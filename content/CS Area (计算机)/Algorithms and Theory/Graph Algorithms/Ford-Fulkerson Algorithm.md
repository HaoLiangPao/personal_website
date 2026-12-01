---
title: Ford-Fulkerson Algorithm
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**Ford-Fulkerson（FF）**：求最大流的基本方法。从零流开始，反复在 [[Residual Network]] 里找任意一条 $s\to t$ 增广路径，沿它增广瓶颈容量，直到找不到为止。容量是**正整数**时，运行时间 **$O(mC)$**，$C$ 是最大流的流值。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 增广 | Augment | 沿增广路径把流增加瓶颈容量 |
| 伪多项式 | Pseudo-polynomial | 运行时间依赖输入的**数值**而不是位数 |
| 整数性 | Integrality | 整数容量 ⟹ 存在整数最大流 |

## 算法（课程 MF1 slide 14）
```text
Ford-Fulkerson(G, c, s, t):
  f_e = 0 for all e ∈ E
  repeat:
    build residual network G^f                 # O(n + m)
    find an s→t path P in G^f (DFS or BFS)     # O(n + m)
    if no such path: return f
    c(P) = min residual capacity on P
    augment f along P by c(P)                  # O(n)
```

## 运行时间（slide 15–16）
- **轮数**：容量是整数，每轮流值至少增加 1，最多 $C$ 轮（$C$ = 最大流值）。
- **每轮**：建残量网络、找路径、增广都是 $O(n+m)$。流网络假设连通，$m\ge n-1$，所以 $O(m)$。
- 总共 **$O(mC)$**。这是**伪多项式**：$C$ 可以是输入位数的指数。

## 例子（脚本跑过）
网络：$s\to a\,3,\ s\to b\,2,\ a\to b\,1,\ a\to t\,2,\ b\to t\,3$。

| 轮 | 增广路径 | 瓶颈 | 流值 |
| --- | --- | --- | --- |
| 1 | $s\to a\to b\to t$ | 1 | 1 |
| 2 | $s\to a\to t$ | 2 | 3 |
| 3 | $s\to b\to t$ | 2 | 5 |
| 4 | 找不到 | — | 5 |

```mermaid
flowchart TD
    A["f = 0"] --> B["建残量网络 G^f"]
    B --> C{"G^f 里有<br/>s→t 路径?"}
    C -->|有| D["沿路径增广瓶颈 c(P)"]
    D --> B
    C -->|没有| E["f 是最大流<br/>(Max-Flow Min-Cut)"]
```

**正确性**来自 [[Max-Flow Min-Cut Theorem]]：找不到增广路径时，$s$ 在 $G^f$ 里可达的集合定义了一个割，其容量等于当前流值，所以流已是最大。

## 糟糕情形：为什么是 $O(mC)$
经典例子：$s\to a,\ s\to b,\ a\to t,\ b\to t$ 容量都是 $10^6$，$a\to b$ 容量 1。如果每轮都选经过 $a\to b$（或其反向边）的路径，每轮只增广 1，要 $2\times10^6$ 轮；选对路径只要 2 轮。[[Edmonds-Karp Algorithm]] 用 BFS 选最短路径，消除了对 $C$ 的依赖。

## Gotchas
- 课程 black box：输入要求**正整数**容量，输出 `flow[]` 和最大流值 $C$，运行时间 $O(mC)$。
- **$C$ 是最大流的值**，不是最大的那条边的容量。
- 无理数容量时 FF 可能不终止，甚至收敛到错误的值；EK 没有这个问题（未深入，见 Sources）。
- 整数容量 ⟹ FF 输出整数流，所以**存在整数最大流**。二分匹配等组合问题靠的就是这一点。

## Connections
- [[Max-Flow Problem]]、[[Residual Network]]、[[Max-Flow Min-Cut Theorem]]、[[Edmonds-Karp Algorithm]]
- [[Pseudo-Polynomial Time]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 MF1（slide 14–18：Ford-Fulkerson Algorithm、Running Time、Time per Round、Discussion、Walkthrough）
- DPV, *Algorithms*, [Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf) §7.2
- 无理容量不终止：Zwick 1995, *The smallest networks on which the Ford-Fulkerson maximum flow procedure may fail to terminate*（未深入）
- 例子的增广过程用脚本 `~/.cache/cs6515-graph/verify.py` 跑过
