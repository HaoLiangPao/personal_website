---
title: Returns
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 收益率
  - Daily Return
  - Cumulative Return
draft: false
---
## Definition
**收益率（Return）**：资产（或投资组合）价格在一段时间内的相对变化。比较不同价格水平的股票时，看"涨了百分之几"，而不是"涨了几块钱"。它是 [[Sharpe Ratio]]、[[Volatility]]、[[Alpha and Beta]] 等所有风险收益指标的原材料。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 日收益率 | Daily Return | 今天的价格相对**前一个交易日**价格的变化 |
| 累计收益率 | Cumulative Return | 整个持有期的总变化，相对期初价格 |
| 平均日收益率 | Average Daily Return | 日收益率序列的均值 |
| 组合价值 | Portfolio Value | 持仓按当日价格计算的总价值 |
| 复利 | Compounding | 每一期的收益在下一期继续滚动 |

## 公式
设 $P_t$ 为第 $t$ 日（通常用复权收盘价 adjusted close）的价格：

$$
r_t = \frac{P_t}{P_{t-1}} - 1
\qquad
R_{cum} = \frac{P_T}{P_0} - 1 = \prod_{t=1}^{T}(1+r_t) - 1
$$

- 第一天没有"前一天"，所以 `daily_rets[0]` 恒为空或 0，计算均值、标准差时要从第二个开始（`daily_rets[1:]`）。
- 对组合同样适用：把 $P_t$ 换成组合价值 `port_val`，`cum_ret = port_val[-1] / port_val[0] - 1`。

## 例子：为什么累计收益不是日收益相加
价格 100 → 102 → 99.96：

| 日 | 价格 | 日收益率 |
| --- | --- | --- |
| 0 | 100 | - |
| 1 | 102 | $102/100-1=+2\%$ |
| 2 | 99.96 | $99.96/102-1=-2\%$ |

- 日收益率相加：$+2\%-2\%=0\%$。
- 累计收益：$99.96/100-1=-0.04\%$，等于 $1.02\times0.98-1$。

涨 2% 再跌 2% 并不回到原点，因为第二天的基数变大了。

```mermaid
flowchart LR
    P["价格序列 P0, P1, ... PT"] --> D["日收益率 r_t"]
    D --> M["均值<br/>平均日收益"]
    D --> S["标准差<br/>见 Volatility"]
    D --> C["连乘得<br/>累计收益"]
    M --> SR["Sharpe Ratio"]
    S --> SR
```

## Gotchas
- **日收益是相对前一日收盘价，不是"当天开盘到收盘"**。盘前盘后的跳空也属于这一天的收益。
- 用**复权价**（Adjusted Close）：分红、拆股会让原始收盘价出现假的跳变。
- 缺失数据要先处理再算收益：开头缺失用后面的值向前填（backward fill），中间或末尾缺失用前面的值向后填（forward fill）。
- 日收益率的均值很小（常见在百分之零点几的量级），所以 Sharpe 等指标常需要年化，见 [[Sharpe Ratio]]。

## Connections
- 风险度量：[[Volatility]]、[[Fat Tails (Kurtosis)]]
- 风险调整：[[Sharpe Ratio]]、[[Risk-Free Rate]]
- 与市场比较：[[Alpha and Beta]]、[[Benchmark]]
- 组合评估：[[Hedge Fund]] 的 Metrics 一节用累计收益、波动率、夏普比率评估基金

## Sources
- 课程笔记 CS7646（Georgia Tech OMSCS, Machine Learning for Trading）
- 概念与公式为标准定义；复权价的意义见任一行情数据服务的说明
