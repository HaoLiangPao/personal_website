---
title: Running Time of Number-Theoretic Algorithms
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: false
---
## Definition
数论算法的输入是**大整数**（RSA 里约 1024–4096 比特），所以运行时间按**比特数 $n$** 计，而不是按数值计。一次 $n$ 比特乘法不再是 $O(1)$，而是 $O(n^2)$（小学竖式）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 比特复杂度 | Bit Complexity | 以位数为输入规模 |
| 大整数 | Huge Integers | 超出机器字长的整数 |
| 多项式时间 | Polynomial Time | $n$ 的多项式 |

## 复杂度表
| 操作 | 时间 | 来源 |
| --- | --- | --- |
| 加 / 减 | $O(n)$ | 逐位 |
| 乘 / 除 / 取模 | $O(n^2)$ | 竖式 |
| 模幂 $x^y \bmod N$ | $O(n^3)$ | $n$ 次模乘 |
| $\gcd$ | $O(n^3)$ | $O(n)$ 轮除法 |
| 逆元 | $O(n^3)$ | 扩展 Euclid |
| 朴素模幂 | $O(n^2 2^n)$ | $y\approx2^n$ 次乘法 |

## Examples
$N$ 是 2048 比特。重复平方大约做 2048 次平方加最多 2048 次乘法；朴素连乘要做约 $2^{2048}$ 次乘法——比宇宙原子数还多得多。

## 为什么重要
- 判断"是不是多项式时间"时，问的是**位数**。数值为 $k$ 的输入只占 $\lceil\log_2 k\rceil$ 位，所以 $O(\log k)$ 是多项式、$O(k)$ 是指数。这和伪多项式时间（Pseudo-Polynomial Time）、Knapsack 的 $O(nW)$ 是同一个逻辑。
- 课程中若题目没有说明，乘法按 $O(n^2)$ 计（也可以用 [[Master Theorem|分治]] 的 Karatsuba 得到 $O(n^{1.59})$，那时模幂相应变为 $O(n^{2.59})$）。

## Connections
- [[Modular Exponentiation]]、[[Euclidean Algorithm]]、[[Extended Euclidean Algorithm]]
- [[Master Theorem]]：Karatsuba 等分治乘法的递推分析

## Sources
- CS6515 Ed Lessons RA1：Huge Integers、GCD Running Time
- DPV [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.1–1.2
