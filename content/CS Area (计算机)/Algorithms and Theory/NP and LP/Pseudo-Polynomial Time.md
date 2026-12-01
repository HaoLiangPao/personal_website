---
title: Pseudo-Polynomial Time
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
一个算法是**伪多项式时间（pseudo-polynomial time）**的，如果它的运行时间是输入中**数值大小**的多项式，而不是输入**比特长度**的多项式。因为数值 $t$ 的二进制只要 $\log_2 t$ 位，一个 $O(t)$ 的算法对输入长度来说是指数时间。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 伪多项式 | Pseudo-polynomial | 运行时间随数值大小多项式增长 |
| 弱 NP-完全 | Weakly NP-complete | 有伪多项式算法的 NPC 问题 |
| 强 NP-完全 | Strongly NP-complete | 即使数字被多项式界住仍是 NPC |
| 一元编码 | Unary Encoding | 把数 $t$ 写成 $t$ 个 1，此时伪多项式 = 多项式 |

## 例子：Subset Sum 的 DP
[[Subset Sum]]：给正整数 $a_1,\dots,a_n$ 和目标 $t$，是否有子集和为 $t$？

令 $S[i][s]$ = 前 $i$ 个数里能否凑出和 $s$：
$$S[i][s]=S[i-1][s]\ \lor\ S[i-1][s-a_i].$$
表大小 $n\times t$，时间 $O(nt)$。

| 输入 | 比特长度 | $O(nt)$ 的步数 |
| --- | --- | --- |
| $n=100$, $t=10^3$ | 约 1,000 位 | $10^5$ |
| $n=100$, $t=10^{30}$ | 约 1,100 位 | $10^{32}$，不可行 |

两个输入的长度几乎一样，运行时间却差了 $10^{27}$ 倍。这就是"伪"。

## 为什么不和 NP-complete 矛盾
Subset Sum 是 NP-complete，但有 $O(nt)$ 算法。这不推出 P = NP，因为 $O(nt)$ 不是多项式时间。反过来，[[3SAT to Subset Sum]] 的归约生成的数有 $n+m$ 位十进制，数值是 $10^{n+m}$ 量级，对这些实例 $O(nt)$ 是指数的。

## 弱 vs 强 NP-完全
| | 弱 NP-complete | 强 NP-complete |
| --- | --- | --- |
| 数字限制为多项式大时 | 变成 P（有伪多项式算法） | 仍然 NP-complete |
| 例子 | Subset Sum、0-1 Knapsack | Bin Packing、3-Partition、TSP |
| FPTAS | 常常存在（如 Knapsack） | 不存在（除非 P = NP，对目标值有多项式上界的优化问题） |

## 数值 vs 比特长度
```mermaid
flowchart LR
    T["目标 t = 1,000,000"] --> BITS["二进制只需约 20 位<br/>输入长度 ≈ 20"]
    T --> VAL["数值 = 10^6<br/>O(nt) 要做 10^6 · n 步"]
    BITS --> G["t 每多 1 位<br/>数值翻倍，时间翻倍"]
    VAL --> G
```

## Gotchas
- 看到 DP 的时间含 $t$ 或 $W$（背包容量）这类**数值**，要想到"伪多项式"。
- 把输入数字用一元编码时伪多项式就是多项式，所以"伪多项式 vs 多项式"是编码方式的问题。
- TSP 的强 NP-完全性可从 [[Rudrata Cycle to TSP]] 看出：距离只用 1 和 2 就够了。

## Connections
- [[Subset Sum]]、[[Polynomial Time]]
- [[Approximation Algorithm]]：Knapsack 的 FPTAS 依赖伪多项式 DP
- [[Modular Exponentiation]]：朴素连乘 $O(y)$ 次是指数时间，重复平方才是多项式

## Sources
- Wikipedia: [Pseudo-polynomial time](https://en.wikipedia.org/wiki/Pseudo-polynomial_time)
- Wikipedia: [Strong NP-completeness](https://en.wikipedia.org/wiki/Strong_NP-completeness)
- DPV, *Algorithms*, [Ch. 9](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap9.pdf) §9.2.4 Knapsack
