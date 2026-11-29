---
title: Finance Overview
tags:
  - Finance
type: concept
source: omscs
Status: growing
aliases:
  - 金融总览
  - Finance Map
draft: false
---
## Definition
这是 **Finance (金融)** 知识图谱的入口：把市场机制、收益与风险、资产定价、策略评估和投资心理这几条线串起来。大部分技术内容来自 Georgia Tech OMSCS **CS7646 Machine Learning for Trading**。

## 学习路线
```mermaid
flowchart TD
    M["市场与交易机制<br/>Order Book / Market Cap"] --> R["收益与风险<br/>Returns / Volatility"]
    R --> RR["风险调整<br/>Sharpe Ratio"]
    RR --> P["资产定价与组合<br/>CAPM / Alpha and Beta"]
    P --> O["Portfolio Optimization"]
    R --> T["信号与策略<br/>Technical Analysis"]
    T --> E["评估<br/>Backtesting / Benchmark / TOS"]
    M --> C["Transaction Costs"]
    C --> E
    O --> E
    H["认知与情绪<br/>投资坐标"] -. 影响所有决策 .-> E
```

## 1. 市场与交易机制
- [[Market Cap]]：股价乘股数，衡量公司规模
- [[Order Book]]：订单怎么下、怎么成交；做空、期权
- [[Bull Market]]：牛市与熊市
- [[Hedge Fund]]：对冲基金的目标、指标、架构
- [[Transaction Costs]]：佣金与市场冲击
- [[Short Selling]]：做空
- [[Leverage]]：杠杆与保证金

### 期权与观点
入口：[[Options Strategy Map]]（看好 / 不看好 / 加减杠杆怎么选工具）；基础：[[Options Basics]]
- 买方：[[Long Call]]、[[Long Put]]
- 卖方：[[Short Put]]、[[Short Call]]
- 组合：[[Covered Call]]、[[Protective Put]]、[[Butterfly Spread]]

## 2. 收益与风险
- [[Returns]]：日收益率、累计收益率
- [[Volatility]]：收益的标准差
- [[Risk-Free Rate]]：T-bill、SOFR（LIBOR 已停用）
- [[Sharpe Ratio]]：每单位风险的超额收益
- [[Fat Tails (Kurtosis)]]：极端事件比正态更多
- [[Martingale Strategy]]：期望值、本金约束、赌徒破产

## 3. 资产定价与组合
- [[CAPM]]：预期收益 = 无风险利率 + Beta × 风险溢价
- [[Alpha and Beta]]：回归的斜率与截距
- [[Portfolio Optimization]]：用优化器选权重，分散化

## 4. 信号与策略
- [[Technical Analysis]]：总览
  - 趋势：[[Simple Moving Average (SMA)]]、[[Moving Average Convergence Divergence (MACD)]]、[[Momentum]]
  - 均值回归 / 波动：[[Bollinger Bands (BB)]]、[[Relative Strength Index (RSI)]]、[[Commodity Channel Index (CCI)]]

## 5. 评估策略
- [[Benchmark]]：下界参照（买入并持有）
- [[Theoretically Optimal Strategy]]：上界参照（先知）
- [[Backtesting]]：样本内 / 样本外，过拟合

## 6. 认知与情绪
- [[投资坐标]]：把投资分成认知和情绪两个维度
- [[认知]]：有效认知需要事实证据

## 核心问题与对应笔记
| 问题 | 去哪看 |
| --- | --- |
| 这个策略收益多少、风险多大？ | [[Returns]]、[[Volatility]] |
| 收益和风险怎么合成一个数？ | [[Sharpe Ratio]] |
| 赚的是市场的钱还是自己的本事？ | [[Alpha and Beta]]、[[CAPM]] |
| 怎么分配资金？ | [[Portfolio Optimization]] |
| 信号从哪来？ | [[Technical Analysis]] |
| 策略真的有效吗？ | [[Backtesting]]、[[Benchmark]]、[[Transaction Costs]] |
| 为什么"稳赚"的方法会爆仓？ | [[Martingale Strategy]]、[[Fat Tails (Kurtosis)]] |
| 看好 / 不看好一只股票，用什么工具？ | [[Options Strategy Map]] |
| 怎么加杠杆或降杠杆？ | [[Leverage]]、[[Covered Call]]、[[Protective Put]] |

## Connections
- 课程原始材料（归档）：`4. Archives (存档)/CS7646-ML4T/`
- 尚未展开的主题：期权定价（Black-Scholes）、Dark Pool、Order Book 里的两个 scenario，仍是 [[Order Book]] 里的待办
