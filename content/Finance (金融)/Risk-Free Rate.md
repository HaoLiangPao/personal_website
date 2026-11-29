---
title: Risk-Free Rate
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 无风险利率
  - Risk-Free Rate of Return
draft: false
---
## Definition
**无风险利率（Risk-Free Rate, $R_f$）**：几乎没有违约风险的投资所能拿到的收益率。它是风险资产收益的"起跑线"：只有超过它的部分，才是承担风险换来的回报（超额收益 excess return）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 超额收益 | Excess Return | $R_p - R_f$ |
| 国库券 | Treasury Bill (T-bill) | 美国政府发行的短期债券，常用的无风险利率代理 |
| 担保隔夜融资利率 | SOFR (Secured Overnight Financing Rate) | 纽约联储发布，美元 LIBOR 的接替基准 |
| 伦敦银行同业拆借利率 | LIBOR | 曾经常用的基准，美元 LIBOR 已于 2023 年 6 月停止 |
| 风险溢价 | Risk Premium | 为承担风险所要求的额外收益 |

## 常用的取法
| 取法 | 说明 |
| --- | --- |
| 3 个月 T-bill 收益率 | 最常用的代理：期限短、政府信用 |
| SOFR | 以美国国债回购交易为基础的隔夜利率；LIBOR 退出后成为美元市场的主要参考利率 |
| 直接取 0% | 课程作业常用的简化。利率接近 0 的时期误差不大，但利率高时会高估 Sharpe |

> [!warning] LIBOR 已经停用
> 课程材料把 LIBOR 列为取法之一，这是课程当时的说法。美元 LIBOR 的报价面板在 2023 年 6 月结束，纽约联储的 ARRC 推荐用 SOFR 取代。今天要选"银行间"基准，应该用 SOFR。

## 年化利率换成日利率
$R_f$ 通常按年报价。和日收益率配合使用时，需要先换算：

$$
r_{f,daily}=(1+R_{f,annual})^{1/252}-1
$$

例：年利率 3% → $(1.03)^{1/252}-1\approx 0.0117\%$ / 天。

## Gotchas
- "无风险"是相对的：T-bill 仍有通胀风险和（极小的）信用风险，只是通常当作可忽略。
- $R_f$ 随时间变化。回测跨越多年时，用一个常数可能不合适。
- 取 0% 不是"错"，但要在报告里说明；比较不同策略时保持一致即可。

## Connections
- 用于：[[Sharpe Ratio]]、[[CAPM]]
- 基线含义：[[Benchmark]]（一个策略连无风险利率都没跑赢，就没有承担风险的理由）
- 来源：[[Returns]]

## Sources
- Federal Reserve Bank of New York, [ARRC: About](https://www.newyorkfed.org/arrc/about)（SOFR 为 ARRC 推荐的美元基准，USD LIBOR 2023 年 6 月停止）
- 课程笔记 CS7646（原文列出 LIBOR / 3 个月 T-bill / 0%）
