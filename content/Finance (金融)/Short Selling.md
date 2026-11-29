---
title: Short Selling
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 做空
  - Selling Short
  - Short Position
draft: false
---
## Definition
**做空（Short Selling）**：先向别人**借**股票卖掉，等价格下跌后再**买回**还给对方，赚中间的差价。你持有的是**负的头寸**，赌价格下跌；与普通持股的"先买后卖"顺序相反。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 空头 | Short Position | 负的持仓：你欠别人股票 |
| 多头 | Long Position | 正的持仓：你拥有股票 |
| 借券 | Borrow / Stock Loan | 券商替你从持有人那里借股票 |
| 平仓 / 回补 | Cover | 买回股票并归还，了结空头 |
| 保证金 | Margin | 券商要求的抵押资金 |
| 追加保证金通知 | Margin Call | 账户权益低于要求时，被要求补钱或被强平 |
| 逼空 | Short Squeeze | 股价上涨迫使空头买回，进一步推高股价 |

## 机制（课程里的 IBM 例子）
`$IBM` 现价 \$100，你认为被高估：

1. 向 Joe（的券商）借 100 股，卖给 Lisa，账户收到 \$10,000，**你欠 Joe 100 股**。
2. 股价跌到 \$90，你从 Nate 手里买回 100 股，花 \$9,000，把股票还给 Joe。
3. 利润 $=10{,}000-9{,}000=+\$1{,}000$。

若股价反而涨到 \$150，你要花 \$15,000 买回，亏 \$5,000。

```mermaid
sequenceDiagram
    participant Y as 你
    participant B as 券商（借券）
    participant M as 市场
    Y->>B: 借 100 股
    Y->>M: 卖出 100 股，得 $10,000
    Note over Y: 欠 100 股，等价格下跌
    Y->>M: 买回 100 股，花 $9,000
    Y->>B: 归还 100 股
    Note over Y: 利润 $1,000
```

## 盈亏
$$
\text{盈亏}=(P_{sell}-P_{cover})\times\text{股数}-\text{借券费}-\text{应付分红}
$$

- 最大盈利：股价跌到 0，$P_{sell}\times$ 股数（有上限）
- 最大亏损：**无限**，因为股价没有上限

| 持股（多头） | 做空（空头） |
| --- | --- |
| 最坏：股价归零，亏光本金 | 最坏：无限，**欠券商钱**，可能亏得比本金多 |

## 做空的主要风险
- **亏损无限**：课程里强调这比普通交易更糟，你在退出空头后可能还欠券商钱。
- **被召回**：出借人想要回股票，你必须尽快买回（"Joe eventually going to want his shares back"）。
- **保证金与强平**：价格上涨时权益下降，券商可能要求你追加保证金，否则强平，常常在最不利的时点。
- **逼空**：空头集中被迫回补，把价格进一步推高。
- **持仓成本**：通常要付借券费，持有期间的分红也要补给出借人（具体费率因股票而异，本笔记没有逐项核实）。

## 与其他看跌工具对比
| 工具 | 最大亏损 | 是否需要借券 | 备注 |
| --- | --- | --- | --- |
| Short Selling | 无限 | 是 | 没有到期日，但有借券成本 |
| [[Long Put]] | 权利金 | 否 | 有到期日；亏损封顶 |
| [[Short Call]]（裸） | 无限 | 否（用保证金） | 收权利金，上涨时亏损 |

## 在基金里的用途
[[Hedge Fund]] 的"绝对收益"目标常通过**做多好股票，同时做空坏股票**来实现，使组合对市场整体涨跌不那么敏感，见 [[Benchmark]]、[[Alpha and Beta]]。

## Gotchas
- 做空**不是"买入的镜像"**：多头最多亏本金，空头亏损无上限。
- 股价"看起来高估"不代表马上会跌，市场保持非理性的时间可能比你能撑的时间更长。
- 每次做空前都要想清楚**止损**，见 [[Order Book]] 的 Stop Loss。
- 做空会受监管和券商规则约束（可借性、保证金等），具体规则因市场而异。

## Connections
- 看跌替代：[[Long Put]]
- 杠杆与保证金：[[Leverage]]
- 机制：[[Order Book]]（原长笔记）、[[Transaction Costs]]
- 选择工具：[[Options Strategy Map]]

## Sources
- 课程笔记 CS7646 Selling Short 一节（见 [[Order Book]]）：IBM 借券卖出与回补的完整例子；风险描述
- OIC, [Long Put](https://prd-web.optionseducation.org/strategies/all-strategies/long-put)：put 买方无需像卖空者那样承担无限资本风险
- FINRA, [Brokerage Accounts](https://www.finra.org/investors/investing/investment-accounts/brokerage-accounts)：保证金账户的追加保证金与强制平仓规则
