---
title: Backtesting
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 回测
  - In-Sample and Out-of-Sample
draft: false
---
## Definition
**回测（Backtesting）**：把一个交易策略放到**历史数据**上模拟运行，看它如果当年这样操作会得到什么结果。它是评估策略的主要手段，但最大的风险是：策略只是"记住了历史"，而不是真有规律。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 样本内 | In-Sample | 用来设计、训练、调参的那段历史 |
| 样本外 | Out-of-Sample | 留出来只用于检验的另一段历史 |
| 过拟合 | Overfitting | 在样本内很好，样本外变差 |
| 前视偏差 | Look-Ahead Bias | 策略用了当时还不知道的未来信息 |
| 数据窥探 | Data Snooping | 反复看检验结果并据此改策略，检验集因此被污染 |
| 市场模拟器 | Market Simulator | 输入订单，输出每日组合价值 |
| 组合价值 | Portfolio Value | 现金加持仓市值 |

## 课程里的流程
A6 先实现**市场模拟器**：输入 `orders, start_val, commission, impact`，订单格式 `DATE SYMBOL ORDER SHARES`，输出每日组合价值。之后所有策略只需要产生订单列表，剩下的计算交给模拟器。

A8 对 JPM 比较三个交易者：
| 交易者 | 说明 |
| --- | --- |
| Benchmark | 第 1 天买入 1000 股持有，见 [[Benchmark]] |
| Manual Strategy | 人工规则：BBP / RSI / MACD 加权 + Momentum 过滤，窗口和阈值手工调 |
| Strategy Learner | 以指标为特征、未来 5 日收益为标签，用随机树 + Bagging 学习，输出 BUY / SELL / HOLD |

约束：持仓只能是 +1000、-1000 或 0 股，不用杠杆。

- 样本内：2008-01-02 至 2009-12-31
- 样本外：2010-01-02 至 2011-12-31
- 所有组合价值**归一化到 1.0**后比较。

```mermaid
flowchart LR
    D["历史价格"] --> IS["样本内<br/>设计与训练"]
    D --> OOS["样本外<br/>只检验"]
    IS --> S["策略"]
    S --> SIM["市场模拟器<br/>含成本"]
    OOS --> SIM
    SIM --> M["累计收益 / 波动 / Sharpe<br/>对比 Benchmark"]
    M -. 样本内好 样本外差 .-> O["过拟合"]
```

## 怎么识别过拟合
- 样本内非常好、样本外明显差，是最典型的信号；A8 里一个阈值选得不好的随机树学习器就是这样。
- 缓解办法：调整叶子大小（A8 最终取 5，取 10、15 时表现更差）、使用 Bagging 平均多个学习器、把固定阈值改为随数据变化的阈值（如均值 ± 标准差）。
- 在样本内期间，市场状态本身可能特殊（2008-2009 年包含金融危机），样本外的市场状态很不同，策略的表现差异不一定是过拟合所致，也可能是**市场环境变了**（regime change）。

## 前视偏差
训练时可以用**未来 5 日收益**做标签（那是答案），但预测时只能用当天及之前的指标。把未来数据泄露进特征是回测中最常见的作弊。

## Gotchas
- **样本外一旦被用来调参，就不再是样本外**。要保证它只用于最后检验。
- 样本外结果好也可能是运气，一段样本外不足以证明策略有效。
- 回测要扣 [[Transaction Costs]]，否则交易频繁的策略会被高估。
- 评价指标不止收益：看 [[Sharpe Ratio]]、[[Volatility]]、交易次数。
- 单只股票的结果不能推广到整个市场。

## Connections
- 对象：[[Technical Analysis]]、[[Portfolio Optimization]]
- 参照：[[Benchmark]]、[[Theoretically Optimal Strategy]]
- 指标：[[Returns]]、[[Sharpe Ratio]]
- 成本：[[Transaction Costs]]
- 风险：[[Martingale Strategy]]（用期望值而不是单次结果评估策略）

## Sources
- 课程笔记 CS7646 与本人报告 A6（Market Simulator）、A8（Manual / Strategy Learner 实验）
