---
title: Edmonds-Karp Algorithm
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**Edmonds-Karp（EK）**：[[Ford-Fulkerson Algorithm]] 的一个特例：每轮用 **BFS** 在残量网络里找**边数最少**的增广路径。这样轮数最多 $O(nm)$，与容量大小无关，总时间 **$O(nm^2)$**，是强多项式的。容量只要是正数，不必是整数。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 最短增广路径 | Shortest Augmenting Path | 边数最少的 $s\to t$ 残量路径 |
| 层 | Level $\text{level}(v)$ | 残量网络里 $s$ 到 $v$ 的 BFS 距离 |
| 瓶颈边 | Bottleneck Edge | 增广后残量容量变 0、从 $G^f$ 里被删除的边 |
| 强多项式 | Strongly Polynomial | 运行时间只和 $n,m$ 有关，不和数值大小有关 |

## 为什么最多 $O(nm)$ 轮（课程 MF4 的证明结构）
1. **每轮至少删掉一条边**：增广的瓶颈边残量变 0，从 $G^f$ 里消失。
2. **层数不会下降**（slide 5–8）：BFS 最短路上的边都是 $\text{level}(w)=\text{level}(v)+1$。增广只会**删掉**这样的边，或者**加上**它们的反向边（从高一层指向低一层）。这两种改动都不会让任何点到 $s$ 的距离变短。
3. **一条边被删后要再被加回来，层数至少涨 2**（slide 10–12）：边 $\vec{vw}$ 被删时 $\text{level}(w)=\text{level}(v)+1$。要加回 $\vec{vw}$，必须沿反向边 $\vec{wv}$ 增广，那时 $\text{level}(v)=\text{level}(w)+1$。$\text{level}(w)$ 不降，所以 $\text{level}(v)$ 至少涨了 2。
4. 层数最大是 $n$，所以每条边最多被删 $n/2$ 次。共 $m$ 条边（加反向边也只是 $O(m)$），总轮数 **$O(nm)$**。
5. 每轮 BFS + 建残量网络 + 增广是 $O(m)$，总时间 **$O(nm^2)$**。

```mermaid
flowchart LR
    A["边 v→w 被删<br/>level(w) = level(v)+1"] --> B["之后沿 w→v 增广<br/>level(v) = level(w)+1"]
    B --> C["level(v) 至少 +2"]
    C --> D["每条边最多被删 n/2 次<br/>⇒ O(nm) 轮"]
```

## 例子
[[Ford-Fulkerson Algorithm]] 的糟糕情形（四条容量 $10^6$ 的边加一条容量 1 的 $a\to b$）：EK 第一轮 BFS 找到 2 条边的路径 $s\to a\to t$ 或 $s\to b\to t$，不会选 3 条边的 $s\to a\to b\to t$。两轮就结束，流值 $2\times10^6$。

脚本在 300 个随机 7 点网络上跑 EK：每轮 BFS 距离**从未下降**，轮数都不超过 $nm$，流值和 networkx 一致。

## FF vs EK
| | Ford-Fulkerson | Edmonds-Karp |
| --- | --- | --- |
| 选路径 | 任意（DFS 或 BFS） | BFS，边数最少 |
| 容量要求 | 正整数 | 正数 |
| 轮数 | $\le C$ | $O(nm)$ |
| 总时间 | $O(mC)$ | $O(nm^2)$ |
| 什么时候选 | $C$ 小（比如单位容量，$C\le n$） | $C$ 未知或很大 |

## Gotchas
- 课程 black box：EK 是 $O(nm^2)$，输入要求**正**容量，输出和 FF 一样（`flow[]` 和 $C$）。
- 二分匹配这类 $C\le n$ 的问题，FF 的 $O(mC)=O(nm)$ 比 EK 的 $O(nm^2)$ 更紧；题目要求最快时注意选 FF。
- 更快的最大流算法（Dinic、push-relabel、Orlin 的 $O(nm)$）不在课程 black box 里，考试不能用。

## Connections
- [[Ford-Fulkerson Algorithm]]、[[Residual Network]]、[[Breadth-First Search]]、[[Max-Flow Min-Cut Theorem]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 MF4（slide 1–12：Max-Flow Min-Cut Algorithms、Edmonds-Karp Algorithm、Proof Outline、BFS Properties、BFS Example、Add/Delete Edges、Conclusion、Proof of Claim、Delete/Add Effect、Finishing Off）
- DPV, *Algorithms*, [Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf) §7.2.5（"$O(|V|\cdot|E|^2)$"）
- Edmonds & Karp 1972, *Theoretical improvements in algorithmic efficiency for network flow problems*, JACM
- 随机网络上的单调性检查：脚本 `~/.cache/cs6515-graph/verify.py` 第 J 部分
