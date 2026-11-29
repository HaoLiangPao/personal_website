---
title: Class P
tags:
  - CS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**P** 是所有能被确定性算法在**多项式时间**内解决的判定问题的集合。粗略地说，P 就是"有高效算法的问题"。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| P 类 | Class P | 多项式时间可解的判定问题 |
| 确定性算法 | Deterministic Algorithm | 每一步都没有"猜测"，同输入同行为 |
| 多项式时间 | Polynomial Time | 见 [[Polynomial Time]] |

## P 里的常见问题
这些你在 CS6515 其他章节已经见过：

| 问题 | 算法 |
| --- | --- |
| 最短路径（非负权） | Dijkstra |
| 最小生成树 | Kruskal / Prim |
| 最大流 | Ford-Fulkerson 家族 / Edmonds-Karp |
| 二部图最大匹配 | 化成最大流 |
| 线性规划（LP） | 椭圆法 / 内点法，见 [[Linear Programming]] |
| 2SAT | 在蕴含图上做强连通分量，线性时间，见 [[2SAT]] |
| 树上的 Independent Set | 动态规划，见 [[Independent Set]] |

## 边界案例：看起来像、其实相差很大
| 在 P 里 | 对应的 NP-complete 版本 |
| --- | --- |
| Euler 回路（每条**边**走一次） | [[Rudrata Path and Cycle]]（每个**点**走一次） |
| 2SAT | [[3SAT]] |
| 二部图/树上的 Independent Set | 一般图上的 [[Independent Set]] |
| 最小生成树 | [[Traveling Salesman Problem]] |
| [[Linear Programming]] | [[Integer Linear Programming]] |

## P 与 NP 的位置
```mermaid
flowchart LR
    P["P<br/>Euler 路径、2SAT、LP、MST"] -->|"⊆"| NP["NP<br/>Rudrata、3SAT、ILP、TSP 判定"]
    E["Euler 路径"] -. "边 → 点" .-> R["Rudrata 路径"]
    T["2SAT"] -. "2 → 3" .-> T3["3SAT"]
```

## Gotchas
- P 是**判定问题**的类，见 [[Decision vs Search vs Optimization Problems]]。
- 质数判定在 P 里（AKS，2002），而**整数分解**既不知道在 P 里，也不相信是 NP-complete（DPV §8.2）。
- $P\subseteq NP$：能快速解就能快速验证。是否相等是 [[P vs NP]]。

## Connections
- [[Class NP]]
- [[Polynomial Time]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1–8.2
- Wikipedia: [2-satisfiability](https://en.wikipedia.org/wiki/2-satisfiability)（线性时间，SCC 方法）
