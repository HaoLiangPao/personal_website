---
title: LP Relaxation and Rounding
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**LP 松弛与舍入**：把 NP-hard 的 [[Integer Linear Programming|ILP]] 里的整数限制**去掉**（松弛），得到可以多项式时间解的 [[Linear Programming|LP]]；再把 LP 的分数最优解**舍入**成整数解，分析质量。LP 松弛的最优值给出 OPT 的**界**，这是近似比的依据。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 松弛 | Relaxation | 放宽约束得到更容易的问题 |
| 舍入 | Rounding | 把分数解变成整数解 |
| 整数性间隙 | Integrality Gap | OPT 与 LP 最优值的最坏比 |
| 随机舍入 | Randomized Rounding | 以 LP 值为概率随机取整 |

## 流程
```mermaid
flowchart LR
    P["NP-hard 问题"] --> I["写成 ILP<br/>x ∈ {0,1}"]
    I --> R["松弛<br/>0 ≤ x ≤ 1"]
    R --> S["解 LP<br/>得分数解 x*"]
    S --> D["舍入<br/>得整数解"]
    R -->|"LP 最优值 ≤ OPT（最小化）"| B["下界"]
    D --> A["证明：解 ≤ α · LP 值 ≤ α · OPT"]
    B --> A
```
关键不等式（最小化问题）：$\text{LP}^*\le\text{OPT}$，因为 ILP 的可行解也是 LP 的可行解；最大化问题则 $\text{LP}^*\ge\text{OPT}$。

## 例：Vertex Cover 的 2-近似
ILP：$\min\sum_vx_v$，约束 $x_u+x_v\ge1$（每条边 $(u,v)$），$x_v\in\{0,1\}$。
LP 松弛：$x_v\in[0,1]$。
**舍入**：$x_v^*\ge\tfrac12$ 的点放入覆盖。
- **可行**：每条边 $x_u^*+x_v^*\ge1$，至少一个 $\ge\frac12$，被覆盖。
- **代价**：每个入选点有 $1\le2x_v^*$，所以 $|S|\le2\sum x_v^*=2\,\text{LP}^*\le2\,\text{OPT}$。

### 整数性间隙
完全图 $K_n$：LP 取 $x_v=\frac12$ 满足所有约束，值 $n/2$。最优点覆盖需要 $n-1$ 个点。**间隙 $\to2$**，所以用这个 LP 的分析不能比 2 更好。三角形（$K_3$）：LP 值 1.5，OPT = 2。

## 例：Max-SAT
见 [[Max-SAT Approximation]]：LP 变量 $y_i\in[0,1]$，随机舍入（$y_i$ 的概率设为真）。

## Gotchas
- **直接四舍五入可能不可行**。上面 VC 的阈值 $\frac12$ 恰好保证每条边有一端入选，要验证可行性。
- LP 最优值与 ILP 最优值**不一定相等**（强对偶只对 LP 成立）。
- 有些 LP 的最优解天然是整数（如最大流、二部匹配），此时松弛就是精确的。

## Connections
- [[Integer Linear Programming]]、[[Vertex Cover 2-Approximation]]（组合版 2-近似）
- [[Approximation Algorithm]]、[[Max-SAT Approximation]]

## Sources
- 推导为标准结果；Max-SAT 部分参见 [Wikipedia: Maximum satisfiability problem](https://en.wikipedia.org/wiki/Maximum_satisfiability_problem)
- DPV, *Algorithms*, [Ch. 9](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap9.pdf)（近似算法的背景）
