---
title: Cross-Validation
tags:
  - CS
  - MachineLearning
type: concept
source: reading
Status: growing
draft: true
---

## Definition

Cross-Validation（交叉验证）反复把训练数据分为拟合部分与验证部分，估计训练流程对未见样本的预测表现。评估对象包含预处理、特征构造和模型，不能只验证模型末端。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 分层划分 | Stratified Split | 尽量保留各折的类别比例 |
| 分组验证 | Grouped Validation | 整个实体/群组只落在训练或验证一侧 |
| 折外预测 | Out-of-Fold Prediction / OOF | 一行由训练时没有见过它的模型预测 |
| 嵌套交叉验证 | Nested CV | 外层评估，内层选择特征/超参数 |

## Choose the Split for the Question

| 数据和预测目标 | 起点 | 关键限制 |
| --- | --- | --- |
| 近似独立的二分类行 | StratifiedKFold | 分层不能消除实体依赖 |
| 同一客户多行，预测新客户 | GroupKFold / StratifiedGroupKFold | 同一客户不能跨训练和验证 |
| 预测未来记录 | 时间顺序划分 | 不能用未来信息帮助过去 |

```mermaid
flowchart LR
    A[训练数据] --> B[按任务划分折]
    B --> C[训练部分拟合完整流程]
    C --> D[验证部分只变换与预测]
    D --> E[记录逐折指标与OOF]
```

五折每次用四折训练，剩余一折验证。不同方案要用相同折才能方便配对比较。重复多组随机划分可以观察划分敏感性，但仍是同一批样本。OOF 可以做误差分析和模型集成；若用它反复选择方案，其分数也不再是未参与选择的最终评估。

## Gotchas

- 分组验证衡量“新群组”，随机行划分可能衡量“已有群组的另一行”，二者问题不同，不能不加说明直接比较。
- 特征来自验证标签时，即使外面写了 KFold，也可能已经泄漏。
- 相关家庭/客户重复出现时，独立样本假设可能不成立。

## Connections

### Protects
- [[Feature Ablation]]

### Requires
- [[Machine Learning Pipeline]]
- [[Data Leakage]]

### Case studies
- [[Titanic Competition Case Study]]：种子 42–46 的重复分层五折；未额外验证新家庭泛化。

## Sources

- [scikit-learn：Cross-validation，含 grouped 与 time-series 数据](https://scikit-learn.org/stable/modules/cross_validation.html)
- [scikit-learn：cross_val_predict](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.cross_val_predict.html)
