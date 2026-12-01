---
title: Solving Recurrences
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Recurrence Relations
  - 解递推式
draft: true
---
## Definition
**解递推式（Solving Recurrences）**：把分治算法的运行时间 $T(n)=aT(n/b)+O(n)$ 化成封闭形式。课程（DC3）的方法是**展开（unroll）**：一层层代入，得到一个**几何级数**，再看级数的公比 $a/b$ 是大于、等于还是小于 1。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 展开 | Expanding / Unrolling | 反复代入递推式，写出每一层的工作量 |
| 几何级数 | Geometric Series | $1+r+r^2+\cdots+r^k$ |
| 公比 | Ratio $r$ | 相邻两层工作量之比 |
| 递归树 | Recursion Tree | 每个节点是一次调用，节点上标本层工作 |

## 课程的 General Recurrence
设常数 $a>0$，$b>1$，$T(n)=aT(n/b)+cn$。展开 $\log_bn$ 层：
$$T(n)=cn\Big(1+\tfrac ab+\big(\tfrac ab\big)^2+\cdots+\big(\tfrac ab\big)^{\log_bn-1}\Big)+a^{\log_bn}\,T(1).$$

| 情况 | 几何级数由谁主导 | 结果 |
| --- | --- | --- |
| $a>b$ | 最后一项（叶子） | $O(n^{\log_ba})$ |
| $a=b$ | 每项都是 1，共 $\log_bn$ 项 | $O(n\log n)$ |
| $a<b$ | 第一项（根） | $O(n)$ |

$a>b$ 时，最后一项是 $cn(a/b)^{\log_bn}=c\,a^{\log_bn}=c\,n^{\log_ba}$，用到恒等式 $a^{\log_bn}=n^{\log_ba}$。

## 几何级数的规则
$r\ne1$ 时 $\sum_{j=0}^{k}r^j=\frac{r^{k+1}-1}{r-1}$，所以在大 O 下：
- $r<1$：和 $=O(1)$，由**第一项**主导。
- $r=1$：和 $=k+1$。
- $r>1$：和 $=O(r^k)$，由**最后一项**主导。

## 例子
- **Karatsuba**：$T(n)=3T(n/2)+O(n)$，$a=3>b=2$，所以 $O(n^{\log_23})\approx O(n^{1.585})$。
- **Merge Sort**：$2T(n/2)+O(n)$，$a=b$，$O(n\log n)$。
- **线性合并、一个子问题**：$T(n/2)+O(n)$，$a<b$，$O(n)$。
- **朴素乘法**：$4T(n/2)+O(n)$，$O(n^{\log_24})=O(n^2)$。

用脚本按 $n=2^{10},2^{15},2^{20}$ 算了这四个递推式的精确值（$T(1)=1$），与预测阶的比值分别收敛到约 3、1（$n\log n$ 的比值从 1.10 降到 1.05）、2、2，阶都对。

```mermaid
flowchart TD
    A["T(n) = aT(n/b) + cn"] --> B["展开：第 j 层工作 = cn·(a/b)^j"]
    B --> C{"公比 a/b"}
    C -->|"> 1"| D["叶子主导<br/>O(n^(log_b a))"]
    C -->|"= 1"| E["每层一样<br/>O(n log n)"]
    C -->|"< 1"| F["根主导<br/>O(n)"]
```

## 两个子问题大小不同时
FastSelect 的 $T(n)=T(n/5)+T(7n/10)+O(n)$（Ed #846 的写法；讲课写 $T(3n/4)$）不符合 $aT(n/b)$ 的形式，不能用上表。看**每层总规模**：$\tfrac15+\tfrac7{10}=0.9<1$，每层工作按 0.9 缩小，几何级数由第一层主导，$T(n)\le10cn=O(n)$。用讲课的 $3n/4$，比例和是 $0.95$，结论相同。见 [[FastSelect]]。

## Gotchas
- 课程的 General Recurrence 只讲**合并代价 $O(n)$** 的情形；合并代价是 $O(n^d)$ 时用 [[Master Theorem]]，比较 $a$ 和 $b^d$。
- $a^{\log_bn}=n^{\log_ba}$ 是展开法的关键恒等式，两边取 $\log_b$ 就能验证。
- 对数的底在大 O 里不重要（$\log_2n$ 和 $\log_bn$ 差常数倍），但**指数里的底很重要**：$n^{\log_23}\ne n^{\log_33}$。
- 只有一个递归调用、合并代价 $O(1)$ 时（Binary Search），$T(n)=O(\log n)$，不是 $O(1)$。

## Connections
- [[Master Theorem]]、[[Divide and Conquer Overview]]
- [[Fast Integer Multiplication]]、[[Merge Sort]]、[[FastSelect]]

## Sources
- CS6515 讲课 DC3: Solving Recurrences（Expanding out、Geometric Series、General Recurrence：$T(n)=aT(n/b)+O(n)$，$a>0,b>1$）
- DPV, *Algorithms*, [Ch. 2](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap2.pdf) §2.2 Recurrence relations
