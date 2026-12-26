---
date: '2026-12-26T10:41:29+08:00'
draft: false
title: '论文阅读：OneTrans: Unified Feature Interaction and Sequence Modeling with One Transformer in Industrial Recommender'
categories: ["Paper Reading"]
tags: ["字节","OneTrans","推荐系统","特征交叉","序列建模","Scaling"]
---
![](OneTrans-paper-cover.png)

# 基本信息
* 论文标题：OneTrans: Unified Feature Interaction and Sequence Modeling with One Transformer in Industrial Recommender
* 作者单位：字节
* 论文链接：[https://arxiv.org/abs/2510.26104](https://arxiv.org/abs/2510.26104)
* 来源：WWW2026

# Motivation：论文要解决的问题是什么
工业级推荐系统的模型结构大致如下Fig1a所示，行为序列特征通过序列建模模块压缩成用户表征，和非序列特征过特征交叉模块，然后再接上层的多目标模块。作者称这种结构是encode-then-interaction的结构。基于此，推荐系统的Scaling主要分两条路线，一条是序列建模scaling，例如LONGER；另一条是特征交叉scaling，例如Wukong, RankMixer。作者认为，这种encode-then-interaction结构和两个模块分开scaling的策略，一是导致序列特征和非序列特征无法深度交互，二是模块碎片化导致训推的延时和效率都比较低。

因此，本文提出OneTrans的结构，统一使用一个Transformer block进行序列建模和特征交叉，如图Fig1b所示。统一的结构既能深度交互序列和非序列特征，又方便借助LLM社区进展，提升训推效率。

![](OneTrans-fig1.png)

# OneTrans系统结构
OneTrans的系统结构如图Fig2a所示，核心思想是，把输入特征划分为两类，一类是序列特征S，例如点击行为序列、下单行为序列等；另一类是非序列特征NS，例如用户画像、候选商品画像、上下文信息等。然后通过不同的Tokenizer，转换成统一的token，再输入到Transformer block中。

PS：通过NS特征描述，就知道OneTrans还是传统判别式的模型，不是生成式模型。

![](OneTrans-fig2.png)


# 特征与分词
对于非序列特征，主要包括两类，一类是数值特征，例如商品价格、点击率等，通过分桶查emb的方式进行处理；另一类是id类特征，例如用户id、商品类目id等，通过one-hot编码查emb的方式进行处理。

由于非序列特征的数量很多，通常有数百个，为了高效处理，通常有两种做法：
* Group-wise Tokenizer：对特征进行分组，每一组特征concat起来过mlp转换成Transformer的输入token，类似于之前的特征分域的做法
$$
\text{NS-tokens} = \left[ \mathrm{MLP}_1(\mathrm{concat}(\mathbf{g}_1)), \dots, \mathrm{MLP}_{L_{NS}}(\mathrm{concat}(\mathbf{g}_{L_{NS}})) \right]. \tag{6}
$$

* Auto-Split Tokenizer：将所有特征一起concat起来，过mlp之后再把隐藏表征拆分成多个token：

$$
\text{NS-tokens} = \mathrm{split}\!\left(\mathrm{MLP}(\mathrm{concat}(\mathcal{N}\mathcal{S})),\, L_{NS}\right). \tag{7}
$$

Group-wise的方法引入了专家知识，有可能效果更好，但是模块更碎片化，训推效率可能不如Auto-Split方法。Auto-Split方法简单无脑，而且只有一个大的MLP计算，训推效率更好。作者实验也发现Auto-Split方法更好。

通过公式7，把所有非序列特征转换成\(L_{NS}\)个隐式token，token表征维度是d。

对于序列特征，如下公式8，假设共有n种序列，每种序列\(S_i\)有\(L_i\)个行为，则第i种序列的第j个行为的表征\(e_{ij}\)可以通过把该行为的所有side info的表征concat起来表示。

$$
\mathcal{S} = \{\mathrm{S}_1, \dots, \mathrm{S}_n\}, \quad \mathrm{S}_i = \left[\mathbf{e}_{i1}, \dots, \mathbf{e}_{iL_i}\right]. \tag{8}
$$

为了统一序列表征的维度，把所有行为\(e_{ij}\)都会过一个MLP。对于第i种序列的所有行为，共享一个\(\mathrm{MLP}_i\)，将行为表征\(e_{ij}\)映射到统一的d维，与非序列特征token的维度相同，如下公式9：

$$
\tilde{\mathbf{S}}_i = \left[ \mathrm{MLP}_i(\mathbf{e}_{i1}), \dots, \mathrm{MLP}_i(\mathbf{e}_{iL_i}) \right] \in \mathbb{R}^{L_i \times d}. \tag{9}
$$

如何把n种序列的所有行为合并排序，作者提出了两种策略：
* Timestamp-aware：把所有n种序列的所有行为混在一起，统一按发生时间排序，为了区分该行为是来自哪种序列，会加上序列id的编码，类似segmant id
* Timestamp-agnostic，按序列意图重要性排序，purchase → add-to-cart → click，即所有下单行为排在所有加购行为前面，最后是点击行为。因为OneTrans有个金字塔缩减序列token的过程，作者认为将更重要、质量更高的下单行为排在前面，通过casual attention，能指导后面更不重要的加购、点击行为的过滤和浓缩。为了区分不同类型的行为，如图Fig2a所示，在不同类型行为中间增加了[SEP]分隔符token。

最终，序列token表示如下公式10，其中的Merge就是上述两种策略之一。得到\(L_S\)个序列token，token表征维度为d。其中\(L_S\)等于所有序列的行为数量之和，再加上[SEP]分隔符的数量。

$$
\text{S-Tokens} = \mathrm{Merge}(\tilde{\mathbf{S}}_1, \dots, \tilde{\mathbf{S}}_n) \in \mathbb{R}^{L_S \times d}, \quad L_S = \sum_{i=1}^{n} L_i + L_{\mathrm{SEP}}. \tag{10}
$$

作者通过消融实验，发现Timestamp-aware的方式效果更好，如果是这种方式的话，应该就没有[SEP]了。

# OneTrans金字塔缩减结构
通过上述处理，序列特征和非序列特征都转换成统一的d维token序列，其中包括\(L_S\)个序列token和\(L_{NS}\)个非序列token，而且序列token在前，非序列token在后，如下公式3。

$$
\mathbf{X}^{(0)} = [\text{S-tokens}\,;\,\text{NS-tokens}] \in \mathbb{R}^{(L_{\mathrm{S}} + L_{\mathrm{NS}}) \times d}. \tag{3}
$$

上述\(L_S+L_{NS}\)个token输入到OneTrans模块中，OneTrans结构如图Fig2b所示，整体和Transformer差不多，主要是把参数初始化方法改了：所有\(L_S\)个序列token的Q/K/V权重参数共享，每个非序列token的Q/K/V权重参数各自独立。上述策略对Multi Head Attention和FFN都是生效的。

上面的策略为什么设计成非序列token的Q/K/V参数独立，而序列token的Q/K/V参数共享，还需要和下面的OneTrans金字塔缩减结构搭配使用。

由于原始行为序列很长，为了提升训推效率，OneTrans设计了金字塔缩减结构，随着层数的增加，上层的token长度逐渐缩短，最终序列token长度压缩为0，即所有信息均压缩到非序列token中。因此，非序列token的参数容量要足够大，才能压缩存储足够多的信息，所以需要设计成每个非序列token的Q/K/V参数独立；相对来说，序列token的信息量就没那么多，Q/K/V参数可以共享。

由于OneTrans使用的是decoder-only的结构，序列token在非序列token的前面，配合causal attention因果注意力机制，非序列token天然能看到序列token，故正好可以和上述金字塔缩减结构配合使用。


金字塔缩减具体的策略就是，比如第一层输入有\(L_S+L_{NS}\)个token，输出也有\(L_S+L_{NS}\)个隐藏表征；但是第二层可能只用\((L_S-K)+L_{NS}\)个token，也就是丢掉开头的K个序列token的输出，认为这些信息都压缩到后续的\((L_S-K)+L_{NS}\)个token中了。随着层数的堆叠，丢掉的序列token数量越来越多，最终只剩\(L_{NS}\)个序列token输出。具体实操的话，文章非常含糊地提到每次缩减token长度到32的倍数。

# 结果
核心结果如下表2所示。由于OneTrans最大的卖点是统一了序列模型的scaling和特征交叉的scaling，故其对比的base是在DCNv2+DIN的基础上，一方面是把特征交叉进行scaling，另一方面是把序列建模进行scaling。最终是本文统一的OneTrans模型。OneTrans不但AUC指标有大幅提升，而且由于结构统一，减少了kernel lanuch；且配合LLM的优化策略（如flash attention，混合精度，kv cache等），训推效率也有大幅提升。

![](OneTrans-table2.png)

# 评价
* 优点：
    * 没有跟风纯生成式推荐，仍然是判别式模型，但是借鉴了LLM的很多策略，包括统一模型结构、训推效率优化等。
    * 非序列特征使用一个大的MLP进行投影变换，然后再拆分多个token的Auto-Split Tokenizer策略效率和效果都不错
    * Decoder-only的金字塔缩减结构从原理上听起来挺合理的，提升效率的同时不太会损害效果
    * OneTrans参数量不大，\(\mathrm{OneTrans}_S\)才0.1B，\(\mathrm{OneTrans}_L\)也才0.3B，字节很务实啊，没有盲目跟风大参数量模型。
* 不足：
    * 金字塔缩减结构真的不会损害效果吗？如果有这么好事情，为什么LLM领域不用这种结构节省参数量和计算量呢？是不是搜推领域的特有现象，即行为序列中很多token的信息量较少、作用有限，所以极致压缩之后对最终效果影响很小？而文本领域的LLM，文本token的信息密度很大，如果也用这种金字塔缩减，对效果折损影响较大？
    * Cross-candidate的KV cache这个挺好理解的，但是cross-request为什么也能做到KV cache，这个没有讲太清楚。对应到LLM不同样本是不是天然就是cross-request的KV cache？





