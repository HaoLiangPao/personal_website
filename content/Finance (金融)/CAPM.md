---
title: CAPM
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Capital Asset Pricing Model
  - 资本资产定价模型
draft: false
---
## Definition
**资本资产定价模型（CAPM）**：一项资产的**预期收益**等于无风险利率，加上它的市场风险（Beta）乘以市场风险溢价。它回答"承担多少风险，应该要求多少补偿"。

$$
E(R_i)=R_f+\beta_i\,\big(E(R_m)-R_f\big)
$$

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 预期收益 | Expected Return $E(R_i)$ | 资产 $i$ 应该提供的收益 |
| 无风险利率 | Risk-Free Rate $R_f$ | 见 [[Risk-Free Rate]] |
| 市场风险溢价 | Market Risk Premium $E(R_m)-R_f$ | 持有整个市场相对无风险资产多拿的收益 |
| 贝塔 | Beta $\beta_i$ | 资产对市场的敏感度，见 [[Alpha and Beta]] |
| 证券市场线 | Security Market Line (SML) | 以 Beta 为横轴、预期收益为纵轴的那条线 |
| 詹森阿尔法 | Jensen's Alpha | 实际收益相对 CAPM 预测的差 |

## 例子
$R_f=3\%$，市场预期收益 8%（风险溢价 5%）：

| 资产 | $\beta$ | CAPM 预期收益 |
| --- | --- | --- |
| 国库券 | 0 | $3\%$ |
| 指数基金 | 1.0 | $3\%+1.0\times5\%=8\%$ |
| 高 Beta 股票 | 1.2 | $3\%+1.2\times5\%=9\%$ |

若这只高 Beta 股票实际预期能赚 11%，则 $\alpha=11\%-9\%=+2\%$。

```mermaid
flowchart LR
    RF["Risk-Free Rate<br/>时间的价格"] --> E["预期收益 E(Ri)"]
    B["Beta<br/>承担的市场风险"] --> E
    P["市场风险溢价<br/>E(Rm) - Rf"] --> E
    E --> A["与实际比较<br/>得出 Alpha"]
```

## 核心思想
- **只有系统性风险被定价**。特异风险可以通过分散化消除，市场不会为"可以免费消除的风险"付补偿。
- 风险与收益**线性**相关，斜率就是市场风险溢价。
- 均衡下所有资产落在 SML 上，**Alpha 为 0**。落在线上方的资产"被低估"，下方的"被高估"。

## 主要假设
Wikipedia 列出：投资者理性、风险厌恶、充分分散化；是价格接受者；无交易成本和税；预期同质、信息同时获得。**这些假设和现实有差距**（例如 [[Transaction Costs]] 并非为零，大单对价格的冲击也被忽略），所以 CAPM 是一个参照框架，而不是现实的精确描述。

## Gotchas
- CAPM 是**事前**（预期）关系，回归得到的 Beta、Alpha 是**事后**估计。
- 市场组合在理论上包含所有风险资产，现实中只能用指数（如 S&P 500）代替，选哪个指数会影响 Beta。
- "Alpha 为正"在 CAPM 框架下可以意味着策略有真本事，也可以意味着模型漏掉了别的风险因子。

## Connections
- 输入：[[Risk-Free Rate]]、[[Returns]]
- 拆解：[[Alpha and Beta]]
- 与组合理论的关系：[[Portfolio Optimization]]（分散化降低特异风险）
- 参照物：[[Benchmark]]、[[Hedge Fund]]（主动管理者追求 Alpha）

## Sources
- Wikipedia: [Capital asset pricing model](https://en.wikipedia.org/wiki/Capital_asset_pricing_model)：公式、SML、假设；由 Treynor（1961-62）、Sharpe（1964）、Lintner（1965）、Mossin（1966）各自独立发展；Sharpe 因此获 1990 年诺贝尔经济学奖
- 课程笔记 CS7646（该章节标题存在，内容此前为空，这篇补上）
