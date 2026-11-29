---
title: Momentum
tags:
  - CS
draft: false
---
## Definition

Momentum measures **the rate of price changes** over a given lookback period, which changes in the same extend as the original price. It is often been interpreted as an indicator of the strength of a trend.

**The Momentum is calculated as:**
$$
Momentum(t) = P(t) - P(t - N)
$$
where $P(t)$ is the price at time $t$, and $N$ is the lookback period.

## Connections
- 总览：[[Technical Analysis]]；常与 [[Moving Average Convergence Divergence (MACD)]] 搭配（MACD 判断有没有趋势，Momentum 判断趋势多强）
- 数据：[[Returns]]（课程代码里的 `prices / prices.shift(N) - 1` 即 N 日收益率）

[^1]:Martin Pring, Technical Analysis Explained: The Successful Investor's Guide to Spotting Investment Trends and Turning Points (McGraw-Hill, 2002)
