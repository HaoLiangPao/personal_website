---
title: Polynomial-Time Reduction
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**从问题 A 到问题 B 的（多项式时间）归约**，记作 $A\to B$ 或 $A\le_p B$：把 A 的任意实例 $I$ 用多项式时间翻译成 B 的实例 $f(I)$，使得 $I$ 有解 ⟺ $f(I)$ 有解。这样**任何解 B 的算法都能用来解 A**。

DPV 的搜索问题版本多带一个后处理：$f$ 把实例 $I$ 映射为 $f(I)$，$h$ 把 $f(I)$ 的解 $S$ 映射回 $I$ 的解 $h(S)$；若 $f(I)$ 无解，则 $I$ 也无解。$f,h$ 都是多项式时间的。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 归约 | Reduction | $A\to B$，用 B 解 A |
| 前处理 / 后处理 | Preprocessing $f$ / Postprocessing $h$ | 实例映射 / 解映射 |
| 多一归约 | Many-one (Karp) reduction | 只调用一次 B 的算法 |
| 图灵归约 | Turing (Cook) reduction | 可以多次调用 B |
| 源问题 | Source / Known problem | 已知很难的 A |
| 目标问题 | Target problem | 要证明难的 B |

## 流程图
```mermaid
flowchart LR
    I["A 的实例 I"] -->|"f（多项式）"| FI["B 的实例 f(I)"]
    FI --> ALG["解 B 的算法"]
    ALG -->|"解 S"| H["h（多项式）"]
    H --> OUT["I 的解 h(S)"]
    ALG -->|"无解"| NO["I 无解"]
```

## 两种用法，方向相反
| 目的 | 做法 | 结论 |
| --- | --- | --- |
| **设计算法** | 已知 B 容易，把 A 归约到 B | A 容易（如把二部图匹配归约到最大流） |
| **证明困难** | 已知 A 难，把 **A 归约到 B** | B 也难（B 至少和 A 一样难） |

DPV 的口诀：**difficulty flows in the direction of the arrow, while efficient algorithms move in the opposite direction.**

## 重要性质
- **传递性**：$A\to B$ 且 $B\to C$，则 $A\to C$。实例映射是 $f_{BC}\circ f_{AB}$，解映射是 $h_{AB}\circ h_{BC}$。
- 若 $A\to B$ 且 $B\in P$，则 $A\in P$。
- 若 $A$ 是 [[NP-Hard]] 且 $A\to B$，则 $B$ 是 NP-hard。

## Gotchas
- **方向搞反是头号错误。** 证明 Vertex Cover 难，是把 Independent Set 归约**到** Vertex Cover，不是反过来。
- **$f$ 必须对 A 的所有实例都有定义**，不能只处理"有解"的实例（你不知道哪些有解）。
- **必须双向证明**：A 有解 ⟹ $f(A)$ 有解，且 $f(A)$ 有解 ⟹ A 有解。只证一边是不完整的。
- **$f$ 本身必须多项式时间。** 输出规模不能指数膨胀；输出里的数字位数也不能指数大（例如 [[3SAT to Subset Sum]] 里的数有 $n+m$ 位，是多项式位数）。
- 归约 $A\to B$ 在 A 是 B 的特殊情形时往往很平凡（如 [[3SAT]] 是 [[SAT]] 的特殊情形，所以 3SAT → SAT 是恒等映射）。有意义的方向是 SAT → 3SAT。

## Connections
- [[Proving NP-Completeness]]、[[Reduction Tree of NP-Complete Problems]]
- [[NP-Hard]]、[[NP-Complete]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.2 "Reductions, again" 与 "The two ways to use reductions"
