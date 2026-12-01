---
title: Shortest Path Algorithms Comparison
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
> [!note] 这是综合稿
> 综合了 CS6515 讲课 GR1 slide 24、DP3 slide 20（Comparing Algorithms）、课程的 black box 清单和 DPV Ch. 4、6。

## Definition
四个最短路 black box 怎么选：看三件事，**有没有边权、有没有负权、要单源还是全源**，再看要不要**检测负环**。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 单源 | Single-Source | 从一个 $s$ 到所有点 |
| 全源 | All-Pairs | 所有点对 |
| 负环 | Negative Cycle | 总权重为负的环 |
| 可达 | Reachable | 从 $s$ 有路径到达 |

## 选择流程
```mermaid
flowchart TD
    Q1{"有边权?"} -->|没有| BFS["BFS<br/>O(n+m)"]
    Q1 -->|有| Q2{"有负权?"}
    Q2 -->|没有| Q3{"单源?"}
    Q3 -->|是| DJ["Dijkstra<br/>O((n+m) log n)"]
    Q3 -->|全源| DJN["n 次 Dijkstra<br/>O(n(n+m) log n)<br/>或 FW O(n³)"]
    Q2 -->|有| Q4{"单源?"}
    Q4 -->|是| BF["Bellman-Ford<br/>O(nm)"]
    Q4 -->|全源| FW["Floyd-Warshall<br/>O(n³)"]
```

## 对照表
| | [[Breadth-First Search]] | [[Dijkstra Algorithm]] | [[Bellman-Ford Algorithm]] | [[Floyd-Warshall Algorithm]] |
| --- | --- | --- | --- | --- |
| 问题 | 单源，无权 | 单源 | 单源 | 全源 |
| 负权 | — | **不允许** | 允许 | 允许 |
| 检测负环 | — | — | 只检测**从 $s$ 可达**的 | 检测**任何位置**的 |
| 判据 | — | — | $D(n,z)<D(n-1,z)$ | $D(n,y,y)<0$ |
| 时间 | $O(n+m)$ | $O((n+m)\log n)$ | $O(nm)$ | $O(n^3)$ |
| 课程讲课 | GR1 | GR1 | DP3 | DP3 |

## 例子：BF 漏掉的负环（DP3 slide 20 的要点）
图：$s\to a\,1$，$b\to c\,{-3}$，$c\to b\,1$（$b,c$ 从 $s$ 不可达）。环 $b\to c\to b$ 的权是 $-2$。
- 从 $s$ 跑 Bellman-Ford：$b,c$ 一直是 $\infty$，$D(n,\cdot)=D(n-1,\cdot)$，**报告没有负环**。
- Floyd-Warshall：$D(n,b,b)=-2<0$，检测到负环（$D(n,c,c)=-4$，绕了两圈，数值本身没有意义）。

两个结果都用脚本 `~/.cache/cs6515-graph/bf_unreach.py` 跑过。

想用 BF 检测全图的负环：加一个新点 $s'$，连 $s'\to v$（权 0）到所有点，再从 $s'$ 跑 BF。$O(nm)$，比 FW 的 $O(n^3)$ 在稀疏图上快。

## Gotchas
- "所有点到 $t$ 的最短距离"：在反图上从 $t$ 跑单源算法。
- DAG 上（即使有负权）：按拓扑序做一遍 DP，$O(n+m)$。但课程 black box 里没有"DAG 最短路"，要写的话需要描述过程，不能当黑盒用。
- 给所有边加常数消除负权是**错**的；但所有边**乘**一个正常数不改变最短路。
- 选择题问"最快"时，看清是不是稀疏图：$m=O(n)$ 时 $n$ 次 Dijkstra 是 $O(n^2\log n)$，比 FW 快。

## Connections
- [[Breadth-First Search]]、[[Dijkstra Algorithm]]、[[Bellman-Ford Algorithm]]、[[Floyd-Warshall Algorithm]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 DP3（slide 20 Comparing Algorithms，截图核对："Bellman-Ford with s = d only finds negative weight cycles reachable from start s"）；GR1 slide 24
- DPV, *Algorithms*, [Ch. 4](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap4.pdf) §4.4–4.7；[Ch. 6](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap6.pdf) §6.6
