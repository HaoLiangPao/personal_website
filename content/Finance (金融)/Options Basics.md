---
title: Options Basics
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 期权基础
  - Call and Put
  - Option Contract
draft: false
---
## Definition
**期权（Option）** 是一份合约：买方付一笔钱（权利金），换来在到期日**之前或当天**，以约定价格（行权价）买入或卖出标的股票的**权利而非义务**。卖方（writer）收下权利金，承担**被要求履约的义务**。

- **看涨期权（Call）**：买入的权利。
- **看跌期权（Put）**：卖出的权利。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 标的 | Underlying / Root | 期权对应的股票，如 `$AAPL` |
| 行权价 | Strike Price $K$ | 约定的买入 / 卖出价格 |
| 权利金 | Premium | 期权的价格，**按每股报价** |
| 到期日 | Expiration Date | 权利失效的日期 |
| 行权 | Exercise | 买方使用权利 |
| 被指派 | Assignment | 卖方被要求履约 |
| 买方 / 多头 | Buyer / Long | 付权利金，拥有权利 |
| 卖方 / 空头 | Writer / Short | 收权利金，承担义务；卖出期权也叫 **write** |
| 实值 / 平值 / 虚值 | ITM / ATM / OTM | 立即行权有没有内在价值 |
| 内在价值 | Intrinsic Value | 立即行权能拿到的部分 |
| 时间价值 | Time Value | 权利金超出内在价值的部分 |
| 盈亏平衡点 | Break-Even | 到期时刚好不亏不赚的股价 |
| 合约乘数 | Contract Size | 一份期权对应 **100 股** |

## 买方和卖方的权利与义务
| | Call | Put |
| --- | --- | --- |
| **买方（Long）** | 有权**买**入，付权利金 | 有权**卖**出，付权利金 |
| **卖方（Short / Write）** | 若被指派，必须按行权价**卖**出 | 若被指派，必须按行权价**买**入 |

一份期权的总价 = 报价 × 100。例：权利金 \$2.73 的期权，一份花 \$273。

## 到期时的盈亏
设到期股价 $S$，行权价 $K$，每股权利金 $p$：

| 头寸 | 每股盈亏 | 最大亏损 | 最大盈利 | 盈亏平衡 |
| --- | --- | --- | --- | --- |
| [[Long Call]] | $\max(S-K,0)-p$ | $p$ | 无上限 | $K+p$ |
| [[Long Put]] | $\max(K-S,0)-p$ | $p$ | $K-p$ | $K-p$ |
| [[Short Call]] | $p-\max(S-K,0)$ | 无上限 | $p$ | $K+p$ |
| [[Short Put]] | $p-\max(K-S,0)$ | $K-p$ | $p$ | $K-p$ |

买方与卖方互为镜像：一方的盈利正好是另一方的亏损。

```mermaid
flowchart TD
    V["对股价的看法"] --> B["看涨"]
    V --> D["看跌"]
    B --> LC["Long Call<br/>买权利：付权利金"]
    B --> SP["Short Put<br/>卖义务：收权利金"]
    D --> LP["Long Put<br/>买权利：付权利金"]
    D --> SC["Short Call<br/>卖义务：收权利金"]
```

## 权利金 = 内在价值 + 时间价值
股价 \$110.55 时，110 行权价的 call：
- 内在价值 $=110.55-110=\$0.55$
- 市价 \$2.73 → 时间价值 $=2.73-0.55=\$2.18$

离到期越远，股价能走到的区间越大，时间价值越高；到期时时间价值归零，权利金只剩内在价值。因此**对买方来说，时间流逝是成本**（time decay）。

## Gotchas
- **报价是每股价格，一份合约是 100 股**，算盈亏、算资金占用别漏乘 100。
- **买方亏损封顶在权利金，卖方可能亏更多**，这点不对称是理解整个期权策略的钥匙。
- 美式期权在到期前任何一天都可能被行权；欧式期权只能在到期日行权（美国的股票期权多为美式）。
- 持有期权**不拥有股票**，没有投票权，也拿不到分红。
- 权利金一旦付出就无法收回，这是"沉没成本"。

## Connections
- 买方策略：[[Long Call]]、[[Long Put]]
- 卖方策略：[[Short Put]]、[[Short Call]]
- 组合策略：[[Covered Call]]、[[Protective Put]]、[[Butterfly Spread]]
- 杠杆：[[Leverage]]
- 选择工具：[[Options Strategy Map]]
- 原始长文：[[Order Book]]（Exchange-Traded Options 一节）

## Sources
- 课程笔记 CS7646 Lesson on options（见 [[Order Book]]）
- Options Industry Council (OIC), [Long Call](https://prd-web.optionseducation.org/strategies/all-strategies/long-call)、[Long Put](https://prd-web.optionseducation.org/strategies/all-strategies/long-put)、[Naked Put](https://prd-web.optionseducation.org/strategies/all-strategies/naked-put-uncovered-put-short-put)、[Naked Call](https://prd-web.optionseducation.org/strategies/all-strategies/naked-call-uncovered-call-short-call)：最大盈亏与盈亏平衡公式
- 本文为学习笔记，不构成投资建议
