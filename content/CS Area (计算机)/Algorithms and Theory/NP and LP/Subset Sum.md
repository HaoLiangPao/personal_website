---
title: Subset Sum
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - SSS
draft: true
---
## Definition
**Subset Sum（子集和）**：给 $n$ 个正整数 $a_1,\dots,a_n$ 和目标 $t$，是否存在一个子集，其和**恰好**等于 $t$？[[NP-Complete]]，但有 $O(nt)$ 的[[Pseudo-Polynomial Time|伪多项式]] DP，所以是**弱** NP-complete。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 子集和 | Subset Sum (SSS) | 找子集使和 = $t$ |
| 背包 | Knapsack | 带价值和重量，Subset Sum 的推广 |
| 伪多项式 | Pseudo-polynomial | 时间随数值多项式增长 |

## 输入输出
- **输入**：正整数 $a_1,\dots,a_n$，目标 $t$。
- **输出**：下标子集 $I$ 使 $\sum_{i\in I}a_i=t$；没有就 NO。

## 例子
$a=\{3,34,4,12,5,2\}$，$t=9$。$\{4,5\}$ 的和是 9。DP 表 $S[i][s]$ 从 $S[0][0]=\text{true}$ 开始，逐个数字更新：
$$S[i][s]=S[i-1][s]\lor S[i-1][s-a_i]\quad(s\ge a_i).$$
时间 $O(nt)$，空间 $O(nt)$（可压缩为 $O(t)$）。

## 在 NP 里
证书是下标子集；做加法并和 $t$ 比较。注意数字本身有 $\log$ 位，加法是多项式的。

## NP-hard 来源
- 经 DPV 的路径：[[Zero-One Equations|ZOE]] → Subset Sum，把 0/1 列当作 $n+1$ 进制数。
- 课程里的路径：[[3SAT to Subset Sum]]，用十进制数位。

## DP 的转移
```mermaid
flowchart LR
    P["S[i-1][s]<br/>不用 a_i 凑出 s"] --> N["S[i][s]"]
    Q["S[i-1][s - a_i]<br/>用 a_i，其余凑出 s - a_i"] --> N
```
$S[i][s]$ 为真，当且仅当"不用第 $i$ 个数"或"用第 $i$ 个数"其中一种可以凑出 $s$。

## Gotchas
- **有 $O(nt)$ 算法与 NP-complete 并不矛盾**：$t$ 的数值是输入长度的指数。见 [[Pseudo-Polynomial Time]]。
- Subset Sum 不是 Knapsack：Knapsack 带价值，求最大价值；SSS 只问能否恰好凑出。Knapsack 不在课程 13 个 source problem 里，但思路很像。
- 数字必须是**正**整数（含 0 或负数的版本是另一个问题）。

## Connections
- [[3SAT to Subset Sum]]、[[Zero-One Equations]]、[[Integer Linear Programming]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1 与 §8.3（ZOE → Subset Sum）
- Wikipedia: [Pseudo-polynomial time](https://en.wikipedia.org/wiki/Pseudo-polynomial_time)
