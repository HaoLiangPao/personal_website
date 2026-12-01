---
title: NP-Hard
tags:
  - CS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
问题 $B$ 是 **NP-hard**，如果 NP 里的**每一个**问题都能多项式时间归约到 $B$。换句话说，$B$ **至少和 NP 里最难的问题一样难**。NP-hard 问题**不要求**自己在 NP 里。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| NP-难 | NP-hard | 所有 NP 问题都归约到它 |
| 归约 | Reduction | 见 [[Polynomial-Time Reduction]] |
| 至少一样难 | At least as hard | 若它多项式可解，则 P = NP |

## 关系图
```mermaid
flowchart LR
    P["P<br/>排序、最短路、LP ..."] -->|"⊆"| NP["NP"]
    NPC["NP-complete<br/>SAT, 3SAT, IS, TSP 判定版 ..."] -->|"⊆"| NP
    NPC -->|"⊆"| NPH["NP-hard"]
    OPT["只在 NP-hard 里<br/>TSP 优化版、停机问题 ..."] -->|"⊆"| NPH
```
NP-complete 恰好是 NP 与 NP-hard 的交集：NP ∩ NP-hard = NP-complete。

## 例子
| 问题 | 是 NP-hard | 在 NP 里 | 说明 |
| --- | --- | --- | --- |
| [[SAT]] | 是 | 是 | 所以是 NP-complete |
| TSP 的**优化**版本（求最短环游） | 是 | 否 | 不是判定问题，所以不在 NP 里 |
| [[Halting Problem|停机问题]] | 是 | 否 | 不可判定，更不在 NP 里 |
| 排序 | 否（除非 P = NP） | 是 | 在 P 里 |

## 怎么证明 NP-hard
选一个已知的 NP-hard（通常是 NP-complete）问题 $A$，证明 $A\le_p B$。难度沿着归约箭头流向 $B$：**从已知难题出发，归约到新问题**。方向搞反是最常见的错误，见 [[Polynomial-Time Reduction]]。

## Gotchas
- 很多文献、包括 DPV 的 §9.2，把优化问题（如 Vertex Cover 求最小覆盖）直接称为 "NP-hard"，意思是它的判定版本是 NP-complete。
- NP-hard 不意味着没有好办法：可以用 [[Approximation Algorithm|近似算法]]、特殊情形或启发式。
- 想说"这题和 NP 完全问题一样难且就在 NP 里"，用 [[NP-Complete]]。

## Connections
- [[NP-Complete]]、[[Class NP]]、[[P vs NP]]

## Sources
- DPV, *Algorithms*, [Ch. 9](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap9.pdf) §9.2.1（"We already know the VERTEX COVER problem is NP-hard"）
- Wikipedia: [Cook–Levin theorem](https://en.wikipedia.org/wiki/Cook%E2%80%93Levin_theorem)
