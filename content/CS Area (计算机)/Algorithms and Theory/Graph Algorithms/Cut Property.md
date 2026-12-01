---
title: Cut Property
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**割性质（Cut Property）**：MST 贪心算法正确性的核心引理。课程 GR3 的版本：

> 设 $X\subseteq E$ 是某个 MST $T$ 的一部分。取一个割 $(S,\bar S)$，使 **$X$ 里没有边跨过这个割**。令 $e^*$ 是跨过这个割的**最轻**边。那么 $X\cup\{e^*\}$ 也是某个 MST $T'$ 的一部分。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 割 | Cut $(S,\bar S)$ | 顶点集的一个二分 |
| 跨割边 | Crossing Edge | 一端在 $S$、一端在 $\bar S$ 的边 |
| 交换论证 | Exchange Argument | 把最优解里的一条边换掉，证明不变差 |

## 证明（课程 slide 11–14 的结构）
若 $e^*\in T$，取 $T'=T$ 即可。否则：
1. **构造 $T'$**：把 $e^*=(u,v)$ 加进 $T$，形成唯一一个环。$u\in S$、$v\in\bar S$，环要从 $\bar S$ 回到 $S$，所以环上还有另一条跨割边 $e'$。令 $T'=T\cup\{e^*\}\setminus\{e'\}$。
2. **$T'$ 是树**：去掉环上的一条边仍连通，边数还是 $n-1$。
3. **$T'$ 是 MST**：$e^*$ 是最轻的跨割边，所以 $w(e^*)\le w(e')$，$w(T')\le w(T)$。$T$ 已是最小，所以相等。
4. **$X\subseteq T'$**：$e'$ 跨割，而 $X$ 没有跨割边，所以 $e'\notin X$，没被删掉。

```mermaid
flowchart LR
    subgraph S["S"]
        u
        x
    end
    subgraph SB["S̄"]
        v
        y
    end
    u ===|"e* 最轻跨割边"| v
    x ---|"e' (在 T 中)"| y
    u -.-|T 中的路径| x
    v -.-|T 中的路径| y
```

## 用在 Kruskal 和 Prim 上
| 算法 | 加入的边 $e=(u,v)$ | 选的割 |
| --- | --- | --- |
| [[Kruskal Algorithm]] | 当前最轻的、不成环的边 | $S$ = $u$ 所在的当前连通分量 |
| [[Prim Algorithm]] | 连接已建树和外部的最轻边 | $S$ = 当前已建的树 |

两种情况下 $X$ 都没有跨割边，$e$ 是最轻的跨割边，所以每一步都保持"$X$ 是某个 MST 的一部分"。

## 例子
沿用 [[Minimum Spanning Tree]] 的图。取 $S=\{A,B,C,D\}$：跨割边是 $DE{:}6$、$CE{:}7$、$DF{:}8$，最轻的是 $DE$，它确实在 MST 里。再取 $S=\{A\}$：跨割边 $AB{:}1$、$AC{:}4$，最轻的 $AB$ 在 MST 里。

## Gotchas
- 有并列最轻时，任选一条都对（结论是"**某个** MST"）。
- 前提"$X$ 没有边跨过这个割"不能省；选择题常把这个前提去掉来问对不对。
- 反面的**环性质**：环上**严格**最重的边不在任何 MST 里。只是"最重之一"（有并列）时，它可能在某个 MST 里。
- 一条边在**某个** MST 里 ⟺ 它是某个割的最轻跨割边（之一）⟺ 不存在一个环使它是环上严格最重的边。

## Connections
- [[Minimum Spanning Tree]]、[[Kruskal Algorithm]]、[[Prim Algorithm]]
- 割的另一个用法：[[Max-Flow Min-Cut Theorem]] 里的 $st$-割
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 GR3（slide 8–14：Cuts、Cut Property、Cut Property: Kruskal's、Proof Outline、Constructing T、T is a Tree、T is a MST）
- DPV, *Algorithms*, [Ch. 5](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap5.pdf) §5.1.2（The cut property）
