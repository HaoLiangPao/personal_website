---
title: Strongly Connected Components
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
有向图里，$u$ 和 $v$ **强连通**指 $u$ 能到 $v$、$v$ 也能到 $u$。**强连通分量（Strongly Connected Component, SCC）** 是极大的强连通顶点集。每个 SCC 缩成一点，得到的**元图（metagraph）一定是 DAG**。两趟 [[Depth-First Search]] 就能在 $O(n+m)$ 里求出全部 SCC，并且按拓扑序（的逆序）产出。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 强连通分量 | Strongly Connected Component (SCC) | 极大的互相可达的顶点集 |
| 元图 / 缩点图 | Metagraph / Condensation | 每个 SCC 一个点，SCC 之间有边就连 |
| 源 SCC / 汇 SCC | Source / Sink SCC | 元图里没有入边 / 没有出边的 SCC |
| 反图 | Reverse Graph $G^R$ | 每条边反向 |

## 为什么元图是 DAG
如果元图有环 $S_1\to S_2\to\cdots\to S_1$，环上所有 SCC 的点都互相可达，应该合成一个 SCC，与"极大"矛盾。

## 算法思路（课程 GR1 slide 17–21）
1. **从 sink SCC 里的点出发跑 Explore，恰好访问这个 SCC**：sink SCC 没有出边，走不出去。
2. 把它删掉，剩下的图里再找一个 sink SCC，重复。按这个顺序得到的 SCC 是**从 sink 到 source**。
3. 难点是怎么找 sink SCC 里的点。DFS 只能直接给出 **source** SCC 里的点：**post 最大的顶点一定在 source SCC 里**。
4. 技巧：$G^R$ 的 source SCC 就是 $G$ 的 sink SCC（SCC 本身不变，边全反向）。所以先在 $G^R$ 上跑 DFS，取 post 最大的点，它在 $G$ 的 sink SCC 里。

```mermaid
flowchart TD
    A["在 G^R 上跑 DFS<br/>得到 post"] --> B["按 post 从大到小<br/>排列顶点"]
    B --> C["在 G 上跑无向图式的<br/>连通分量 DFS<br/>外层循环按上述顺序"]
    C --> D["每次 Explore 到的点 = 一个 SCC<br/>ccnum 1, 2, … 从 sink 到 source"]
```
两趟 DFS 加反图，总共 $O(n+m)$。

## 关键引理（Key SCC Fact，slide 22–23）
> 若 $S, S'$ 是两个 SCC，且有边 $v\to w$，$v\in S$、$w\in S'$，则 **$S$ 里的最大 post > $S'$ 里的最大 post**。

证明分两种情况：
- DFS 先进入 $S'$：从 $S'$ 走不到 $S$（否则它们是同一个 SCC），所以 $S'$ 全部结束之后才会进入 $S$，$S$ 的 post 都更大。
- DFS 先进入 $S$（在点 $z$）：从 $z$ 能到达 $S\cup S'$ 的所有点，它们都是 $z$ 的后代，在 $z$ 之前结束，所以 $\text{post}(z)$ 最大。

推论：按 SCC 里的最大 post 排序就是元图的拓扑序；**post 最大的顶点在 source SCC 里**。注意"post 最小的顶点在 sink SCC 里"**不成立**。

## 例子
$G$：$A\to B,\ B\to C,\ C\to A,\ B\to H,\ C\to D,\ D\to E,\ E\to D,\ E\to F,\ F\to G,\ G\to F,\ H\to F$。

```mermaid
flowchart LR
    S1["{A,B,C}<br/>source"] --> S2["{H}"]
    S1 --> S3["{D,E}"]
    S2 --> S4["{F,G}<br/>sink"]
    S3 --> S4
```
脚本跑课程版本的算法：$G^R$ 上按字母序 DFS，post 从大到小是 $F,H,G,D,E,A,C,B$。再在 $G$ 上按这个顺序 Explore：
- 从 $F$ 出发：访问 $\{F,G\}$，ccnum 1（sink SCC）
- 从 $H$：只访问 $\{H\}$（$F$ 已访问），ccnum 2
- $G$ 已访问，跳过；从 $D$：$\{D,E\}$，ccnum 3
- 从 $A$：$\{A,B,C\}$，ccnum 4（source SCC）

和 `networkx.strongly_connected_components` 的结果一致。

## Gotchas
- 第一趟在 $G^R$ 上，第二趟在 $G$ 上。DPV 和课程都这么写；反过来（第一趟在 $G$、第二趟在 $G^R$）也对，叫 Kosaraju，但 ccnum 的顺序就变成从 source 到 sink。**考试按课程版本**。
- 课程 black box 的输出：元图 $G_{SCC}$ 是 DAG，顶点**按 sink → source 排列**（逆拓扑序），ccnum 为 1 的是一个 sink SCC。另外最后一次 DFS 的输出（ccnum、pre、post……）都可以用。
- 常见用法：找 source / sink SCC；"从哪些点能到达所有点"= source SCC 只有一个时它里面的点；判断 2SAT（[[2SAT]]）。
- 无向图不需要 SCC，连通分量直接用 DFS 的 ccnum。

## Connections
- [[Depth-First Search]]、[[DFS Edge Classification]]、[[Topological Sort]]
- 应用：[[2SAT]]（GR2 用 sink SCC 一个个赋值）；[[Markov Chain]] 里"多个 SCC"导致平稳分布不唯一
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 GR1（slide 14–23：Connectivity in Directed Graphs、SCC Quiz、Graph of SCC、SCC Algorithm Idea、Vertex in sink SCC、Finding sink SCC、SCC Example、SCC Algorithm、Proof of Key SCC Fact、Simpler Claim）
- DPV, *Algorithms*, [Ch. 3](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap3.pdf) §3.4（Property 1–3）
- 例子用脚本 `~/.cache/cs6515-graph/verify.py` 跑过两趟 DFS，并与 networkx 对照
