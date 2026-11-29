---
title: Target Encoding
tags:
  - CS
  - MachineLearning
type: concept
source: reading
Status: growing
draft: true
---

## Definition

Target Encoding（目标编码）把类别替换为基于训练标签估计的统计量，例如类别内生还比例或平均消费额。它能压缩高基数类别，但标签参与转换，必须特别防止目标泄漏。

**学习状态：已阅读方法与官方实现说明，尚未在本项目中运行。** Titanic 的 Title 提取是固定字符串规则，不是 Target Encoding。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 目标编码 | Target Encoding | 用标签统计表示类别 |
| 平滑 | Smoothing | 混合类别均值与全局先验 |
| 交叉拟合 | Cross-Fitting | 用其他数据部分构造当前行的编码 |
| 先验 | Prior | 未知/稀有类别回退的训练标签统计 |

## Example and Safe Boundary

订单某渠道有 2 行，平均退款率 1.0，全局退款率 0.2。一个示意平滑公式为 `(2×1.0 + 10×0.2)/(2+10) = 0.3333`；10 是平滑强度，这只是例子，不是推荐参数或 sklearn 自动平滑的完整公式。

```mermaid
flowchart TD
    A[外层训练部分] --> B[内部划分]
    B --> C[其他内折标签估计映射]
    C --> D[当前内折的训练编码]
    A --> E[全外层训练标签估计映射]
    E --> F[外层验证只查映射]
```

在外层训练里，对训练行使用内部交叉拟合；外层验证用外层训练学到的映射，不接触验证标签。最终训练也用交叉拟合编码，最终测试用完整训练映射。sklearn TargetEncoder 的 fit_transform 包含内部 cross-fitting，因此不等于 fit(...).transform(...)。

## Gotchas

- 简单先按全训练集 groupby 标签、再做 CV，会把验证标签混入特征。
- 只排除自己标签不够：同一验证折的其他标签也不能使用。
- 群组依赖要结合部署目标选择分组验证；高基数类别、小组样本数和分布变化都可能让均值不稳定。
- 不为了得到更高公榜分数反复修改测试行标签。

## Connections

### Requires
- [[Data Leakage]]
- [[Cross-Validation]]

### Alternative representation
- [[Feature Engineering]]

### Case studies
- [[Titanic Competition Case Study]]：阅读家庭/票号生还率后的候选方法记录。

## Sources

- [scikit-learn：TargetEncoder](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.TargetEncoder.html)
- [scikit-learn：Target Encoder's Internal Cross fitting](https://scikit-learn.org/stable/auto_examples/preprocessing/plot_target_encoder_cross_val.html)
