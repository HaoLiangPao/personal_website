---
title: NP-Complete
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - NPC
  - NP-completeness
draft: true
---
## Definition
问题 $B$ 是 **NP-complete（NPC）**，当且仅当：
1. $B\in NP$（[[Class NP|能快速验证]]），并且
2. $B$ 是 [[NP-Hard]]（NP 里的每个问题都能[[Polynomial-Time Reduction|归约]]到它）。

NPC 就是 **NP 里最难的那批问题**。DPV 的说法：*A search problem is NP-complete if all other search problems reduce to it.*

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| NP-完全 | NP-complete | NP 且 NP-hard |
| 传递性 | Transitivity | $A\le B,\ B\le C\Rightarrow A\le C$ |
| 难度传播 | Propagation of difficulty | 难度顺着归约箭头流向目标问题 |

## 三个核心推论
1. **一个 NPC 问题有多项式时间算法 ⟹ P = NP。** 因为所有 NP 问题都能经由它被快速解决。
2. **若 $P\ne NP$，则任何 NPC 问题都没有多项式时间算法。**
3. **NPC 问题彼此是"同一个问题的不同写法"。** 正因为互相能归约，找到一个就能转成另一个。

```mermaid
flowchart LR
    CL["Cook-Levin<br/>SAT 是 NPC"] --> A["已知 NPC 问题 A"]
    A -->|"A ≤p B"| B["新问题 B"]
    B2["B ∈ NP"] --> BC["B 是 NPC"]
    B --> BC
```

## 怎样得到更多 NPC 问题
不必每次都把"所有 NP 问题"归约过来。只要：
- $B\in NP$；
- 对某个**已知的** NPC 问题 $A$，证明 $A\le_p B$。

归约的传递性保证 $B$ 是 NP-hard。第一个 NPC 问题是 [[SAT]]（[[Cook-Levin Theorem]]），之后靠归约一路扩展出 [[Reduction Tree of NP-Complete Problems|归约树]]。操作细节见 [[Proving NP-Completeness]]。

## Gotchas
- 不是所有 NP 里不在 P 的问题都是 NPC。若 $P\ne NP$，Ladner 定理说明存在**既不在 P、也不是 NPC** 的 NP 问题（"NP-intermediate"）。整数分解、图同构被认为是候选。DPV 明确说没有人相信 Factoring 是 NP-complete。
- NPC 说的是**最坏情况**。很多 NPC 问题的实际实例在实践中很好解（SAT solver 就是例子）。
- "NPC"是个问题的性质，不是算法的性质；一个具体问题的多项式特殊情形（如树上的 Independent Set）不矛盾。

## Connections
- [[P vs NP]]、[[NP-Hard]]、[[Class NP]]、[[Class P]]
- [[Approximation Algorithm]]：面对 NPC 优化问题时的出路

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.2 "Reductions, again"
- Wikipedia: [P versus NP problem](https://en.wikipedia.org/wiki/P_versus_NP_problem)
