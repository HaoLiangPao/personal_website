---
title: Prim Algorithm
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**Prim 算法**：求 [[Minimum Spanning Tree]] 的另一个贪心算法。从任意一个顶点出发，始终维护**一棵树**，每一步加入**连接树内和树外的最轻边**。实现方式和 [[Dijkstra Algorithm]] 几乎一样，$O(m\log n)$。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 已建树 | Tree so far $S$ | 已经加入的顶点集合 |
| 键值 | key / cost | 树外顶点到树的最轻边权 |
| 最小堆 | Min-Heap | 每次取出 key 最小的树外顶点 |

## 算法
```text
Prim(G, w):
  cost[v] = ∞, prev[v] = nil for all v
  pick any u0; cost[u0] = 0
  H = min-heap of V keyed by cost
  while H not empty:
    v = H.delete_min()                 # 加入树
    for (v, z) in E with z in H:
      if w(v, z) < cost[z]:            # Dijkstra 这里是 dist[v] + w(v, z)
        cost[z] = w(v, z); prev[z] = v
        H.decrease_key(z)
```
和 Dijkstra 一样是 $O((n+m)\log n)$；图连通时 $m\ge n-1$，课程写成 **$O(m\log n)$**。

**正确性**：取 $S$ = 当前树的顶点集合。已选的边都在 $S$ 内部，不跨割；新加的边是最轻的跨割边。由 [[Cut Property]] 成立。

## 例子（脚本跑过）
图见 [[Minimum Spanning Tree]]，从 $A$ 出发：

| 步 | 树内顶点 | 最轻的跨割边 |
| --- | --- | --- |
| 1 | {A} | AB 1 |
| 2 | {A,B} | BC 3（AC 4、BD 5 更重） |
| 3 | {A,B,C} | CD 2 |
| 4 | {A,B,C,D} | DE 6（CE 7、DF 8 更重） |
| 5 | {A,B,C,D,E} | EF 3 |

得到和 [[Kruskal Algorithm]] 一样的 MST，总权重 15。注意 Prim 加边的顺序**不是**按权重递增（第 2 步加了 3，第 3 步才加 2）。

```mermaid
flowchart LR
    K["Kruskal<br/>全局最轻、不成环<br/>中间是森林"] --- C["都靠 Cut Property"]
    P["Prim<br/>树的边界上最轻<br/>中间是一棵树"] --- C
```

## Gotchas
- 课程 black box：输出 `prev[]`，每个顶点到它在 MST 里的父节点，起点任选、父节点为 nil；$O(m\log n)$。
- Prim vs Dijkstra 只差堆的键：Prim 用**一条边**的权 $w(v,z)$，Dijkstra 用**整条路径**的长度 $\text{dist}(v)+w(v,z)$。所以 Prim 允许负权，Dijkstra 不允许。
- Prim 得到的生成树的 prev 关系**不是**最短路树。

## Connections
- [[Minimum Spanning Tree]]、[[Cut Property]]、[[Kruskal Algorithm]]、[[Dijkstra Algorithm]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 GR3（slide 15 Prim's Algorithm）
- DPV, *Algorithms*, [Ch. 5](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap5.pdf) §5.1.5
- 例子的加边顺序用脚本 `~/.cache/cs6515-graph/verify.py` 跑过
