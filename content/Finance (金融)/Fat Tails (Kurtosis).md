---
title: Fat Tails (Kurtosis)
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 肥尾
  - 峰度
  - Kurtosis
draft: false
---
## Definition
**肥尾（Fat Tails）**：分布的两端"尾巴"比正态分布更厚，即极端涨跌出现的次数比正态模型预测的多。**峰度（Kurtosis）** 是度量尾部厚度的统计量。比较不同股票的日收益率直方图时，可以和正态分布（高斯）对照，并用峰度概括差异。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 峰度 | Kurtosis | 标准化后的四阶矩，度量尾部极端值的多少 |
| 超额峰度 | Excess Kurtosis | 峰度减 3，使正态分布的值为 0 |
| 尖峰厚尾 | Leptokurtic | 超额峰度 > 0，尾部更厚 |
| 瘦尾 | Platykurtic | 超额峰度 < 0，尾部更薄 |
| 高斯 / 正态分布 | Gaussian / Normal | 峰度 = 3，超额峰度 = 0 |
| 直方图 | Histogram | 收益率的频数分布图，用来观察形状 |

## 怎么读
| 超额峰度 | 名称 | 尾部事件 |
| --- | --- | --- |
| $+$ | Leptokurtic | 落在尾部的观测更多（肥尾） |
| $0$ | 正态 | 基准 |
| $-$ | Platykurtic | 落在尾部的观测更少（瘦尾） |

课程笔记里写的 `+` 肥尾、`-` 瘦尾指的就是**超额峰度**。pandas 的 `Series.kurt()` 用 Fisher 定义（正态 = 0），所以直接返回超额峰度。

```mermaid
flowchart LR
    H["日收益率直方图"] --> C["与正态分布对比"]
    C --> K{"超额峰度"}
    K -->|大于 0| F["肥尾<br/>极端涨跌更多"]
    K -->|等于 0| N["接近正态"]
    K -->|小于 0| T["瘦尾<br/>极端涨跌更少"]
```

## 为什么金融上要在意
- 很多风险模型默认收益是正态的，尾部事件的概率被低估，所以实际中"几十年一遇"的暴跌出现得比预期频繁。
- [[Sharpe Ratio]] 只用均值和标准差，**看不到尾部**：两个 Sharpe 相同的策略，一个可能偶尔暴亏。
- 实证文献把"收益分布有重尾"列为多个市场共有的典型事实之一（Cont, 2001）。

## Gotchas
- 峰度**度量的是尾部，不是"峰尖有多高"**，这是常见误解。
- 峰度对少数极端值很敏感，样本太短时估计不稳。
- 不同软件对峰度的定义不同（有的返回 3 为基准，有的返回 0 为基准），使用前要看文档。

## Connections
- 数据来源：[[Returns]]
- 相关度量：[[Volatility]]（只刻画尺度，不刻画尾部）
- 影响：[[Sharpe Ratio]] 的解读、[[Martingale Strategy]]（小概率的连续亏损就是尾部事件）

## Sources
- Wikipedia: [Kurtosis](https://en.wikipedia.org/wiki/Kurtosis)：正态峰度为 3、超额峰度为 0；超额峰度 > 0 称 leptokurtic（尾更厚），< 0 称 platykurtic
- pandas: [Series.kurt](https://pandas.pydata.org/docs/reference/api/pandas.Series.kurt.html)：Fisher 定义，正态 == 0.0
- R. Cont, "Empirical properties of asset returns: stylized facts and statistical issues", *Quantitative Finance* 1(2), 2001, 223-236（摘要列出尾部性质等典型事实；全文需订阅，此处仅依据摘要）
