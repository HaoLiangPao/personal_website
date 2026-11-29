---
title: Alpha and Beta
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 阿尔法与贝塔
  - Alpha
  - Beta
draft: false
---
## Definition
把某只股票的日收益率（纵轴）对市场的日收益率（横轴）做散点图并拟合一条直线，直线的**斜率是 Beta**，**截距是 Alpha**：

$$
r_{stock,t}=\alpha+\beta\, r_{market,t}+\varepsilon_t
$$

- **Beta**：股票随市场同向移动的程度（对市场的敏感度）。
- **Alpha**：市场收益为 0 时，股票自己的收益，用来衡量**跑赢还是跑输市场**。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 斜率 | Slope ($\beta$) | 市场涨 1%，股票平均涨多少 |
| 截距 | Intercept ($\alpha$) | 回归线与纵轴（市场收益 = 0）的交点 |
| 相关系数 | Correlation ($\rho$) | 点离回归线有多近，取值 -1 到 1 |
| 残差 | Residual ($\varepsilon$) | 不能被市场解释的部分（特异风险） |
| 系统性风险 | Systematic Risk | 随市场整体波动的风险，由 Beta 度量 |
| 特异风险 | Idiosyncratic Risk | 个股自身的风险，可以通过分散化降低 |

## 怎么读
| 量 | 取值 | 含义 |
| --- | --- | --- |
| $\beta=1$ | | 与市场同幅度涨跌 |
| $\beta>1$ | 如 1.5 | 放大市场波动：市场 +1%，预期 +1.5% |
| $0<\beta<1$ | 如 0.5 | 比市场稳 |
| $\beta<0$ | | 与市场反向 |
| $\alpha>0$ | | 在承担相同市场风险下跑赢 |
| $\alpha<0$ | | 跑输 |

## 斜率不是相关系数
两者容易混淆。设股票日波动率 $\sigma_s$、市场日波动率 $\sigma_m$、相关系数 $\rho$，则：

$$
\beta=\frac{\operatorname{Cov}(r_s,r_m)}{\operatorname{Var}(r_m)}=\rho\,\frac{\sigma_s}{\sigma_m}
$$

| 情形 | $\rho$ | $\sigma_s$ | $\sigma_m$ | $\beta$ |
| --- | --- | --- | --- | --- |
| 股票紧跟市场但波动小 | 0.9 | 0.5% | 1% | 0.45 |
| 股票只松散跟随市场但波动大 | 0.5 | 2% | 1% | 1.0 |

第一行点紧贴直线（相关性强）但斜率很平；第二行点很散但斜率是 1。**相关系数说明点离线多近，斜率说明线有多陡。**

```mermaid
flowchart TD
    T["股票的总风险"] --> S["系统性风险<br/>随市场波动<br/>Beta 度量"]
    T --> I["特异风险<br/>个股自身<br/>残差 epsilon"]
    S -. 无法分散 .-> M["要靠 Beta 暴露<br/>获得风险补偿"]
    I -. 可分散 .-> D["持有多只股票后<br/>相互抵消"]
```

## 主动 vs 被动
- 被动投资（如买指数）基本只获得 Beta。
- 主动管理者（如 [[Hedge Fund]]）宣称自己能赚 Alpha。
- 在 [[CAPM]] 的世界里，均衡下 Alpha 为 0；长期持续为正的 Alpha 是稀缺且难以证明的。

## Gotchas
- 这里的回归用的是**日收益率**，不是价格。对价格做回归会得到虚假的相关。
- 严格的 CAPM 回归用**超额收益**（减去 [[Risk-Free Rate]]）；只用原始收益时，截距里混有 $R_f(1-\beta)$ 的成分，和"纯 Alpha"不完全是一回事。
- Beta 和 Alpha 都是用**历史窗口估计**的，随窗口长度和所选"市场指数"变化，且有估计误差，并不是股票的固定属性。
- 一个很好的 Alpha 估计值可能只是噪声；要看它的统计显著性。

## Connections
- 理论背景：[[CAPM]]
- 数据来源：[[Returns]]
- 度量对象：[[Benchmark]]（"市场"通常用指数，如 S&P 500）
- 评估指标：[[Sharpe Ratio]]、[[Volatility]]

## Sources
- 课程笔记 CS7646（散点图 + 线性回归比较个股与市场）
- Wikipedia: [Capital asset pricing model](https://en.wikipedia.org/wiki/Capital_asset_pricing_model)：$\beta=\operatorname{Cov}(R_i,R_m)/\operatorname{Var}(R_m)$；Jensen's alpha 为相对 CAPM 预测的超额部分
