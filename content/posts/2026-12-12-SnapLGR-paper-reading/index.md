---
date: '2026-12-12T10:46:15+08:00'
draft: false
title: '论文阅读：LLM-Based Generative Retrieval for Snapchat Content Recommendation'
categories: ["Paper Reading"]
tags: ["Snap","SnapLGR","生成式","推荐系统"]
---
![](SnapLGR-paper-cover.png)

# 基本信息
* 论文标题：LLM-Based Generative Retrieval for Snapchat Content Recommendation
* 作者单位：Snap
* 论文链接：[https://arxiv.org/abs/2607.28895](https://arxiv.org/abs/2607.28895)
* 来源：arXiv


# Motivation：论文要解决的问题是什么
预训练LLM展现了很强大的能力，因此将其应用到推荐系统有很大的前景，但同时也面临了很大的挑战：例如如何让LLM理解推荐系统的item id，如何在给定时延约束下高效生成候选item。

本文详细介绍了将开源预训练LLM改造成生成式召回模型的全过程，主要包括3个步骤：1）将item id量化编码成sid；2）通过CPT让LLM理解SID；3）通过SFT让LLM学会序列推荐任务。

总体来说，论文的算法创新性一般，但可以作为一个比较全面的工程手册，对刚接触这个方向的新同学很有帮助。

# 整体流程
SnapLGR的应用场景是SnapChat的短视频推荐场景，其整体流程如下图所示：
* Stage1: Tokenization，将视频item id量化编码成SID
* Stage2: CPT，通过持续预训练，让LLM理解SID
* Stage3: SFT，通过有监督微调，让LLM学会根据历史行为的SID，生成用户可能点击的下一个视频的SID

下面详细介绍每一个环节。

![](SnapLGR-fig1.png)

# Stage1: Tokenization视频分词
对应Fig1左上角Stage1部分。给定一个视频\(v_i\)，使用Gemini 2.5 Flash生成视频描述\(t_i\)，然后把\(v_i\)和\(t_i\)给Qwen3-VL-Embedding-8B，产出视频i的多模态embedding表征\(\boldsymbol{e}_i=\boldsymbol{\phi}(v_i,t_i)\)。注意，Qwen3-VL-Embedding-8B在这个环节是冻结的。

得到视频的多模态表征之后，通过RQ-VAE训练SID，SID码本设计为[1024, 512, 256]。

为了让SID感知推荐系统中的协同信号，本文事先通过用户交互行为构建了U-I二部图，然后通过个性化pagerank算法（PPR）挖掘出高质量的i2i二元组。在训练RQ-VAE的时候，除了RQ-VAE的重构loss、commit loss，还额外增加了i2i的对比学习loss。具体方法是通过SID的码本恢复回原始emb，然后用i2i协同信号进行InfoNCE loss训练。

核心思想是让SID既包含语义信息，又包含协同信息。常规做法是微调多模态模型，让多模态表征就同时包含两种信息，本文是冻结了多模态模型，在生产SID的时候融合了协同信息，是一样的道理。

另外，本文是通过PPR挖掘高质量i2i，类似的[京东的MMRM](https://arxiv.org/abs/2607.11030)也是通过图采样挖掘高质量i2i。

# Stage2: CPT持续预训练理解SID
由于开源预训练LLM基本都是在通用语料上预训练的，无法理解Stage1产出的SID。为此，本文通过持续预训练CPT（continued pretraining）微调LLM，让LLM理解SID。

具体方法是，首先将所有的SID token加入到LLM的词表中，本文使用的是Qwen3-0.6B。然后以Qwen3-0.6B原有词表emb的均值和方差为参数的正态分布初始化新加入的SID token的embedding。

CPT训练过程如图Fig1 Stage2。主要任务是根据视频SID生成视频描述，prompt如图Fig5。为了不遗忘LLM原有的世界知识，作者在CPT的时候，冻结了LLM所有参数，只训练新增的SID token embedding。这是和大多数其他论文的不同之处。

![](SnapLGR-fig5.png)

# Stage3: SFT有监督微调学会推荐

通过Stage2，LLM基本理解了SID，接下来就是训练LLM学会根据用户历史行为生成下一个可能点击的视频SID了。

具体如图Fig1 Stage3所示，根据用户历史上点击视频的SID序列，预测下一次可能点击的视频的SID。此时所有LLM参数都需要更新。

在SFT阶段，NTP loss只作用于待预测的下一个视频的SID token，不作用于历史行为序列的SID token。其实就是历史行为序列作为输入特征，下一个视频作为label。只有label的NTP，不是完整历史行为序列的NTP。

# 离在线系统
SnapLGR的离在线系统如图Fig2所示。离线部分，根据用户过去的历史行为，批量调用SnapLGR模型，产出用户未来可能点击的视频SID，并根据映射关系拿到具体的视频ID。本质上相当于U2I召回，然后把召回结果存到线上索引库里。本文推理的时候beam size=32。

在线的时候，根据请求的用户ID，查询索引库，然后进行U2I召回。模型和索引都是天级别更新。

![](SnapLGR-fig2.png)

# 性能优化
离线训练性能优化：
* 使用torch.compile，提速1.29倍，但是笔者在自己的项目中试着开了这个选项，反而变慢了。。。
* Flash attention 2变长支持功能
* 动态序列packing，把多条样本的不等长序列拼接成连续样本，减少padding空计算
* A100升级成H100

![](SnapLGR-tab6.png)

在线性能优化：
* 使用TensorRT-LLM推理引擎
* 去中心化的worker拓扑结构，避免单节点瓶颈
* 异步I/O消费

![](SnapLGR-tab7.png)

# 结果

论文实验比较多，摘录几个印象深刻的结论如下：

* SFT可能遗忘CPT的知识，但CPT对SFT有帮助

这个结论听起来有点矛盾，但细想其实不矛盾。首先CPT是帮忙LLM理解SID，SFT是让LLM学会序列推荐，两个任务本身的目的不一样。

从CPT的指标来看（Table2）：只用CPT训练指标肯定是最好的；CPT后继续用SFT训练之后，CPT的能力基本忘得差不多了（CPT+SFT），和不进行CPT，只进行SFT的能力是差不多的（SFT Only）。也就是说明经过SFT之后，CPT的能力损失了很多，基本上已经遗忘了CPT的知识。

但是，从SFT的指标来看（Table4），加了CPT之后，SFT的指标有明显提升，表中Lift (2)→ (3)就是提升幅度。

文中结论和我们的实验结论基本一致，其实细想也是合理的：SFT阶段利用到了CPT的能力，但遗忘了CPT的大部分能力。即“用到了有用的，遗忘了没用的”。

![](SnapLGR-tab24.png)

* 在生成式召回GR任务上，decoder-only结构的Qwen3比encdoer+decoder结构的T5，有显著优势，且scaling收益很大，如下Fig4所示。这也是本文提到的收益最大的一个经验。

![](SnapLGR-fig4.png)

# 评价
* 优点
    * 论文详细介绍了LLM落地GR的各个环节，包括每个环节使用的模型、参数量、评价指标等，对于刚接触GR的新同学有很大帮助
    * RQ-VAE生成SID的时候，融合了协同信号
    * CPT阶段冻结了LLM参数，只微调SID token的embedding，这个有点意思
    * 训练和推理的性能优化，对工程同学有一定帮助
* 不足
    * 算法创新性不足，基本是已有方法的系统整合，感觉像是一篇工程手册
    * 训练和推理加速的技巧太常规了，大部分人都能想到吧，既然写论文应该有点独创的优化技巧吧

