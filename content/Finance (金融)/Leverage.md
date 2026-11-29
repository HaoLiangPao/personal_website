---
title: Leverage
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 杠杆
  - Margin Trading
draft: false
---
## Definition
**杠杆（Leverage）**：用较少的自有资金控制更大的头寸，使收益和亏损按比例**同时放大**。最简单的度量是

$$
\text{杠杆倍数}=\frac{\text{持仓市值（敞口）}}{\text{自有资金（权益）}}
$$

杠杆不创造收益，只放大你对**价格变化**的暴露。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 杠杆倍数 | Leverage Ratio | 敞口 ÷ 自有资金 |
| 保证金账户 | Margin Account | 可向券商借钱买证券的账户 |
| 初始保证金 | Initial Margin | 开仓时要自己出的比例（Reg T 为 50%）|
| 维持保证金 | Maintenance Margin | 之后账户权益至少要保持的比例（FINRA 为 25%）|
| 追加保证金通知 | Margin Call | 权益低于要求，被要求补钱或被强平 |
| 强制平仓 | Forced Liquidation | 券商直接卖出你的持仓 |
| 融资成本 | Financing Cost | 借款利息 |

## 加杠杆的三种方式
| 方式 | 机制 | 最大亏损 |
| --- | --- | --- |
| **保证金买入股票** | 向券商借钱买更多股票 | 可能**超过本金**，还欠券商钱 |
| **用期权替代股票** | 如 [[Long Call]]：只付权利金就拥有 100 股的上涨敞口 | 权利金（100%）|
| **卖空 / 卖出期权** | [[Short Selling]]、[[Short Put]]、[[Short Call]]：用保证金承担义务 | 空头与裸卖 call 可能无限 |

## 例子 1：保证金（Reg T 与维持保证金）
自有资金 \$50,000，按 50% 初始保证金买入 \$100,000 股票（借 \$50,000），杠杆 2 倍：

| 股价变化 | 持仓市值 | 权益 | 权益变化 |
| --- | --- | --- | --- |
| +20% | \$120,000 | \$70,000 | **+40%** |
| -20% | \$80,000 | \$30,000 | **-40%** |

维持保证金 25%：权益 $=V-50{,}000\ge0.25V$ 时才安全，即 $V\ge\$66{,}667$，也就是**约下跌 33%** 就会触发追加保证金（本篇推算，忽略利息）。券商可以在你补钱之前直接卖出你的持仓。

## 例子 2：期权杠杆
沿用 [[Long Call]] 的例子：股票占用 \$11,157，Call 占用 \$273。

| 到期股价 | 股票收益率 | Call 收益率 |
| --- | --- | --- |
| 120 | +7.6% | +266% |
| 100 | -10.4% | -100% |

Call 的"杠杆"体现在：百分比收益被大幅放大，但最大亏损封顶在权利金。

## 加杠杆 vs 减杠杆
| 目标 | 做法 | 说明 |
| --- | --- | --- |
| **加杠杆**（看好，想放大） | 保证金买股票 | 最直接；有融资利息与追加保证金风险 |
| | 买 [[Long Call]] | 本金小、亏损封顶；有时间损耗 |
| | 卖 [[Short Put]]（保证金担保） | 义务大于权利金，被指派时资金占用很大 |
| **减杠杆**（降风险） | 卖出部分持仓、持有现金 | 最简单有效 |
| | 偿还保证金借款 | 降低追加保证金风险 |
| | 买 [[Protective Put]] | 限制下行，类似保险 |
| | 卖 [[Covered Call]] | 用权利金缓冲一点点，上涨收益被封顶 |

```mermaid
flowchart LR
    C["自有资金"] --> M["保证金借款<br/>敞口大于本金"]
    C --> O["期权<br/>权利金控制 100 股"]
    C --> S["卖空 / 卖出期权<br/>保证金担保义务"]
    M --> X["收益与亏损<br/>同时放大"]
    O --> X
    S --> X
    X --> R["亏损过大<br/>追加保证金 / 强平"]
```

## 杠杆与风险调整收益
杠杆同时放大平均收益和 [[Volatility]]，所以**在不考虑融资成本时，Sharpe 基本不变**（用均值 ÷ 标准差：分子分母同乘一个倍数）。借款利率高于 [[Risk-Free Rate]] 时，Sharpe 会下降。所以"收益更高"不等于"更好的策略"，要看 [[Sharpe Ratio]] 和回撤承受力。

## Gotchas
- **亏损被放大得比你想的快**：2 倍杠杆下 20% 的下跌就是 40% 的权益损失。
- **强平发生在最差的时刻**，且往往在价格大跌的低点，亏损被"锁定"。
- 买入股票加杠杆的最大亏损可能超过本金；买入期权则不会（但可能 100% 亏光权利金）。
- 券商（house）的保证金要求可能比监管最低要求更严格，且会随市场波动调整。
- 加杠杆前先回答：**最坏情况我能承受多少？** 而不是"期望收益多少"。

## Connections
- 期权：[[Options Basics]]、[[Long Call]]、[[Short Put]]
- 做空：[[Short Selling]]
- 风险与收益：[[Volatility]]、[[Sharpe Ratio]]、[[Risk-Free Rate]]、[[Fat Tails (Kurtosis)]]
- 反面案例：[[Martingale Strategy]]（用加倍下注放大风险）
- 选择工具：[[Options Strategy Map]]

## Sources
- FINRA, [Brokerage Accounts](https://www.finra.org/investors/investing/investment-accounts/brokerage-accounts)：Regulation T 要求 50% 初始保证金；权益不得低于证券市值的 25%；低于时券商可卖出证券；亏损可能超过存入的资金
- OIC, [Long Call](https://prd-web.optionseducation.org/strategies/all-strategies/long-call)：较少的前期投入带来更大的百分比收益
- 课程笔记 CS7646（期权的 leverage 例子，见 [[Order Book]]）；33% 触发线与收益率为本篇推算
