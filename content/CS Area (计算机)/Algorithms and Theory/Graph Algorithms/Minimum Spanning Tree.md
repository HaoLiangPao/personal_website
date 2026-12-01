---
title: Minimum Spanning Tree
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**最小生成树（Minimum Spanning Tree, MST）**：给定**连通、无向**、带边权的图，找一个连接所有顶点、总权重最小的**树**。它是贪心算法的经典例子：[[Kruskal Algorithm]] 和 [[Prim Algorithm]] 都是 $O(m\log n)$，正确性都来自 [[Cut Property]]。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 生成树 | Spanning Tree | 包含所有顶点的无环连通子图 |
| 贪心 | Greedy | 每一步选当前看起来最好的，不回头 |
| 割 | Cut | 把顶点分成 $S$ 和 $\bar S$ 两部分 |
| 环性质 | Cycle Property | 环上严格最重的边不在任何 MST 里 |

## 树的性质（课程 GR3 slide 3）
1. $n$ 个顶点的树恰好有 $n-1$ 条边。
2. 任意两点之间恰好一条路径。
3. 连通且有 $n-1$ 条边的无向图一定是树。
4. 树里加任意一条边恰好形成一个环；去掉这个环上任意一条边又是树。

第 4 条是所有 MST 交换论证（exchange argument）的工具。

## 例子（脚本核对过）
```mermaid
flowchart LR
    A ---|1| B
    B ---|3| C
    A ---|4| C
    C ---|2| D
    B ---|5| D
    D ---|6| E
    C ---|7| E
    E ---|3| F
    D ---|8| F
```
MST = $\{AB{:}1,\ CD{:}2,\ BC{:}3,\ EF{:}3,\ DE{:}6\}$，总权重 15。脚本枚举了所有生成树，这是唯一的 MST。Kruskal 和 Prim 的步骤见各自的笔记。

## 唯一性
- 所有边权互不相同 ⟹ MST 唯一（反过来不成立：例子里有两条权 3 的边，MST 仍然唯一）。
- 有相同权重时可能有多个 MST，但它们的**权重多重集相同**。

## 两条常考性质
| 性质 | 说法 | 推出 |
| --- | --- | --- |
| [[Cut Property]] | 跨过某个割的最轻边属于某个 MST | Kruskal、Prim 正确 |
| 环性质 | 某个环上**严格**最重的边不属于任何 MST | 可以删边；判断某条边能否在 MST 里 |

## Gotchas
- MST 只对**无向**图定义；有向图的对应问题叫 arborescence，不是本课内容。
- 课程默认 MST 的输入图连通且无向（Ed 的图论指引）。
- MST 里两点之间的路径**不一定**是最短路。最短路树和 MST 是不同的东西。
- 所有边权加同一个常数，或做任何严格单调递增变换，MST 不变（只依赖边的相对顺序）。这一点和最短路不同。
- 负权边没问题，MST 只关心排序。求**最大**生成树：边权取负再求 MST。

## Connections
- [[Cut Property]]、[[Kruskal Algorithm]]、[[Prim Algorithm]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 GR3（slide 1–4：Greedy Approach、MST Problem、Tree Properties、Greedy Approach for MST）
- DPV, *Algorithms*, [Ch. 5](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap5.pdf) §5.1
- 例子的 MST 和唯一性用 `networkx` 的 `minimum_spanning_tree` 和 `SpanningTreeIterator` 核对过
