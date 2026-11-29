---
title: Feature Ablation
tags:
  - CS
  - MachineLearning
type: concept
source: reading
Status: growing
draft: true
---

## Definition

Feature Ablation（特征消融）在尽量保持其他条件一致时，加入、移除或替换一组特征，比较整个训练配置的预测表现。它可以测试增量价值，但不是特征对现实结果的因果效应。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 消融实验 | Ablation | 控制其他条件后增删一个组件 |
| 参照模型 | Baseline | 比较用的固定配置 |
| 配对差值 | Paired Difference | 相同验证折下新旧分数之差 |
| 选择偏差 | Selection Bias | 多次挑最高分使表现估计偏乐观 |

## A Small Factorial Experiment

想比较订单的“单价特征 A”和“客户历史次数 B”，可固定模型与折划分，跑 baseline、+A、+B、+A+B。这样能看出 A 在已有 B 时是否仍有增量；结果可能有交互，不应直接把独立提升相加。

```mermaid
flowchart TD
    A[固定数据与模型] --> B[基础版]
    A --> C[加入特征甲]
    A --> D[加入特征乙]
    A --> E[同时加入甲乙]
    B --> F[按相同折比较差值]
    C --> F
    D --> F
    E --> F
```

记录每折差值以及多组种子的方向，报告 accuracy 的差用“百分点”。重复五折仍共享样本；不能把 25 个折当成独立实验做简单显著性结论。比较多种候选后，若需要最终无偏估计，使用未参与选择的测试集或 nested CV。

## Gotchas

- 这是本项目采用的实验设计规范，不是一个调用后自动证明因果的算法。
- 增加特征会改变模型容量、正则化效果或树的候选特征采样；记录整个配置。
- 缺少标签或未提交时，云端结果写“未知”。一次提高不代表跨数据集有效。

## Connections

### Tests
- [[Feature Engineering]]

### Depends on
- [[Cross-Validation]]
- [[Data Leakage]]

### Case studies
- [[Titanic Competition Case Study]]：基础、FamilySize、Title、Title + FamilySize 的四格对比。

## Sources

- 本项目的 TIT-RF-001 / 002 / 005 / 006：实验设计与数字见 [[Titanic Competition Case Study]]。
- [scikit-learn：Nested versus non-nested cross-validation](https://scikit-learn.org/stable/auto_examples/model_selection/plot_nested_cross_validation_iris.html)
