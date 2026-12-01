---
title: NP and LP Overview
tags:
  - CS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
这是 CS6515 里 **NP 完全性（NP-completeness）** 和 **线性规划（Linear Programming, LP）** 两部分的原子笔记总览。两部分看起来无关，其实共用一条线：很多组合优化问题可以写成"在线性约束下优化线性目标"，区别只在变量是实数（LP，多项式时间可解）还是整数（ILP，NP-complete）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 多项式时间 | Polynomial Time | 运行时间 $O(n^k)$，$n$ 是输入的比特长度 |
| 归约 | Reduction | 把问题 A 的实例翻译成问题 B 的实例，借 B 的算法解 A |
| 完全 | Complete | 属于某个类，且是这个类里最难的 |
| 线性规划 | Linear Programming | 线性目标 + 线性约束，变量取实数 |
| 对偶 | Duality | 每个 LP 配一个"镜像" LP，最优值相等 |
| 近似算法 | Approximation Algorithm | 不求最优，但保证与最优的比值有界 |

## 学习路线
```mermaid
flowchart LR
    A["判定 vs 搜索<br/>问题"] --> B["P / NP"]
    B --> C["归约"]
    C --> D["NP-hard<br/>NP-complete"]
    D --> E["Cook-Levin<br/>第一个 NPC"]
    E --> F["归约树<br/>具体问题"]
    F --> G["证明模板"]
    G --> H["LP 与 ILP"]
    H --> I["对偶"]
    I --> J["近似算法"]
```

## 一、复杂度基础
- [[Decision vs Search vs Optimization Problems]]
- [[Polynomial Time]]
- [[Class P]]
- [[Class NP]]
- [[NP-Hard]]
- [[NP-Complete]]
- [[P vs NP]]
- [[Polynomial-Time Reduction]]
- [[Cook-Levin Theorem]]
- [[Pseudo-Polynomial Time]]
- [[Halting Problem]]：不可判定，NP-hard 但不在 NP

## 二、怎么证明一个问题是 NP-complete
- [[Proving NP-Completeness]]
- [[Reduction Tree of NP-Complete Problems]]

## 三、经典 NP-complete 问题
- [[SAT]]、[[3SAT]]、[[2SAT]]、[[Horn-SAT]]、[[2SAT vs 3SAT]]
- [[Independent Set]]、[[Clique]]、[[Vertex Cover]]
- [[Subset Sum]]、[[Knapsack NP-Completeness]]
- [[Rudrata Path and Cycle]]、[[Traveling Salesman Problem]]
- [[3D Matching]]、[[Zero-One Equations]]、[[Integer Linear Programming]]

## 四、经典归约
- [[SAT to 3SAT]]
- [[3SAT to Independent Set]]
- [[Independent Set to Vertex Cover and Clique]]
- [[3SAT to Subset Sum]]
- [[Rudrata Cycle to TSP]]

## 五、线性规划
- [[Linear Programming]]
- [[LP Standard Form]]
- [[Simplex Algorithm]]
- [[Checking LP Feasibility and Unboundedness]]
- [[LP Duality]]
- [[Weak and Strong Duality]]
- [[Complementary Slackness]]
- [[Max-Flow Min-Cut as LP Duality]]

## 六、面对 NP-hard 问题怎么办
- [[Approximation Algorithm]]
- [[Vertex Cover 2-Approximation]]
- [[LP Relaxation and Rounding]]
- [[Max-SAT Approximation]]

## Connections
- 课程入口：[[CS6515 Graduate Algorithms]]
- 分治里的另一篇理论笔记：[[Master Theorem]]

## Sources
- Dasgupta, Papadimitriou, Vazirani, *Algorithms*, Ch. 7 [Linear Programming and Reductions](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf)、Ch. 8 [NP-complete Problems](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf)、Ch. 9 [Coping with NP-completeness](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap9.pdf)
