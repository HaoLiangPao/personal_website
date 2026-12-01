---
title: Dijkstra Algorithm
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**Dijkstra 算法**：边权**非负**时的单源最短路。像加权版的 [[Breadth-First Search]]：用最小堆每次取出当前距离最小的未完成顶点，把它的距离定下来，再松弛它的出边。课程写成 $O((n+m)\log n)$。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 单源最短路 | Single-Source Shortest Path | 从一个起点到所有点的最短距离 |
| 松弛 | Relaxation | 若 $\text{dist}(u)+w(u,v)<\text{dist}(v)$，就更新 $\text{dist}(v)$ |
| 最小堆 / 优先队列 | Min-Heap / Priority Queue | 支持 insert、delete-min、decrease-key，各 $O(\log n)$ |
| 负权边 | Negative Edge | 权重 < 0 的边；Dijkstra 不允许 |

## 算法
```text
Dijkstra(G, s, w):           # 要求 w(e) ≥ 0
  dist[v] = ∞ for all v; dist[s] = 0; prev[v] = nil
  H = min-heap of all v keyed by dist
  while H not empty:
    u = H.delete_min()       # u 的距离从此确定
    for (u, v) in E:
      if dist[u] + w(u,v) < dist[v]:
        dist[v] = dist[u] + w(u,v); prev[v] = u
        H.decrease_key(v)
```
$n$ 次 delete-min、至多 $m$ 次 decrease-key，每次 $O(\log n)$，总共 $O((n+m)\log n)$。

**正确性的关键**：被取出的 $u$ 的距离已经最短。任何更短的路径都要先离开"已完成"集合，经过某个还在堆里的点 $x$，而 $\text{dist}(x)\ge\text{dist}(u)$，后面的边权又都非负，所以不可能更短。**这一步用到了非负**。

## 例子：负权边让 Dijkstra 出错
边：$s\to a$ 权 2，$s\to b$ 权 5，$b\to a$ 权 $-4$，$a\to c$ 权 1。

```mermaid
flowchart LR
    s -->|2| a
    s -->|5| b
    b -->|-4| a
    a -->|1| c
```
脚本模拟：Dijkstra 按 $s,a,c,b$ 取出，$a$ 一被取出就定为 2，$c$ 定为 3。之后取出 $b$ 时发现 $5-4=1<2$，但 $a$ 已经完成，不会再更新。结果 $\text{dist}(a)=2,\ \text{dist}(c)=3$；真正的最短距离（[[Bellman-Ford Algorithm]] 算出）是 $a=1,\ c=2$。

## Gotchas
- 课程 black box：输入图、起点、**非负**边权，输出 `dist[]`、`prev[]`，$O((n+m)\log n)$。不要写成 $O(m\log n)$ 或 Fibonacci 堆的 $O(m+n\log n)$，按课程的写法。
- 给所有边加同一个常数把负权变成非负**不行**：边数不同的路径加的总量不同，最短路会变。
- 无向图也能用（每条边看成两条有向边），要求同样是非负权。
- 要从所有点到 $t$ 的最短距离：在反图 $G^R$ 上从 $t$ 跑一次。
- 结构和 [[Prim Algorithm]] 几乎一样，区别只在堆的键：Dijkstra 用 $\text{dist}(u)+w(u,v)$，Prim 用 $w(u,v)$。

## Connections
- [[Breadth-First Search]]、[[Bellman-Ford Algorithm]]、[[Floyd-Warshall Algorithm]]、[[Shortest Path Algorithms Comparison]]
- [[Prim Algorithm]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 GR1（slide 24 BFS/Dijkstra's）
- DPV, *Algorithms*, [Ch. 4](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap4.pdf) §4.4–4.5
- 负权反例用脚本 `~/.cache/cs6515-graph/verify.py` 模拟过
