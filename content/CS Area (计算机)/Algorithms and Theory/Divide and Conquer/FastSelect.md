---
title: FastSelect
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Median of Medians
  - Linear-Time Median
  - Linear-Time Selection
draft: true
---
## Definition
**FastSelect（中位数的中位数，Median of Medians）**：确定性的 $O(n)$ 选择算法。思路是递归地找一个"有代表性的样本"的中位数当 pivot，**保证**它是好 pivot，再用 [[QuickSelect]] 的划分只往一边递归。递推式：
$$T(n)=T(n/5)+T(7n/10)+O(n)=O(n).$$
讲课（DC2）写的是 $T(n/5)+T(3n/4)$；staff 在 Ed #846（2026-11-27）更正：**$T(7n/10)$ 是更准确的写法**，$3n/4$ 是"好 pivot"定义给出的标准，median of medians 比这个标准更好。两种写法都推出 $O(n)$。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 中位数的中位数 | Median of Medians | 每组中位数组成的集合 $S$ 的中位数 |
| 代表性样本 | Representative Sample | 集合 $S$：$n/5$ 个组中位数 |
| 好 pivot | Good Pivot | 课程定义：$\lvert A_{<p}\rvert\le3n/4$ 且 $\lvert A_{>p}\rvert\le3n/4$ |
| 分组 | Groups of 5 | 每 5 个元素一组 |

## 算法（课程版本）
`FastSelect(A, k)`：
1. 把 $A$ 分成 $n/5$ 组，每组 5 个：$G_1,\dots,G_{n/5}$。$O(n)$
2. 对每组排序，取中位数 $m_i$。每组 $O(1)$，合计 $O(n)$
3. $S=\{m_1,\dots,m_{n/5}\}$。
4. $p=$ `FastSelect(S, n/10)`，即 $S$ 的中位数。$T(n/5)$
5. 按 $p$ 划分成 $A_{<p}$、$A_{=p}$、$A_{>p}$。$O(n)$
6. 按 $k$ 往一边递归，或返回 $p$。$\le T(7n/10)$

#148 的参考实现是 1-indexed：每组用 Merge Sort 排序取第 3 个；最后一组不满 5 个时取第 $\lceil m/2\rceil$ 个（$m$ 是这组的大小）；`fast_select(medians, size/2)` 找 pivot。黑盒的常见修改只有一个：改成找第 $k$ 大。

## 为什么 $p$ 是好 pivot
$p$ 是 $n/5$ 个组中位数的中位数，所以至少一半的组（$n/10$ 组）中位数 $\le p$。这些组里各有 3 个元素（中位数和比它小的两个）$\le p$，共 $3n/10\ge n/4$ 个元素 $\le p$。对称地，至少 $3n/10$ 个元素 $\ge p$。所以两边都至多 $7n/10$，比好 pivot 要求的 $3n/4$ 更紧。

讲课的叙事顺序是：随机 pivot 有一半概率是好 pivot，期望递推式 $T(3n/4)+O(n)$；接着问"能不能**确定性地**达到这个标准"，median of medians 给出 $7n/10\le3n/4$，所以达到了，而且更好（Ed #846）。

## 数好 pivot（含取整）
好 pivot 的定义：$|A_{<p}|\le3n/4$ 且 $|A_{>p}|\le3n/4$。$n$ 个**互不相同**的数里，排名第 $r$ 的元素是好 pivot，当且仅当 $r-1\le3n/4$ 且 $n-r\le3n/4$。$3n/4$ 不是整数时向下取整，得到：
$$\text{最小的好 pivot 排名}=n-\lfloor3n/4\rfloor,\qquad\text{最大的}=\lfloor3n/4\rfloor+1,\quad\text{两端都算}.$$
这是 staff 在 Week 5 OH 给的公式（Ed #846 引用）。例：$n=20$ 时排名 5 到 16，共 12 个；$n=10$ 时排名 3 到 8，共 6 个。用脚本按定义逐个检查过。

有**重复值**时，等于 $p$ 的元素既不算 $<p$ 也不算 $>p$，要先去掉再数（Ed #846）。

## 为什么是 $O(n)$
两个子问题的规模比例之和 $\tfrac15+\tfrac7{10}=\tfrac9{10}<1$，每一层递归的总工作量至多是上一层的 $0.9$ 倍，几何级数由第一层主导，所以 $T(n)\le\frac{cn}{1-0.9}=10cn=O(n)$。用讲课的 $3n/4$ 算，比例和是 $0.95$，同样 $O(n)$。见 [[Solving Recurrences]]。

Staff 在 Ed #306 说明了考法：要知道这些边界**为什么**成立，以及"改了组大小或边界，线性时间还成不成立、要跟着改什么"。

## 组大小换成 3 或 7（课程 HW 题）
| 组大小 | 保证每边至多 | 递推式 | 结果 |
| --- | --- | --- | --- |
| 3 | $2n/3$ | $T(n/3)+T(2n/3)+O(n)$ | 比例和 $=1$，$O(n\log n)$ |
| 5 | $7n/10$ | $T(n/5)+T(7n/10)+O(n)$ | 比例和 $9/10<1$，$O(n)$ |
| 7 | $5n/7$ | $T(n/7)+T(5n/7)+O(n)$ | 比例和 $6/7<1$，$O(n)$ |

组大小 3 时，至少一半的组（$n/6$ 组）各有 2 个元素 $\le p$，只保证 $n/3$，所以另一边可能有 $2n/3$。

## 例子
$A=[7,2,9,4,1,8,3,6,5,10,15,12,14,11,13]$（$n=15$），找中位数 $k=8$。
- 三组：$[7,2,9,4,1]$、$[8,3,6,5,10]$、$[15,12,14,11,13]$；组中位数 $4,6,13$。
- $p=$ 中位数$(4,6,13)=6$。$A_{<6}$ 有 5 个，$A_{=6}$ 有 1 个，$k=8>6$，到 $A_{>6}$（8 个元素）里找第 $8-6=2$ 小，得 8。

用脚本核对过：这个例子返回 8；对 300 组随机输入，结果和排序后取第 $k$ 个完全一致；$n\ge50$ 时实际划分的较大一边最多占 0.62，在 $7n/10$ 以内。

```mermaid
flowchart TD
    A["A（n 个）"] --> G["分成 n/5 组，每组取中位数<br/>O(n)"]
    G --> S["S：n/5 个中位数"]
    S --> P["p = FastSelect(S, n/10)<br/>T(n/5)"]
    P --> Q["按 p 划分，O(n)"]
    Q --> R["只递归一边<br/>≤ T(7n/10)"]
```

## Gotchas
- **两次递归**：一次在 $S$ 上找 pivot（$T(n/5)$），一次在划分后的一边（$T(7n/10)$）。漏掉第一次就会误以为是 $T(7n/10)+O(n)$。
- 组大小 5 是使比例和 $<1$ 的**最小奇数**；3 不行。
- 每组排序是 $O(1)$，因为组大小是**常数**。
- 黑盒 FastSelect 的输入是**无序**数组和 $k$，输出第 $k$ 小的**元素**（不是下标），$O(n)$。

## Connections
- [[QuickSelect]]：同样的划分框架
- [[Solving Recurrences]]：比例和 $<1$ 的递推式
- [[Divide and Conquer Black Boxes]]

## Sources
- CS6515 Ed #846（Tim West，2026-11-27：$T(7n/10)$ 是更准确的写法；好 pivot 的取整与重复值）、#306（Jamie McPeek：考边界和组大小的变化）、#148（FastSelect 参考实现）
- CS6515 讲课 DC2: Linear-Time Median（D&C: Recursive Pivot、Representative Sample、Median: Pseudocode、**Median: Running Time**：步骤 4 为 `FastSelect(S, n/10)`，递推式写作 $T(n/5)+T(\tfrac34n)$；HW: Groups of 3? 7?）
- M. Blum, R. Floyd, V. Pratt, R. Rivest, R. Tarjan, "[Time bounds for selection](https://doi.org/10.1016/S0022-0000%2873%2980033-9)", *J. Computer and System Sciences*, 1973（原始论文）
- CLRS, *Introduction to Algorithms*, 3rd ed., §9.3 Selection in worst-case linear time
