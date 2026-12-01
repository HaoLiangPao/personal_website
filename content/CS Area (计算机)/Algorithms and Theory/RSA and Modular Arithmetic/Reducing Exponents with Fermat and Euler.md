---
title: Reducing Exponents with Fermat and Euler
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 降指数
draft: false
---
## Definition
手算 $z^k \bmod N$ 的关键技巧：**指数可以模 $\varphi(N)$**。
- $N=p$ 质数、$p\nmid z$：$z^k\equiv z^{k \bmod (p-1)} \pmod p$。
- 一般 $N$、$\gcd(z,N)=1$：$z^k\equiv z^{k \bmod \varphi(N)} \pmod N$。

原因：$k=q\cdot\varphi(N)+r$，$z^k=(z^{\varphi(N)})^q z^r\equiv z^r$。

> [!note] 这是综合稿
> 规则本身是 Fermat / Euler 定理的直接推论；"先降底数、再降指数、最后重复平方"的顺序是按课程 Ed 讨论区练习题的常见解法整理的。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 降底数 | Reduce the Base | 先把 $z$ 换成 $z \bmod N$ |
| 降指数 | Reduce the Exponent | $k$ 换成 $k \bmod \varphi(N)$ |
| 循环节 | Order / Cycle | $z^i$ 回到 1 的最小 $i$ |

## Examples
| 题 | 步骤 | 答案 |
| --- | --- | --- |
| $2^{100}\bmod13$ | 13 质数，$100\bmod12=4$，$2^4=16$ | 3 |
| $31^{58}\bmod29$ | $31\equiv2$；$58\bmod28=2$，$2^2$ | 4 |
| $5^{50}\bmod21$ | $\varphi(21)=12$，$50\bmod12=2$ | 4 |
| $4^{30}+2^{20}\bmod 11$ | $4^{30}$：$30\bmod10=0\to1$；$2^{20}$：$20\bmod10=0\to1$ | 2 |

## 手算流程
```mermaid
flowchart TD
    A["z^k mod N"] --> B["底数先取模<br/>z 换成 z mod N"]
    B --> C{"gcd(z, N) = 1 ?"}
    C -->|否| G["不能降指数<br/>直接重复平方或拆模数"]
    C -->|是| D{"N 是质数吗"}
    D -->|是| E["k 换成 k mod (p-1)"]
    D -->|否, N = pq| F["k 换成 k mod (p-1)(q-1)"]
    E --> H["剩下的小指数<br/>重复平方"]
    F --> H
```

## Gotchas
- 指数模的是 $p-1$ / $\varphi(N)$，**不是** $N$。
- 底数和 $N$ 不互质时不能用（例如 $6^{k} \bmod 9$）。
- 负底数可以先换：$z\equiv-1$ 时 $z^k\equiv\pm1$，看 $k$ 的奇偶。
- 有时小循环更快：$z^i\equiv1$ 的最小 $i$ 只要整除 $p-1$，例如 $2^{3}=8\equiv1 \pmod{7}$，所以 $2^{k}\bmod 7$ 只看 $k\bmod3$。

## Connections
- [[Fermat Little Theorem]]、[[Euler Theorem]]、[[Modular Exponentiation]]

## Sources
- CS6515 Ed 讨论区 #552 *A Mod Math Supplement to RSA*（FLT 化简示例）
- DPV [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.3
