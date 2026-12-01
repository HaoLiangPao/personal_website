---
title: Fermat Primality Test
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Primality Testing
  - 质数测试
draft: false
---
## Definition
**Fermat 质数测试**：随机选 $z\in\{1,\dots,N-1\}$，若 $z^{N-1}\not\equiv1\pmod N$，则 $N$ **一定是合数**；否则输出"可能是质数"。重复 $k$ 次独立随机 $z$，对非 Carmichael 合数的误判概率 $\le 1/2^k$；对质数永不出错（单侧错误，one-sided error）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| Fermat 证据 | Fermat Witness | $z^{N-1}\not\equiv1 \pmod N$ 的 $z$ |
| 平凡证据 | Trivial Witness | $\gcd(z,N)>1$ 的 $z$（一定是 Fermat 证据） |
| 非平凡证据 | Non-trivial Witness | $\gcd(z,N)=1$ 但仍是 Fermat 证据 |
| 伪质数 | Pseudoprime | 通过测试的合数 |
| 单侧错误 | One-sided Error | 只会把合数误判为质数 |
| 放大 | Boosting | 重复多次降低错误率 |

## Examples
$N=15$，看所有 $z=1..14$ 的 $z^{14}\bmod15$：

| 类别 | $z$ | 个数 |
| --- | --- | --- |
| 平凡证据（与 15 不互质） | 3, 5, 6, 9, 10, 12 | 6 |
| 非平凡证据 | 2, 7, 8, 13 | 4 |
| 骗过测试（$z^{14}\equiv1$） | 1, 4, 11, 14 | 4 |

与 15 互质的 8 个数里恰好一半是证据，符合下面的引理。例：$2^{14}\equiv4\not\equiv1$，所以 15 是合数。（Python 3.13 跑过。）

## 关键引理：一个非平凡证据就意味着一半
若 $N$ 有一个非平凡证据 $a$，则至少一半的 $z\in\{1..N-1\}$ 是证据。
证明思路：每个通过测试的 $b$（$b^{N-1}\equiv1$）配一个 $a\cdot b$，它不通过：$(ab)^{N-1}\equiv a^{N-1}\not\equiv1$；而 $b\mapsto ab$ 是一对一的（$a$ 有逆元）。所以失败的至少和通过的一样多。

## 算法与分析
```
IsPrime(N, k):
    pick z_1..z_k uniformly from {1..N-1}
    if z_i^(N-1) == 1 mod N for all i: return "prime"
    else: return "composite"
```
| $N$ 的真实情况 | 输出"prime"的概率 |
| --- | --- |
| 质数 | 1 |
| 合数，非 Carmichael | $\le 1/2^k$ |
| Carmichael 数 | 只有抽到平凡证据才会被识破，几乎总是误判 |

时间 $O(kn^3)$。

```mermaid
flowchart TD
    A["随机 z"] --> B{"z^(N-1) = 1 mod N ?"}
    B -->|否| C["N 一定是合数"]
    B -->|是| D{"已测够 k 次?"}
    D -->|否| A
    D -->|是| E["输出 prime<br/>错误率最多 2^-k"]
```

## 生成随机质数
质数定理（prime number theorem）：随机 $n$ 比特数是质数的概率约 $1/(n\ln2)\approx1.44/n$。所以"随机选 $n$ 比特数 → 测试 → 不是就重选"期望 $O(n)$ 次就能得到一个质数。

## Gotchas
- 测试说"合数"一定对；说"质数"可能错。不要反过来。
- $1/2^k$ 的界只对**非 Carmichael** 合数成立。
- "每个合数都至少有一个平凡证据"成立（比如它的一个质因子），但平凡证据可能极少，随机抽不到；所以要靠非平凡证据。
- 更强的 Miller–Rabin 测试能处理 Carmichael 数（DPV §1.3 方框），课程只作附录提及。

## Connections
- [[Fermat Little Theorem]]、[[Carmichael Numbers]]、[[Modular Exponentiation]]
- [[RSA Algorithm]]：生成 $p,q$

## Sources
- CS6515 Ed Lessons RA2：Random Primes、Primality Fermat's Test、Trivial / Non-Trivial Witness、Many Witnesses、Simple Primality Alg.、Analysis、Boosting Success
- DPV [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.3，Figures 1.7–1.8，§1.3.1
