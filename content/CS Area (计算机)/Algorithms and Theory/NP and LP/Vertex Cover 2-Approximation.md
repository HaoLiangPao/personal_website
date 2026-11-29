---
title: Vertex Cover 2-Approximation
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**Vertex Cover 的 2-近似**：先找一个**极大匹配（maximal matching）**，把匹配里所有边的两个端点都放进覆盖。得到的点覆盖大小不超过最优的 2 倍。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 匹配 | Matching | 两两无公共顶点的边集 |
| 极大匹配 | Maximal Matching | 不能再加边的匹配（不一定最大） |
| 下界 | Lower Bound | OPT 至少是多少 |

## 算法
1. $M\leftarrow\emptyset$。
2. 重复：任选一条两端都不在 $M$ 已用顶点里的边，加入 $M$，直到不能再加。
3. 返回 $S=$ $M$ 中所有边的端点。

## 为什么是 2-近似
- **$S$ 是点覆盖**：若有一条边 $e$ 没被覆盖，则 $e$ 的两端都不在 $M$ 里，$e$ 还能加入 $M$，与"极大"矛盾。
- **$|S|=2|M|$**：每条匹配边贡献两个顶点，且匹配边不共享顶点。
- **OPT $\ge|M|$**：匹配里的边两两不共点，任何点覆盖至少要为**每条匹配边**选一个不同的顶点。
- 所以 $|S|=2|M|\le2\cdot\text{OPT}$。

```mermaid
flowchart LR
    G["图 G"] --> M["找极大匹配 M"]
    M --> S["S = M 的所有端点<br/>|S| = 2|M|"]
    M --> L["下界：OPT ≥ |M|"]
    S --> R["|S| ≤ 2·OPT"]
    L --> R
```

## 例子（比值恰为 2）
路径 a–b–c–d。极大匹配 $M=\{ab,cd\}$，返回 $S=\{a,b,c,d\}$，大小 4。最优 $\{b,c\}$，大小 2。比值 = 2，说明这个分析**不能再改进**。

若先选 $M=\{bc\}$：边 ab 的 $b$ 已用、边 cd 的 $c$ 已用，不能再加，所以 $M$ 也是极大匹配，返回 $\{b,c\}$，恰好最优。极大匹配选得不同，结果不同，但 2 倍的保证始终成立。

## Gotchas
- 极大（maximal）≠ 最大（maximum）。找**极大**匹配是贪心线性时间；最大匹配更复杂，且不需要。
- 贪心"每次选度最大的点"只有 $O(\log n)$ 近似（DPV 指出存在图使它真的差 $\log n$ 倍）。

## Connections
- [[Vertex Cover]]、[[Approximation Algorithm]]、[[LP Relaxation and Rounding]]（用 LP 也能得 2）

## Sources
- DPV, *Algorithms*, [Ch. 9](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap9.pdf) §9.2.1
