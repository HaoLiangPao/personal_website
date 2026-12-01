---
title: Markov Chain
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**马尔可夫链（Markov Chain）**：一组状态和一个**转移矩阵** $P$，$P(i,j)$ 是"现在在 $i$，下一步到 $j$"的概率。下一步只依赖当前状态。课程 GR4 用它作为 [[PageRank]] 的数学基础：PageRank 就是网页图上一个随机游走的**平稳分布**。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 转移矩阵 | Transition Matrix $P$ | $N\times N$，每行非负、和为 1（随机矩阵） |
| $k$ 步转移 | $k$-step Transition | $P^k(i,j)$：$k$ 步后从 $i$ 到 $j$ 的概率 |
| 平稳分布 | Stationary Distribution $\pi$ | 行向量，$\pi P=\pi$，分量和为 1 |
| 周期的 / 二部 | Periodic / Bipartite | 只能在固定步数的倍数回到某状态 |
| 不可约 | Irreducible | 图强连通（只有一个 SCC） |
| 遍历 | Ergodic | 不可约且非周期 |

## 机制
**$k$ 步转移**（slide 4–5）：$P^2(i,j)=\sum_k P(i,k)P(k,j)$，即矩阵乘法；一般地 $k$ 步就是 $P^k$。

**无穷时间**（slide 7）：对"好"的链，$P^t$ 当 $t\to\infty$ 时**每一行都收敛到同一个向量 $\pi$**，与起点无关。

**线性代数视角**（slide 8–9）：$\pi P=\pi$，即 $\pi$ 是 $P$ 的特征值 1 对应的**左**特征向量，归一化使 $\sum_i\pi_i=1$。

## 例子（脚本跑过）
3 个状态：
$$P=\begin{pmatrix}0.5&0.5&0\\0.2&0.6&0.2\\0&0.5&0.5\end{pmatrix}$$

```mermaid
flowchart LR
    A((1)) -->|0.5| B((2))
    B -->|0.2| A
    B -->|0.2| C((3))
    C -->|0.5| B
    A -->|0.5| A
    B -->|0.6| B
    C -->|0.5| C
```
- $P^2$ 的第一行：$(0.35,\ 0.55,\ 0.10)$。
- 解 $\pi P=\pi$：$\pi=(2/9,\ 5/9,\ 2/9)\approx(0.222,0.556,0.222)$。
- $P^{50}$ 的三行都是 $(0.2222,0.5556,0.2222)$：从哪里出发都收敛到 $\pi$。

## 什么时候唯一、什么时候收敛（slide 10–12）
| 情形 | 现象 | 例子 |
| --- | --- | --- |
| **二部 / 周期** | $P^t$ 不收敛，在两种状态间来回跳；平稳分布存在但不是极限 | $P=\begin{pmatrix}0&1\\1&0\end{pmatrix}$，$P^5=P$，$P^6=I$ |
| **多个 SCC** | 平稳分布**不唯一**，极限依赖起点（落进哪个 sink SCC） | 两个互不相通的子链 |
| **遍历（ergodic）** | 唯一的平稳分布 $\pi$，且 $P^t$ 每行都收敛到 $\pi$ | 上面的 3 状态链 |

**遍历定理**：有限马尔可夫链若**不可约**（强连通）且**非周期**，则存在**唯一**平稳分布，且从任何起点出发都收敛到它。非周期的一个充分条件：强连通并且某个状态有自环（$P(i,i)>0$）。

## Gotchas
- $\pi$ 是**行向量**，$\pi P=\pi$（左乘），不是 $P\pi=\pi$。
- 平稳分布和起点无关只在遍历时成立。
- 和 [[Strongly Connected Components]] 的联系：链的"图"就是 $P(i,j)>0$ 的边；多个 SCC 时，长期看概率都流向 sink SCC。
- 对称随机游走（无向图、每条边等概率）的平稳分布正比于顶点的度（未深入，见 Sources）。

## Connections
- [[PageRank]]
- [[Strongly Connected Components]]
- AI 方向的同一个概念：[[Markov Decision Problem (MDP)]]（加了动作和奖励）
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 GR4（slide 2–13：Example Markov Chain、General Markov Chain、2-Step / k-Step Transitions、Big k for 6210 Example、Infinite Time、Linear Algebra View、Stationary Distribution、Bipartite Markov Chain、Multiple SCC's、Ergodic MC、What is Pi?）
- Levin, Peres & Wilmer, *Markov Chains and Mixing Times*, Ch. 1（遍历定理、随机游走的平稳分布；未深入）
- 例子的 $P^2$、$\pi$、$P^{50}$ 用 numpy 算过（脚本 `~/.cache/cs6515-graph/verify.py` 第 D 部分）
