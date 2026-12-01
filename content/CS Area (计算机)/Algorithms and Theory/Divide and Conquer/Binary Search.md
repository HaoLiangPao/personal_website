---
title: Binary Search
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 二分查找
draft: true
---
## Definition
**二分查找（Binary Search）**：在**已排序**的数组里找目标值，课程版本（Ed #148）返回**第一个遇到的**匹配的下标，找不到返回 NOT FOUND，下标从 1 开始。每轮比较中间元素，丢掉不可能包含答案的一半，递推式 $T(n)=T(n/2)+O(1)$，运行时间 $O(\log n)$。它是课程的 D&C 黑盒之一；很多题是它的**变体**：找边界、找第一个满足条件的位置。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 搜索区间 | Search interval $[lo,hi]$ | 答案可能在的范围 |
| 中点 | Midpoint $m$ | $\lfloor(lo+hi)/2\rfloor$ |
| 下界 | Lower bound | 第一个 $\ge x$ 的位置 |
| 单调性 | Monotonicity | 条件从假变真后不再变回，二分的真正前提 |

## 算法
区间 $[lo,hi]$ 从整个数组开始。取 $m=\lfloor(lo+hi)/2\rfloor$：
- $A[m]=x$：找到。
- $A[m]<x$：答案只可能在右边，$lo\leftarrow m+1$。
- $A[m]>x$：答案只可能在左边，$hi\leftarrow m-1$。

区间为空时返回"不存在"。

## 例子
$A=[1,3,3,3,7,9,12]$（课程的 1-indexed，$n=7$），找 9：

| 轮 | $L$ | $R$ | $m=\lfloor(L+R)/2\rfloor$ | $A[m]$ | 动作 |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | 7 | 4 | 3 | $3<9$，$L=5$ |
| 2 | 5 | 7 | 6 | 9 | 找到，返回 6 |

找 3 时第一轮 $m=4$，$A[4]=3$ 直接返回 4，而最左的 3 在下标 2。这就是"第一个遇到的匹配不一定是最左的"。

**变体**（Ed #148 的常见修改，同一个数组）：最左的 3 在下标 2，最右的 3 在下标 4，缺失值 8 的插入位置是 6。找到 $A[m]=x$ 后**不停下**，继续往左（或往右）缩小区间，就能找到边界。以上结果用 Python `bisect` 核对过（换算成 1-indexed）。

```mermaid
flowchart TD
    S["区间 [lo, hi]"] --> M["m = ⌊(lo+hi)/2⌋"]
    M --> C{"A[m] 与 x"}
    C -->|"="| F["找到"]
    C -->|"<"| R["lo = m + 1"]
    C -->|">"| L["hi = m − 1"]
    R --> S
    L --> S
```

## Gotchas
- **前提是有序**（更一般地，是"条件对下标单调"）。无序数组不能直接二分。
- 每轮必须**严格缩小**区间，否则会死循环。写 $lo\leftarrow m$ 而不是 $m+1$ 时尤其要小心。
- 二分不只用于数组：对**答案的取值范围**二分（比如"最小的可行容量"）也是常见变体，每轮做一次可行性检查，总时间是 $O(\log(\text{范围})\times\text{检查代价})$。
- $T(n)=T(n/2)+O(1)$ 的解是 $O(\log n)$，不是 $O(1)$。

## Connections
- [[Divide and Conquer Black Boxes]]、[[Solving Recurrences]]
- [[Merge Sort]]：先排序再二分

## Sources
- CS6515 Ed #148（Binary Search 的输入、输出、参考实现和常见修改）；Ed #160 的 Binary search 变体练习题
- DPV, *Algorithms*, [Ch. 2](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap2.pdf) §2.2（binary search 作为 $T(n)=T(\lceil n/2\rceil)+O(1)$ 的例子）
