---
date: '2026-12-26T09:59:07+08:00'
draft: false
title: '论文阅读：ViLBERT: Pretraining Task-Agnostic Visiolinguistic Representations for Vision-and-Language Tasks'
categories: ["Paper Reading"]
tags: ["ViLBERT","多模态","FAIR","Meta"]
---

![](ViLBERT-paper-cover.png)

# 基本信息
* 论文标题：ViLBERT: Pretraining Task-Agnostic Visiolinguistic Representations for Vision-and-Language Tasks
* 作者单位：Meta
* 论文链接：[https://proceedings.neurips.cc/paper_files/paper/2019/file/c74d97b01eae257e44aa9d5bade97baf-Paper.pdf](https://proceedings.neurips.cc/paper_files/paper/2019/file/c74d97b01eae257e44aa9d5bade97baf-Paper.pdf)
* 来源：NIPS2019

# Motivation：论文要解决的问题是什么
现在的多模态模型训练范式主要是pretrain-then-transfer，就是文本模型先在文本模态里预训练，视觉模型先在视觉模态里预训练，然后再合并起来针对特定多模态任务进行微调。这种对齐效果较差，且因为是针对特定多模态任务进行微调，迁移到新的多模态任务时效果较差，zero-shot效果不佳。

本文基于BERT结构，设计了一个下游任务无关的多模态模型，并参考BERT的预训练任务，设计了两个多模态的预训练任务。通过多模态预训练，只需要简单的迁移学习，就可以在下游任务中取得很好的效果。

# ViLBERT模型结构
ViLBERT的模型结构比较简单，就是把BERT的纯文本单流，改造成文本+视觉的多流。

如下图Fig2所示，Fig2a是标准的Transformer encoder，也就是BERT，Q/K/V都是文本token。Fig2b是ViLBERT结构，简单理解就是两个BERT拼起来的，左边是视觉BERT，它的Q是视觉token，K/V是文本token，相当于cross attention，输出是基于文本的视觉表征；类似的，右边的文本BERT输出基于视觉的文本表征。

![](ViLBERT-fig2.png)

把文本和视觉拆分成两个BERT的好处是对视觉token和文本token进行相对隔离，可以做一些差异化处理。作者认为，文本token是已经高度浓缩的token，信息密度高，所以需要更复杂的前置处理，如下图Fig1的文本流有前置的L-k层的TRM就是单独处理文本token的。而图片token已经是经过单独的图片模型提取的具有含义的图片token emb了，所以不需要单独的前置处理。

![](ViLBERT-fig1.png)

# 数据格式
数据来源之前的文章：Conceptual Captions数据集，包含330w的网络图文pair，就是从网页中抓取了图片以及对应的alt文本描述，组成弱标注的图文pair。

如上图Fig1所示，对于文本，直接开头加\<CLS\>，结尾加\<SEP\>输入给\(BERT_{BASE}\)。对于图片，先用预训练的Faster R-CNN进行目标检测，拿到10~36个高质量的bounding box作为region；对于每个region，使用Faster R-CNN输出的feature map特征的mean pooling作为这个region的token embedding。如上图Fig1所示，所有img token前面再加一个\<IMG\>特殊token。

由于文本天然有顺序，所以文本token的position encoding就复用BERT的就行。但是对于图片，不同bounding box没有自然顺序，对于每一个region emb token，作者首先拿到这个region的左上角和右下角坐标(x1,y1)和(x2,y2)，以及这个region占全图的比例f；然后将(x1,y1,x2,y2,f)这个5d向量通过mlp映射到region emb的维度，再和region emb加起来，最后输入给视觉BERT。

如上图Fig1所示，假设输入的文本序列有\(T\)个token，表示为\(w_0,…,w_T\)，则ViLBERT的文本流输出\(T\)个隐层表征\(h_{w0},h_{w1},…,h_{wT}\)。假设输入的图片检测出\(\mathcal{T}\)个region，则将会输入\(\mathcal{T}\)个region token，表示为\(v_1,v_2,…,v_\mathcal{T}\)，则ViLBERT的图片流输出\(\mathcal{T}\)个隐层表征\(h_{v0},h_{v1},…,h_{v\mathcal{T}}\)。这些输出结果，将会用于后续的预训练任务以及下游的微调任务。

# 预训练任务
ViLBERT的预训练任务与BERT非常像，简直就是BERT的直观多模态版本。

ViLBERT包括2个预训练任务，如下图Fig3所示。Fig3a是Masked multi-modal learning，模仿BERT的masked language modeling，即随机mask掉15%的视觉或文本token，让剩余token预测mask的结果。对于文本token的预测，直接用分类loss交叉熵；对于图片region的预测，使用KL loss。

Fig3b是Multi-modal alignment prediction，模仿BERT的next sentence prediction，即把\<IMG\>和\<CLS\>分别作为视觉和文本的句子表征，然后两者求哈德玛积，然后过mlp，预测图文pair是否为正样本pair，loss是交叉熵。对于第二个任务，负例是把Conceptual Captions数据集中的正样本pair随机替换其中的图片和文本为其他的图片或者文本，但作者没有提正负比例是多少。

预训练参数方面，lr=1e-4，训练10个epoch，两个训练loss等权重。

![](ViLBERT-fig3.png)


# 下游使用
作者在4个下游任务上都测试了transfer learning的效果，包括视觉问答、图像检索等任务，transfer learning的改造基本上大同小异，就是把视觉BERT和文本BERT输出的隐层表征再过个mlp然后接下游任务。Transfer learning的训练lr在2e-5的量级，都得训练20个epoch。作者还在图像检索的任务上测试了一下zero-shot的效果，虽然不如在该任务上的SOTA，但是效果也还凑合（31.86 vs 48.60），如果加上任务微调的话，效果能涨到58.20。

# 评价
* 优点：
    * 将BERT自然迁移到多模态场景，结构规整漂亮，Transfer learning效果好
* 不足：
    * 对图片的预处理依赖目标检测模型Faster R-CNN，有外部依赖
    * 基于BERT这种encoder结构和MLM的填空预训练任务，导致无法做生成任务
    * 第二个预训练任务Multi-modal alignment prediction，需要详细补充负例采样方法，以及正负比例



