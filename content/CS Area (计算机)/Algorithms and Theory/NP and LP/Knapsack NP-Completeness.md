---
title: Knapsack NP-Completeness
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Knapsack Search
  - Knapsack is NP-complete
draft: true
---
## Definition
DP 单元里的 0-1 背包（Knapsack）有 $O(nB)$ 的算法，但它**不是**多项式时间，因为 $B$ 的数值是输入长度的指数。课程用它说明三件事：$O(nB)$ 是[[Pseudo-Polynomial Time|伪多项式]]；**优化版**不知道在不在 NP；**search 版**在 NP 里，而且是 NP-complete（从 [[Subset Sum]] 归约过来）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 背包问题 | Knapsack | 选物品，重量不超过 $B$，价值尽量大 |
| 容量 | Capacity $B$ | 总重量上限 |
| 目标 | Goal $g$ | search 版要求的最低总价值 |
| 搜索版本 | Search Version | 找一个达到目标的解，或者输出 NO |
| 伪多项式 | Pseudo-polynomial | 对数值多项式，对位数是指数 |

## 两个版本
| 版本 | 输入 | 输出 | 在 NP 里？ |
| --- | --- | --- | --- |
| 优化版 | 重量 $w_1..w_n$、价值 $v_1..v_n$、容量 $B$ | 总重 $\le B$ 且**总价值最大**的子集 | **不知道**：给一个子集，无法在多项式时间内确认它是最优的（除非 P = NP） |
| Search 版 | 同上，再加目标 $g$ | 总重 $\le B$ 且总价值 $\ge g$ 的子集；没有就 NO | **在**：把选中的重量和价值加起来，与 $B$、$g$ 比较，$O(n\log W)$（$W$ 是数值上限） |

这和 Max IS 与 IS 的关系一样：优化版加一个目标参数，就变成可以验证的 search 版，见 [[Decision vs Search vs Optimization Problems]]。

## NP-hard：Subset Sum → Knapsack
给 Subset Sum 实例：正整数 $a_1..a_n$，目标 $t$。构造 Knapsack 实例：
$$w_i=v_i=a_i,\qquad B=g=t.$$

- **正向**：若子集 $S$ 满足 $\sum_{i\in S}a_i=t$，那么它的重量 $=t\le B$，价值 $=t\ge g$，是 Knapsack 的解。
- **反向**：若子集 $S$ 是 Knapsack 的解，则 $\sum a_i\le t$ 且 $\sum a_i\ge t$，所以恰好 $=t$，是 Subset Sum 的解。
- **NO 对应 NO**：Knapsack 黑盒返回 NO，说明不存在这样的子集，Subset Sum 也输出 NO。
- 构造和翻译回去都是 $O(n)$。

例子：$a=\{3,34,4,12,5,2\}$，$t=9$。Knapsack 的解和 Subset Sum 的解完全相同：$\{4,5\}$ 和 $\{3,4,2\}$（用枚举脚本核对过）。

```mermaid
flowchart LR
    SSS["Subset Sum<br/>a_1..a_n, t"] -->|"w_i = v_i = a_i<br/>B = g = t"| KS["Knapsack 黑盒"]
    KS -->|"返回子集 S"| OUT["S 就是 Subset Sum 的解"]
    KS -->|"NO"| NO["Subset Sum 输出 NO"]
```

所以 Knapsack（search 版）∈ NP 且 NP-hard，是 NP-complete。

## Gotchas
- **$O(nB)$ 不是多项式**：$B$ 用 $\log B$ 位表示，$nB$ 是输入长度的指数，见 [[Pseudo-Polynomial Time]]。这不和 NP-complete 矛盾。
- 判断"在不在 NP"要看**版本**：优化版的答案无法验证是最优的；只有带目标 $g$ 的 search 版在 NP 里。
- Knapsack 不在课程允许的 13 个 source problem 里（见 [[Reduction Tree of NP-Complete Problems]]），考试中要证明别的问题 NP-hard 时不能直接拿它当已知问题，用 [[Subset Sum]]。
- 课程讲的 search 版允许"价值 $\ge g$"；有的教材写成判定版（"是否存在…"），两者等价。

## Connections
- [[Subset Sum]]、[[3SAT to Subset Sum]]：Knapsack 的 NP-hard 来源
- [[Pseudo-Polynomial Time]]、[[Decision vs Search vs Optimization Problems]]
- [[Approximation Algorithm]]：Knapsack 有 FPTAS

## Sources
- CS6515 讲课 NP1: Definitions（Knapsack Complexity、Knapsack Search in NP）与 NP4: Knapsack（Knapsack is NP-complete）
- DPV, *Algorithms*, [Ch. 6](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap6.pdf) §6.4（$O(nW)$ 背包 DP）、[Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf)（search problem 的定义）
