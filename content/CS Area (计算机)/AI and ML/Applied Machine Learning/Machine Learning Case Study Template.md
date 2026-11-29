---
title: Machine Learning Case Study Template
tags:
  - CS
  - MachineLearning
type: howto
source: reading
Status: growing
draft: true
---

## Purpose

复制本模板，为每场比赛建立一篇可检索案例；title 改为英文比赛名，draft 保留 true。source 可按实际来源调整，案例用 type: howto、CaseStudy 标签，以适配当前知识库属性约定。

## Key Terms

| 中文 | English | 记录要求 |
| --- | --- | --- |
| 数据画像 | Data Profile | 任务、规模、缺失、类别、时间与群组 |
| 假设 | Hypothesis | 为什么这次改动可能有效 |
| 实验标识 | Experiment ID | 对应独立配置与逐折结果 |
| 停止规则 | Stopping Rule | 学习目标、预算或收益条件 |

## Data Profile

填写 competition slug、URL、日期、规则、预测目标、metric 及方向、行数/类别比例/缺失/基数、实体/时间依赖、预测时可获得信息、数据哈希、最简单基线。

## Experiment Log

| ID / 文档 | 算法第几次 | 特征/参数变化 | 同一验证结果 | 云端结果 | 排名快照时间 |
| --- | --- | --- | --- | --- | --- |
| 待填 | | | | 未提交 | 未知 |

## Hypotheses and Decisions

逐项记录参照→候选 ID、固定了什么、每折变化、支持/没有支持/未测、适用条件、运行代价。公开方案写清作者报告、实际读到代码、自己的复现三者。负结果也保留。

```mermaid
flowchart LR
    A[数据画像] --> B[提出假设]
    B --> C[固定验证实验]
    C --> D[正负结果与局限]
    D --> E[迁移条件与停止决定]
```

## Closeout

写较优本地方案、较优已提交方案、两者是否一致、最终结论、未测项、停止日期和原因。不要把本地提升写成公榜提升。

## Connections

### Reusable methods
- [[Feature Ablation]]
- [[Cross-Validation]]
- [[Data Leakage]]

### Example
- [[Titanic Competition Case Study]]

## Sources

填实际读到的一手文档/论文、官方比赛、运行记录路径；没有查证的内容明确标注。模板是本项目的记录约定，不是研究结论。
