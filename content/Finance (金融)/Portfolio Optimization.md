---
title: Portfolio Optimization
tags:
  - Finance
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 投资组合优化
  - Mean-Variance Optimization
  - Modern Portfolio Theory
draft: false
---
## Definition
**投资组合优化**：在若干只股票之间决定**资金分配比例**（权重），使组合在给定目标下最优，例如让 [[Sharpe Ratio]] 最大。思想来自 Markowitz 的现代投资组合理论：用均值（收益）和方差（风险）选组合，利用**分散化**降低风险。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 权重 / 配置 | Allocation / Weight $w_i$ | 资金投到第 $i$ 只股票的比例 |
| 分散化 | Diversification | 持有不完全相关的资产以降低组合风险 |
| 优化器 | Optimizer | 找函数最小值的数值工具 |
| 目标函数 | Objective Function | 要最小化（或最大化）的量 |
| 约束 | Constraint | 对权重的限制，如总和为 1 |
| 初始猜测 | Initial Guess | 优化器的起点 |
| 有效前沿 | Efficient Frontier | 每个风险水平下收益最高的组合集合 |

## 典型设定
设 $N$ 只股票，权重 $w_i$：
- 约束：$\sum_i w_i=1$（资金全部配置），$0\le w_i\le1$（不做空、不加杠杆）。
- 组合价值：各股价格先**归一化**（除以第一天价格），再乘以权重，逐只相加得到每日组合价值，再算 [[Returns]]。
- 目标：最大化 Sharpe，等价于**最小化 $-SR$**（优化器默认找最小值）。

使用优化器的三步（课程笔记）：
1. 提供要最小化的函数
2. 提供初始猜测
3. 调用优化器（如 `scipy.optimize.minimize`，带约束与边界）

```mermaid
flowchart LR
    A["价格<br/>归一化"] --> B["乘权重 w<br/>求和得组合价值"]
    B --> C["日收益率"]
    C --> D["Sharpe Ratio"]
    D --> E["取负<br/>作为目标函数"]
    E --> F["优化器调整 w<br/>满足约束"]
    F -->|迭代| B
```

## 例子：分散化为什么有效
两只股票，年化波动率都是 20%，相关系数 $\rho=0$，各配 50%：

$$
\sigma_p=\sqrt{0.5^2(0.2)^2+0.5^2(0.2)^2+2\cdot0.5\cdot0.5\cdot\rho\cdot0.2\cdot0.2}=\sqrt{0.02}\approx14.1\%
$$

组合波动率降到 14.1%，低于任何一只的 20%，而预期收益仍是两者的平均。$\rho=1$ 时则没有降低。相关性越低，分散化收益越大。

## Gotchas
- 优化结果是**样本内**最优。它依赖历史收益和相关性估计，样本外往往不再最优，权重可能剧烈变化，见 [[Backtesting]]。
- 目标是 Sharpe 时，可能出现把大部分资金集中在一两只股票的极端解，需要加约束。
- 输入（预期收益、相关性）本身是带误差的估计，优化器会把这些误差当作真实信号去利用，所以结果对输入很敏感。
- 优化器可能收敛到局部最优，换一个初始猜测试一下。
- 不包含 [[Transaction Costs]]；频繁调权重会吃掉收益。

## Connections
- 目标：[[Sharpe Ratio]]
- 风险来源：[[Alpha and Beta]]（系统性 vs 特异风险）、[[Volatility]]
- 理论：[[CAPM]]
- 应用：[[Hedge Fund]]（目标组合 Target Portfolio）

## Sources
- H. Markowitz, "Portfolio Selection", *The Journal of Finance* 7(1), 1952, 77-91：以均值-方差选组合，奠定分散化的数学基础（1990 年诺贝尔经济学奖）
- 课程笔记 CS7646（Optimizer 的三步用法；作业 A2：通过改变配置优化组合，具体约束为常见设定，作业说明未在此归档）
