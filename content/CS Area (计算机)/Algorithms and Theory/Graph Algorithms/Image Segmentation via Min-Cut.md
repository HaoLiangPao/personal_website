---
title: Image Segmentation via Min-Cut
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**图像分割（Image Segmentation）**：把像素分成**前景 $F$** 和**背景 $B$**。每个像素有"像前景"的分数 $f_i$ 和"像背景"的分数 $b_i$；相邻像素被分到两边要付**分离惩罚** $p_{ij}$。这个**最大化**问题可以改写成一个**最小 $st$-割**，用最大流解，是 [[Max-Flow Min-Cut Theorem]] 的经典应用。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 前景 / 背景 | Foreground / Background | 像素的两类 |
| 似然分数 | Likelihood $f_i,\ b_i\ge0$ | 像素 $i$ 属于前景 / 背景的倾向 |
| 分离惩罚 | Separation Penalty $p_{ij}\ge0$ | 相邻像素 $i,j$ 被分开的代价 |
| 无向图 | Undirected Graph $G=(V,E)$ | 顶点是像素，边连接相邻像素 |

## 原问题（课程 MF3 slide 2–5）
求划分 $V=F\cup B$，使
$$w(F,B)=\sum_{i\in F}f_i+\sum_{j\in B}b_j-\sum_{(i,j)\in E,\ i\in F,\ j\in B}p_{ij}$$
**最大**。

## 改写成最小割（slide 7–9）
令 $L=\sum_{i\in V}(f_i+b_i)$，是常数。则
$$w(F,B)=L-w'(F,B),\qquad w'(F,B)=\sum_{i\in F}b_i+\sum_{j\in B}f_j+\sum_{(i,j)\in E,\ i\in F,\ j\in B}p_{ij}.$$
最大化 $w$ ⟺ **最小化 $w'$**。$w'$ 的每一项都非负，正好是一个割的容量。

## 流网络（slide 10–13）
- 加源 $s$ 和汇 $t$。
- 对每个像素 $i$：边 $s\to i$ 容量 $f_i$，边 $i\to t$ 容量 $b_i$。
- 对每条相邻边 $(i,j)$：两条有向边 $i\to j$ 和 $j\to i$，容量都是 $p_{ij}$。

取割 $L=F\cup\{s\}$、$R=B\cup\{t\}$，它的容量：
- $s\to j$，$j\in B$：$\sum_{j\in B}f_j$
- $i\to t$，$i\in F$：$\sum_{i\in F}b_i$
- $i\to j$，$i\in F,\ j\in B$：$\sum p_{ij}$

正好等于 $w'(F,B)$。所以**最小割给出最优分割**：$F$ = 割里和 $s$ 同侧的像素。

```mermaid
flowchart LR
    s((s)) -->|"f_i"| i["像素 i"]
    s -->|"f_j"| j["像素 j"]
    i -->|"p_ij"| j
    j -->|"p_ij"| i
    i -->|"b_i"| t((t))
    j -->|"b_j"| t
```

## 例子（脚本跑过）
4 个像素：$f=(8,6,2,1)$，$b=(1,3,7,9)$；相邻边 $p_{12}=2,\ p_{13}=3,\ p_{24}=4,\ p_{34}=1$。
- 暴力枚举 $2^4=16$ 种划分，最优是 $F=\{1,2\}$，$w=8+6+7+9-p_{13}-p_{24}=30-7=23$。
- 最小割容量 14，$L=\sum(f_i+b_i)=37$，$37-14=23$，割的 $s$ 侧也是 $\{1,2\}$。两种方法一致。

## Gotchas
- 原问题是**最大化**，靠"$L$ 减去"变成最小化；选择题会问 $L$ 是什么、为什么每一项必须非负（容量不能为负）。
- 相邻像素之间要放**两个方向**的边，因为不知道谁会在 $F$ 侧；割只计 $F\to B$ 方向的那一条。
- 边 $s\to i$ 的容量是 $f_i$（**前景**分数）：$i$ 被分到背景时这条边被割掉，相当于"损失了 $f_i$"。很容易把 $f$ 和 $b$ 放反。
- 时间：$n$ 个像素、$m$ 条相邻边，网络有 $n+2$ 个点、$2n+2m$ 条边，用 [[Edmonds-Karp Algorithm]] 是 $O(n(n+m)^2)$。

## Connections
- [[Max-Flow Min-Cut Theorem]]、[[Max-Flow Problem]]、[[Edmonds-Karp Algorithm]]
- 同一类"把 0/1 决策写成割"的建模：project selection、baseball elimination（未深入，见 Sources）
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 MF3（slide 1–14：Image Segmentation、Formulation、Parameters、Example、Partition、Min-Cut、Reformulation、New Weights、New Problem、Flow Network、Foreground、Background、Cuts、Solution）
- Kleinberg & Tardos, *Algorithm Design*, §7.10 Image Segmentation；§7.11–7.12 project selection 和 baseball elimination（未深入）
- 例子用脚本 `~/.cache/cs6515-graph/verify.py` 第 F 部分暴力枚举并和 `networkx.minimum_cut` 对照
