---
title: Options Strategy Map
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 期权策略地图
  - 看涨看跌怎么操作
  - Trading Views and Instruments
draft: false
---
## Definition
这是一张**按你的看法选工具**的地图：看好一只股票怎么做、不看好又怎么做、想加或减杠杆又怎么做。每个工具的细节在各自的原子笔记里，这里只做对比和选择。学习笔记，不构成投资建议。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 多头 | Long | 赌上涨（买入）|
| 空头 | Short | 赌下跌（借券卖出，或卖出期权）|
| 权利金 | Premium | 期权价格 |
| 杠杆 | Leverage | 控制更大敞口，见 [[Leverage]] |
| 对冲 | Hedge | 用一个头寸抵消另一个的风险 |
| 绝对收益 | Absolute Return | 不论市场涨跌都想为正 |

## 一、看好一只股票
| 你的想法 | 工具 | 最大亏损 | 最大盈利 | 杠杆 |
| --- | --- | --- | --- | --- |
| 长期看好，稳健持有 | 买入股票 | 本金 | 无限 | 1 倍 |
| 看好，想放大 | 保证金买入股票 | **可能超过本金** | 无限 | >1 倍 |
| 短期明确看涨、想限定亏损 | [[Long Call]] | 权利金 | 无限 | 高（百分比放大） |
| 看好、愿意在更低价买入 | [[Short Put]]（现金担保） | $K-p$ | 权利金 | 无（现金担保）|
| 已持有、预期平稳 / 小涨、想多赚点 | [[Covered Call]] | $P_0-p$ | $K-P_0+p$ | 降低 |
| 已持有、看好但怕急跌 | [[Protective Put]] | $P_0-K+p$ | 无限 | 降低风险 |

## 二、不看好一只股票
| 你的想法 | 工具 | 最大亏损 | 最大盈利 | 备注 |
| --- | --- | --- | --- | --- |
| 持有的股票，想退出 | 卖出股票 | | | 最简单 |
| 想从下跌中获利，**不想承担无限亏损** | [[Long Put]] | 权利金 | $K-p$ | 有到期日、时间损耗 |
| 想从下跌中获利，能承受风险 | [[Short Selling]] | **无限** | 股价到 0 | 借券、保证金、可能被召回 |
| 温和看跌 / 中性，想赚权利金 | [[Short Call]]（裸） | **无限** | 权利金 | OIC 称"最危险的期权策略" |
| 横盘 | [[Butterfly Spread]] | 净成本 | 有限 | 赌窄幅 |

## 三、加减杠杆
| 目标 | 做法 |
| --- | --- |
| 加杠杆 | 保证金买入；买 Call 代替买股；以保证金卖出 Put |
| 减杠杆 | 卖出部分持仓或持有现金；偿还融资；买 Protective Put；卖 Covered Call |

详见 [[Leverage]]。

## 决策流程
```mermaid
flowchart TD
    V{"你对股价的看法"} -->|看涨| U{"是否已持有股票"}
    V -->|看跌| DN{"能否承受无限亏损"}
    V -->|横盘| SW["Butterfly<br/>或 Covered Call"]
    U -->|否 想放大| UL["Long Call<br/>亏损封顶"]
    U -->|否 想低价接货| SP["Short Put<br/>现金担保"]
    U -->|是 怕急跌| PP["Protective Put"]
    U -->|是 想多赚点| CC["Covered Call"]
    DN -->|不能| LP["Long Put"]
    DN -->|能 且有风控| SS["Short Selling<br/>需止损"]
```

## 关键对比：权利 vs 义务
```mermaid
flowchart LR
    B["买方<br/>Long Call / Long Put"] --> B1["付权利金<br/>亏损封顶<br/>有时间损耗"]
    W["卖方<br/>Short Call / Short Put"] --> W1["收权利金<br/>盈利封顶<br/>亏损可能很大"]
```

买方：**小概率赚大钱，大概率亏小钱**；卖方：**大概率赚小钱，小概率亏大钱**。后者的收益形状很像 [[Martingale Strategy]]，要特别留意 [[Fat Tails (Kurtosis)]]。

## Gotchas
- 同一个看法有多种工具，区别主要在：**最大亏损是否封顶**、**是否占用大量资金**、**是否有到期日**、**是否会被强平**。
- 观点必须带**时间**：期权有到期日，看对方向但时间不对也会亏。
- 先想最坏情况，再想收益。无限亏损的工具（做空、裸卖 call）需要止损纪律与足够的保证金。
- 期权和保证金的具体资格、费用由券商规定，要先弄清自己的账户权限。
- 技术分析信号（见 [[Technical Analysis]]）只是触发工具的一种方式，不能替代风险管理。

## Connections
- 基础：[[Options Basics]]、[[Order Book]]
- 买方：[[Long Call]]、[[Long Put]]
- 卖方：[[Short Put]]、[[Short Call]]
- 组合：[[Covered Call]]、[[Protective Put]]、[[Butterfly Spread]]
- 做空与杠杆：[[Short Selling]]、[[Leverage]]
- 基金视角：[[Hedge Fund]]、[[Benchmark]]
- 全图入口：[[Finance Overview]]

## Sources
- 各策略的最大盈亏与展望：OIC [Long Call](https://prd-web.optionseducation.org/strategies/all-strategies/long-call)、[Long Put](https://prd-web.optionseducation.org/strategies/all-strategies/long-put)、[Naked Put](https://prd-web.optionseducation.org/strategies/all-strategies/naked-put-uncovered-put-short-put)、[Naked Call](https://prd-web.optionseducation.org/strategies/all-strategies/naked-call-uncovered-call-short-call)、[Covered Call](https://www.optionseducation.org/strategies/all-strategies/covered-call-buy-write)、[Protective Put](https://www.optionseducation.org/strategies/all-strategies/protective-put-married-put)
- 课程笔记 CS7646（见 [[Order Book]]）
