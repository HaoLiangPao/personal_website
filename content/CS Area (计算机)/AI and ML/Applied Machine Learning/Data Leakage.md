---
title: Data Leakage
tags:
  - CS
  - MachineLearning
type: concept
source: reading
Status: growing
draft: true
---

## Definition

Data Leakage（数据泄漏）指构建模型或预处理时使用了真实预测时不可获得的信息，导致验证表现偏乐观。标签直接进入输入、验证数据影响预处理、未来数据影响过去预测，都是常见路径。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 目标泄漏 | Target Leakage | 输入直接或间接包含待预测标签 |
| 预处理泄漏 | Preprocessing Leakage | 训练所用统计量包含验证部分 |
| 交叉拟合 | Cross-Fitting | 对一部分数据的转换由其他部分拟合 |
| 时间泄漏 | Temporal Leakage | 使用预测时刻以后的信息 |

## Concrete Failure and Fix

假设某客户只有一条样本，标签是 1。先用全部数据求“该客户的平均标签”，再做 CV，该行的输入就直接含 1；这不是模型学会预测客户。即使组内不止一行，验证标签进入全局组均值仍会污染验证。

```mermaid
flowchart TD
    A[先划分训练与验证] --> B[只用训练部分拟合]
    B --> C[训练行用内部交叉拟合编码]
    B --> D[验证行用训练部分映射]
    C --> E[拟合模型]
    E --> F[验证预测]
    D --> F
```

修复时，在外层训练部分里做训练行的 Target Encoding 交叉拟合；外层验证只用外层训练学到的映射。仅从组均值中减掉当前行标签，不能保证其他验证行的标签没有进入映射。未知组使用训练部分的平滑先验。

## Gotchas

- Pipeline 能管理组件的拟合边界，无法自动纠正预先算好、已经泄漏的输入列。
- 训练/验证来自同一家庭不一定自动等于标签泄漏：要先说明预测场景是已有家庭的新成员，还是新家庭；然后选择相应验证方式。
- 查真实测试乘客的历史结局，不能证明从训练特征学到了一般预测能力。

## Connections

### Prevented by
- [[Machine Learning Pipeline]]
- [[Cross-Validation]]

### High-risk transformation
- [[Target Encoding]]

### Case studies
- [[Titanic Competition Case Study]]：公开 Notebook 中全标签群组生还率的审查。

## Sources

- [scikit-learn：Common pitfalls / Data leakage](https://scikit-learn.org/stable/common_pitfalls.html#data-leakage)
- [scikit-learn：TargetEncoder 的内部交叉拟合](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.TargetEncoder.html)
