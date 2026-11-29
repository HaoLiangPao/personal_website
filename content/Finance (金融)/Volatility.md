---
title: Volatility
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 波动率
draft: false
---
## Definition
**波动率（Volatility）**：收益率围绕其均值上下摆动的幅度，最常用日收益率的**标准差**来度量。它是金融里"风险"最常见的代理变量：价格摆得越厉害，结果越不确定。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 标准差 | Standard Deviation | 偏离均值的典型距离，波动率的度量 |
| 日波动率 | Daily Volatility | 日收益率的标准差 `std_daily_ret` |
| 年化波动率 | Annualized Volatility | 把日波动率换算成以年为单位 |
| 滚动窗口 | Rolling Window | 只用最近 $N$ 天计算的统计量 |
| 风险 | Risk | 这里指收益的不确定性，不等于"亏钱的概率" |

## 公式
$$
\sigma_{daily}=\operatorname{std}(r_1,\dots,r_T),\qquad
\sigma_{annual}\approx\sigma_{daily}\times\sqrt{252}
$$

一年约 252 个美股交易日。乘 $\sqrt{252}$ 的前提是各日收益近似**独立同分布**：方差随天数线性增长，标准差随天数的平方根增长。

例：日波动率 1% → 年化 $1\%\times\sqrt{252}\approx 15.87\%$。

## 在技术指标里的用法
[[Bollinger Bands (BB)]] 用"移动平均 ± 2 倍滚动标准差"画带，带越宽说明近期波动越大；价格冲出带外被视为"不太可能发生"的事件，常被当作信号。

## Gotchas
- 标准差把**向上的波动也算作风险**。一只持续大涨的股票波动率也很高。这是 [[Sharpe Ratio]] 的已知局限之一。
- 它假设收益分布的形状可以被标准差概括，但真实收益常有**肥尾**，极端事件比正态分布预测的多，见 [[Fat Tails (Kurtosis)]]。
- 波动率会随时间变化，不是常数：市场剧烈波动时期（例如 2008 年金融危机）和平静时期差别很大，所以窗口长度的选择会改变结论。
- 日度数据估计的波动率不能直接当成"一年内最大可能亏损"。

## Connections
- 来源：[[Returns]]
- 用于：[[Sharpe Ratio]]、[[Bollinger Bands (BB)]]
- 相关：[[Transaction Costs]]（市场冲击大时，策略的波动更大）、[[Hedge Fund]]（Metrics）

## Sources
- 课程笔记 CS7646
- 年化的 $\sqrt{T}$ 缩放：Sharpe (1994) 建议先用较短周期测量风险与收益再年化，见 [The Sharpe Ratio](https://web.stanford.edu/~wfsharpe/art/sr/sr.htm)
