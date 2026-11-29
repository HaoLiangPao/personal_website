---
title: Long Put
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Buy Put
  - 买入看跌期权
draft: false
---
## Definition
**Long Put（买入看跌期权）**：付权利金，换取在到期前以行权价**卖出**股票的权利。适合**看跌**、想从下跌中获利，但不愿像[[Short Selling]]那样承担无限亏损的人。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 权利金 | Premium $p$ | 付出的价格，也是最大亏损 |
| 行权价 | Strike $K$ | 约定的卖出价 |
| 盈亏平衡点 | Break-Even | $K-p$ |
| 保证金账户 | Margin Account | 允许先卖空再买回，行权 put 时可能涉及 |
| 保护性看跌 | Protective Put | 持股同时买 put，见 [[Protective Put]] |

## 盈亏
$$
\text{到期每股盈亏}=\max(K-S,0)-p
$$

- 最大亏损：权利金 $p$（到期股价 $\ge K$）
- 最大盈利：$K-p$，股价不可能低于 0，所以有上限，不像 [[Long Call]] 无上限
- 盈亏平衡：$K-p$

![[simple_buy_put_option.png]]

## 例子（假设数字）
行权价 \$110，权利金 \$2.00，一份合约花 \$200：

| 到期股价 | 每股盈亏 | 一份合约 |
| --- | --- | --- |
| 120 | $-2.00$ | **-\$200**（最大亏损） |
| 110 | $-2.00$ | -\$200 |
| 108 | $0$ | 盈亏平衡 |
| 100 | $+8.00$ | +\$800 |
| 0 | $+108$ | +\$10,800（最大盈利） |

## 与做空股票的对比
| | [[Short Selling]] | Long Put |
| --- | --- | --- |
| 看跌观点 | 同 | 同 |
| 最大亏损 | **无限**（股价无上限） | 权利金 |
| 需要借券 / 保证金 | 是 | 否（买方只付权利金） |
| 时间限制 | 无明确到期，但借券可能被召回 | 有到期日，时间价值会衰减 |
| 成本 | 借券费、分红补偿 | 权利金 |

OIC 的总结：put 买方可以从下跌获利，而不必像卖空者那样冒无限资本的风险。

## Gotchas
- 股票**不跌或慢跌**都会亏：需要在到期前跌破 $K-p$。
- 与 Call 一样，买方要为时间付费，权利金会逐日损耗。
- 最大盈利有上限（股价最低为 0），但对多数人来说这并不重要。
- 已持有股票时买 put 的目的是"保险"而非"赚钱"，见 [[Protective Put]]。

## Connections
- 对手方：[[Short Put]]
- 同一看跌观点的其他工具：[[Short Selling]]、[[Short Call]]
- 对冲：[[Protective Put]]
- 全图：[[Options Basics]]、[[Options Strategy Map]]

## Sources
- OIC, [Long Put](https://prd-web.optionseducation.org/strategies/all-strategies/long-put)：看跌；最大亏损为权利金，最大盈利 = 行权价 − 权利金，盈亏平衡 = 行权价 − 权利金；对比卖空股票的无限风险
- 课程笔记 CS7646（见 [[Order Book]] 的 Buy-Put Option）；上表数字为假设值
