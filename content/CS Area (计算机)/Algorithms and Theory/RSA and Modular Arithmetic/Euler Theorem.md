---
title: Euler's Theorem
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Euler's Theorem
  - Euler's Totient
  - 欧拉定理
draft: false
---
## Definition
**Euler 定理（Euler's Theorem）**：对任意 $N$ 和 $\gcd(z,N)=1$ 的 $z$，
$$z^{\varphi(N)}\equiv1\pmod N,$$
其中 **Euler 函数（Euler's totient）** $\varphi(N)=|\{x: 1\le x\le N,\ \gcd(x,N)=1\}|$。$N=p$ 是质数时 $\varphi(p)=p-1$，退化为 [[Fermat Little Theorem|Fermat 小定理]]。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 欧拉函数 | Euler's Totient $\varphi(N)$ | 与 $N$ 互质的数的个数 |
| 欧拉定理 | Euler's Theorem | $z^{\varphi(N)}\equiv1$ |

## 常用的 $\varphi$ 值
| $N$ 的形式 | $\varphi(N)$ | 例子 |
| --- | --- | --- |
| 质数 $p$ | $p-1$ | $\varphi(13)=12$ |
| $p\cdot q$（两不同质数） | $(p-1)(q-1)$ | $\varphi(21)=2\cdot6=12$ |
| $p^k$ | $p^{k-1}(p-1)$ | $\varphi(8)=4$ |

$N=pq$ 的推导：$1..pq$ 里与 $N$ 不互质的是 $p$ 的倍数（$q$ 个）和 $q$ 的倍数（$p$ 个），$pq$ 被数了两次，所以 $\varphi=pq-q-p+1=(p-1)(q-1)$。

## Examples
$N=21$：与 21 互质的数是 $1,2,4,5,8,10,11,13,16,17,19,20$，共 12 个。
求 $5^{50}\bmod21$：$\gcd(5,21)=1$，$50\bmod12=2$，所以 $5^{50}\equiv5^2=25\equiv4$。（Python 核对 `pow(5,50,21)=4`。）

## RSA 里怎么用
对 $N=pq$：若 $de\equiv1\pmod{(p-1)(q-1)}$，即 $de=1+k(p-1)(q-1)$，则
$$m^{de}=m\cdot\left(m^{(p-1)(q-1)}\right)^k\equiv m\cdot1^k=m\pmod N.$$

```mermaid
flowchart LR
    A["Euler 定理"] --> B["z^phi(N) = 1"]
    B --> C["N = pq 时<br/>phi = (p-1)(q-1)"]
    C --> D["选 d 使 de = 1 mod phi"]
    D --> E["m^(de) = m mod N"]
```

## Gotchas
- 前提 $\gcd(z,N)=1$；课程用 Euler 证明 RSA 时也带着这个前提（见 [[RSA Pitfalls]]）。
- 不知道 $p,q$ 就算不出 $\varphi(N)$——这正是 RSA 安全性的来源。
- 课程只需要 $\varphi(p)$ 和 $\varphi(pq)$，一般不需要 $\varphi$ 的一般公式。

## Connections
- [[Fermat Little Theorem]]、[[Reducing Exponents with Fermat and Euler]]、[[RSA Algorithm]]

## Sources
- CS6515 Ed Lessons RA2：Euler's Theorem、Euler's Totient Quiz、Euler's Thm. for N=pq
- DPV [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.4.2（DPV 直接用 Fermat 分别对 $p$、$q$ 证明）
