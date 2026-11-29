---
title: SAT
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Boolean Satisfiability
draft: true
---
## Definition
**SAT（布尔可满足性问题）**：给一个 CNF 布尔公式 $f$（若干子句的合取，每个子句是若干 literal 的析取），是否存在一组变量赋值使 $f$ 为真？它是第一个被证明 [[NP-Complete]] 的问题（[[Cook-Levin Theorem]]）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 变量 | Variable | 取 true / false，如 $x_1$ |
| 文字 | Literal | 变量或它的否定，如 $x_1$、$\bar x_1$ |
| 子句 | Clause | 若干 literal 的或，如 $(x_1\lor \bar x_2\lor x_3)$ |
| 合取范式 | CNF (Conjunctive Normal Form) | 子句的与 |
| 满足赋值 | Satisfying Assignment | 使所有子句为真的赋值 |
| 蕴含图 | Implication Graph | 2SAT 的图表示 |

## 输入输出
- **输入**：CNF 公式，$n$ 个变量、$m$ 个子句。
- **输出**：一个满足赋值，或 NO（不可满足）。

## 例子
$f=(x_1\lor x_2)\land(\bar x_1\lor x_3)\land(\bar x_2\lor\bar x_3)$

| $x_1$ | $x_2$ | $x_3$ | 子句1 | 子句2 | 子句3 | $f$ |
| --- | --- | --- | --- | --- | --- | --- |
| T | F | T | T | T | T | **T** |
| T | T | T | T | T | F | F |

$x_1=T,x_2=F,x_3=T$ 是满足赋值。

## 在 NP 里
证书 = 赋值；代入每个子句检查，$O(\text{公式长度})$。

## 特殊情形的复杂度
| 版本 | 复杂度 |
| --- | --- |
| SAT（任意长度子句） | NP-complete |
| [[3SAT]]（每个子句至多 3 个 literal） | NP-complete |
| **2SAT**（每个子句至多 2 个 literal） | 在 P 里，线性时间，见 [[2SAT]] |
| **Horn-SAT**（每个子句至多一个正 literal） | 在 P 里，见 [[Horn-SAT]] |

2SAT 的做法：每个子句 $(a\lor b)$ 等价于 $\bar a\to b$ 和 $\bar b\to a$，建蕴含图；公式不可满足 ⟺ 某个变量 $x$ 与 $\bar x$ 在同一个强连通分量里。完整证明见 [[2SAT]]，Horn-SAT 见 [[Horn-SAT]]。**从 2 个 literal 到 3 个 literal 是难度的断崖**，原因见 [[2SAT vs 3SAT]]。

## 公式族的难度边界
```mermaid
flowchart TD
    SAT["SAT：任意长度子句<br/>NP-complete"] --> S3["3SAT：子句至多 3 个 literal<br/>NP-complete"]
    S3 --> S2["2SAT：子句至多 2 个 literal<br/>线性时间（SCC）"]
    SAT --> H["Horn-SAT：每个子句至多一个正 literal<br/>多项式时间"]
```
子句宽度 $\le2$ 是易解的，$\ge3$ 起 NP-complete。

## Gotchas
- SAT 要求**每个**子句都为真，而不是整个公式的某一部分。
- 公式不可满足时要报告 NO；这是 NP 里"NO 实例没有短证书"的典型例子，见 [[Class NP]]。
- 实践里的 SAT solver（CDCL）对很多工业实例很高效，但最坏情形仍是指数的，这不与 NPC 矛盾。

## Connections
- [[3SAT]]、[[SAT to 3SAT]]、[[2SAT]]、[[Horn-SAT]]、[[2SAT vs 3SAT]]
- [[Reduction Tree of NP-Complete Problems]]、[[Max-SAT Approximation]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1
- Wikipedia: [2-satisfiability](https://en.wikipedia.org/wiki/2-satisfiability)
