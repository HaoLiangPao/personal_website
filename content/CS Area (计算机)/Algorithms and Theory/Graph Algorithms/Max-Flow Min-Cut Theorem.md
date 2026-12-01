---
title: Max-Flow Min-Cut Theorem
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**最大流最小割定理**：任何流网络里，**最大流的值 = 最小 $st$-割的容量**。它同时证明了 [[Ford-Fulkerson Algorithm]] 的正确性：找不到增广路径时，残量网络里 $s$ 可达的点集就是一个最小割。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| $st$-割 | st-Cut $(L,R)$ | 顶点二分，$s\in L$、$t\in R$ |
| 割的容量 | Capacity of Cut | $\text{cap}(L,R)=\sum_{\vec{vw}\in E,\ v\in L,\ w\in R}c_{vw}$，**只算 $L\to R$ 方向** |
| 最小割 | Min st-Cut | 容量最小的 $st$-割 |
| 弱对偶 / 强对偶 | Weak / Strong Duality | 任何流 ≤ 任何割 / 最大流 = 最小割 |

## 证明（课程 MF2 的两个方向）
**方向一：max-flow ≤ min st-cut**（slide 7–9）。对任意流 $f$ 和任意 $st$-割 $(L,R)$：
$$\text{size}(f)=f^{\text{out}}(L)-f^{\text{in}}(L)\le f^{\text{out}}(L)\le\text{cap}(L,R).$$
第一步：$L$ 里除 $s$ 以外的点都守恒，所以流出 $L$ 的净量就是从 $s$ 流出的量。

**方向二：max-flow ≥ min st-cut**（slide 10–13）。取 FF 结束时的流 $f^*$，令 $L$ = 残量网络 $G^{f^*}$ 里从 $s$ 可达的点，$R=V\setminus L$。$t\in R$（否则还有增广路径）。性质：
- 每条 $L\to R$ 的原边都**满**：$f_{vw}=c_{vw}$（否则 $G^{f^*}$ 里有正向边，$w$ 可达）。
- 每条 $R\to L$ 的原边流量都是 **0**（否则 $G^{f^*}$ 里有反向边 $v\to w$，$w$ 可达）。

所以 $\text{size}(f^*)=f^{\text{out}}(L)-f^{\text{in}}(L)=\text{cap}(L,R)-0$。于是 $\text{size}(f^*)\ge\min\text{cut}$。两个方向合起来就是等号，并且 $f^*$ 是最大流。

```mermaid
flowchart LR
    subgraph L["L = G^f* 中 s 可达"]
        s
        x
    end
    subgraph R["R"]
        y
        t
    end
    x -->|"满载 f = c"| y
    y -->|"流量 0"| x
```

## 例子（脚本跑过）
网络：$s\to a\,3,\ s\to b\,2,\ a\to b\,1,\ a\to t\,2,\ b\to t\,3$。最大流 5。

| 割 $L$ | $L\to R$ 的边 | 容量 |
| --- | --- | --- |
| $\{s\}$ | $sa$ 3、$sb$ 2 | **5** |
| $\{s,a\}$ | $sb$ 2、$ab$ 1、$at$ 2 | 5 |
| $\{s,a,b\}$ | $at$ 2、$bt$ 3 | **5** |
| $\{s,b\}$ | $sa$ 3、$bt$ 3 | 6 |

这里有**三个**最小割。FF 结束后残量网络里 $s$ 没有出边，算法给出的是 $L=\{s\}$；networkx 给出的是 $\{s,a,b\}$。最小割的**值**唯一，割本身不一定唯一。

## 怎么在考试里用
- 判断一个流是不是最大流（MF2 的 quiz "Verifying Max-Flow"）：建残量网络，看 $t$ 是否从 $s$ 可达；或者找一个容量等于流值的割。
- 找最小割：跑完最大流，在残量网络上从 $s$ 跑 BFS / DFS，可达的是 $L$。整体时间就是最大流算法的时间加 $O(n+m)$。
- 割的容量**只算从 $L$ 指向 $R$ 的边**，$R\to L$ 的边不算。

## Gotchas
- 割容量的方向：选择题最常见的陷阱。
- 增大一条不在任何最小割里的边的容量，最大流不变。减小一条在最小割里、且满载的边，最大流会下降。
- 这个定理是 LP 强对偶的一个特例，见 [[Max-Flow Min-Cut as LP Duality]]。

## Connections
- [[Max-Flow Problem]]、[[Residual Network]]、[[Ford-Fulkerson Algorithm]]、[[Edmonds-Karp Algorithm]]
- 应用：[[Image Segmentation via Min-Cut]]
- [[Max-Flow Min-Cut as LP Duality]]、[[Weak and Strong Duality]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 MF2（slide 1–13：Recap、Quiz: Verifying Max-Flow、Min-Cut Problem、Problem Formulation、Max-Flow = Min st-Cut、Proof of Claim、Finishing Off、Reverse Inequality、Properties of Cut、Completing the Proof）
- DPV, *Algorithms*, [Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf) §7.2.3
- 例子的所有割容量用 `networkx.minimum_cut` 和手工枚举核对
