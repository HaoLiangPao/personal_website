---
title: Vertex Cover
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - VC
draft: true
---
## Definition
**Vertex Cover（点覆盖）**：在无向图 $G=(V,E)$ 中选一个顶点子集 $S$，使**每条边至少有一个端点在 $S$ 中**。判定/搜索版本：给预算 $b$，找 $|S|\le b$ 的点覆盖，没有就 NO。[[NP-Complete]]。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 点覆盖 | Vertex Cover | 每条边至少一个端点被选中 |
| 预算 | Budget $b$ | 点覆盖大小上限 |
| 匹配 | Matching | 两两无公共顶点的边集 |

## 例子
```mermaid
graph LR
    a((a)) --- b((b))
    b --- c((c))
    c --- d((d))
```
路径 a–b–c–d：$\{b,c\}$ 是大小为 2 的点覆盖（三条边 ab、bc、cd 都被覆盖）。$\{a,d\}$ 不行（没覆盖 bc）。

## 关系
- $S$ 是 IS ⟺ $V\setminus S$ 是 VC，见 [[Independent Set to Vertex Cover and Clique]]。因此 VC 是 NPC 当且仅当 [[Independent Set]] 是。
- 最小化问题：**2-近似**很简单，见 [[Vertex Cover 2-Approximation]]；它是 Set Cover 的特例（DPV）。

## 在 NP 里
证书 $S$；检查 $|S|\le b$ 并遍历每条边：$O(n+m)$。

## Gotchas
- 预算方向：VC 是**至多** $b$；IS 是**至少** $g$。
- 优化版本"求最小点覆盖"通常被称为 NP-hard（见 [[NP-Hard]]）。
- 在二部图上多项式可解。一般图 NPC。

## Connections
- [[Independent Set]]、[[Clique]]、[[LP Relaxation and Rounding]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1，[Ch. 9](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap9.pdf) §9.2.1
