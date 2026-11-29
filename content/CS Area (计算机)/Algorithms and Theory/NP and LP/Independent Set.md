---
title: Independent Set
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - IS
  - Stable Set
draft: true
---
## Definition
**Independent Set（独立集）**：在无向图 $G=(V,E)$ 中，选一个顶点子集 $S$，使得 $S$ 内**任意两点之间都没有边**。判定/搜索版本：给定目标 $g$，找 $|S|\ge g$ 的独立集，没有就 NO。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 独立集 | Independent Set | 两两不相邻的顶点集 |
| 团 | Clique | 两两相邻的顶点集，见 [[Clique]] |
| 点覆盖 | Vertex Cover | 每条边至少一端点在集合里，见 [[Vertex Cover]] |
| 目标 | Goal $g$ | 要求独立集至少这么大 |

## 例子
```mermaid
graph LR
    a((a)) --- b((b))
    b --- c((c))
    c --- d((d))
    a --- d
    b --- d
```
$S=\{a,c\}$ 是独立集：$a,c$ 之间没有边。$\{b,d\}$ 不是（有边 b–d）。最大独立集大小为 2（环 a-b-c-d 加弦 b–d）。

## 复杂度
- 一般图：NP-complete。由 [[3SAT to Independent Set]] 证明。
- 在**树**上：动态规划线性时间可解。
- 在**二部图**上：多项式可解，大小 = $n-$最大匹配（König 定理，课程里不要求）。
- **平面图**上仍然 NP-complete（DPV §9）。

## 在 NP 里
证书是 $S$：检查 $|S|\ge g$，再检查 $S$ 内所有点对无边，$O(n^2)$。

## 与相邻问题的关系
| 关系 | 怎么转 | 笔记 |
| --- | --- | --- |
| IS ⟷ Vertex Cover | $S$ 是 IS ⟺ $V\setminus S$ 是 VC | [[Independent Set to Vertex Cover and Clique]] |
| IS ⟷ Clique | $S$ 是 IS ⟺ $S$ 是补图里的团 | 同上 |

## Gotchas
- IS 是**最大化**（求至少 $g$）；VC 是**最小化**（求至多 $b$）。转换时 $g\leftrightarrow n-b$。
- 贪心（反复选最小度顶点）不保证最优。

## Connections
- [[Clique]]、[[Vertex Cover]]、[[3SAT]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1 与 [Ch. 9](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap9.pdf) 开头（planar 与树上的 IS）
