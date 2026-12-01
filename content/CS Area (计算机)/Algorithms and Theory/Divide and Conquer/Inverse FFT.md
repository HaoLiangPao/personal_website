---
title: Inverse FFT
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - IFFT
  - Interpolation via FFT
draft: true
---
## Definition
**逆 FFT（Inverse FFT）**：已知多项式在 $n$ 个单位根上的取值，还原它的系数（插值）。关键结论是逆变换**还是一次 FFT**，只是把 $\omega_n$ 换成 $\omega_n^{-1}$，最后除以 $n$：
$$a=\tfrac1n\,\text{FFT}\big(A(\omega_n^0),\dots,A(\omega_n^{n-1});\ \omega_n^{-1}\big),\qquad\omega_n^{-1}=\omega_n^{n-1}.$$
所以插值也是 $O(n\log n)$。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 插值 | Interpolation | 点值 → 系数 |
| Vandermonde 矩阵 | Vandermonde matrix $M_n(\omega)$ | 第 $(j,k)$ 个元素是 $\omega^{jk}$ |
| 共轭 / 逆单位根 | $\omega_n^{-1}$ | 反方向转 $2\pi/n$ |

## 线性代数视角
在 $\omega^0,\dots,\omega^{n-1}$ 上求值，就是乘一个矩阵：
$$\begin{pmatrix}A(\omega^0)\\A(\omega^1)\\\vdots\\A(\omega^{n-1})\end{pmatrix}=M_n(\omega)\begin{pmatrix}a_0\\a_1\\\vdots\\a_{n-1}\end{pmatrix},\qquad M_n(\omega)_{jk}=\omega^{jk}.$$
FFT 就是用 $O(n\log n)$ 算出这个矩阵-向量乘积。插值要乘它的逆矩阵。

**引理**：$M_n(\omega_n)\,M_n(\omega_n^{-1})=nI$，所以 $M_n(\omega_n)^{-1}=\tfrac1n M_n(\omega_n^{-1})$。

证明：乘积第 $(j,k)$ 个元素是 $\sum_{l=0}^{n-1}\omega^{lj}\omega^{-lk}=\sum_{l=0}^{n-1}\omega^{l(j-k)}$。
- **对角线**（$j=k$）：每一项都是 $\omega^0=1$，和为 $n$。
- **非对角线**（$j\ne k$）：$\omega^{j-k}\ne1$ 是一个单位根，由 [[Roots of Unity]] 的求和性质，几何级数和为 0。

$M_n(\omega^{-1})$ 和 $M_n(\omega)$ 形式相同（$\omega^{-1}$ 也是本原 $n$ 次单位根），所以乘它也能用 FFT 算。

## 例子
接 [[Fast Fourier Transform]] 的例子：$A$ 在 $1,i,-1,-i$ 上的值是 $(10,\,-2-2i,\,-2,\,-2+2i)$。用 $\omega_4^{-1}=-i$ 做一次 FFT，再除以 4，得到 $(1,2,3,4)$，正是原系数。用脚本核对过；也核对了 $n=8$ 时 $M_8(\omega)M_8(\omega^{-1})=8I$。

```mermaid
flowchart LR
    V["点值 A(ω^j)"] --> F["FFT(值, ω^(−1))"]
    F --> D["每个分量 ÷ n"]
    D --> C["系数 a_0 … a_(n−1)"]
```

## Gotchas
- **两个改动缺一不可**：用 $\omega_n^{-1}$（不是 $\omega_n$）**并且**除以 $n$。只用 $\omega_n$ 再除以 $n$，得到的是顺序反过来的 $(a_0,a_{n-1},\dots,a_1)$；用了 $\omega_n^{-1}$ 却不除，得到 $n$ 倍的系数。上面的例子里分别得到 $(1,4,3,2)$ 和 $(4,8,12,16)$，用脚本跑过。
- $\omega_n^{-1}=\omega_n^{n-1}$：在单位圆上反方向转一格。一般地，$(\omega_n^j)^{-1}=\omega_n^{n-j}$。
- 非对角线为 0 用的是"$\omega^{j-k}\ne1$"，这要求 $\omega$ 是**本原**根且 $0<|j-k|<n$。

## Connections
- [[Fast Fourier Transform]]、[[Roots of Unity]]、[[Polynomial Multiplication]]
- [[Multiplicative Inverse]]：模运算里的逆元，对比复数里 $\omega^{-1}=\omega^{n-1}$

## Sources
- CS6515 讲课 DC5: FFT - Part 2（Linear Algebra View、LA View of FFT、LA for Inverse FFT、Inverse FFT via FFT、Proof of Lemma、Diagonal Entries、Off-Diagonal Entries、Back to Poly Mult.）
- DPV, *Algorithms*, [Ch. 2](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap2.pdf) §2.6.3 Interpolation（"Interpolation resolved"、"Inversion formula" 两段）
