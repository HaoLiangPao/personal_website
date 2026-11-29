---
title: Sharpe Ratio
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 夏普比率
  - SR
draft: false
---
## Definition
**夏普比率（Sharpe Ratio）**：每承担一单位风险，换来多少超额收益。其他条件相同时，**收益越高越好，风险越低越好**，Sharpe 把这两件事合成一个数，用来比较收益水平和风险水平都不同的策略。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 风险调整后收益 | Risk-Adjusted Return | 收益除以所承担的风险 |
| 超额收益 | Excess / Differential Return | 组合收益减去基准（常取 [[Risk-Free Rate]]） |
| 事前夏普 | Ex Ante Sharpe | 预期超额收益 ÷ 预测的标准差 |
| 事后夏普 | Ex Post Sharpe | 历史平均超额收益 ÷ 历史标准差，回测里用的是这个 |
| 年化 | Annualization | 换算成以年为单位，便于不同周期的结果比较 |

## 公式
$$
SR=\frac{E[R_p-R_f]}{\sigma_{p}}\qquad\text{（}\sigma_p\text{ 是超额收益 }R_p-R_f\text{ 的标准差）}
$$

用日收益率回测时，常见做法是先算日度的 Sharpe，再乘 $K=\sqrt{252}$ 年化：

$$
SR_{annual}=\sqrt{252}\times\frac{\operatorname{mean}(r_p-r_f)}{\operatorname{std}(r_p-r_f)}
$$

均值随天数线性增长，标准差随天数的平方根增长，所以比值按 $\sqrt{\text{天数}}$ 放大（前提同 [[Volatility]]：收益近似独立同分布）。

## 例子
日均超额收益 0.05%，日标准差 1%：
- 日度 $SR=0.05\%/1\%=0.05$
- 年化 $SR=0.05\times\sqrt{252}\approx 0.79$

策略 A：年化收益 20%，年化波动 40%（SR = 0.5，取 $R_f=0$）。策略 B：年化收益 10%，年化波动 10%（SR = 1.0）。A 的绝对收益更高，但每单位风险换到的收益只有 B 的一半；若允许用杠杆调节风险，B 更有吸引力。

```mermaid
flowchart LR
    R["Returns<br/>日收益率"] --> E["减去无风险利率<br/>得超额收益"]
    RF["Risk-Free Rate"] --> E
    E --> M["均值 分子"]
    E --> S["标准差 分母"]
    M --> SR["日度 Sharpe"]
    S --> SR
    SR --> A["x sqrt(252)<br/>年化 Sharpe"]
```

## 经验阈值
课程笔记里写"大于 1 通常算好"。这只是粗略的经验线，没有统一标准，要结合资产类别、回测长度、交易成本一起看。

## Gotchas
- **分母把向上波动也算作风险**，不区分涨和跌（只看下行的变体如 Sortino 比率）。
- **假设收益分布能被均值和标准差概括**。肥尾分布下，两个策略 Sharpe 相同，极端亏损的风险可能差很多，见 [[Fat Tails (Kurtosis)]]。
- **取 $R_f=0$ 会改变数值，也可能改变排序。** $R_f$ 对每个策略的影响被各自的 $\sigma$ 缩放，波动小的策略受影响更大；利率高的时期差别明显。比较时要保持 $R_f$ 取法一致。
- **回测的 Sharpe 是事后的**，不保证未来。样本内调参得到的高 Sharpe 常在样本外消失，见 [[Backtesting]]。
- **没扣交易成本的 Sharpe 偏高**，见 [[Transaction Costs]]。
- 日收益率的自相关会让 $\sqrt{252}$ 年化出现偏差。

## Connections
- 输入：[[Returns]]、[[Volatility]]、[[Risk-Free Rate]]
- 用作优化目标：[[Portfolio Optimization]]
- 相关指标：[[Alpha and Beta]]、[[CAPM]]
- 应用：[[Hedge Fund]] 的 Metrics、[[Benchmark]] 对比

## Sources
- W. F. Sharpe, "The Sharpe Ratio", *Journal of Portfolio Management* 21(1), 1994, 49-58. [原文](https://web.stanford.edu/~wfsharpe/art/sr/sr.htm)：事前版为预期差额收益除以预测标准差，事后版为历史平均差额收益除以其标准差；建议先用较短周期测量再年化
- 课程笔记 CS7646（$\sqrt{252}$ 年化是课程约定，上面已给出推导条件）
