---
title: Euclidean Algorithm
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Euclid's Algorithm
  - GCD
draft: false
---
## Definition
**Euclid 算法**用 **Euclid's rule** $\gcd(x,y)=\gcd(y,\ x \bmod y)$（$x\ge y>0$）递归求最大公约数，基本情形 $\gcd(x,0)=x$。对 $n$ 比特输入运行 $O(n^3)$。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 最大公约数 | GCD | 同时整除两数的最大整数 |
| Euclid 规则 | Euclid's Rule | $\gcd(x,y)=\gcd(x-y,y)=\gcd(x \bmod y, y)$ |
| 基本情形 | Base Case | $\gcd(x,0)=x$ |

## 算法
```
Euclid(x, y):        # x >= y >= 0
    if y == 0: return x
    return Euclid(y, x mod y)
```

## Examples
$\gcd(252,105)$：$(252,105)\to(105,42)\to(42,21)\to(21,0)$，答案 21。

## 为什么是 $O(n^3)$
- **引理**（DPV §1.2.3）：若 $a\ge b$，则 $a \bmod b < a/2$。所以每**两**轮，两个参数都至少减半，即至少掉一位。
- 于是最多 $O(n)$ 轮，每轮一次 $n$ 比特除法 $O(n^2)$，共 $O(n^3)$。

```mermaid
flowchart LR
    A["(x, y)"] -->|"一轮"| B["(y, x mod y)"]
    B -->|"一轮"| C["两个参数<br/>都不到原来一半"]
    C --> D["最多 2n 轮"]
```

## Gotchas
- 基本情形是 $y=0$ 返回 $x$，不是返回 1。
- 课程里的"$\gcd(x,0)=x$"是讲 base case 的一节，经常被考成判断题。
- 运行时间的 $n$ 是位数；对数值来说只需要对数轮。

## Connections
- [[Extended Euclidean Algorithm]]：同样的递归，多带回两个系数
- [[Multiplicative Inverse]]：判断逆元是否存在
- [[Running Time of Number-Theoretic Algorithms]]

## Sources
- CS6515 Ed Lessons RA1：GCD Euclid's Rule / Algorithm / Base Case / Running Time
- DPV [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.2.3，Figure 1.5
