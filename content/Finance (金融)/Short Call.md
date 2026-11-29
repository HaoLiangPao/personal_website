---
title: Short Call
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Write Call
  - Naked Call
  - Sell Call
  - 卖出看涨期权
draft: false
---
## Definition
**Short Call（卖出看涨期权，write call）**：收下权利金，承诺若被指派，必须按行权价**卖出**100 股。如果你**手里没有这些股票**（裸卖 naked call），股价上涨时亏损没有上限，是最危险的期权策略之一；如果你**持有股票**，就变成 [[Covered Call]]。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 权利金 | Premium $p$ | 收到的钱，也是最大盈利 |
| 裸卖 | Naked / Uncovered | 没有对应股票作为担保 |
| 备兑 | Covered | 持有对应股票，见 [[Covered Call]] |
| 指派 | Assignment | 买方行权，你必须卖出股票 |
| 保证金 | Margin | 券商要求预留的资金，必要时会追加 |

## 盈亏
$$
\text{到期每股盈亏}=p-\max(S-K,0)
$$

- 最大盈利：权利金 $p$（到期股价 $\le K$）
- 最大亏损：**无限**（股价无上限）
- 盈亏平衡：$K+p$

![[simple_write_call_option.png]]

## 例子：与 Long Call 互为镜像
行权价 \$110，权利金 \$2.73（一份 \$273），买方是 [[Long Call]]：

| 到期股价 | 买方盈亏 | **你（卖方）盈亏** |
| --- | --- | --- |
| 100 | -\$273 | **+\$273**（最大盈利） |
| 112.73 | \$0 | \$0 |
| 120 | +\$727 | **-\$727** |
| 130 | +\$1,727 | **-\$1,727** |

股价每多涨 \$1，你多亏 \$100，没有上限。

## 什么时候用
- 对股价**中性或温和看跌**，想赚权利金；
- **更常见的做法是持有股票后卖出 call**，即 [[Covered Call]]，风险小得多。

## Gotchas
- **裸卖 call 的最坏结果远大于你收到的权利金**。OIC 的评价是"最危险的期权策略，不适合大多数投资者"。
- 需要预留较多保证金，行情不利时券商可能要求你**短时间内追加保证金或被强平**，往往恰好在亏损最大时。
- 提前指派可能在任何时候发生，通常在股票除息前后更常见。
- "稳定赚小钱、偶尔亏大钱"的收益分布很具迷惑性，和 [[Martingale Strategy]] 的风险形状相似。

## Connections
- 对手方：[[Long Call]]
- 有股票担保的版本：[[Covered Call]]
- 同一看跌观点：[[Long Put]]、[[Short Selling]]（同样无限亏损）
- 全图：[[Options Basics]]、[[Options Strategy Map]]

## Sources
- OIC, [Naked Call](https://prd-web.optionseducation.org/strategies/all-strategies/naked-call-uncovered-call-short-call)：展望稳定或下跌；最大盈利为权利金，最大亏损无限，盈亏平衡 = 行权价 + 权利金；巨大的指派风险；保证金可能被追加；"the riskiest option strategy there is"
- 课程笔记 CS7646（Write-Call，见 [[Order Book]]）；对照表为本篇推算
