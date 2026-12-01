---
title: RSA Algorithm
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - RSA
draft: false
---
## Definition
**RSA** 是公钥加密（public-key cryptography）协议：Bob 选两个大质数 $p,q$，公开 $(N,e)$，保留 $d$。任何人用 $c=m^e\bmod N$ 加密，只有 Bob 能用 $m=c^d\bmod N$ 解密。安全性基于"已知 $N$ 很难分解出 $p,q$"。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 公钥 | Public Key | $(N,e)$ |
| 私钥 | Private Key | $d$ |
| 加密指数 | Encryption Exponent $e$ | 与 $(p-1)(q-1)$ 互质 |
| 解密指数 | Decryption Exponent $d$ | $e^{-1}\bmod(p-1)(q-1)$ |
| 明文 / 密文 | Plaintext $m$ / Ciphertext $c$ | $0\le m<N$ |
| 分解 | Factoring | 由 $N$ 求 $p,q$ |

## 协议
| 步骤 | 谁 | 做什么 | 用到的工具 |
| --- | --- | --- | --- |
| 1 | Bob | 随机选 $n$ 比特质数 $p,q$，$N=pq$ | [[Fermat Primality Test]] |
| 2 | Bob | 选 $e$ 使 $\gcd(e,(p-1)(q-1))=1$ | [[Euclidean Algorithm]] |
| 3 | Bob | $d=e^{-1}\bmod(p-1)(q-1)$ | [[Extended Euclidean Algorithm]] |
| 4 | Bob | 公布 $(N,e)$，保留 $d$ | |
| 5 | Alice | $c=m^e\bmod N$ | [[Modular Exponentiation]] |
| 6 | Bob | $m=c^d\bmod N$ | [[Modular Exponentiation]] |

```mermaid
sequenceDiagram
    participant B as Bob
    participant A as Alice
    participant E as Eve
    B->>B: 选 p, q, 算 N 和 phi
    B->>B: 选 e, 算 d
    B->>A: 公钥 (N, e)
    B-->>E: Eve 也看得到 (N, e)
    A->>B: c = m^e mod N
    A-->>E: Eve 也看得到 c
    B->>B: m = c^d mod N
```

## Examples
$p=7,\ q=11$（DPV 练习 1.28 用的也是这组质数）：
1. $N=77$，$\varphi=(7-1)(11-1)=60$。
2. 最小可用的 $e$：$e=2,3,4,5,6$ 都和 60 有公因子，$e=7$ 可用。
3. $d=7^{-1}\bmod60=43$，验证 $7\cdot43=301=5\cdot60+1$。
4. 加密 $m=2$：$c=2^7=128\equiv51 \pmod{77}$。
5. 解密：$51^{43}\bmod77=2$。

用 Python 3.13 对 $m=0..76$ 全部做了加密再解密，全部还原（包括与 77 不互质的 $m$，如 14）。

## 为什么能解密
$ed=1+k(p-1)(q-1)$。若 $\gcd(m,N)=1$，由 [[Euler Theorem]]：$m^{ed}=m\cdot(m^{(p-1)(q-1)})^k\equiv m$。
DPV 的证明更强：分别模 $p$、模 $q$ 用 Fermat，说明 $m^{ed}-m$ 同时被 $p$ 和 $q$ 整除，因此对所有 $0\le m<N$ 都成立。

## 为什么安全（课程假设）
- Eve 知道 $(N,e,c)$。要解密就要 $d$，要 $d$ 就要 $\varphi(N)$，要 $\varphi(N)$ 就要分解 $N$。
- 一般认为分解大整数没有多项式时间算法（未被证明）。

## Gotchas
- $d$ 是模 $\varphi(N)=(p-1)(q-1)$ 求逆，不是模 $N$。最常见的计算错误。
- $e$ 必须与 $(p-1)(q-1)$ 互质，否则 $d$ 不存在；题目给的 $e,d$ 也要先检查 $ed\equiv1$。
- 解密的模数是 $N$，不是 $\varphi(N)$。
- 实际中 $e$ 常取 3 或 65537 这类小数，加密快；但小 $e$ 有 [[RSA Pitfalls|陷阱]]。

## Connections
- [[RSA Pitfalls]]、[[Euler Theorem]]、[[Fermat Little Theorem]]
- [[RSA and Modular Arithmetic Overview]]

## Sources
- CS6515 Ed Lessons RA2：RSA Alg. Idea、Crypto Setting、RSA Protocol Keys / Encrypting、Recap of RSA
- DPV [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.4.2，Figure 1.9
