---
title: 2SAT vs 3SAT
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
为什么**每个子句 2 个 literal 是多项式时间**，**3 个 literal 就变成 NP-complete**？这篇讲清三件事：(1) 2SAT 的方法在哪里失效；(2) "难"的准确含义，3SAT/SAT 不是"不可解"，而是"没有已知多项式算法，且很可能不存在"；(3) 为什么 2-literal 子句**表达不了**3-literal 子句。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 单位传播 | Unit Propagation | 一个 literal 被设定后，强制其他 literal 的取值 |
| 分支 | Branching | 子句里有多个选择，必须"猜一个" |
| 回溯 | Backtracking | 猜错后撤销重来 |
| 多数函数 | Majority Function | 三个布尔值里取多数 |
| 指数时间假设 | Exponential Time Hypothesis (ETH) | 3SAT 没有 $2^{o(n)}$ 算法的猜想 |

## 先纠正一个说法：3SAT 不是"不可解"
- **可解**：暴力枚举 $2^n$ 种赋值，每种检查 $O(m)$。3SAT 当然能解，只是**指数时间**。
- **未知**：是否存在多项式时间算法。没人找到；若找到，则 P = NP（见 [[P vs NP]]）。
- **没有证明它不存在**。NP-complete 的意义是**条件性**的："除非 P = NP，否则没有多项式算法"。

## 1. 2SAT 的方法为什么在 3 个 literal 时失效
**2SAT**：设 $a=F$，子句 $(a\lor b)$ 立即**强制** $b=T$。每步都是被逼的，没有选择。

**3SAT**：设 $a=F$，子句 $(a\lor b\lor c)$ 只剩 $(b\lor c)$。它**不强制任何东西**：$b$ 真、$c$ 真、都真都行。出现了**分支**。

```mermaid
flowchart TD
    subgraph T2["2SAT：设 a = 假"]
        direction TB
        A1["(a ∨ b)"] -->|"强制"| B1["b = 真"]
        B1 -->|"强制"| C1["继续传播，没有选择"]
    end
    subgraph T3["3SAT：设 a = 假"]
        direction TB
        A2["(a ∨ b ∨ c)"] --> B2["剩下 (b ∨ c)"]
        B2 --> C2["b = 真"]
        B2 --> D2["c = 真"]
        C2 --> E2["每层 2 种选择<br/>最坏 2^n 个叶子"]
        D2 --> E2
    end
```

**2SAT 为什么不需要回溯**（见 [[2SAT]] 的"一个更直观的算法"）：传播无矛盾后，碰到的子句都已满足，没碰到的子句只含未赋值变量，是原公式的一部分，仍然可满足，**所以这次选择可以永久锁定**。

**3SAT 里这个论证失效**：传播后留下的 $(b\lor c)$ 是"碰到了但未满足"的子句，它依赖后面的选择；这次选择能否锁定要看后面，可能需要撤销，搜索树指数增长。

> 这是**直觉**，不是不可能性证明。它解释了为什么 2SAT 的技巧不能直接推广，但不能证明所有 3SAT 算法都慢。

## 2. 2-literal 子句**表达不了** 3-literal 子句（一个严格的结论）
**多数函数（majority）**：对三个赋值，逐个变量取多数。
- **2SAT 的解集对多数函数封闭**：若三个赋值都满足一个 2-literal 子句 $(\ell_1\lor\ell_2)$，它们的多数赋值也满足它。证明：若多数赋值让 $\ell_1,\ell_2$ 都假，则三个赋值里至少有两个让 $\ell_1$ 假，至少有两个让 $\ell_2$ 假，两个"至少两个"的集合在 3 个赋值里必有交，即至少有一个赋值让 $\ell_1,\ell_2$ 同时假，矛盾。
- **一个 3-literal 子句 $(a\lor b\lor c)$ 的解集不封闭**：取 $(1,0,0)$、$(0,1,0)$、$(0,0,1)$ 都是解，逐位多数得到 $(0,0,0)$，**不是**解。

**结论**：不管用多少 2-literal 子句、不管加多少辅助变量（辅助变量的取值也是三个赋值的一部分，多数运算照样封闭，再投影到原变量上性质不变），**都无法精确表达 $(a\lor b\lor c)$**。

这就是**为什么 SAT → 3SAT 的拆分链用到了 3 个 literal 的子句**（见 [[SAT to 3SAT]]），而到 2 个 literal 就做不到：拆分的每一步都要保留"三选一"的能力。Wikipedia 的说法：2SAT 的所有解构成一个 median graph，任意三个解的多数仍是解。

## 3. 3SAT 和 SAT 是 NP-complete 说明了什么
```mermaid
flowchart LR
    CL["Cook-Levin<br/>任意 NP 问题 ≤p SAT"] --> SAT["SAT"]
    SAT -->|"拆长子句"| S3["3SAT"]
    S3 -->|"若有多项式算法"| PNP["则 P = NP"]
    S2["2SAT 有线性算法"] -.->|"不会推出 P = NP"| X["因为 2SAT 不是 NP-hard<br/>（除非 P = NP）"]
```
- [[Cook-Levin Theorem]]：任何 NP 问题都能多项式归约到 [[SAT]]。
- [[SAT to 3SAT]]：SAT 又能归约到 3SAT。所以 3SAT 也"至少和 NP 里最难的问题一样难"。
- SAT 与 3SAT 在多项式意义下**一样难**（互相可归约），SAT 不比 3SAT 更难；它们都 [[NP-Complete]]。
- 因此：若 3SAT 有多项式算法 ⟹ P = NP。多数研究者相信 $P\ne NP$，所以相信 3SAT 没有。

## 现状：证明了什么，没证明什么
| 命题 | 状态 |
| --- | --- |
| 2SAT 有线性时间算法 | **已证明**（[[2SAT]]） |
| 3SAT 是 NP-complete | **已证明**（Cook-Levin + SAT → 3SAT） |
| 3SAT 有多项式时间算法 | **未知**，等价于 P = NP |
| 3SAT 没有多项式时间算法 | **未证明**，只是广泛相信 |
| 3SAT 有比 $2^n$ 更快的算法 | **有**，如 Schöning（1999）的随机算法 $O((4/3)^n)$，但仍是指数 |
| 3SAT 没有 $2^{o(n)}$ 算法 | 这是 **ETH 猜想**，未证明 |

## 小结对比
| | 2SAT | 3SAT |
| --- | --- | --- |
| 子句可写成 | 两条蕴含 | 一个"三选一"，不能拆成蕴含 |
| 可达性模型 | 蕴含图，SCC | 无简单图模型 |
| 赋值后 | 其余 literal 被强制 | 剩下 2 个 literal 要选 |
| 解集结构 | 对多数函数封闭 | 不封闭 |
| 复杂度 | $O(n+m)$ | NP-complete，已知算法指数 |

## Gotchas
- **"NP-complete ⟹ 不可解"是错的**：NP-complete 问题都**可解**，只是（除非 P = NP）不能多项式时间解。
- 3SAT 的难不是因为子句里 literal 多，而是因为"**至少一个**为真"这个约束无法用"一个推出一个"的形式表达。
- 实际的 SAT solver（CDCL）能解很多大实例，但最坏情形仍是指数。

## Connections
- [[2SAT]]、[[3SAT]]、[[SAT]]、[[Horn-SAT]]
- [[NP-Complete]]、[[P vs NP]]、[[Cook-Levin Theorem]]、[[SAT to 3SAT]]

## Sources
- Wikipedia: [2-satisfiability](https://en.wikipedia.org/wiki/2-satisfiability)（median graph 与多数运算封闭）
- Wikipedia: [Boolean satisfiability problem](https://en.wikipedia.org/wiki/Boolean_satisfiability_problem)（Schöning 算法 $(4/3)^n$，ETH）
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1–8.2
- "多数函数不能表达 3-literal 子句"的论证是标准的多态性（polymorphism）思路，证明按上文自己写出，未逐字对照教材
