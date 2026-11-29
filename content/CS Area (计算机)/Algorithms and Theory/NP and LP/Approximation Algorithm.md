---
title: Approximation Algorithm
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**近似算法（approximation algorithm）**：对 NP-hard 的**优化**问题，在多项式时间内给出**不一定最优、但有可证明的质量保证**的解。质量用**近似比（approximation ratio）**衡量。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 近似比 | Approximation Ratio $\alpha$ | 与最优值的最坏比 |
| 最优值 | OPT | 真实最优 |
| 多项式时间近似方案 | PTAS | 对任意 $\varepsilon>0$ 给 $(1\pm\varepsilon)$-近似，时间对固定 $\varepsilon$ 多项式 |
| 完全多项式近似方案 | FPTAS | 时间对 $n$ **和 $1/\varepsilon$** 都多项式 |
| 不可近似性 | Inapproximability | 除非 P = NP，否则做不到某个近似比 |

## 近似比的定义
有两种约定，读材料时要注意：
| 约定 | 最小化问题 | 最大化问题 |
| --- | --- | --- |
| DPV | $\alpha=\max\frac{\text{ALG}}{\text{OPT}}\ge1$ | $\alpha=\max\frac{\text{OPT}}{\text{ALG}}\ge1$（取倒数让它 $\ge1$） |
| 常见写法（如 Max-SAT） | $\text{ALG}\le\alpha\,\text{OPT}$，$\alpha\ge1$ | $\text{ALG}\ge\alpha\,\text{OPT}$，$\alpha\le1$（如 3/4） |

课程里说 "3/4-approximation" 是后一种写法。

## 面对 NP-hard 问题的手段
```mermaid
flowchart TD
    H["NP-hard 优化问题"] --> A["看有没有多项式的<br/>特殊情形（如树上的 IS）"]
    H --> B["聪明的指数搜索<br/>backtracking, branch and bound"]
    H --> C["近似算法<br/>有保证"]
    H --> D["启发式 / 局部搜索<br/>无保证"]
```
DPV Ch. 9 的清单：**特殊情形**、**intelligent exhaustive search**、**近似算法**、**启发式**。

## 常见例子
| 问题 | 近似结果 | 方法 |
| --- | --- | --- |
| [[Vertex Cover]] | 2-近似 | 极大匹配，见 [[Vertex Cover 2-Approximation]] |
| Max-SAT | 3/4 | LP 松弛 + 随机舍入 + 随机赋值取优，见 [[Max-SAT Approximation]] |
| 度量 TSP，见 [[Traveling Salesman Problem]] | 2（MST）、1.5（Christofides） | MST 双倍遍历 |
| 一般 TSP | **无常数近似**（除非 P = NP） | 来自 [[Rudrata Cycle to TSP]] 的间隙 |
| Knapsack | FPTAS：$(1-\varepsilon)$ 倍 | 伪多项式 DP + 数值缩放，见 [[Pseudo-Polynomial Time]] |
| $k$-Cluster | 2 | 最远优先遍历（farthest-first） |
| Set Cover | $\ln n$ 量级 | 贪心 |

## 两个核心套路
1. **找一个容易算、又和 OPT 有关的结构**：Vertex Cover 用极大匹配，TSP 用 MST，Clustering 用最远点集。它既用来构造解，又给 OPT 的**下界**。
2. **LP 松弛 + 舍入**：把 ILP 松弛成 LP，LP 最优值是 OPT 的上界/下界，再舍入成整数解，见 [[LP Relaxation and Rounding]]。

## Gotchas
- 近似比是**最坏情况**的保证，实际表现常好得多。
- 不是所有 NP-hard 问题都能近似：一般 TSP 在 P ≠ NP 下没有常数近似。
- 近似算法必须是**多项式时间**，否则就是精确指数算法。
- FPTAS 与强 NP-complete 问题不兼容（对目标值有多项式上界的优化问题）。

## Connections
- [[NP-Complete]]、[[NP-Hard]]
- [[LP Relaxation and Rounding]]、[[Max-SAT Approximation]]

## Sources
- DPV, *Algorithms*, [Ch. 9](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap9.pdf) 开头与 §9.2
- Wikipedia: [Strong NP-completeness](https://en.wikipedia.org/wiki/Strong_NP-completeness)
