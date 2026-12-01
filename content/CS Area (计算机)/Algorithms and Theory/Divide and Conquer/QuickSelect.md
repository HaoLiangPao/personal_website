---
title: QuickSelect
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Selection Problem
  - Median Problem
draft: true
---
## Definition
**选择问题（Selection）**：给 $n$ 个数的无序数组 $A$ 和整数 $k$，找出第 $k$ 小的元素。$k=\lceil n/2\rceil$ 时就是**中位数（median）**。排序后取第 $k$ 个要 $O(n\log n)$。**QuickSelect** 借用 QuickSort 的划分：选一个 pivot $p$，把 $A$ 分成 $<p$、$=p$、$>p$ 三部分，**只往一边递归**。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 第 $k$ 小 | $k$-th smallest | 排序后排在第 $k$ 位的元素 |
| 中位数 | Median | $k=\lceil n/2\rceil$ |
| 枢轴 | Pivot | 用来划分数组的元素 |
| 划分 | Partition | 分成 $A_{<p}$、$A_{=p}$、$A_{>p}$ |
| 好 pivot | Good pivot | 排名在 $n/4$ 到 $3n/4$ 之间（课程定义） |

## 算法
1. 选 pivot $p$，划分成 $A_{<p}$、$A_{=p}$、$A_{>p}$，$O(n)$。
2. 若 $k\le|A_{<p}|$：在 $A_{<p}$ 里找第 $k$ 小。
3. 若 $|A_{<p}|<k\le|A_{<p}|+|A_{=p}|$：答案就是 $p$。
4. 否则：在 $A_{>p}$ 里找第 $k-|A_{<p}|-|A_{=p}|$ 小。

## pivot 决定运行时间
| pivot 质量 | 递推式 | 结果 |
| --- | --- | --- |
| 最坏（每次是最小或最大） | $T(n)=T(n-1)+O(n)$ | $O(n^2)$ |
| 刚好中位数 | $T(n)=T(n/2)+O(n)$ | $O(n)$ |
| 好 pivot（排名在 $[n/4,3n/4]$） | $T(n)\le T(3n/4)+O(n)$ | $O(n)$ |
| FastSelect 的 pivot（median of medians） | $T(n/5)+T(7n/10)+O(n)$ | $O(n)$，比好 pivot 的标准更好（Ed #846） |

好 pivot 的个数怎么数（含 $3n/4$ 不是整数时的取整、重复值），见 [[FastSelect]] 的「数好 pivot」一节。

**随机 pivot**：有一半的元素是好 pivot，所以期望 2 次就选到一个好的，期望运行时间 $O(n)$。但最坏仍是 $O(n^2)$。课程（DC2）的目标是**确定性**地找到好 pivot，这就是 [[FastSelect]]。

## 例子
$A=[7,2,9,4,1,8,3,6,5]$，找第 $k=5$ 小。选 $p=4$：$A_{<4}=[2,1,3]$，$A_{=4}=[4]$，$A_{>4}=[7,9,8,6,5]$。$k=5>3+1$，到 $A_{>4}$ 里找第 $5-4=1$ 小，得 5。排序后 $[1,\dots,9]$ 的第 5 个确实是 5。

```mermaid
flowchart TD
    A["A, k"] --> P["选 pivot p，划分 O(n)"]
    P --> L{"k 落在哪里"}
    L -->|"k ≤ |A<p|"| R1["递归 A<p, k"]
    L -->|"在 A=p 里"| R2["返回 p"]
    L -->|"k > |A<p|+|A=p|"| R3["递归 A>p, k − |A<p| − |A=p|"]
```

## Gotchas
- 往 $A_{>p}$ 递归时，$k$ 要**减去**左边和中间的大小。
- 有重复元素时要分出 $A_{=p}$，否则可能不缩小（全是同一个值时死循环）。
- 随机 QuickSelect **不是**课程的 D&C 黑盒，考试只能用确定性的 FastSelect（Ed #148）。

## Connections
- [[FastSelect]]：确定性 $O(n)$ 选择
- [[Merge Sort]]：先排序再取，$O(n\log n)$
- [[Divide and Conquer Black Boxes]]

## Sources
- CS6515 讲课 DC2: Linear-Time Median（Median Problem、QuickSort、QuickSelect、Simple Recurrence、Goal: Good Pivot、Random Pivot）
- DPV, *Algorithms*, [Ch. 2](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap2.pdf) §2.4 Medians（随机选择，好 pivot 是 25%–75% 分位）
