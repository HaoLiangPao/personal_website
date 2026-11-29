---
title: Machine Learning Pipeline
tags:
  - CS
  - MachineLearning
type: concept
source: reading
Status: growing
draft: true
---

## Definition

Machine Learning Pipeline（机器学习流水线）把特征构造、预处理、估计器组成统一的 fit/predict 对象，使训练和预测执行一致的步骤。工程上也常用 pipeline 泛指实验、记录、部署流程；需要说明具体指哪一层。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 转换器 | Transformer | 通过 fit/transform 学习并应用输入转换 |
| 估计器 | Estimator | 最后拟合并预测的模型 |
| 列转换器 | ColumnTransformer | 给不同列组合不同预处理 |
| 实验登记 | Experiment Registry | 稳定 ID 对应配置、指标和产物 |

## Mechanism

```mermaid
flowchart LR
    A[订单原始字段] --> B[特征构造]
    B --> C[数值填充与缩放]
    B --> D[类别填充与编码]
    C --> E[分类模型]
    D --> E
    E --> F[预测]
```

把完整对象交给 CV，每折克隆并只用训练部分 fit；验证部分用已学习的转换。数值填充用训练折中位数；编码词表也来自训练折。未知类别使用预先定义的处理方式。固定逐行公式通常不需要估计参数，但仍放在流程中保证训练与预测一致。

Logistic Regression 和 Random Forest 可以共享预处理构造器，通过替换最后的 estimator 比较。它们不一定需要相同预处理：LR 对缩放敏感，树通常不需要缩放；为了特征消融保留共同流程是实验选择，不是树模型的强制要求。

## Gotchas

- 定义了一个叫 ml_pipeline 的包，不代表所有比赛已经调用它；必须追踪真实入口。
- 实验 ID、数据哈希、折、参数和结果记录不由 sklearn Pipeline 自动提供，需要额外登记。
- 在创建 Pipeline 前用全标签生成统计列，泄漏仍然存在。

## Connections

### Organizes
- [[Feature Engineering]]
- [[Random Forest]]

### Evaluated by
- [[Cross-Validation]]

### Case studies
- [[Titanic Competition Case Study]]：Titanic 调用 sklearn Pipeline，独立于仓库的回归包。

## Sources

- [scikit-learn：Pipelines and composite estimators](https://scikit-learn.org/stable/modules/compose.html)
- [scikit-learn：Common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html)
