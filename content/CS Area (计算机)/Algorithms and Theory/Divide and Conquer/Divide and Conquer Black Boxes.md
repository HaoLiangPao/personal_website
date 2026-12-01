---
title: Divide and Conquer Black Boxes
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - D&C Black Boxes
draft: true
---
## Definition
CS6515 规定 D&C 部分**只有 4 个算法可以当黑盒（black box）直接调用**：Binary Search、Merge Sort、FastSelect、Fast Multiply（Ed #148）。黑盒的意思是：直接引用它的输入、输出和运行时间，不用重新证明。其他算法（FFT、随机 QuickSelect、Strassen 矩阵乘法、单独的 `merge` 子过程）不在名单上，用了会扣分；不用黑盒、自己设计分治是允许的。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 黑盒 | Black Box | 只看输入输出和运行时间，不看内部 |
| 修改黑盒 | Modified Black Box | 改了内部步骤，必须重新论证运行时间 |
| 暴力解 | Brute Force | 设计的算法必须比它快 |

## 4 个黑盒
下表按 Ed #148 的课程版本（"Where differences exist, this post represents the version used in this course"）。下标都**从 1 开始**，起止下标省略时默认 $1$ 和 $n$。

| 黑盒 | 输入 | 输出 | 运行时间 | 允许的常见修改 |
| --- | --- | --- | --- | --- |
| [[Binary Search]] | **已排序**的可比较元素、起止下标、目标值 | **第一个遇到的**匹配的下标，或 NOT FOUND | $O(\log n)$ | 找最左匹配、找最右匹配、找缺失值的插入位置 |
| [[Merge Sort]] | 可比较元素、起止下标 | 升序排好的列表 | $O(n\log n)$ | 改成降序 |
| [[FastSelect]] | 可比较元素（**无序**）、起止下标、整数 $k$ | 第 $k$ 小的**元素** | $O(n)$ | 改成找第 $k$ 大 |
| [[Fast Integer Multiplication\|Fast Multiply]] | 两个 $n$ 位**整数**，$n=2^k$ | 乘积 | $O(n^{\log_23})$ | 无 |

常见修改不用详细描述，但要明确说用了修改版，并在运行时间分析里交代影响。

## 例子：先判断再调用
"在无序数组里找中位数"：直接用 FastSelect，$k=\lceil n/2\rceil$，$O(n)$。如果先 Merge Sort 再取中间，是 $O(n\log n)$，正确但更慢。

"在已排序数组里找第一个 $\ge x$ 的位置"：这要**修改** Binary Search（找到 $x$ 后继续往左找），属于修改过的黑盒，运行时间要说明一句"每轮仍然把区间减半，$O(\log n)$"。

```mermaid
flowchart TD
    Q["题目要什么？"] --> A{"数组已排序？"}
    A -->|"是，找值或边界"| BS["Binary Search<br/>O(log n)"]
    A -->|"否"| B{"要第 k 小 / 中位数？"}
    B -->|"是"| FS["FastSelect<br/>O(n)"]
    B -->|"否，要全部有序"| MS["Merge Sort<br/>O(n log n)"]
    Q --> C{"大整数相乘？"}
    C -->|"是"| FM["Fast Multiply<br/>O(n^1.59)"]
```

## Gotchas
- **FFT 不是 D&C 黑盒**：FFT 是课程内容（DC4–DC5），但不在 D&C 设计题的黑盒名单里。Exam 5 没有 free-response，这条主要影响"哪个算法可以当黑盒"这类判断题。
- **修改过的黑盒要论证**：未修改的直接引用运行时间；改过的要说明改动对运行时间的影响，即使影响为零也要写一句。
- **必须是分治**、每层子问题必须更小、必须比暴力解快。
- Binary Search 的前提是有序。对无序数组先排序再二分，总时间是 $O(n\log n)$，不是 $O(\log n)$。
- Binary Search 黑盒返回"第一个遇到的"匹配，**不保证是最左的**；要最左或最右匹配，必须声明用了修改版。
- Exponential search（DPV 2.16 的无限数组）算是 Binary Search 的应用（Ed #148 staff 回复）。
- Fast Multiply 只接受整数；位数不是 2 的幂时，在前面补 0 再用是允许的（Ed #148）。
- 这些黑盒也可以在图论题里用（Ed #148：图论题的核心必须用图论黑盒，其余部分可以用这 4 个）。

## Connections
- [[Divide and Conquer Overview]]
- [[Binary Search]]、[[Merge Sort]]、[[FastSelect]]、[[Fast Integer Multiplication]]

## Sources
- CS6515 Ed #148 Usable D&C Algorithms（Jamie McPeek，staff：黑盒名单、输入输出、参考实现、常见修改；评论区关于 merge、补 0、exponential search 的回复）
- DPV, *Algorithms*, [Ch. 2](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap2.pdf)
