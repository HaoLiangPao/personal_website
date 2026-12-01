---
title: Fast Integer Multiplication
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Karatsuba
  - Fast Multiply
  - Gauss Trick
draft: true
---
## Definition
**快速整数乘法（Fast Integer Multiplication）**：两个 $n$ 位整数相乘。小学算法是 $O(n^2)$。把每个数切成高低两半，**朴素分治**要 4 次半长乘法，仍是 $O(n^2)$；用 **Gauss 的技巧**把 4 次减到 3 次，得到 $O(n^{\log_23})\approx O(n^{1.59})$（Karatsuba 算法）。它是课程允许的 D&C 黑盒之一（Fast Multiply）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 高位 / 低位 | $x_L$ / $x_R$ | 前一半位和后一半位 |
| Gauss 技巧 | Gauss's trick | 用 $(a+b)(c+d)$ 省掉一次乘法 |
| Karatsuba 算法 | Karatsuba algorithm | 3 次递归乘法的分治 |
| 位数 | $n$ bits | 复杂度按输入的位数算，不是数值 |

## 起点：复数乘法
$(a+bi)(c+di)=(ac-bd)+(bc+ad)i$ 看起来要 4 次实数乘法。Gauss 注意到
$$bc+ad=(a+b)(c+d)-ac-bd,$$
所以只需 $ac$、$bd$、$(a+b)(c+d)$ **三次**乘法。例：$(3+4i)(5+6i)$：$ac=15$，$bd=24$，$(a+b)(c+d)=63$，实部 $15-24=-9$，虚部 $63-15-24=38$，结果 $-9+38i$。

## 整数版本
$n$ 位二进制数写成 $x=x_L2^{n/2}+x_R$，$y=y_L2^{n/2}+y_R$：
$$xy=2^n\,x_Ly_L+2^{n/2}(x_Ly_R+x_Ry_L)+x_Ry_R.$$
- **朴素**：4 次乘法，$T(n)=4T(n/2)+O(n)=O(n^2)$，没有改进。
- **改进**：算 $A=x_Ly_L$，$B=x_Ry_R$，$C=(x_L+x_R)(y_L+y_R)$，中间项 $=C-A-B$：
$$xy=2^nA+2^{n/2}(C-A-B)+B,\qquad T(n)=3T(n/2)+O(n)=O(n^{\log_23}).$$
加法、减法、乘以 $2^k$（移位）都是 $O(n)$。

## 例子（十进制，便于手算）
$1234\times5678$，切成 $x_L=12,x_R=34$，$y_L=56,y_R=78$：
- $A=12\cdot56=672$，$B=34\cdot78=2652$，$C=46\cdot134=6164$，$C-A-B=2840$
- $672\cdot10^4+2840\cdot10^2+2652=7\,006\,652$ ✓

用脚本核对过这个例子，并对 200 对随机 8 位整数检查了递归实现。课程用二进制（乘 $2^{n/2}$ 是移位），十进制只是为了方便看。

```mermaid
flowchart TD
    X["x·y（n 位）"] --> A["A = x_L·y_L"]
    X --> B["B = x_R·y_R"]
    X --> C["C = (x_L+x_R)(y_L+y_R)"]
    A & B & C --> R["2^n·A + 2^(n/2)·(C−A−B) + B<br/>合并 O(n)"]
```

## Gotchas
- **切成两半后还要 4 次乘法，就没有改进**：$4T(n/2)+O(n)$ 仍是 $O(n^2)$。改进全靠把 4 降到 3。
- $x_L+x_R$ 可能有 $n/2+1$ 位，不影响渐近复杂度。
- 课程黑盒 Fast Multiply（Ed #148）的输入是两个 $n=2^k$ 位的**整数**，不接受浮点数，没有"常见修改"。位数不是 2 的幂时，可以在前面补 0（Ed #148 staff 回复）。
- 复杂度按**位数**算。乘两个数值为 $N$ 的数，$n=\log N$。
- 更快的算法存在（Schönhage–Strassen $O(n\log n\log\log n)$，Harvey–van der Hoeven 2019 的 $O(n\log n)$），课程不考，见考后深化。

## Connections
- [[Solving Recurrences]]：$3T(n/2)+O(n)$ 的求解
- [[Divide and Conquer Black Boxes]]：Fast Multiply
- [[Running Time of Number-Theoretic Algorithms]]：RSA 里的乘法成本
- [[Fast Fourier Transform]]：多项式乘法的 $O(n\log n)$ 版本，思路相同（换一种表示来减少乘法）

## Sources
- CS6515 Ed #148（Fast Multiply 的输入输出与参考实现）
- CS6515 讲课 DC1: Fast Integer Multiplication（Multiplying Complex #'s、Naive Approach、Improved Approach、Running Time）
- DPV, *Algorithms*, [Ch. 2](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap2.pdf) §2.1 Multiplication
- A. Karatsuba, Yu. Ofman, "Multiplication of many-digital numbers by automatic computers", *Doklady Akad. Nauk SSSR*, 1962
