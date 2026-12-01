---
title: Modular Arithmetic
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 模运算
  - Congruence
draft: false
---
## Definition
**模运算（Modular Arithmetic）**：$x \bmod N$ 是 $x$ 除以 $N$ 的余数。$x \equiv y \pmod N$（读作 "x is congruent to y mod N"）的意思是 $N$ 整除 $x-y$。它把所有整数分成 $N$ 个**等价类（equivalence classes / congruence classes）**，每类用 $0,\dots,N-1$ 中的一个数代表。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 同余 | Congruence $\equiv$ | $N \mid (x-y)$ |
| 模数 | Modulus | $N$，必须是正整数 |
| 等价类 | Equivalence / Congruence Class | 模 $N$ 下彼此同余的一组整数 |
| 规范代表 | Canonical Representative | 等价类里落在 $0..N-1$ 的那个数 |

## Examples
模 3 有三个等价类：
| 代表 | 等价类 |
| --- | --- |
| 0 | $\dots,-6,-3,0,3,6,\dots$ |
| 1 | $\dots,-5,-2,1,4,7,\dots$ |
| 2 | $\dots,-4,-1,2,5,8,\dots$ |

所以 $-1 \equiv 2 \pmod 3$，$8 \equiv 2 \pmod 3$；$15 \equiv 25 \equiv -5 \pmod{10}$ 都成立，同余不要求一边是另一边的余数。

## 什么可以做、什么不能做
**基本事实（Basic Fact）**：若 $x \equiv y$ 且 $a \equiv b \pmod N$，则
$$x+a \equiv y+b,\qquad x\cdot a \equiv y\cdot b \pmod N.$$
所以加、减、乘、整数次幂都可以**先取模再算**，结果不变。

```mermaid
flowchart TD
    Q["想对同余式做某个运算"] --> A{"是加减乘<br/>或正整数次幂吗"}
    A -->|是| OK["两边同时做<br/>随时可以先取模"]
    A -->|否, 是除法| INV{"除数与 N 互质吗"}
    INV -->|是| MUL["改成乘以逆元"]
    INV -->|否| NO["无解或不唯一<br/>不能直接除"]
```

| 运算 | 能否直接做 | 说明 |
| --- | --- | --- |
| 加 / 减 / 乘 | 可以 | 两边同时做 |
| 正整数次幂 | 可以 | 指数**不能**随便模 $N$，见 [[Reducing Exponents with Fermat and Euler]] |
| 除法 | 不行 | 改成乘 [[Multiplicative Inverse|逆元]]，逆元可能不存在 |
| 分数 / 小数 / 开方 | 不行 | 模运算只在整数上定义 |
| 混用不同模数 | 不行 | $\bmod 5$ 的式子不能和 $\bmod 7$ 的直接合并 |

## Gotchas
- 填空 / 选择题的答案要写成 $0..N-1$ 里的代表；算出负数要加 $N$。
- $x^{a^b}$ 是 $x^{(a^b)}$，不是 $(x^a)^b = x^{ab}$。
- 指数不是在模 $N$ 下运算的：$2^{10} \bmod 7 \ne 2^{10 \bmod 7} \bmod 7$（$2^{10}\bmod 7 = 2$，$2^3 \bmod 7 = 1$）。指数要模的是 $p-1$ 或 $\varphi(N)$。

## Connections
- [[Modular Exponentiation]]、[[Multiplicative Inverse]]
- [[RSA and Modular Arithmetic Overview]]

## Sources
- CS6515 Ed Lessons RA1：Huge Integers、Modular Arithmetic、Example Mod 3、Basic Fact
- CS6515 Ed 讨论区 #552 *A Mod Math Supplement to RSA*（助教补充材料，2026-10）
- DPV [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.2
