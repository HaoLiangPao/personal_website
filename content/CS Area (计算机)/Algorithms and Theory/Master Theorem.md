---
title: Master Theorem
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 主定理
draft: false
---
## Definition
**主定理（Master Theorem）**：分治算法的递推式
$$T(n)=aT(n/b)+O(n^d),\qquad a>0,\ b>1,\ d\ge0$$
的解，取决于 $a$ 和 $b^d$ 的大小关系（等价地，$d$ 和 $\log_ba$ 的大小关系）：

| 情况 | 结果 | 谁主导 |
| --- | --- | --- |
| $d>\log_ba$（$a<b^d$） | $O(n^d)$ | 根：合并代价 |
| $d=\log_ba$（$a=b^d$） | $O(n^d\log n)$ | 每层一样多 |
| $d<\log_ba$（$a>b^d$） | $O(n^{\log_ba})$ | 叶子：子问题的数量 |

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 子问题数 | $a$ | 每次递归调用几次 |
| 缩小比例 | $b$ | 子问题规模是 $n/b$ |
| 合并代价指数 | $d$ | 本层切分与合并的工作是 $O(n^d)$ |
| 递归树 | Recursion tree | 第 $j$ 层有 $a^j$ 个规模 $n/b^j$ 的子问题 |

## 为什么是这三种情况
画递归树：第 $j$ 层有 $a^j$ 个子问题，每个规模 $n/b^j$，本层工作合计
$$a^j\cdot O\big((n/b^j)^d\big)=O(n^d)\cdot\big(\tfrac{a}{b^d}\big)^j.$$
从根到叶共 $\log_bn$ 层，总工作是公比为 $r=a/b^d$ 的几何级数：
- $r<1$：每往下一层工作变少，**第一层（根）**主导，$O(n^d)$。
- $r=1$：每层工作都是 $O(n^d)$，乘以 $\log_bn$ 层，$O(n^d\log n)$。
- $r>1$：每往下一层工作变多，**最后一层（叶子）**主导。叶子有 $a^{\log_bn}=n^{\log_ba}$ 个，$O(n^{\log_ba})$。

直觉：比较"子问题增殖得多快"（$a$）和"每个子问题的合并代价缩小得多快"（$b^d$）。谁快谁主导；一样快就每层平分，多一个 $\log n$。

```mermaid
flowchart TD
    A["T(n) = aT(n/b) + O(n^d)"] --> R["第 j 层工作 = O(n^d)·(a/b^d)^j"]
    R --> C{"比较 a 和 b^d"}
    C -->|"a < b^d"| D1["根主导：O(n^d)"]
    C -->|"a = b^d"| D2["每层相同：O(n^d log n)"]
    C -->|"a > b^d"| D3["叶子主导：O(n^(log_b a))"]
```

## 例子
| 递推式 | $a,b,d$ | 比较 | 结果 |
| --- | --- | --- | --- |
| Binary Search：$T(n/2)+O(1)$ | $1,2,0$ | $1=2^0$ | $O(\log n)$ |
| Merge Sort：$2T(n/2)+O(n)$ | $2,2,1$ | $2=2^1$ | $O(n\log n)$ |
| Karatsuba：$3T(n/2)+O(n)$ | $3,2,1$ | $3>2$ | $O(n^{\log_23})\approx O(n^{1.585})$ |
| Strassen：$7T(n/2)+O(n^2)$ | $7,2,2$ | $7>4$ | $O(n^{\log_27})\approx O(n^{2.81})$ |
| $8T(n/2)+O(n^2)$ | $8,2,2$ | $8>4$ | $O(n^3)$ |
| $3T(n/4)+O(n)$ | $3,4,1$ | $3<4$ | $O(n)$ |
| $25T(n/5)+O(n^2)$ | $25,5,2$ | $25=25$ | $O(n^2\log n)$ |

用脚本按 $T(1)=1$ 精确计算了表中后五个递推式（$n=b^6,b^9,b^{12}$），与预测阶之比都收敛到常数，阶都对。

## CS6515 的写法
课程讲课（DC3）只推导了合并代价为 $O(n)$ 的特例 $T(n)=aT(n/b)+O(n)$：$a>b$ 时 $O(n^{\log_ba})$，$a=b$ 时 $O(n\log n)$，$a<b$ 时 $O(n)$。这就是上表 $d=1$ 的情形。

## Gotchas
- **只适用于等分的子问题**。FastSelect（median of medians）的 $T(n/5)+T(7n/10)+O(n)$ 不是 $aT(n/b)$ 的形式，要看每层总规模 $\tfrac15+\tfrac7{10}=\tfrac9{10}<1$，得到 $O(n)$。
- **合并代价带 $\log$ 时不在三种情况里**。例如 $2T(n/2)+O(n\log n)$：每层工作是 $O(n\log(n/2^j))$，总和是 $O(n\log^2n)$。一般地，$a=b^d$ 且合并代价是 $n^d\log^kn$ 时结果是 $O(n^d\log^{k+1}n)$（CLRS 第 4 章的扩展情形）。用脚本核对过 $2T(n/2)+n\log n$ 的阶。
- 子问题个数 $a$ 和缩小比例 $b$ 互相独立：$2T(n/3)$ 是 2 个规模 $n/3$ 的子问题，结果 $O(n^{\log_32})\approx O(n^{0.63})$（合并代价更大时由合并主导）。
- 只有一个子问题、合并代价 $O(1)$ 时是 $O(\log n)$，不是 $O(1)$。
- 对数的底在 $O(\log n)$ 里无所谓，在**指数** $n^{\log_ba}$ 里很要紧。

## Connections
- [[Running Time of Number-Theoretic Algorithms]]：大整数乘法的复杂度决定了模幂和 RSA 的复杂度
- [[CS6515 Graduate Algorithms]]

## Sources
- DPV, *Algorithms*, [Ch. 2](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap2.pdf) §2.2 Recurrence relations（Master theorem：$T(n)=aT(\lceil n/b\rceil)+O(n^d)$，三种情况与递归树证明）
- CLRS, *Introduction to Algorithms*, 3rd ed., §4.5 The master method（含 $\log^k n$ 的扩展情形见 §4.6 与习题 4.6-2）
- CS6515 讲课 DC3: Solving Recurrences（General Recurrence）
