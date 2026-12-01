---
title: Divide and Conquer Overview
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - D&C
  - 分治
draft: true
---
## Definition
**分治（Divide and Conquer, D&C）**：把问题切成几个**更小的同类子问题**，递归解决，再把结果**合并**。运行时间写成递推式 $T(n)=aT(n/b)+f(n)$，用 [[Solving Recurrences|展开]]或 [[Master Theorem]] 求解。这是 CS6515 DC1–DC5 的总览。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 分治 | Divide and Conquer | 切分 → 递归 → 合并 |
| 递推式 | Recurrence | 用更小规模的 $T$ 表示 $T(n)$ |
| 子问题数 | Branching factor $a$ | 每层递归调用几次 |
| 缩小比例 | Shrink factor $b$ | 子问题规模是 $n/b$ |
| 合并代价 | Combine cost $f(n)$ | 切分和合并本层的工作 |
| 黑盒 | Black box | 考试里可以直接调用、不用证明的已知算法 |

## 学习路线
```mermaid
flowchart LR
    R["DC3 解递推式"] --> M["DC1 快速整数乘法"]
    M --> S["DC2 线性时间选择"]
    S --> P["DC4 多项式乘法<br/>与单位根"]
    P --> F["DC5 FFT 与逆 FFT"]
```

## 一、递推式
- [[Solving Recurrences]]（DC3：展开、几何级数、课程的 General Recurrence）
- [[Master Theorem]]（一般形式 $aT(n/b)+O(n^d)$）

## 二、经典算法与考试黑盒
- [[Divide and Conquer Black Boxes]]：Binary Search、Merge Sort、FastSelect、Fast Multiply
- [[Binary Search]]、[[Merge Sort]]
- [[Fast Integer Multiplication]]（DC1，Karatsuba）
- [[QuickSelect]] → [[FastSelect]]（DC2，Median of Medians）

## 三、FFT
- [[Polynomial Multiplication]]（DC4：系数与点值、卷积）
- [[Roots of Unity]]（DC4：复数、单位根的两个关键性质）
- [[Fast Fourier Transform]]（DC5：偶奇拆分、$O(n\log n)$）
- [[Inverse FFT]]（DC5：矩阵视角、用 FFT 求逆）

## 递推式速查
| 算法 | 递推式 | 结果 |
| --- | --- | --- |
| Binary Search | $T(n/2)+O(1)$ | $O(\log n)$ |
| Merge Sort | $2T(n/2)+O(n)$ | $O(n\log n)$ |
| Karatsuba | $3T(n/2)+O(n)$ | $O(n^{\log_23})\approx O(n^{1.59})$ |
| FastSelect | $T(n/5)+T(7n/10)+O(n)$（Ed #846；讲课写 $3n/4$） | $O(n)$ |
| FFT | $2T(n/2)+O(n)$ | $O(n\log n)$ |

## Connections
- 课程入口：[[CS6515 Graduate Algorithms]]
- [[Running Time of Number-Theoretic Algorithms]]：乘法的复杂度决定模幂和 RSA 的复杂度
- [[Pseudo-Polynomial Time]]：数值大小和位数的区别，整数乘法按位数 $n$ 计

## Sources
- CS6515 讲课 DC1–DC5
- DPV, *Algorithms*, [Ch. 2 Divide-and-conquer algorithms](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap2.pdf)
