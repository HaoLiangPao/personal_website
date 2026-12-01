---
title: Linear Programming
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - LP
draft: true
---
## Definition
**线性规划（Linear Programming, LP）**：在一组**线性等式/不等式约束**下，最大化或最小化一个**线性目标函数**，变量取**实数**。LP 在 P 里，是少数"既强大又易解"的优化框架；它与 [[Integer Linear Programming]]（变量取整数）只差一个"整数"，后者却是 NP-complete。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 目标函数 | Objective Function | 要优化的线性函数 $c^\top x$ |
| 约束 | Constraint | 线性不等式或等式 |
| 可行域 | Feasible Region | 满足所有约束的 $x$ 的集合 |
| 可行解 | Feasible Solution | 可行域里的一个点 |
| 顶点 | Vertex | 恰好 $n$ 个线性无关约束同时取等的点 |
| 无界 | Unbounded | 目标可以无限变好 |
| 不可行 | Infeasible | 没有任何可行解 |

## 例子（DPV 的第一个例子）
$$\max\ x_1+6x_2\quad\text{s.t.}\quad x_1\le200,\ x_2\le300,\ x_1+x_2\le400,\ x_1,x_2\ge0$$
可行域是平面上的凸多边形；目标是一条"利润线" $x_1+6x_2=c$。把它尽量往上平移，最后接触可行域的点必在顶点：$(100,300)$，目标值 **1900**。

## 三种结局
```mermaid
flowchart TD
    LP["一个 LP"] --> Q{"可行域为空？"}
    Q -->|是| INF["Infeasible 不可行"]
    Q -->|否| U{"目标可无限改善？"}
    U -->|是| UNB["Unbounded 无界"]
    U -->|否| OPT["有最优解<br/>必有一个顶点是最优的"]
```
- 判断属于哪一种：见 [[Checking LP Feasibility and Unboundedness]]。注意不可行只由约束决定，无界还取决于目标函数。
- **最优解总能在顶点取到**（只要有最优解）。最优解可能不唯一（一整条边），但一定有一个顶点。
- 可行域是**凸**的：任意两个可行点的连线上的点也可行。这是 simplex 的"局部最优 = 全局最优"的根据。

## 怎么解
| 算法 | 特点 |
| --- | --- |
| [[Simplex Algorithm]] | 沿顶点爬山，实践中很快，最坏情形指数（Klee-Minty，1972） |
| 椭圆法（Ellipsoid, Khachiyan 1979） | 第一个多项式时间 LP 算法，实践中很慢 |
| 内点法（Interior point, Karmarkar） | 多项式时间，从可行域内部穿过，实践中很快 |

所以 **LP ∈ P**。

## 应用
最大流、最短路、二部匹配、两人零和博弈等问题都可以写成 LP（DPV Ch. 7）。
- 最大流 = LP，对偶 = 最小割，见 [[Max-Flow Min-Cut as LP Duality]]。
- 很多 NP-hard 的优化问题（Vertex Cover、Max-SAT）可以写成 ILP，再用 LP 松弛 + 舍入拿到近似解，见 [[LP Relaxation and Rounding]]。

## Gotchas
- **不允许严格不等式**（如 $x<100$）：可行域不是闭集，可能没有最优点。
- 目标必须是线性的，约束也必须是线性的：不能有 $x_1x_2$ 或 $x^2$。
- 变量允许为负时，需要转标准形，见 [[LP Standard Form]]。

## Connections
- [[LP Standard Form]]、[[Simplex Algorithm]]、[[LP Duality]]
- [[Integer Linear Programming]]：整数版本 NP-complete

## Sources
- DPV, *Algorithms*, [Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf) §7.1
- Wikipedia: [Klee–Minty cube](https://en.wikipedia.org/wiki/Klee%E2%80%93Minty_cube)
