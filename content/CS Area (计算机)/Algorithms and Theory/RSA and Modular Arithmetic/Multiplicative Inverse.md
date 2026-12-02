---
title: Multiplicative Inverse
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Modular Inverse
  - 乘法逆元
draft: false
---
## Definition
$z$ 是 $x$ 模 $N$ 的**乘法逆元（Multiplicative Inverse）**，记作 $x^{-1} \bmod N$，如果 $x\cdot z \equiv 1 \pmod N$。模运算里没有除法，"除以 $x$" 就是"乘以 $x^{-1}$"。

**存在性**：$x^{-1} \bmod N$ 存在 $\iff \gcd(x,N)=1$。存在时在 $\{1,\dots,N-1\}$ 里**唯一**。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 乘法逆元 | Multiplicative Inverse | $xz\equiv1$ |
| 互质 | Relatively Prime | $\gcd(x,N)=1$ |
| 模除法 | Modular Division | 乘以逆元 |

## Examples
| 问题 | 结果 | 理由 |
| --- | --- | --- |
| $3^{-1} \bmod 7$ | 5 | $3\cdot5=15\equiv1$ |
| $7^{-1} \bmod 40$ | 23 | $7\cdot23=161=4\cdot40+1$ |
| $4^{-1} \bmod 6$ | 不存在 | $\gcd(4,6)=2$ |
| $2^{-1} \bmod 4$ | 不存在 | $2\cdot\{0,1,2,3\} \equiv \{0,2,0,2\}$，永远到不了 1 |

**$N$ 是质数时**，$1..N-1$ 每个数都有逆元；$N$ 是合数时，只有与 $N$ 互质的数才有。

### 课上的 $N=14$ 例子
| $x$ | $\gcd(x,14)$ | $x^{-1} \bmod 14$ |
| --- | --- | --- |
| 1 | 1 | 1 |
| 2 | 2 | 不存在 |
| 3 | 1 | 5（$3\cdot5=15\equiv1$） |
| 4 | 2 | 不存在 |
| 5 | 1 | 3 |

以 $x=2$ 为例：$2z \bmod 14$ 只能取 $\{0,2,4,6,8,10,12\}$（全是偶数，用 Python 枚举过），取不到 1。

## 为什么 gcd 必须是 1
**直觉**：$xz \bmod N = xz - kN$。若 $d=\gcd(x,N)>1$，$xz$ 和 $kN$ 都是 $d$ 的倍数，所以 $xz \bmod N$ **恒为 $d$ 的倍数**，而 1 不是 $d$ 的倍数（$d>1$），所以永远凑不出 1。上面 $N=14$、$x=2$ 时 $d=2$，结果恒为偶数，正是这个原因。

**严格写法**：
- **不存在（Non-existence）**：若 $\gcd(x,N)=d>1$，$xz-1$ 要被 $N$ 整除，因而被 $d$ 整除；但 $d\mid xz$，于是 $d\mid 1$，矛盾。
- **唯一（Unique）**：若 $xz_1\equiv xz_2\equiv1$，两边乘 $z_1$ 得 $z_1\equiv z_2$。
- **存在**：$\gcd(x,N)=1$ 时扩展 Euclid 给出 $\alpha x+\beta N=1$，于是 $\alpha$ 就是逆元。

```mermaid
flowchart TD
    A["求 x 模 N 的逆元"] --> B["Ext-Euclid(x, N)"]
    B --> C{"gcd = 1 ?"}
    C -->|是| D["系数 alpha 取模 N<br/>就是逆元"]
    C -->|否| E["逆元不存在"]
```

## Gotchas
- 选择题里**验证候选答案**（乘一下看是不是 1）通常比跑扩展 Euclid 快。
- 扩展 Euclid 给出的系数可能是负数，要加 $N$ 变回 $0..N-1$。
- RSA 里求的是 $e^{-1} \bmod (p-1)(q-1)$，模数是 $\varphi(N)$，**不是** $N$。

## Connections
- [[Extended Euclidean Algorithm]]：求逆元的算法
- [[RSA Algorithm]]：$d = e^{-1} \bmod \varphi(N)$
- [[Modular Arithmetic]]

## Sources
- CS6515 Ed Lessons RA1：Multiplicative Inverse、Inverse Existence / Unique / Non-existence
- DPV [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.2.5 Modular division
