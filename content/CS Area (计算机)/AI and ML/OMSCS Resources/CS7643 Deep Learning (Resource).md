---
title: CS7643 Deep Learning (Resource)
tags:
  - CS
  - OMSCS
type: resource
source: omscs
Status: seed
draft: true
aliases:
  - CS7643 Resource
---
## 这是什么
OMSCS CS7643 (Deep Learning) 的材料索引：小组项目报告、作业 3 的实验对比、问题集 0。概念总览见 [[Deep Learning]]。

> [!warning] 学术诚信
> 作业答案和小组项目报告只存放在存档里，不要发布。小组成员信息和 PEAC 说明含个人信息，也不要发布。

## 材料位置
路径相对于 `4. Archives (存档)/CS7643-DL/`。

| 材料 | 位置 | 内容 |
| --- | --- | --- |
| 作业 3 对比 | `A3 Comparision.md` | Seq2Seq 实验：RNN、LSTM、带注意力的 RNN 对比，网格搜索结果，最佳 Transformer 与最佳 Seq2Seq 的比较 |
| 小组项目 | `Group Project/`、`Overleaf/Project-Report/` | 报告 LaTeX 源码、图、bib |
| 问题集 0 | `Overleaf/PS0/` | 选择题和证明题的解答尝试 |
| 其他 | `GaTech PEAC Instruction.md`、`Team Member.md` | 课程流程和团队信息，不做提炼 |

## 小组项目：语音识别的自监督预训练
**问题**：减少语音识别对人工标注数据的依赖。

**方法**：两阶段。先用自监督任务（重建被遮盖的频谱图）学通用音频特征，再用监督学习微调去转写文字。数据是 LibriSpeech 的 dev-clean。

**实验**：
1. 比较卷积层加不同时间模块 (RNN / LSTM / Transformer)。
2. CNN 前端是否有帮助。
3. 预训练时遮盖比例的影响。
4. 有标注与无标注数据的划分比例的影响。

**结论**：RNN 和 LSTM 的频谱重建做得好，但下游转写的字符错误率 (CER) 最低的是 Transformer。CNN 对 RNN 有帮助，自注意力在最终准确率上占优。中高遮盖比例的预训练能学到更丰富的表示。

参考的工作：Deep Speech 2、wav2vec 2.0、Jasper、Conformer。

## 作业 3 的关键对比
- RNN、LSTM、带注意力的 RNN 的差异，以及为什么 Transformer 在最优配置下胜过最好的 Seq2Seq。
- 详细的数学和架构比较在 `A3 Comparision.md`，是提炼 LSTM、注意力、Transformer 笔记的好来源。

## 对应到现有笔记
已有：[[Convolutional Neural Network (CNN)]]、[[Transformers]]、[[Deep Learning]]。其中 [[Transformers]] 只有 37 行，应该扩充。缺失的概念见 [[OMSCS 原子笔记建议清单]]。

## 链接
- [[CS7641 Machine Learning (Resource)]]
- [[CS7642 Reinforcement Learning (Resource)]]
