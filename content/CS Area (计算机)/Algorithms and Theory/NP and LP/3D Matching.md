---
title: 3D Matching
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 3DM
draft: true
---
## Definition
**3D Matching（三维匹配）**：给三个大小都是 $n$ 的集合 $B$（男孩）、$G$（女孩）、$P$（宠物），以及一组"相容"的三元组 $T\subseteq B\times G\times P$；找 $n$ 个**两两不相交**的三元组，使每个元素恰好被覆盖一次（**完美匹配**）。没有就 NO。[[NP-Complete]]。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 三元组 | Triple | (男孩, 女孩, 宠物) 的相容组合 |
| 完美匹配 | Perfect Matching | 每个元素恰好被覆盖一次 |
| 二部匹配 | Bipartite Matching | 二维版本，在 P 里（最大流） |

## 与二维的对比
| 版本 | 复杂度 |
| --- | --- |
| 男孩-女孩（二维，二部匹配） | P（最大流） |
| 男孩-女孩-宠物（三维） | NP-complete |

从 2 到 3 同样是难度断崖，类似 [[3SAT]] 对 2SAT。

## 到 ZOE
变量 $x_j\in\{0,1\}$ 表示第 $j$ 个三元组是否被选中。每个元素（男孩/女孩/宠物）一个等式：包含该元素的所有三元组的变量之和 $=1$。即 $Ax=\mathbf 1$，$A$ 是 $3n\times|T|$ 的 0/1 矩阵。这就是 [[Zero-One Equations]]。

## 在 NP 里
证书 = 选出的 $n$ 个三元组；检查两两不相交且覆盖所有元素，$O(n)$ 到 $O(n^2)$。

## 例子
```mermaid
graph LR
    B1["男孩 b1"] --- T1(("t1"))
    G1["女孩 g1"] --- T1
    P1["宠物 p1"] --- T1
    B2["男孩 b2"] --- T2(("t2"))
    G2["女孩 g2"] --- T2
    P2["宠物 p2"] --- T2
```
$n=2$，三元组 $t_1=(b_1,g_1,p_1)$、$t_2=(b_2,g_2,p_2)$。两个三元组不相交且覆盖全部 6 个元素，是完美匹配。

## Gotchas
- 必须**完美**覆盖：每个元素恰好一次。
- 3SAT → 3DM 的 gadget 较复杂（DPV §8.3），每个变量一个"轮子"，子句用宠物；多出来的宠物用"万能"情侣补齐。课程里基本不要求自己设计这个归约，但要会把 3DM 当源问题使用。

## Connections
- [[Zero-One Equations]]、[[3SAT]]、[[Reduction Tree of NP-Complete Problems]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1 与 §8.3（3D MATCHING → ZOE）
