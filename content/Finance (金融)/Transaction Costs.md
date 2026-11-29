---
title: Transaction Costs
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 交易成本
  - Market Impact
  - Commission
  - 市场冲击
draft: false
---
## Definition
**交易成本（Transaction Costs）**：把交易想法变成真实成交所付出的代价。回测里最常建模的两种是**佣金（Commission）** 和**市场冲击（Market Impact）**。不扣成本的回测会高估策略，交易越频繁越严重。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 佣金 | Commission | 券商每笔交易收的费用，课程模拟器里是一笔固定金额 |
| 市场冲击 | Market Impact | 你自己的买卖推动价格朝对你不利的方向移动 |
| 滑点 | Slippage | 预期价和实际成交价的差，市场冲击是其来源之一 |
| 买卖价差 | Bid-Ask Spread | 最优买价和最优卖价之差，见 [[Order Book]] |
| 周转率 | Turnover | 交易的频繁程度，决定成本总额 |
| 隐性成本 | Implicit Cost | 不出现在账单上，如冲击、价差 |

## 两种成本
| 成本 | 性质 | 在模拟器中 |
| --- | --- | --- |
| 佣金 | 显性，按笔收 | 每笔订单扣一笔固定费用 |
| 市场冲击 | 隐性，按成交价格体现 | 买入价抬高、卖出价压低一个比例 `impact` |

课程的市场模拟器接收 `orders, start_val, commission, impact`：买入按 $P(1+impact)$ 成交，卖出按 $P(1-impact)$ 成交。

## 例子：冲击如何吃掉利润
股价 100 买入，涨到 102 卖出，`impact = 0.5%`，佣金忽略：

| | 无冲击 | 冲击 0.5% |
| --- | --- | --- |
| 买入价 | 100 | $100\times1.005=100.50$ |
| 卖出价 | 102 | $102\times0.995=101.49$ |
| 每股利润 | 2.00 | 0.99 |

一来一回，约 **51% 的毛利**被冲击吃掉。高频策略每天都在付这个成本。

## 课程实验：冲击越大，学习器越少交易
A8 实验 2 用 JPM 的 2008-2009 年样本内数据，令 `impact` 从 0 到 0.25 共 6 档、佣金为 0：
- impact 为 0 时累计收益最高，接近 300%。
- impact 到约 0.1，收益回落到接近 0（与初始组合价值相当）；到 0.25 时同样策略可能亏光本金。
- 交易次数随 impact 增大而明显下降：成本超过单笔收益后，学习器自然少交易。
- 中间档（0.15、0.2）出现不单调的点，报告里判断可能是噪声。

这是单只股票、单个时间窗口的实验，只能说明方向，不能当成定量结论。

```mermaid
flowchart LR
    I["市场冲击增大"] --> C["每笔交易的成本上升"]
    C --> P["策略净收益下降"]
    P --> T["学习器减少交易"]
    C --> V["表现更不稳定"]
```

## 大单的问题
[[Hedge Fund]] 的目标组合若需要买入 10,000 股 $AAPL，一次性全部买入会推高价格，使成本变高；所以实际做法是**分批接近目标组合**，用更小的冲击完成建仓，这就是市场冲击的实际含义。

## Gotchas
- **模拟器里的 impact 是一个简化的常数比例**。真实冲击取决于订单规模、当时的流动性与成交量；常用的模型会让冲击随成交量的平方根或订单流变化。
- **佣金与冲击的量级不同**：小账户主要受佣金影响，大资金主要受冲击影响。
- 一个策略如果毛收益刚好超过 0，扣完成本多半为负。评估要看**净收益**。
- [[CAPM]] 假设无交易成本，现实中并非如此。

## Connections
- 机制：[[Order Book]]（订单怎么成交、价差、Dark Pool）
- 影响的指标：[[Returns]]、[[Sharpe Ratio]]、[[Volatility]]
- 评估方法：[[Backtesting]]、[[Theoretically Optimal Strategy]]（TOS 假设成本为 0）
- 应用：[[Hedge Fund]]

## Sources
- 课程笔记 CS7646 与本人报告 A8（Experiment 2：Market Impact）
- Wikipedia: [Market impact](https://en.wikipedia.org/wiki/Market_impact)：交易者买入时推高价格、卖出时压低价格；冲击成本是交易成本的隐性部分；常用 Kyle's Lambda 或随成交量平方根变化的模型
