---
title: Fast Fourier Transform
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - FFT
draft: true
---
## Definition
**快速傅里叶变换（Fast Fourier Transform, FFT）**：给一个多项式的 $n$ 个系数（$n$ 是 2 的幂），在全部 $n$ 个 [[Roots of Unity|$n$ 次单位根]] $\omega_n^0,\dots,\omega_n^{n-1}$ 上求值，用分治做到 $O(n\log n)$（直接求值是 $O(n^2)$）。它是 [[Polynomial Multiplication|多项式乘法]] $O(n\log n)$ 算法的核心。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 偶次部分 | $A_{\text{even}}$ | 由 $a_0,a_2,a_4,\dots$ 组成 |
| 奇次部分 | $A_{\text{odd}}$ | 由 $a_1,a_3,a_5,\dots$ 组成 |
| 正负配对 | $\pm$ pairs | $x$ 和 $-x$ 共用 $x^2$ |
| 蝶形运算 | Butterfly | $s_j\pm\omega^jt_j$ 一步得到两个值 |

## 核心拆分
$$A(x)=A_{\text{even}}(x^2)+x\,A_{\text{odd}}(x^2),$$
其中 $A_{\text{even}}(y)=a_0+a_2y+a_4y^2+\cdots$，$A_{\text{odd}}(y)=a_1+a_3y+\cdots$，都只有 $n/2$ 个系数。于是
$$A(x)=A_{\text{even}}(x^2)+xA_{\text{odd}}(x^2),\qquad A(-x)=A_{\text{even}}(x^2)-xA_{\text{odd}}(x^2).$$
$x$ 和 $-x$ 只需要在 $x^2$ 一个点上求 $A_{\text{even}}$ 和 $A_{\text{odd}}$。选单位根当求值点时，$\omega_n^{j+n/2}=-\omega_n^j$（正负配对），而且它们的平方正好是 $n/2$ 个 $n/2$ 次单位根，所以子问题和原问题同类。

## 算法（课程版本）
`FFT(a, ω)`，输入 $n$ 个系数和 $\omega=\omega_n$：
1. 若 $n=1$，返回 $(a_0)$。
2. $(s_0,\dots,s_{n/2-1})=$ `FFT(a_even, ω²)`
3. $(t_0,\dots,t_{n/2-1})=$ `FFT(a_odd, ω²)`
4. 对 $j=0,\dots,n/2-1$：
$$r_j=s_j+\omega^jt_j,\qquad r_{j+n/2}=s_j-\omega^jt_j.$$
5. 返回 $(r_0,\dots,r_{n-1})$，其中 $r_j=A(\omega_n^j)$。

运行时间：$T(n)=2T(n/2)+O(n)=O(n\log n)$。

## 例子：$a=[1,2,3,4]$，$n=4$，$\omega=i$
- 偶：$[1,3]$，用 $\omega^2=-1$：$s=(1+3,\ 1-3)=(4,-2)$
- 奇：$[2,4]$：$t=(6,-2)$
- $j=0$：$r_0=4+6=10$，$r_2=4-6=-2$
- $j=1$：$\omega^1=i$，$r_1=-2+i(-2)=-2-2i$，$r_3=-2-i(-2)=-2+2i$

所以 $A(1),A(i),A(-1),A(-i)=10,\ -2-2i,\ -2,\ -2+2i$。直接代入：$A(i)=1+2i-3-4i=-2-2i$ ✓。用脚本核对过（手写的课程版 FFT 与直接求值一致；`numpy.fft.fft` 给出的是 $[10,-2+2i,-2,-2-2i]$，因为 numpy 用 $e^{-2\pi i/n}$，见 [[Roots of Unity]] 的 Gotchas）。

```mermaid
flowchart TD
    A["FFT([1,2,3,4], i)"] --> E["FFT([1,3], −1)<br/>s = (4, −2)"]
    A --> O["FFT([2,4], −1)<br/>t = (6, −2)"]
    E & O --> B["蝶形：r_j = s_j + i^j t_j<br/>r_(j+2) = s_j − i^j t_j"]
    B --> R["(10, −2−2i, −2, −2+2i)"]
```

## 用 FFT 做多项式乘法
两个 $d$ 次多项式 $A,B$：
1. 取 $n=$ 不小于 $2d+1$ 的最小 2 的幂，系数补 0 到 $n$ 个。
2. $\text{FFT}(a,\omega_n)$、$\text{FFT}(b,\omega_n)$：$O(n\log n)$
3. 逐点相乘 $C(\omega_n^j)=A(\omega_n^j)B(\omega_n^j)$：$O(n)$
4. [[Inverse FFT]] 还原 $C$ 的系数：$O(n\log n)$

## Gotchas
- **输出顺序**：`FFT(a, ω)` 返回的第 $j$ 个值是 $A(\omega^j)$，前一半和后一半是正负配对。
- 递归时传的是 $\omega^2$，不是 $\omega$；子问题在 $n/2$ 次单位根上求值。
- $n$ 必须是 2 的幂，不够就补 0。点数不够 $2d+1$ 时，乘积会"绕回来"（循环卷积），结果是错的。
- FFT **不在** D&C 设计题的黑盒名单里（Ed #148）；Exam 5 考的是 FFT 的 mechanics。Staff（Ed #842）建议以讲课里的 quiz 为模型，DPV 习题 2.9 里"点值表示 → 系数表示"这类步骤也适合出成选择题。
- **下标从 0 开始**：系数是 $a_0,\dots,a_{n-1}$，第 $j$ 个输出是 $A(\omega_n^j)$，$j=0,\dots,n-1$。这和其他算法的 1-indexed 不同，原因是 $d$ 次多项式有 $d+1$ 个系数、幂从 0 开始。讲课有时把点值写成 $A(x_1),\dots,A(x_n)$，比较随意（Ed #844）。
- **FFT 本身不做乘法**：它只负责表示之间的转换，多项式乘法是"FFT → 逐点相乘 → 逆 FFT"整个流程（Ed #816）。
- 偶奇拆分要求 $n$ 是偶数，所以一路取 2 的幂（Ed #816 staff 回复）。

## Connections
- [[Roots of Unity]]、[[Polynomial Multiplication]]、[[Inverse FFT]]
- [[Solving Recurrences]]：$2T(n/2)+O(n)$
- [[Divide and Conquer Overview]]

## Sources
- CS6515 Ed #816 A Supplement to FFT（Tim West，staff 补充材料）、#842（考法：以讲课 quiz 为模型）、#844（下标约定）
- CS6515 讲课 DC4: FFT - Part 1（FFT: Opposites、Splitting A(x)、Even & Odd、Recursion）与 DC5: FFT - Part 2（FFT: Pseudocode、Core、Running Time、Poly Mult. using FFT）
- DPV, *Algorithms*, [Ch. 2](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap2.pdf) §2.6.2（Figure 2.7，多项式形式的 FFT）、§2.6.4（Figure 2.9，蝶形网络）
- J. W. Cooley, J. W. Tukey, "[An algorithm for the machine calculation of complex Fourier series](https://doi.org/10.1090/S0025-5718-1965-0178586-1)", *Mathematics of Computation*, 1965
