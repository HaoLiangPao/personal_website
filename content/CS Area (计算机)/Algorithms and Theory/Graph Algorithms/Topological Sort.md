---
title: Topological Sort
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**拓扑排序（Topological Sort）**：把 DAG 的顶点排成一列，使每条边都从前指向后。做法：跑一次 [[Depth-First Search]]，按 **post 从大到小** 排列。$O(n+m)$。只有 DAG 才有拓扑序。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 拓扑序 | Topological Ordering | 所有边 $u\to v$ 都满足 $u$ 排在 $v$ 前面 |
| 源点 | Source | 没有入边的顶点 |
| 汇点 | Sink | 没有出边的顶点 |
| 有向无环图 | DAG | 没有有向环 |

## 为什么按 post 递减就对
DAG 没有后向边（[[DFS Edge Classification]]），所以每条边 $z\to w$ 都满足 $\text{post}(z)>\text{post}(w)$。按 post 递减排，$z$ 就在 $w$ 前面。

post 的取值是 $1..2n$，可以用桶排序做到线性；或者在每个顶点结束时把它插到链表头。所以总时间 $O(n+m)$。

## DAG 的结构（课程 slide 12）
- post **最小**的顶点是一个 **sink**；post **最大**的是一个 **source**。
- 每个 DAG 至少有一个 source 和一个 sink。
- **另一种拓扑排序**：反复找一个 sink，输出并删掉它（或者反复找 source）。这个思路就是 [[Strongly Connected Components]] 算法的出发点。

## 例子
DAG：$A\to B,\ A\to C,\ B\to D,\ C\to D$。

```mermaid
flowchart LR
    A --> B --> D
    A --> C --> D
```
脚本枚举出全部拓扑序只有两个：$A,B,C,D$ 和 $A,C,B,D$。$A$ 是唯一的 source，$D$ 是唯一的 sink。**拓扑序一般不唯一**，选择题问"哪个是合法拓扑序"时，逐条边检查即可。

## Gotchas
- 有环的图没有拓扑序。在一般有向图上，"按 post 递减"只对 **SCC 的元图（metagraph）** 成立：post 最大的顶点在一个 **source SCC** 里，但 post 最小的顶点**不一定**在 sink SCC 里。这是 SCC 算法要先反转图的原因。
- 课程 black box 的输出 `order[]` 是**从 source 到 sink**；SCC black box 的元图顶点顺序是**从 sink 到 source**（逆拓扑序），两个方向相反，别记混。
- DAG 上的单源最短路 / 最长路可以按拓扑序做一遍 DP，$O(n+m)$，负权也可以。

## Connections
- [[Depth-First Search]]、[[DFS Edge Classification]]、[[Strongly Connected Components]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 GR1（slide 10 Topological Sorting、11 Topological Ordering Quiz、12 DAG Structure）
- DPV, *Algorithms*, [Ch. 3](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap3.pdf) §3.3.2
- 例子的拓扑序用 `networkx.all_topological_sorts` 枚举核对
