---
title: Reduction Tree of NP-Complete Problems
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**归约树**画的是 NP-complete 问题之间的归约关系：箭头 $A\to B$ 表示"$A$ 可多项式归约到 $B$"，因此 $B$ 也是 NPC。树根是 [[SAT]]（由 [[Cook-Levin Theorem]] 保证），所有其他问题都由它一步步推出来。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 归约树 | Reduction Tree | 问题间的归约有向图 |
| 难度沿箭头流动 | Difficulty flows along arrows | 见 [[Polynomial-Time Reduction]] |
| 同构问题 | Equivalent problems | 双向可归约的两个问题 |

## 树（DPV Figure 8.7）
```mermaid
flowchart TD
    ALL["NP 里所有问题"] --> SAT
    SAT --> SAT3["3SAT"]
    SAT3 --> IS["Independent Set"]
    SAT3 --> DM["3D Matching"]
    IS --> VC["Vertex Cover"]
    IS --> CL["Clique"]
    DM --> ZOE["ZOE"]
    ZOE --> SSS["Subset Sum"]
    ZOE --> ILP["ILP"]
    ZOE --> RC["Rudrata Cycle"]
    RC --> TSP["TSP"]
    RP["Rudrata (s,t)-Path"] <--> RC
    SAT3 -. "课上的直接归约" .-> SSS
```
实线是 DPV 教材的版本。虚线是课程 lecture 里讲的另一种做法：3SAT 直接归约到 Subset Sum。

## 各条边怎么做
| 归约 | 核心想法 | 详细笔记 |
| --- | --- | --- |
| SAT → 3SAT | 把长子句用新变量拆成链 | [[SAT to 3SAT]] |
| 3SAT → Independent Set | 每个子句一个小团，互补文字连边 | [[3SAT to Independent Set]] |
| IS → VC / Clique | 补集 / 补图 | [[Independent Set to Vertex Cover and Clique]] |
| 3SAT → 3D Matching | 变量用"轮子"，子句用宠物 | DPV §8.3，不在这里展开 |
| 3DM → ZOE | 每个元素一行，每个三元组一列 | [[3D Matching]]、[[Zero-One Equations]] |
| ZOE → Subset Sum | 列当作 $n+1$ 进制数 | [[Zero-One Equations]]、[[Subset Sum]] |
| ZOE → ILP | $0\le x\le 1$，等式拆成两个不等式 | [[Integer Linear Programming]] |
| ZOE → Rudrata Cycle | 配对边的钻石形 gadget | DPV §8.3，不在这里展开 |
| Rudrata (s,t)-Path ↔ Cycle | 加一个邻接 s、t 的新点 | [[Rudrata Path and Cycle]] |
| Rudrata Cycle → TSP | 有边距离 1，无边距离 2，预算 $n$ | [[Rudrata Cycle to TSP]] |
| 3SAT → Subset Sum | 十进制数位：变量位 + 子句位 | [[3SAT to Subset Sum]] |

## 怎么用这张图
当你要证新问题 $B$ 是 NPC：在树里找**最像 $B$ 的节点**当源问题（见 [[Proving NP-Completeness]]）。

## Gotchas
- 树只是**一种**证明路径，不代表唯一。Karp 1972 的原始归约顺序和 DPV 不同。
- 树上"向下"才是证明难度的方向；"向上"的归约（如 Subset Sum → SAT）也存在，但在证明新问题难度时没用。
- 课程允许的 13 个 source problem 是：SAT、3SAT、IS、Clique、VC、Subset Sum、Rudrata Path、Rudrata (s,t)-Path、Rudrata Cycle、TSP、ILP、ZOE、3DM；Knapsack 不在里面。

## Connections
- [[NP-Complete]]、[[Proving NP-Completeness]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) Figure 8.7 与 §8.3
- 课程复习页：[[CS6515 Graduate Algorithms]]（13 个 known problems）
