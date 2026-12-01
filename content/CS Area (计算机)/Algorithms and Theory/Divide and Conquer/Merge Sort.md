---
title: Merge Sort
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Mergesort
  - Counting Inversions
draft: true
---
## Definition
**归并排序（Merge Sort）**：把数组切成两半，分别递归排序，再用线性时间把两个有序数组**合并（merge）**。$T(n)=2T(n/2)+O(n)=O(n\log n)$。它是课程的 D&C 黑盒之一；在合并步骤里顺便计数，可以 $O(n\log n)$ 数出**逆序对**。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 合并 | Merge | 两个有序数组合成一个，$O(n)$ |
| 逆序对 | Inversion | $i<j$ 但 $A[i]>A[j]$ |
| 稳定排序 | Stable sort | 相等元素保持原来的先后顺序 |
| 基于比较的排序 | Comparison sort | 下界 $\Omega(n\log n)$ |

## 算法
1. 若 $n\le1$，直接返回。
2. 递归排序左半 $L$ 和右半 $R$。
3. 合并：两个指针分别指向 $L$、$R$ 的开头，每次取较小的放进结果，$O(n)$。

## 例子：顺便数逆序对
$A=[2,4,1,3,5]$，切成 $[2,4]$ 和 $[1,3,5]$，两半内部都没有逆序对。合并时，每当从**右半**取一个元素，左半**还没取走的**元素都比它大，各构成一个逆序对：

| 取出 | 来自 | 左半剩下 | 新增逆序对 |
| --- | --- | --- | --- |
| 1 | 右 | $[2,4]$ | $(2,1)$、$(4,1)$ |
| 2 | 左 | $[4]$ | — |
| 3 | 右 | $[4]$ | $(4,3)$ |
| 4 | 左 | $[\,]$ | — |
| 5 | 右 | $[\,]$ | — |

总共 3 个逆序对：$(2,1)$、$(4,1)$、$(4,3)$。用脚本把归并计数和 $O(n^2)$ 暴力计数比过，结果都是 3。

```mermaid
flowchart TD
    A["[2,4,1,3,5]"] --> L["[2,4]"]
    A --> R["[1,3,5]"]
    L --> LS["排好 [2,4]"]
    R --> RS["排好 [1,3,5]"]
    LS & RS --> M["merge：O(n)<br/>[1,2,3,4,5]"]
```

## Gotchas
- 黑盒是**整个** Merge Sort；单独的 `merge` 子过程不在黑盒名单里，要用就自己说明它做什么、为什么是 $O(n)$。
- 合并时相等元素先取左边，排序才稳定；数逆序对时也要用 $\le$ 取左边，否则相等元素会被误算成逆序。
- $O(n\log n)$ 是基于比较的排序的下界（决策树论证），所以 Merge Sort 在这个模型里是最优的。

## Connections
- [[Divide and Conquer Black Boxes]]、[[Solving Recurrences]]（$a=b=2$ 的情形）
- [[Binary Search]]：排好序之后才能二分

## Sources
- CS6515 D&C 黑盒名单（Ed #148）
- DPV, *Algorithms*, [Ch. 2](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap2.pdf) §2.3 Mergesort（含 $n\log n$ 下界）
- Kleinberg & Tardos, *Algorithm Design*, §5.3 Counting Inversions
