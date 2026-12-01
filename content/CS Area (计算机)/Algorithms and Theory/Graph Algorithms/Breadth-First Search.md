---
title: Breadth-First Search
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**广度优先搜索（Breadth-First Search, BFS）**：从起点 $s$ 出发，用队列按层访问：先访问所有距离 1 的点，再访问距离 2 的点……它给出**无权图**里从 $s$ 到每个点的**最少边数**。$O(n+m)$。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 队列 | Queue | 先进先出，保证按层访问 |
| 距离 | dist | 从 $s$ 出发的最少边数；不可达为 $\infty$ |
| 父节点 | prev | 用来回溯出一条最短路径 |
| 层 | Layer / Level | 距离相同的顶点集合 |

## 算法
```text
BFS(G, s):
  for v in V: dist[v] = ∞; prev[v] = nil
  dist[s] = 0; Q = [s]
  while Q not empty:
    u = Q.pop_front()
    for (u, v) in E:
      if dist[v] == ∞:
        dist[v] = dist[u] + 1; prev[v] = u
        Q.push_back(v)
```

## 例子
无向图：$s-a,\ s-b,\ a-c,\ b-c,\ c-d$。

```mermaid
flowchart LR
    s["s<br/>dist 0"] --- a["a<br/>1"]
    s --- b["b<br/>1"]
    a --- c["c<br/>2"]
    b --- c
    c --- d["d<br/>3"]
```
按 $s,a,b,c,d$ 出队。$c$ 第一次被 $a$ 发现，所以 $\text{prev}(c)=a$，回溯路径 $s\to a\to c\to d$。

## 课程里的用法
- 课程 black box：输入图和起点，输出 `dist[]` 和 `prev[]`，$O(n+m)$。
- **可达性**：$\text{dist}[v]<\infty$ ⟺ $v$ 从 $s$ 可达。课程助教建议有向图的可达性 / 连通性用 BFS 而不是 DFS 的 ccnum。
- **无权最短路**。
- [[Edmonds-Karp Algorithm]] 用 BFS 找边数最少的增广路径。
- 带权的话 BFS 不对，要用 [[Dijkstra Algorithm]]。BFS 可以看作所有边权为 1 的 Dijkstra。

## Gotchas
- 边权不全相同时 BFS 的 dist 不是最短路。小整数权可以把一条权为 $k$ 的边拆成 $k$ 条单位边再跑 BFS，但这会让规模变成 $O(\sum w)$，是伪多项式的。
- DFS 的 prev 也给出一条路径，但不保证最短。

## Connections
- [[Depth-First Search]]、[[Dijkstra Algorithm]]、[[Edmonds-Karp Algorithm]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 GR1（slide 24 BFS/Dijkstra's）
- DPV, *Algorithms*, [Ch. 4](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap4.pdf) §4.2
