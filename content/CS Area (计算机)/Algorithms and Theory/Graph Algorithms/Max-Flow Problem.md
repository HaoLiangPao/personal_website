---
title: Max-Flow Problem
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**最大流问题（Max-Flow Problem）**：给一个**流网络**（有向图、源 $s$、汇 $t$、每条边容量 $c_e>0$），给每条边分配流量 $f_e$，满足**容量约束**和**流守恒**，使从 $s$ 流出的总量最大。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 流网络 | Flow Network | $G=(V,E)$，源 $s$、汇 $t$、容量 $c$ |
| 容量约束 | Capacity Constraint | $0\le f_e\le c_e$ |
| 流守恒 | Conservation of Flow | 除 $s,t$ 外，流入 = 流出 |
| 流值 | Size / Value of Flow | $\text{size}(f)=\sum_{\vec{sv}}f_{sv}$ = 进入 $t$ 的总量 |
| 反平行边 | Anti-parallel Edges | 同时有 $u\to v$ 和 $v\to u$ |

## 形式化（课程 MF1 slide 4–6）
输入：有向图 $G=(V,E)$，$s,t\in V$，每条边容量 $c_e>0$。
找 $f_e$ 使：
1. 容量：对所有 $e\in E$，$0\le f_e\le c_e$。
2. 守恒：对所有 $v\in V\setminus\{s,t\}$，$\sum_{\vec{uv}\in E}f_{uv}=\sum_{\vec{vz}\in E}f_{vz}$。
3. 目标：最大化 $\text{size}(f)=\sum_{\vec{sv}}f_{sv}$。

这正好是一个 LP，见 [[Max-Flow Min-Cut as LP Duality]]。

## 例子
$s\to a\,3,\ s\to b\,2,\ a\to b\,1,\ a\to t\,2,\ b\to t\,3$。

```mermaid
flowchart LR
    s -->|"3/3"| a
    s -->|"2/2"| b
    a -->|"1/1"| b
    a -->|"2/2"| t
    b -->|"3/3"| t
```
标注是 流量/容量。最大流 = 5（脚本用 networkx 核对）。$s$ 的两条出边都满了，不可能再多。

## 两个建模细节
- **环没有关系（Cycles are OK）**：网络里可以有环；最大流里有环流也不影响流值。
- **反平行边**：课程的残量网络要求没有 $u\to v$ 和 $v\to u$ 同时存在。处理：把其中一条 $u\to v$ 拆成 $u\to x\to v$，新点 $x$，两段容量都等于原容量。流值不变，顶点和边数只多 $O(m)$。

## Gotchas
- 课程默认流网络**连通且有向**；FF 要求容量是**正整数**，EK 只要求正数。
- 流值也等于进入 $t$ 的净流量（守恒加总）。
- 最大流的**值**唯一，但流本身可能有多个。
- 无向图上的最大流：每条无向边换成两条方向相反、容量相同的有向边（再按上面的方法处理反平行边）。

## Connections
- [[Residual Network]]、[[Ford-Fulkerson Algorithm]]、[[Edmonds-Karp Algorithm]]
- [[Max-Flow Min-Cut Theorem]]、[[Max-Flow with Demands]]、[[Image Segmentation via Min-Cut]]
- [[Max-Flow Min-Cut as LP Duality]]、[[Linear Programming]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 MF1（slide 1–9：Max-Flow、Problem Setup、Problem Formulation、Max-Flow Problem、Max-Flow Goal、Quiz: Max-Flow Example、Cycles are OK、Anti-parallel Edges）
- DPV, *Algorithms*, [Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf) §7.2
- 例子的最大流用 `networkx.maximum_flow` 核对
