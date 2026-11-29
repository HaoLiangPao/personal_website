---
title: Random Forest
tags:
  - CS
  - MachineLearning
type: concept
source: reading
Status: growing
draft: true
---

## Definition

Random Forest（随机森林）训练多棵带随机性的决策树，分类时汇总各树的类别概率。样本重采样和分裂时的特征子集降低树之间的相关性，使模型能学习非线性与交互，同时缓和单棵树的方差。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 自助采样 | Bootstrap | 有放回抽取训练样本，默认开启 |
| 树深 | max_depth | 控制分支复杂度 |
| 叶节点最少样本 | min_samples_leaf | 限制过细的局部规则 |
| 候选特征数 | max_features | 每次分裂搜索的特征数量 |

## Mechanism and Tuning

```mermaid
flowchart LR
    A[训练数据] --> B[抽样并训练树甲]
    A --> C[抽样并训练树乙]
    A --> D[抽样并训练更多树]
    B --> E[平均类别概率]
    C --> E
    D --> E
    E --> F[预测类别]
```

例如欺诈检测中，树可以学习“金额高且账号新”的交互，不要求单一线性边界。先用限制深度与叶节点样本数的配置做基线，在固定 CV 上比较容量，再增加 n_estimators 看稳定性和运行代价。更多树不保证解决数据偏差或标签泄漏。

分类器默认 max_features=sqrt，特征经过独热编码后的列数会影响每次分裂考虑多少候选列。加入一组类别输入后，即使其他显式参数相同，整个森林的搜索过程也改变。

## Gotchas

- 小数据仍会过拟合；不能因为“集成很多树”就跳过验证。
- 树通常不需要标准化，但类别字段仍需适当编码。
- 内置 impurity importance 不是因果重要性；相关特征可分摊重要性。
- 小样本或高缺失字段的表现要结合具体编码检查，不能简单说“RF 最适合表格”。

## Connections

### Trained through
- [[Machine Learning Pipeline]]

### Compared with
- [[Feature Ablation]]
- [[Cross-Validation]]

### Case studies
- [[Titanic Competition Case Study]]：300 棵树、depth=5、min_samples_leaf=5 的局部结果。

## Sources

- [scikit-learn：RandomForestClassifier，参数及说明](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
- [scikit-learn：Permutation feature importance，含 impurity importance 的局限](https://scikit-learn.org/stable/modules/permutation_importance.html)
