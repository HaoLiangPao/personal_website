---
title: Protective Put
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Married Put
  - 保护性看跌
  - 保险式 Put
draft: false
---
## Definition
**Protective Put（保护性看跌）**：持有股票，同时**买入**一份 put，给持仓设一个"底"。总体看涨，但担心**短期急跌**。上涨时照常获利，下跌时亏损被限制在固定范围内，代价是权利金。如果股票和 put **同时买入**，就叫 **Married Put**，两者的盈亏结构相同。

> [!warning] 更正
> 课程笔记在 Covered Calls 之后写"We can take a similar position except with a write-put option called a married put"。这与定义不符：married put 是**买入** put（不是卖出），见 OIC。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 保护性看跌 | Protective Put | 已持有股票，再买 put |
| 夫妻看跌 | Married Put | 买股票的同时买 put |
| 行权价 | Strike $K$ | 保护线 |
| 权利金 | Premium $p$ | 保险费 |
| 底 / 保护线 | Floor | 股价跌破 $K$ 后，亏损不再增加 |

## 盈亏
设买入价 $P_0$、行权价 $K$、权利金 $p$、到期价 $S$：

| 到期情形 | 每股盈亏 |
| --- | --- |
| $S\ge K$ | $S-P_0-p$ |
| $S<K$ | $K-P_0-p$（**固定**）|

- 最大亏损：$P_0-K+p$，有限
- 最大盈利：理论上无限
- 盈亏平衡：$P_0+p$

## 例子（假设数字）
\$110 买入股票，同时买行权价 \$105 的 put，权利金 \$1.20：

| 到期股价 | 只持股 | Protective Put |
| --- | --- | --- |
| 120 | +\$1,000 | **+\$880** |
| 111.2 | +\$120 | 0（盈亏平衡）|
| 105 | -\$500 | -\$620 |
| 90 | -\$2,000 | **-\$620**（封底：$(110-105+1.2)\times100$）|
| 50 | -\$6,000 | -\$620 |

```mermaid
flowchart LR
    S["持有股票"] --> P["买入 Put<br/>付权利金"]
    P --> U["股价上涨<br/>照常获利<br/>只扣保险费"]
    P --> D["股价大跌<br/>亏损锁定在<br/>P0 - K + p"]
```

## 对杠杆的作用：降低风险
它不改变股数，但**限制了下行**，等于降低了"最坏情况下的有效杠杆"。适合重仓、不想卖出又怕黑天鹅的人。这是**减杠杆（降风险）**的方式之一，见 [[Leverage]]。

## Gotchas
- **保险有成本**：只要股价没跌破 $K$，权利金就白付，长期反复买会拖累收益。
- 行权价越高保护越好，但权利金也越贵；这是保险程度和价格的权衡。
- put 有到期日，保护只持续到到期，之后要重新买。
- 保护线并不代表你不亏钱：从 $P_0$ 到 $K$ 之间的下跌，加上权利金，仍然是亏损。

## Connections
- 对手方的镜像：[[Long Put]]
- 对照：[[Covered Call]]（卖 call 换权利金，保护更弱但不付钱）
- 杠杆：[[Leverage]]
- 全图：[[Options Basics]]、[[Options Strategy Map]]

## Sources
- OIC, [Protective Put (Married Put)](https://www.optionseducation.org/strategies/all-strategies/protective-put-married-put)：总体看涨但担心短期下跌；最大亏损 = 买入价 − 行权价 + 权利金；盈亏平衡 = 起始股价 + 权利金；married put 与 protective put 只差买股票的时点
- 课程笔记 CS7646（见 [[Order Book]] 末尾，已更正）；表中数字为假设值
