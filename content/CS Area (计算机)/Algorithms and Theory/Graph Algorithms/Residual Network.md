---
title: Residual Network
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**残量网络（Residual Network）** $G^f$：给定当前流 $f$，它表示"还能怎么调整流"。正向边表示还能**多送**多少，反向边表示还能**退回**多少。在 $G^f$ 里找到一条 $s\to t$ 路径（**增广路径**），就能把流值变大。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 残量容量 | Residual Capacity | 一条残量边还能承载的量 |
| 正向边 | Forward Edge | $\vec{vw}\in E$ 且 $f_{vw}<c_{vw}$，容量 $c_{vw}-f_{vw}$ |
| 反向边 | Backward Edge | $\vec{vw}\in E$ 且 $f_{vw}>0$，加边 $\vec{wv}$，容量 $f_{vw}$ |
| 增广路径 | Augmenting Path | $G^f$ 里的 $s\to t$ 路径 |
| 瓶颈 | Bottleneck | 增广路径上残量容量的最小值 |

## 定义（课程 MF1 slide 12–13）
对每条原边 $\vec{vw}\in E$：

| 条件 | 加到 $G^f$ 的边 | 残量容量 |
| --- | --- | --- |
| $f_{vw}<c_{vw}$ | $\vec{vw}$ | $c_{vw}-f_{vw}$ |
| $f_{vw}>0$ | $\vec{wv}$ | $f_{vw}$ |

两个条件可以同时成立（部分使用的边在 $G^f$ 里有两条）。因为原图没有反平行边（见 [[Max-Flow Problem]]），反向边不会和原边重叠。

**沿增广路径 $P$ 增广 $c(P)$**：对路径上每条边，若是正向边就 $f_{vw}\mathrel{+}=c(P)$；若是反向边 $\vec{wv}$，就 $f_{vw}\mathrel{-}=c(P)$。

## 例子：为什么需要反向边（脚本跑过）
单位容量：$s\to a,\ s\to b,\ a\to b,\ a\to t,\ b\to t$，都是 1。

```mermaid
flowchart LR
    s -->|1| a
    s -->|1| b
    a -->|1| b
    a -->|1| t
    b -->|1| t
```
1. 先走了"坏"路径 $s\to a\to b\to t$，流值 1。此时 $s\to a$、$a\to b$、$b\to t$ 都满了。只看原图的剩余容量，找不到新路径，会卡在 1。
2. 残量网络里有反向边 $b\to a$（容量 1）。路径 $s\to b\to a\to t$ 可以增广 1：等于**撤销**了 $a\to b$ 上的流，改成 $a\to t$ 和 $s\to b\to t$ 各走一条。
3. 流值 2 = 最大流。此时 $G^f$ 里从 $s$ 出发没有出边，$s$ 可达的集合只有 $\{s\}$。

## Gotchas
- 反向边的容量是**当前流量** $f_{vw}$，不是原容量。
- 增广之后要**重新建**残量网络（$O(n+m)$），课程把这一步算进每轮的时间。
- 结束时，$G^f$ 里从 $s$ 可达的点集 $L$ 给出一个最小割，见 [[Max-Flow Min-Cut Theorem]]。
- 课程的 black box 规则允许"用 EK 跑出的流构造残量图"作为 $O(n+m)$ 的常见操作。

## Connections
- [[Max-Flow Problem]]、[[Ford-Fulkerson Algorithm]]、[[Edmonds-Karp Algorithm]]、[[Max-Flow Min-Cut Theorem]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 MF1（slide 10–13：Toy Example、Simple Algorithm、Backward Edges、Residual Network）
- DPV, *Algorithms*, [Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf) §7.2.2
- 例子的两次增广用脚本 `~/.cache/cs6515-graph/verify.py` 跑过
