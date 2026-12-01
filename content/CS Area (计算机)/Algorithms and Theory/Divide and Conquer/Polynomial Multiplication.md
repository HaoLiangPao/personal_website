---
title: Polynomial Multiplication
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Convolution
  - 卷积
draft: true
---
## Definition
**多项式乘法（Polynomial Multiplication）**：给两个多项式的系数 $a=(a_0,\dots,a_{n-1})$、$b=(b_0,\dots,b_{n-1})$，求乘积 $C(x)=A(x)B(x)$ 的系数
$$c_k=\sum_{j=0}^{k}a_jb_{k-j},\qquad k=0,\dots,2n-2.$$
这个运算也叫向量 $a$ 和 $b$ 的**卷积（convolution）** $c=a*b$。直接算是 $O(n^2)$；换成**点值表示**后只要 $O(n)$ 次乘法，而两种表示之间的转换用 [[Fast Fourier Transform|FFT]] 做到 $O(n\log n)$。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 系数表示 | Coefficient representation | $(a_0,\dots,a_{d})$ |
| 点值表示 | Value representation | $d+1$ 个点上的取值 $A(x_0),\dots,A(x_d)$ |
| 求值 | Evaluation | 系数 → 点值 |
| 插值 | Interpolation | 点值 → 系数 |
| 卷积 | Convolution | $c_k=\sum_ja_jb_{k-j}$ |

## 两种表示
- 一个 $d$ 次多项式由任意 $d+1$ 个**不同**点上的取值唯一确定（Vandermonde 矩阵可逆）。
- 点值表示下相乘很容易：$C(x_i)=A(x_i)B(x_i)$，$O(n)$ 次乘法。
- 但乘积是 $2d$ 次，所以要在 **$2d+1$ 个点**上取值，否则无法唯一还原 $C$。

## 例子
$A(x)=1+2x+3x^2$，$B(x)=2+x$。
- 直接卷积：$c_0=1\cdot2=2$，$c_1=1\cdot1+2\cdot2=5$，$c_2=2\cdot1+3\cdot2=8$，$c_3=3\cdot1=3$。所以 $C(x)=2+5x+8x^2+3x^3$。
- 乘积是 3 次，需要 4 个点。用 FFT 在 4 次单位根 $1,i,-1,-i$ 上求值、逐点相乘、再逆变换，得到同样的系数 $[2,5,8,3]$。用脚本（手写的课程版 FFT）和 `numpy.polymul` 都核对过。

```mermaid
flowchart LR
    AC["a, b 系数"] -->|"FFT 求值<br/>O(n log n)"| AV["A(ω^j), B(ω^j)"]
    AV -->|"逐点相乘<br/>O(n)"| CV["C(ω^j)"]
    CV -->|"逆 FFT 插值<br/>O(n log n)"| CC["c 系数"]
    AC -.->|"直接卷积 O(n²)"| CC
```

## 卷积的应用
- 信号处理：用一个权重窗口和信号做卷积，就是平滑（例如 Gaussian 滤波）。
- 大整数乘法：数字的每一位当作系数，相乘就是卷积再进位。
- 计数：$c_k$ 数的是"两个数之和等于 $k$"的组合数。

## Gotchas
- **点数要够**：两个 $d$ 次多项式的乘积是 $2d$ 次，需要 $2d+1$ 个点。FFT 还要求点数是 2 的幂，所以取 $n=$ 不小于 $2d+1$ 的最小 2 的幂，系数不够的补 0（padding）。
- 求值点不能随便选：选**单位根**，才能用正负配对的递归把求值降到 $O(n\log n)$，见 [[Roots of Unity]]。
- 两种表示的转换（求值、插值）才是瓶颈；相乘本身是 $O(n)$。
- 这里的 $n$ 是**传给 FFT 的输入大小**（补 0 之后的 2 的幂）。题目里 $n$ 另有含义时，单位根、缩放因子 $1/n$ 和 $O(n\log n)$ 里的 $n$ 都要换成这个大小（Ed #816）。

## Connections
- [[Fast Fourier Transform]]、[[Inverse FFT]]、[[Roots of Unity]]
- [[Fast Integer Multiplication]]：同样是"乘法太贵，换个表示减少乘法"

## Sources
- CS6515 讲课 DC4: FFT - Part 1（Polynomial Multiplication、Quiz: PM: Example、PM: General Problem、Convolution Applications、Polynomials Basics、MP: Values）
- DPV, *Algorithms*, [Ch. 2](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap2.pdf) §2.6.1 An alternative representation of polynomials
