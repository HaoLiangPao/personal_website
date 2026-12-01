---
title: Bellman-Ford Algorithm
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**Bellman-Ford**：允许**负权边**的单源最短路，课程（DP3）把它讲成一个 DP：按"最多用几条边"分层。$O(nm)$。再多算一轮还能**检测从起点可达的负环**。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 负环 | Negative Weight Cycle | 总权重 < 0 的环；经过它的"最短路"无下界 |
| 子问题 | Subproblem | $D(i,z)$：从 $s$ 到 $z$、**最多用 $i$ 条边**的最短路径长度 |
| 简单路径 | Simple Path | 不重复顶点的路径，最多 $n-1$ 条边 |

## DP（课程版本）
**子问题**：对 $0\le i\le n-1$、$z\in V$，$D(i,z)$ = 从 $s$ 到 $z$、使用 **$\le i$ 条边**的最短路径长度。

**基例**：$D(0,s)=0$；对所有 $z\ne s$，$D(0,z)=\infty$。

**递推**（$i\ge1$）：
$$D(i,z)=\min\Big\{\,D(i-1,z),\ \min_{y:\ \vec{yz}\in E}\big(D(i-1,y)+w(y,z)\big)\Big\}$$
第一项是"不用第 $i$ 条边"，第二项是"最后一条边是 $y\to z$"。

**答案**：没有负环时，最短路是简单路径，最多 $n-1$ 条边，所以答案是 $D(n-1,\cdot)$。

**时间**：每一轮 $i$ 要看每个 $z$ 的所有入边，合起来是每条边看一次，$O(m)$；共 $n$ 轮，**$O(nm)$**。

## 检测负环（slide 7）
再算一轮 $i=n$。**若存在 $z$ 使 $D(n,z)<D(n-1,z)$，就有负环**。理由：没有负环时，多给一条边不会让最短路变短。

```mermaid
flowchart LR
    A["D(0,·)<br/>只有 s 为 0"] --> B["D(1,·) … D(n-1,·)<br/>每轮 O(m)"]
    B --> C["答案 D(n-1,·)"]
    B --> D["多算一轮 D(n,·)"]
    D --> E{"有 z 使<br/>D(n,z) < D(n-1,z)?"}
    E -->|是| F["有从 s 可达的负环"]
    E -->|否| G["没有从 s 可达的负环"]
```

## 例子（脚本跑过）
边：$s\to a\,5,\ s\to b\,2,\ b\to a\,{-4},\ a\to c\,1,\ b\to c\,6,\ c\to d\,3,\ a\to d\,7$，$n=5$。

| $i$ | $s$ | $a$ | $b$ | $c$ | $d$ |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | ∞ | ∞ | ∞ | ∞ |
| 1 | 0 | 5 | 2 | ∞ | ∞ |
| 2 | 0 | **−2** | 2 | 6 | 12 |
| 3 | 0 | −2 | 2 | **−1** | 5 |
| 4 | 0 | −2 | 2 | −1 | **2** |
| 5 | 0 | −2 | 2 | −1 | 2 |

$D(4,\cdot)=D(5,\cdot)$，没有负环。最短路 $s\to b\to a\to c\to d$，长度 $2-4+1+3=2$。

**加一条 $d\to b$ 权 $-6$**：环 $b\to a\to c\to d\to b$ 的权是 $-4+1+3-6=-6<0$。脚本算出 $D(4,a)=-2$ 而 $D(5,a)=-5$，$D(5,b)=-4<D(4,b)=-1$，检测到负环。

## Gotchas
- 只能检测**从 $s$ 可达**的负环。要检测图里任意位置的负环，用 [[Floyd-Warshall Algorithm]] 看对角线，或者加一个超级源点连向所有点再跑 Bellman-Ford。
- 课程 black box 的输出：`dist[]` 是**第 $n-1$ 轮**的值；另外有 `iter[i][v]`，$i=0..n$，可以直接拿第 $n$ 轮和第 $n-1$ 轮比较来找负环。
- 无向图有负权边就自带负环（来回走那条边），Bellman-Ford 不适用于无向负权图。
- 课程子问题是"$\le i$ 条边"，不是"恰好 $i$ 条边"；所以递推里有 $D(i-1,z)$ 这一项。
- 运行时间是 $O(nm)$。Dijkstra 是 $O((n+m)\log n)$，非负权时选 Dijkstra 更快。
- 实际实现常用一维数组原地松弛，提前收敛就停；这是常见写法，但考试按课程的二维 DP。

## Connections
- [[Dijkstra Algorithm]]、[[Floyd-Warshall Algorithm]]、[[Shortest Path Algorithms Comparison]]
- 和 DP 的联系：同样是"子问题 + 递推 + 填表"（DP1–DP2）
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 DP3（slide 1–7：Shortest Paths via DP、Negative Weight Cycles、Single Source: Subproblem / Recurrence / Summary / Pseudocode、Finding Negative Wt. Cycle）；slide 5 的子问题和基例截图核对过
- DPV, *Algorithms*, [Ch. 4](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap4.pdf) §4.6
- 例子的 DP 表和负环检测用脚本 `~/.cache/cs6515-graph/verify.py` 算过
