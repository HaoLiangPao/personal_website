---
title: Clique
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**Clique（团）**：在无向图 $G$ 中选一个顶点子集 $S$，使得 $S$ 内**任意两点都相邻**。判定/搜索版本：给目标 $g$，找 $|S|\ge g$ 的团。[[NP-Complete]]。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 团 | Clique | 两两相邻的顶点集 |
| 补图 | Complement Graph $\bar G$ | 有边 ⟺ 原图无边 |
| 独立集 | Independent Set | 见 [[Independent Set]] |

## 与 Independent Set 的对偶
$S$ 是 $G$ 的团 ⟺ $S$ 是 $\bar G$ 的独立集。所以
$$G\text{ 有大小 }\ge g\text{ 的团}\iff \bar G\text{ 有大小 }\ge g\text{ 的独立集}.$$
补图在 $O(n^2)$ 时间内可构造。归约见 [[Independent Set to Vertex Cover and Clique]]。

## 在 NP 里
证书是 $S$；检查 $|S|\ge g$ 并检查所有 $\binom{|S|}{2}$ 个点对有边，$O(n^2)$。

## 例子
```mermaid
graph LR
    a((a)) --- b((b))
    b --- c((c))
    a --- c
    c --- d((d))
```
$\{a,b,c\}$ 是大小为 3 的团（三个点两两相邻）；d 只与 c 相邻，加进来就不是团了。补图里 $\{a,b,c\}$ 两两无边，是独立集。

## Gotchas
- 固定 $k$ 时，$k$-Clique 可以暴力 $O(n^k)$ 解，对常数 $k$ 是多项式的。当 $k$ 是输入的一部分时才是 NPC。
- "Clique" 和 "Independent Set" 方向相反：Clique 要**加边**，IS 要**无边**；别在补图转换时忘了取补。
- 社交网络分析里的 clique 就是这个定义。

## Connections
- [[Independent Set]]、[[Vertex Cover]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1 与 §8.3
