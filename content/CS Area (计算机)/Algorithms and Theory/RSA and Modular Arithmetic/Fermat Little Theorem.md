---
title: Fermat's Little Theorem
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Fermat's Little Theorem
  - FLT
  - 费马小定理
draft: false
---
## Definition
**Fermat 小定理（Fermat's Little Theorem）**：若 $p$ 是质数，$z$ 满足 $1\le z\le p-1$（等价地 $\gcd(z,p)=1$），则
$$z^{p-1}\equiv 1 \pmod p.$$

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 费马小定理 | Fermat's Little Theorem (FLT) | $z^{p-1}\equiv1 \pmod p$ |
| 关键引理 | Key Lemma | $z\cdot S$ 是 $S$ 的一个排列 |
| 排列 | Permutation | 同一组数换了顺序 |

## Examples
$p=7,\ z=3$：$3^1..3^6 \bmod 7 = 3,2,6,4,5,1$，第 6 次方回到 1。

## 证明（课程讲法）
令 $S=\{1,2,\dots,p-1\}$，$S'=z\cdot S \bmod p$。

1. **关键引理（Key Lemma）**：$S'=S$。若 $zi\equiv zj$，两边乘 $z^{-1}$（$p$ 是质数所以存在）得 $i\equiv j$，所以 $S'$ 里的 $p-1$ 个数互不相同；又都不为 0，所以正好是 $S$。
   例：$3\cdot\{1,..,6\} \bmod 7 = \{3,6,2,5,1,4\}$，正是 $\{1..6\}$ 换了顺序。
2. **收尾（Finishing Up）**：两个集合所有元素的乘积相等：
   $$z^{p-1}(p-1)! \equiv (p-1)! \pmod p.$$
   $(p-1)!$ 与 $p$ 互质，两边乘它的逆元，得 $z^{p-1}\equiv1$。

```mermaid
flowchart LR
    A["S = 1..p-1"] --> B["每个元素乘 z"]
    B --> C["关键引理<br/>得到 S 的排列"]
    C --> D["两边连乘"]
    D --> E["消去 (p-1)!"]
    E --> F["z^(p-1) = 1 mod p"]
```

## Gotchas
- **逆命题不成立**：$z^{N-1}\equiv1$ 不能推出 $N$ 是质数（见 [[Carmichael Numbers]]、[[Fermat Primality Test]]）。
- 条件是 $p\nmid z$。$z\equiv0$ 时 $z^{p-1}\equiv0$。
- 指数是 $p-1$，不是 $p$。另一种形式 $z^p\equiv z$ 对所有 $z$ 成立。

## Connections
- [[Euler Theorem]]：模数推广到合数
- [[Reducing Exponents with Fermat and Euler]]：考试最常用的用法
- [[Fermat Primality Test]]、[[RSA Algorithm]]

## Sources
- CS6515 Ed Lessons RA2：Fermat's Little Theorem、Proof Key Lemma、Finishing Up
- DPV [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.3
