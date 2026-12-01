---
title: Extended Euclidean Algorithm
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Ext-Euclid
  - EGCD
  - 扩展欧几里得
draft: false
---
## Definition
**扩展 Euclid 算法（Extended Euclid）**：输入 $x\ge y\ge0$，输出 $(d,\alpha,\beta)$，满足 $d=\gcd(x,y)=\alpha x+\beta y$。当 $d=1$ 时，$\beta$ 就是 $y^{-1} \bmod x$（$\alpha$ 就是 $x^{-1}\bmod y$）。时间 $O(n^3)$。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 扩展 Euclid | Extended Euclid | 带系数的 GCD |
| Bézout 系数 | Bézout Coefficients | $\alpha,\beta$ |
| 逆元 | Inverse | $d=1$ 时由系数得到 |

## 算法
```
Ext-Euclid(x, y):            # x >= y >= 0
    if y == 0: return (x, 1, 0)
    (d, a', b') = Ext-Euclid(y, x mod y)
    return (d, b', a' - floor(x/y) * b')
```
返回值那一行来自：$d = a'y + b'(x \bmod y) = a'y + b'(x-\lfloor x/y\rfloor y) = b'x + (a'-\lfloor x/y\rfloor b')y$。

## Examples
求 $7^{-1} \bmod 40$：调用 Ext-Euclid(40, 7)。**先往下递归，再从下往上回代**：

| 调用 | $\lfloor x/y \rfloor$ | 返回 $(d,\alpha,\beta)$ |
| --- | --- | --- |
| (1, 0) | – | (1, 1, 0) |
| (2, 1) | 2 | (1, 0, 1) |
| (5, 2) | 2 | (1, 1, −2) |
| (7, 5) | 1 | (1, −2, 3) |
| (40, 7) | 5 | (1, 3, −17) |

验证：$3\cdot40 + (-17)\cdot7 = 120-119 = 1$。所以 $7^{-1}\equiv -17 \equiv 23 \pmod{40}$。（Python 3.13 跑过，`pow(7,-1,40)=23`。）

```mermaid
sequenceDiagram
    participant A as "Ext(40,7)"
    participant B as "Ext(7,5)"
    participant C as "Ext(5,2)"
    participant D as "Ext(2,1)"
    participant E as "Ext(1,0)"
    A->>B: 40 mod 7 = 5
    B->>C: 7 mod 5 = 2
    C->>D: 5 mod 2 = 1
    D->>E: 2 mod 1 = 0
    E-->>D: (1, 1, 0)
    D-->>C: (1, 0, 1)
    C-->>B: (1, 1, -2)
    B-->>A: (1, -2, 3)
```
最后一步在 A 里算出 $(1, 3, -2-5\cdot3) = (1,3,-17)$。

## Gotchas
- **参数顺序**：调用 Ext-Euclid($N$, $x$) 时，逆元是返回的**第三个**分量 $\beta$；调用 Ext-Euclid($x$, $N$) 时是第二个。手算时最容易在这里拿错。
- 系数常为负数，最后要加模数。
- 回代公式里是 $\lfloor x/y \rfloor$，用的是**这一层**的 $x,y$。
- 选择题里可以直接把选项乘回去验证，不必跑完整算法。

## Connections
- [[Euclidean Algorithm]]、[[Multiplicative Inverse]]
- [[RSA Algorithm]]：用它从 $e$ 算 $d$

## Sources
- CS6515 Ed Lessons RA1：Computing Inverses、Inverses Ext. Euclid Alg.
- DPV [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.2.4，Figure 1.6
