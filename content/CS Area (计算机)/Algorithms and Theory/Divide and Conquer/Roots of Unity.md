---
title: Roots of Unity
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Complex Roots of Unity
  - 单位根
draft: true
---
## Definition
**$n$ 次单位根（$n$-th roots of unity）**：满足 $z^n=1$ 的 $n$ 个复数。课程（DC4）用极坐标定义
$$\omega_n=(1,\tfrac{2\pi}{n})=e^{2\pi i/n},\qquad\text{$n$ 个根是 }\omega_n^0,\omega_n^1,\dots,\omega_n^{n-1}.$$
它们均匀分布在单位圆上。FFT 选它们当求值点，靠的是两个性质：**正负配对**和**平方后变成 $n/2$ 次单位根**。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 极坐标 | Polar coordinates $(r,\theta)$ | 长度 $r$、角度 $\theta$ |
| 本原单位根 | Primitive root $\omega_n$ | 它的幂恰好得到全部 $n$ 个根 |
| 正负配对 | Plus-minus property | $\omega_n^{j+n/2}=-\omega_n^j$ |
| 平方性质 | Squaring property | $(\omega_n^j)^2=\omega_{n/2}^j$ |

## 复数乘法在极坐标下
$(r_1,\theta_1)\cdot(r_2,\theta_2)=(r_1r_2,\ \theta_1+\theta_2)$：长度相乘、角度相加。所以 $\omega_n^j=(1,\tfrac{2\pi j}{n})$，乘 $\omega_n$ 就是绕原点转 $2\pi/n$。

## 四个性质（$n$ 是 2 的幂）
| 性质 | 公式 | 用在哪 |
| --- | --- | --- |
| 正负配对 | $\omega_n^{j+n/2}=-\omega_n^j$ | 一次递归同时得到 $A(x)$ 和 $A(-x)$ |
| 平方 | $(\omega_n^j)^2=\omega_{n/2}^j$，$n$ 个根的平方正好是 $n/2$ 个 $n/2$ 次根（各出现两次） | 子问题仍是"在单位根上求值" |
| 求和 | $n\ge2$ 时 $\sum_{j=0}^{n-1}\omega_n^j=0$；更一般地 $\sum_{j=0}^{n-1}\omega_n^{jk}=0$，除非 $n\mid k$ | 证明逆 FFT |
| 逆元 | $(\omega_n^j)^{-1}=\omega_n^{n-j}$，$\omega_n^{-1}=\omega_n^{n-1}$ 也是本原根 | 逆 FFT 用 $\omega_n^{-1}$ |

求和性质的证明：$\omega_n\ne1$，用几何级数 $\sum_{j=0}^{n-1}\omega_n^j=\frac{\omega_n^n-1}{\omega_n-1}=0$。

## 例子
- $n=4$：$\omega_4=i$，四个根是 $1,i,-1,-i$。正负配对：$\omega_4^{1+2}=-i=-\omega_4^1$。平方：$1,i,-1,-i$ 平方后是 $1,-1,1,-1$，正好是 2 次单位根 $\pm1$。和：$1+i-1-i=0$。
- $n=8$：$\omega_8=e^{i\pi/4}=\tfrac{\sqrt2}{2}(1+i)$，$\omega_8^2=i=\omega_4$。$\omega_8^2$ 的逆元是 $\omega_8^6$，因为 $2+6=8$。

用脚本核对过：$n=2,4,8$ 时根的和为 0；$\omega_8^2\cdot\omega_8^6=1$。

```mermaid
flowchart LR
    R8["8 个 8 次根"] -->|"平方"| R4["4 个 4 次根<br/>（各两次）"]
    R4 -->|"平方"| R2["2 个 2 次根 ±1"]
    R2 -->|"平方"| R1["1"]
```

## Gotchas
- **符号约定**：课程和 DPV 用 $\omega_n=e^{+2\pi i/n}$。`numpy.fft.fft` 用的是 $e^{-2\pi i/n}$，所以 numpy 的 `fft` 第 $j$ 个输出等于课程 FFT 的第 $(n-j)\bmod n$ 个（除第 0 个外顺序反过来）；课程的 FFT 等于 `n * numpy.fft.ifft`。用库验算时要注意（用脚本核对过）。
- 正负配对要求 $n$ **是偶数**；FFT 一路递归下去，要求 $n$ 是 2 的幂。
- 求和性质对 $n=1$ 不成立（只有一个根 1，和是 1）。

## Connections
- [[Fast Fourier Transform]]：用正负配对和平方性质做递归
- [[Inverse FFT]]：用求和性质证明 $M_n(\omega)M_n(\omega^{-1})=nI$
- [[Modular Arithmetic]]：模 $p$ 的乘法群里也有"单位根"，数论变换（NTT）是 FFT 的模运算版本（考后深化）

## Sources
- CS6515 讲课 DC4: FFT - Part 1（Review: Complex Numbers、Multiplying in Polar、Complex Roots、**Roots: Notation**：$\omega_n=(1,\tfrac{2\pi}{n})$、Key Property: Opposites、Key Property: Squares）；DC5（Quiz: Sum of Roots）
- DPV, *Algorithms*, [Ch. 2](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap2.pdf) §2.6.2（Figure 2.6 The complex roots of unity）
- NumPy 文档：[numpy.fft 的定义](https://numpy.org/doc/stable/reference/routines.fft.html)（正变换用 $e^{-2\pi i\,mk/n}$）
