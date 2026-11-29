---
title: Traveling Salesman Problem
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - TSP
draft: true
---
## Definition
**TSP（旅行商问题）**：给 $n$ 个城市和两两距离 $d_{ij}$，找一条经过每个城市恰好一次并返回起点的环游（tour），总长最短。判定/搜索版本加一个预算 $b$：找总长 $\le b$ 的环游。判定版本是 [[NP-Complete]]；优化版本是 [[NP-Hard]]。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 环游 | Tour | 经过每个城市一次并回到起点的回路 |
| 预算 | Budget $b$ | 判定版本里的长度上限 |
| 三角不等式 | Triangle Inequality | $d_{ik}\le d_{ij}+d_{jk}$ |
| 度量 TSP | Metric TSP | 距离满足三角不等式 |

## 输入输出
- **输入**：完全图（任意两城市有距离），预算 $b$。
- **输出**：长度 $\le b$ 的环游，或 NO。

## 精确算法
- 暴力枚举 $(n-1)!$ 条环游。
- DP（Held-Karp）：状态 $[a,S,b]$ = 起点 $a$、访问集合 $S$、当前在 $b$，时间 $O(n^2 2^n)$。（DPV Ch. 6 的 DP，仍是指数时间）

## 复杂度与近似
| 版本 | 结论 |
| --- | --- |
| 一般 TSP | NP-hard；**除非 P = NP，不存在任何常数倍近似算法**（DPV §9.2.3） |
| 度量 TSP（满足三角不等式） | NP-hard，但有 2-近似（MST 双倍遍历）与 1.5-近似（Christofides） |

度量 TSP 的 2-近似思路：任何环游删一条边得到一棵生成树，所以 $\text{TSP}\ge\text{MST}$；沿着 MST 走一遍（每条边走两次），再用三角不等式"抄近路"跳过重复访问，得到环游，长度 $\le 2\cdot\text{MST}\le 2\cdot\text{OPT}$。

## NP-hard 来源
[[Rudrata Cycle to TSP]]：用 1/2 距离，预算 $n$。

## 例子
```mermaid
graph LR
    A((A)) ---|"1"| B((B))
    B ---|"1"| C((C))
    C ---|"1"| D((D))
    D ---|"1"| A
    A ---|"2"| C
    B ---|"2"| D
```
四个城市，完全图。环游 A→B→C→D→A 长度 $1+1+1+1=4$。预算 $b=4$ 时是 YES；任何用到距离 2 的边的环游长度至少 5。

## Gotchas
- TSP 的判定版本需要预算 $b$，没有 $b$ 就是优化问题，不在 NP 里。
- 对称 vs 非对称、完全图 vs 稀疏图：课程默认完全图。
- 只用距离 1 和 2 就已经是 NPC，所以 TSP 是**强** NP-complete，见 [[Pseudo-Polynomial Time]]。

## Connections
- [[Rudrata Path and Cycle]]、[[Approximation Algorithm]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.3，[Ch. 9](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap9.pdf) §9.2.3
