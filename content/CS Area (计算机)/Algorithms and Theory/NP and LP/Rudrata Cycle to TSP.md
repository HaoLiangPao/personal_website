---
title: Rudrata Cycle to TSP
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**Rudrata Cycle → TSP**：把图 $G$ 变成完全图上的 TSP 实例：有边的两点距离 1，无边的两点距离 2，预算 $b=n$。则 $G$ 有 [[Rudrata Path and Cycle|Rudrata 回路]] ⟺ TSP 实例有长度 $\le n$ 的环游。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 距离函数 | Distance function $d$ | $d(u,v)=1$ 若 $\{u,v\}\in E$，否则 2 |
| 预算 | Budget $b=n$ | 恰好是顶点数 |

## 构造
- 城市 = $V$。
- $d(u,v)=1$ 若 $\{u,v\}\in E$，否则 $d(u,v)=2$。
- 预算 $b=n$。

```mermaid
flowchart LR
    G["图 G（n 个点）"] --> F["f：有边 → 1，无边 → 2"]
    F --> T["完全图上的 TSP<br/>预算 n"]
    T -->|"环游长度 = n"| Y["G 有 Rudrata 回路"]
    T -->|"环游长度 ≥ n+1"| N["G 没有"]
```

## 正确性
- **有 Rudrata 回路 ⟹ 环游 $\le n$**：沿回路走，$n$ 条边，每条距离 1，总长 $n$。
- **环游 $\le n$ ⟹ 有 Rudrata 回路**：环游共 $n$ 段，每段距离至少 1，总长 $\le n$ 迫使每段都是 1，所以每段都是 $G$ 的边，这就是 Rudrata 回路。若 $G$ 无 Rudrata 回路，任何环游至少用到一条距离 2 的边，长度 $\ge n+1>n$。
- $h$：环游本身就是回路。

## 重要性质
距离只取 1 和 2 时**满足三角不等式**（$a+b\ge c$ 对任意 $1\le a,b,c\le2$）。所以 **Metric TSP 仍然 NP-hard**。距离只用 1 和 2 也说明 TSP 是**强** NP-complete，见 [[Pseudo-Polynomial Time]]。

DPV 的推广：无边距离取 $1+\alpha$。此时有解长度为 $n$，无解长度 $\ge n+\alpha$。取 $\alpha$ 足够大，就推出一般 TSP **没有任何多项式时间的常数近似**（除非 P = NP），见 [[Traveling Salesman Problem]]。

## Gotchas
- TSP 必须在**完全图**上；原图没有的边要补成大距离。
- 预算是 $n$（城市数），不是边数。
- 回路 vs 路径：TSP 要回到起点。若源问题是 Rudrata Path，需要先用 [[Rudrata Path and Cycle]] 里的 (s,t)-Path ↔ Cycle 转换。

## Connections
- [[Traveling Salesman Problem]]、[[Rudrata Path and Cycle]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.3 "RUDRATA CYCLE → TSP"，[Ch. 9](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap9.pdf) §9.2.3
