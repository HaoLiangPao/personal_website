---
title: Benchmark
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 基准
  - Buy and Hold
  - Passive Investing
draft: false
---
## Definition
**基准（Benchmark）**：用来衡量一个策略好坏的参照物。策略的收益本身没有意义，要和"什么都不做"或"买个指数"比。课程里的基准最简单：**第一天买入并持有，最后一天卖出**（Buy and Hold）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 基准 | Benchmark | 比较用的参照策略或指数 |
| 买入并持有 | Buy and Hold | 期初买入，期末卖出，期间不动 |
| 被动投资 | Passive Investing | 不择时、不选股，跟踪指数 |
| 主动投资 | Active Investing | 通过交易试图跑赢基准 |
| 标普 500 | S&P 500 | 美国大盘股指数，常用的股票市场基准 |
| 绝对收益 | Absolute Return | 不与基准比，目标是任何市况下为正 |

## 课程里的基准
- A6：第 1 天**买入 1000 股**、最后 1 天卖出 1000 股。目的是以最少的人为干预复现市场自身的走势。
- A8：Benchmark Learner 没有学习过程，同样是第 1 天买入 1000 股持有到实验结束，是被动投资的例子。

## 为什么需要基准
| 目的 | 说明 |
| --- | --- |
| 判断是否真有价值 | 策略若跑不赢买入持有，却付了成本和风险，就没有意义 |
| 统一尺度 | 所有策略的组合价值归一化到 1.0，直接比较走势 |
| 度量 Alpha | 相对市场的超额部分，见 [[Alpha and Beta]] |
| 募资与考核 | [[Hedge Fund]] 的常见目标之一就是"持续跑赢 S&P 500" |

```mermaid
flowchart LR
    S["候选策略"] --> C{"与基准比较"}
    B["基准<br/>买入并持有"] --> C
    C -->|净收益与 Sharpe 都更高| G["有价值"]
    C -->|不如基准| N["不值得承担<br/>成本与风险"]
    U["理论上限<br/>TOS"] -. 参照 .-> C
```

基准是下界参照，[[Theoretically Optimal Strategy]] 是上界参照，真实策略应落在两者之间。

## 两种目标
- **跑赢基准（Beating a benchmark）**：和指数比相对收益，指数跌 10%、你只跌 5% 也算赢。
- **绝对收益（Absolute Return）**：不管市场怎样都要为正，通常靠"做多好股、做空坏股"（见 [[Order Book]] 的 Selling Short）。

选哪一种取决于管理者的专长和投资者的需求。

## Gotchas
- 基准要**可比**：同样的标的、时间区间、成本口径，否则比较没有意义。
- 单只股票的买入持有基准很容易受到那只股票自身走势的影响（该股涨了基准就好看）；更一般的基准用指数。
- 预期上，持有股票应获得高于 [[Risk-Free Rate]] 的风险溢价；但某一段历史上基准完全可能低于它，不要把单段回测当成规律。

## Connections
- 参照：[[Theoretically Optimal Strategy]]、[[Backtesting]]
- 评估：[[Sharpe Ratio]]、[[Returns]]、[[Alpha and Beta]]
- 理论：[[CAPM]]
- 应用：[[Hedge Fund]]、[[Technical Analysis]]

## Sources
- 课程笔记 CS7646，作业 A6、A8 报告（Benchmark 的定义与设定）
- [[Hedge Fund]]：Goals 一节（Beating a benchmark / Absolute return）
