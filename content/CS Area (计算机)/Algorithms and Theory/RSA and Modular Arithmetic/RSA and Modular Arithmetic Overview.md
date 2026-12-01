---
title: RSA and Modular Arithmetic Overview
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: false
---
## Definition
这是 CS6515 **Randomized Algorithms** 单元里 RA1（Modular Arithmetic）和 RA2（RSA）两课的原子笔记总览。主线只有一条：**RSA 加密和解密都是模幂（modular exponentiation），而解密指数 $d$ 是 $e$ 关于 $(p-1)(q-1)$ 的乘法逆元；它为什么能还原明文，由 Fermat / Euler 定理保证。** 质数测试负责生成 $p,q$。

> [!note] 这是综合稿
> 结构按课程 Ed Lessons RA1 / RA2 的章节顺序整理，数学内容对照 DPV 第 1 章核对。RA3（Bloom Filters）本学期不在考试范围内（课程 Ed 讨论区助教说明，2026-11），这里不收。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 模运算 | Modular Arithmetic | 只关心除以 $N$ 的余数的算术 |
| 模幂 | Modular Exponentiation | 计算 $x^y \bmod N$ |
| 乘法逆元 | Multiplicative Inverse | $x \cdot z \equiv 1 \pmod N$ 的 $z$ |
| 最大公约数 | Greatest Common Divisor (GCD) | 同时整除两数的最大整数 |
| 互质 | Relatively Prime / Coprime | $\gcd(x,N)=1$ |
| 欧拉函数 | Euler's Totient $\varphi(N)$ | $1..N$ 中与 $N$ 互质的个数 |
| 公钥 / 私钥 | Public Key / Private Key | $(N,e)$ / $d$ |
| 质数测试 | Primality Testing | 判断 $N$ 是否为质数 |

## 学习路线
```mermaid
flowchart LR
    A["模运算基础"] --> B["模幂<br/>重复平方"]
    A --> C["GCD<br/>Euclid"]
    C --> D["扩展 Euclid<br/>求逆元"]
    B --> E["Fermat 小定理"]
    E --> F["Euler 定理"]
    D --> G["RSA"]
    F --> G
    E --> H["Fermat 质数测试"]
    H --> G
```

## 一、模运算工具
- [[Modular Arithmetic]]
- [[Modular Exponentiation]]
- [[Multiplicative Inverse]]
- [[Euclidean Algorithm]]
- [[Extended Euclidean Algorithm]]
- [[Running Time of Number-Theoretic Algorithms]]

## 二、定理
- [[Fermat Little Theorem]]
- [[Euler Theorem]]
- [[Reducing Exponents with Fermat and Euler]]

## 三、RSA
- [[RSA Algorithm]]
- [[RSA Pitfalls]]

## 四、生成质数
- [[Fermat Primality Test]]
- [[Carmichael Numbers]]

## 一张表记住复杂度
$n$ 是输入的**比特数**。

| 操作 | 时间 | 笔记 |
| --- | --- | --- |
| 模加法 | $O(n)$ | [[Modular Arithmetic]] |
| 模乘法 | $O(n^2)$ | [[Modular Arithmetic]] |
| 模幂（重复平方） | $O(n^3)$ | [[Modular Exponentiation]] |
| GCD（Euclid） | $O(n^3)$ | [[Euclidean Algorithm]] |
| 求逆元（扩展 Euclid） | $O(n^3)$ | [[Extended Euclidean Algorithm]] |
| Fermat 测试 $k$ 轮 | $O(kn^3)$ | [[Fermat Primality Test]] |

## Connections
- [[CS6515 Graduate Algorithms]]：课程总页
- 互动复习：<a href="interactive/cs6515/rsa-modular-arithmetic.html" target="_blank" rel="noopener" data-router-ignore data-standalone>RSA &amp; Modular Arithmetic Review</a>（手算模幂、逆元、完整 RSA）
- [[Running Time of Number-Theoretic Algorithms]]：为什么模幂朴素算法是指数时间（与伪多项式时间同理）
- [[Master Theorem]]：分治与快速整数乘法

## Sources
- CS6515 Ed Lessons：RA1 Modular Arithmetic，RA2 RSA
- DPV, *Algorithms*, [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.2–1.4
