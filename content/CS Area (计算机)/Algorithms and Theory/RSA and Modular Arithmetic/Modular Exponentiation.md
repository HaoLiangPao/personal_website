---
title: Modular Exponentiation
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Repeated Squaring
  - 模幂
  - 重复平方
draft: false
---
## Definition
**模幂（Modular Exponentiation）**：给 $n$ 比特的 $x, y, N$，求 $x^y \bmod N$。**重复平方（Repeated Squaring）**只需要 $O(\log y)=O(n)$ 次模乘，总时间 $O(n^3)$。它是 RSA 加密、解密和 Fermat 质数测试的共同底层操作。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 模幂 | Modular Exponentiation | $x^y \bmod N$ |
| 重复平方 | Repeated Squaring | 用 $x^{2^i}$ 拼出 $x^y$ |
| 朴素算法 | Naive Algorithm | 连乘 $y$ 次 |
| 比特长度 | Bit Length $n$ | 输入规模的度量 |

## 朴素做法为什么不行
连乘 $x \cdot x \cdots x$ 要 $y-1$ 次乘法，而 $y$ 最大约 $2^n$，所以是 $O(n^2 2^n)$——对输入长度是**指数**的。和 伪多项式（Pseudo-Polynomial Time） 是同一个道理：运行时间跟着数值 $y$ 走，而不是跟着位数 $n$ 走。

## 朴素 vs 重复平方：同一题 $7^5 \bmod 23$
朴素算法（课上写法）：$a_1 = x \bmod N$，$a_k = (a_{k-1}\cdot x) \bmod N$，**每轮只乘一次 $x$，立刻取模**。

| 方法 | 过程 | 乘法次数 |
| --- | --- | --- |
| 朴素 | $7 \to 7\cdot7=49\equiv\mathbf{3} \to 3\cdot7=21 \to 21\cdot7=147\equiv9 \to 9\cdot7=63\equiv17$ | 4 |
| 重复平方 | $7^2\equiv3,\ 7^4\equiv3^2=9,\ 7^5=7^4\cdot7=63\equiv17$（$5=4+1$） | 3（2 次平方 + 1 次乘） |

两者答案都是 17。第二步的 3 就是 $7^2=49$ 对 23 取模（$49-2\cdot23=3$），不是凭空来的。

| | 朴素 | 重复平方 |
| --- | --- | --- |
| 乘法次数 | $y-1$，约 $2^n$ | $\le 2\log y \approx 2n$ |
| 总时间 | $O(n^2 2^n)$ | $O(n^3)$ |
| 对 $n$ 的增长 | 指数 | 多项式 |
| 能用于 RSA 规模吗 | 不能 | 能 |

每步取模之所以合法，是因为 $(ab) \bmod N = ((a \bmod N)(b \bmod N)) \bmod N$，参见 [[Modular Arithmetic]]。

## 算法（DPV Figure 1.4 的递归写法）
$$x^y = \begin{cases}(x^{\lfloor y/2\rfloor})^2 & y \text{ 偶数}\\ x\cdot(x^{\lfloor y/2\rfloor})^2 & y \text{ 奇数}\end{cases}$$
```
ModExp(x, y, N):
    if y == 0: return 1
    z = ModExp(x, floor(y/2), N)
    if y is even: return z^2 mod N
    else:         return x * z^2 mod N
```
递归深度 = $y$ 的位数 $\le n$，每层一到两次 $n$ 比特模乘（$O(n^2)$），所以 $O(n^3)$。

## Examples
### 手算写法：按二进制位拼
求 $3^{45} \bmod 17$。$45 = 101101_2 = 32+8+4+1$。

| $i$ | $3^{2^i} \bmod 17$ | 45 的这一位 |
| --- | --- | --- |
| 1 | 3 | 1 |
| 2 | 9 | 0 |
| 4 | 13 | 1 |
| 8 | 16 | 1 |
| 16 | 1 | 0 |
| 32 | 1 | 1 |

$3^{45} \equiv 3^{32}\cdot 3^{8}\cdot 3^{4}\cdot 3^{1} \equiv 1\cdot16\cdot13\cdot3 = 624 \equiv 12 \pmod{17}$。每一行都是上一行平方再取模（如 $13^2=169\equiv 16$）。

### 递归写法的调用栈
同一题按上面的伪代码，$y$ 从下往上：$1\to3$，$2\to9$，$5\to5$，$11\to7$，$22\to15$，$45\to12$。
（两种写法都用 Python 3.13 跑过，结果与 `pow(3,45,17)=12` 一致。）

```mermaid
flowchart LR
    A["y=45 奇"] --> B["y=22 偶"] --> C["y=11 奇"] --> D["y=5 奇"] --> E["y=2 偶"] --> F["y=1 奇"] --> G["y=0 返回 1"]
```

## Gotchas
- 每一步都要**先取模**再继续，否则中间数会膨胀到 $2^n$ 量级的位数。
- 手算时先看能不能用 [[Reducing Exponents with Fermat and Euler|Fermat / Euler 降指数]]，往往比直接重复平方快得多。
- 时间是 $O(n^3)$，不是 $O(\log y)$：后者只是乘法**次数**。

## Connections
- [[RSA Algorithm]]：加解密都是一次模幂
- [[Fermat Primality Test]]：每轮一次模幂
- [[Running Time of Number-Theoretic Algorithms]]

## Sources
- CS6515 Ed Lessons RA1：Modular Exp. Naive / Fast、Mod Exp Algorithm
- DPV [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.2.2，Figure 1.4
