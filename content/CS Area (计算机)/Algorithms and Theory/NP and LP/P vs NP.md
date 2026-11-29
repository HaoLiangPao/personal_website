---
title: P vs NP
tags:
  - CS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**P vs NP** 问：[[Class P|P]] 是否等于 [[Class NP|NP]]？即，凡是能被快速**验证**的问题，是不是也能被快速**求解**？它是 Clay 数学研究所七个千禧年大奖难题之一，奖金 100 万美元，至今未解。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| P = NP | P equals NP | 所有 NP 问题都有多项式时间算法 |
| P ≠ NP | P not equal NP | 存在 NP 问题没有多项式时间算法 |
| 千禧年大奖难题 | Millennium Prize Problem | Clay 研究所的七个难题 |

## 已知与未知
```mermaid
flowchart LR
    P["P"] -->|"⊆ （已证）"| NP["NP"]
    NP -->|"⊆ （已证）"| PS["PSPACE"]
    PS -->|"⊆ （已证）"| EXP["EXP"]
    P -. "P ≠ EXP（已证）" .-> EXP
    P -. "P = NP？（未知）" .-> NP
```
- 已证：$P\subseteq NP$。
- 未知：$P=NP$ 与否。大多数研究者相信 $P\ne NP$。
- 直觉证据（DPV）：找数学命题的证明是 NP 问题。若 $P=NP$，就有高效方法证明任何定理，"数学家将不再需要"。几十年来没人找到哪怕一个 NPC 问题的多项式算法。

## 若 P = NP 会怎样
- 所有 NPC 问题（[[SAT]]、[[Traveling Salesman Problem|TSP]] 等）都有多项式算法。
- 依赖"分解难"的公钥密码（如 RSA）会被破解（DPV 习题 8.18）。
- 自动定理证明、最优调度在原则上都可以高效。

## 对做题和工程的意义
- 实务假设 $P\ne NP$：遇到 [[NP-Complete]] 问题就不要再找精确多项式算法，转向 [[Approximation Algorithm|近似]]、启发式、特殊情形或指数级但聪明的搜索（backtracking, branch and bound）。
- 本课程里"证明 NP-complete"是一种**否定性结论的证据**：不是证明没有算法，而是证明"除非 P = NP，否则没有"。

## Gotchas
- 没人证明 $P\ne NP$ 或 $P=NP$。说"NP-complete 问题没有多项式算法"是有条件的结论（条件是 $P\ne NP$）。
- 常见误解："NP"是"非多项式"。不是，见 [[Class NP]]。
- 一个 NPC 问题被多项式解决 ⟺ P = NP。

## Connections
- [[NP-Complete]]、[[Polynomial-Time Reduction]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.2
- Wikipedia: [P versus NP problem](https://en.wikipedia.org/wiki/P_versus_NP_problem)（Clay 千禧年大奖、100 万美元）
