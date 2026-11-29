---
title: CS7646 Machine Learning for Trading (Resource)
tags:
  - CS
  - OMSCS
type: resource
source: omscs
Status: seed
draft: true
aliases:
  - CS7646 Resource
---
## 这是什么
OMSCS CS7646 (Machine Learning for Trading) 的课程笔记和作业报告索引。已有的整理见 [[Machine Learning For Trading]]。

> [!warning] 学术诚信
> 作业报告属于评分材料，只存放在存档里，不要发布。

## 材料位置
路径相对于 `4. Archives (存档)/CS7646-ML4T/`。

| 材料 | 位置 | 内容 |
| --- | --- | --- |
| 课程笔记 | `ML4T.md` | 金融术语、金融统计、数据处理、分析技术、资本资产定价模型 (CAPM)、选定的五个技术指标（含伪代码） |
| 作业 1 | `Assignment 1.md`、`A1 Latex Backup.md` | 备份 |
| 作业源码 | `Overleaf/A1` `A2` `A3` `A6` `A8` | LaTeX 源码、图、bib（A2 的报告几乎是空的） |

## 作业概览
| 作业 | 主题 | 内容 |
| --- | --- | --- |
| A1 | 马丁格尔下注 | 用美式轮盘模拟器比较无限本金和有限本金（下限 -$256，目标 $80）下的马丁格尔策略，回答 7 个问题。理论上胜率 100%，有限本金下只有约 65%–67% |
| A2 | 投资组合优化 | 调整持仓比例，优化组合 |
| A3 | 决策树学习器 | DTLearner 的过拟合、Bagging 的作用、DTLearner 与 RTLearner 的比较 |
| A6 | 市场指标 | 市场模拟器；理论最优策略 (TOS) 与基准；BB、RSI、MACD、Momentum、CCI 五个指标的实验 |
| A8 | 交易策略评估 | 基准、人工策略、Strategy Learner（Bagging 加决策树）；2008–2009 训练，2010–2011 样本外验证；市场冲击的影响 |

结论：TOS 优于基准，五个技术指标都能用于交易决策；指标组合的关系还需要更多实验。

## 对应到现有笔记
- 指标：[[Bollinger Bands (BB)]]、[[Relative Strength Index (RSI)]]、[[Moving Average Convergence Divergence (MACD)]]、[[Momentum]]、[[Commodity Channel Index (CCI)]]、[[Simple Moving Average (SMA)]]（都在 Finance 区）
- 强化学习部分：[[Q-Learning]]、[[Dyna-Q]]、[[Coin Flipping Casino]]
- 缺失的概念（马丁格尔、夏普比率、有效前沿、市场冲击、Bagging、过拟合等）见 [[OMSCS 原子笔记建议清单]]。

## 链接
- [[CS7641 Machine Learning (Resource)]]
- [[CS7642 Reinforcement Learning (Resource)]]
