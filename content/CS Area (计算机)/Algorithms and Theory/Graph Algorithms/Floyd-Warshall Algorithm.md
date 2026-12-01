---
title: Floyd-Warshall Algorithm
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**Floyd-Warshall**：**全源最短路（All-Pairs Shortest Path）**，允许负权边，课程（DP3）讲成按"允许用哪些中间顶点"分层的 DP。$O(n^3)$。最后看对角线还能检测图里**任意位置**的负环。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 全源最短路 | All-Pairs Shortest Path (APSP) | 所有顶点对之间的最短距离 |
| 中间顶点 | Intermediate Vertex | 路径上除起点、终点以外的点 |
| 子问题 | Subproblem | $D(i,s,t)$：只用 $\{1,\dots,i\}$ 作中间顶点时 $s\to t$ 的最短路径长度 |

## DP（课程版本，slide 10–17 截图核对过）
把顶点编号为 $1..n$。

**子问题**：对 $0\le i\le n$、$1\le s,t\le n$，$D(i,s,t)$ = 从 $s$ 到 $t$、**只用 $\{1,\dots,i\}$ 的子集作中间顶点**的最短路径长度。

**基例**：
$$D(0,s,t)=\begin{cases}w(s,t)&\text{if }\vec{st}\in E\\ \infty&\text{otherwise}\end{cases}$$

**递推**（$i\ge1$）：看 $i$ 在不在最短路径上。
$$D(i,s,t)=\min\big\{\,D(i-1,s,t),\ \ D(i-1,s,i)+D(i-1,i,t)\,\big\}$$
- $i$ 不在路径上：和只用 $\{1..i-1\}$ 一样。
- $i$ 在路径上：拆成 $s\rightsquigarrow i$ 和 $i\rightsquigarrow t$ 两段，两段的中间顶点都在 $\{1..i-1\}$ 里。

**答案**：$D(n,\cdot,\cdot)$。三层循环（$i$ 在最外层），**$O(n^3)$**。

```mermaid
flowchart LR
    S["s"] -->|"D(i-1, s, i)"| I["i"]
    I -->|"D(i-1, i, t)"| T["t"]
    S -.->|"D(i-1, s, t)<br/>不经过 i"| T
```

## 检测负环（slide 19）
**若某个 $y$ 满足 $D(n,y,y)<0$，图里有负环**（$y$ 在负环上）。

## 课程基例的一个细节：对角线
课程（和 DPV）的基例**没有**把 $D(0,s,s)$ 设成 0。简单图没有自环，所以 $D(0,s,s)=\infty$，于是 $D(n,s,s)$ 的含义是"**经过 $s$ 的最短环**的长度"。CLRS 和 Wikipedia 的写法先把对角线设为 0。脚本在同一张图上比较两种写法：

| 情形 | 课程写法的对角线 | 对角线先设 0 的写法 |
| --- | --- | --- |
| 无环 | 全是 $\infty$ | 全是 0 |
| 有正环（权 6）经过所有点 | 全是 6 | 全是 0 |
| 有负环 $b\to a\to c\to d\to b$（权 −6） | $s$ 为 $\infty$，其余为负数 | $s$ 为 0，其余为负数 |

**非对角线元素两种写法完全一样**，"对角线有负数 ⟺ 有负环"的判据也一样。所以这是等价写法，只在问"$D(n,s,s)$ 等于多少"时有区别：按课程写法回答。

## 例子（脚本跑过）
边：$s\to a\,5,\ s\to b\,2,\ b\to a\,{-4},\ a\to c\,1,\ b\to c\,6,\ c\to d\,3,\ a\to d\,7$。
$D(n,s,\cdot)$ = $(s{:}\ \infty,\ a{:}\ {-2},\ b{:}\ 2,\ c{:}\ {-1},\ d{:}\ 2)$，和 [[Bellman-Ford Algorithm]] 从 $s$ 出发的结果一致（$s$ 自己是 $\infty$，因为图里没有经过 $s$ 的环）。

## Gotchas
- 课程 black box 的输出：`dist[u][v]` 是第 $n$ 轮的值；`iter[i][u][v]`，$i=0..n$。
- 和 Bellman-Ford 的区别：FW 检测**任何位置**的负环；BF 只检测从 $s$ 可达的。
- 稀疏图上跑 $n$ 次 BF 是 $O(n^2m)$，比 $O(n^3)$ 慢（$m\ge n$ 时）；跑 $n$ 次 Dijkstra（非负权）是 $O(n(n+m)\log n)$，稀疏图更快。
- 子问题是"**用前 $i$ 个顶点作中间点**"，不是"最多 $i$ 条边"。后者是 Bellman-Ford 的子问题，选择题常互换。
- 有负环时 $D(n,\cdot,\cdot)$ 里的数没有"最短路"的意义（例子里 $d$ 的对角线是 −12，绕了两圈）。

## Connections
- [[Bellman-Ford Algorithm]]、[[Dijkstra Algorithm]]、[[Shortest Path Algorithms Comparison]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 DP3（slide 8–19：All Pairs Shortest Path、Naive Approach、All Pairs: Subproblem / Base Case / Recurrence、Case: i not on path、Case: i is on path、Recurrence: Summary、All Pairs: Pseudocode、Running Time、Finding Neg. Wt. Cycle #2）；子问题、基例和伪代码截图核对过
- DPV, *Algorithms*, [Ch. 6](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap6.pdf) §6.6（同样把 $\text{dist}(i,j,0)$ 初始化为 $\infty$，再填边权）
- Wikipedia: [Floyd–Warshall algorithm](https://en.wikipedia.org/wiki/Floyd%E2%80%93Warshall_algorithm)（对角线先设 0 的写法）
- 两种写法的对比用脚本 `~/.cache/cs6515-graph/fw_diag.py` 跑过
