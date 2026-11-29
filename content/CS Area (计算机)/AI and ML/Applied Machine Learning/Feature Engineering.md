---
title: Feature Engineering
tags:
  - CS
  - MachineLearning
type: concept
source: reading
Status: growing
draft: true
---

## Definition

Feature Engineering（特征工程）把预测时可获得的原始信息转换成模型更容易学习的输入表示。它通常没有增加事实信息，而是改变归纳偏好或降低学习难度；是否有效要通过固定验证比较。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 输入特征 | Feature | 模型读取的变量，不是评价分数 |
| 特征工程 | Feature Engineering | 构造或转换输入表示 |
| 评估指标 | Metric | 衡量预测质量，如 accuracy、RMSE |
| 分箱 | Binning | 把数值映射到有限区间/类别 |

## Mechanism and Example

电商订单已有 Quantity 与 TotalPrice，可构造 UnitPrice；这让模型更容易区分“买得多”与“单价高”。只有预测时已知的 TotalPrice 才能用，成交后才知道的变量不能用于成交前预测。

```mermaid
flowchart LR
    A[原始字段] --> B[固定公式或训练折内拟合]
    B --> C[新表示]
    C --> D[相同模型与验证]
    D --> E[保留或否决]
```

数值分箱可让线性模型表达不同区间的差异，也会损失区间内信息。树本来会学习阈值，因此手动分箱不一定改善树模型。基于分位数学习的箱边界必须在训练折内拟合；事先固定的业务规则可逐行计算。

## Gotchas

- 不从字段名字猜因果，也不根据姓氏推断族裔。
- 独热编码增加列数后，Random Forest 的默认特征采样行为也可能改变；增益不一定全部来自新字段本身。
- 同一特征在一个模型有用，在另一个模型可能没有收益。
- 同时改很多特征、参数、数据划分，无法判断变化来源。

## Connections

### Evaluated by
- [[Feature Ablation]]
- [[Cross-Validation]]

### Implemented with
- [[Machine Learning Pipeline]]

### Case studies
- [[Titanic Competition Case Study]]：Title 和 FamilySize 的表示实验。

## Sources

- [scikit-learn：Preprocessing / Discretization](https://scikit-learn.org/stable/modules/preprocessing.html#discretization)
- [scikit-learn：RandomForestClassifier / max_features](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
