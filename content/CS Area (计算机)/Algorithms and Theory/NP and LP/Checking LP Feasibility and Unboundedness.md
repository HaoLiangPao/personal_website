---
title: Checking LP Feasibility and Unboundedness
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - LP Feasibility Check
  - Unbounded LP
draft: true
---
## Definition
一个 [[Linear Programming|LP]] 只有三种结局：**有最优解**、**不可行（infeasible）**、**无界（unbounded）**。课程 LP2 和 LP3 给了两个判断方法：用一个加了变量 $z$ 的**辅助 LP** 判断可行性；用 **dual 是否可行**判断无界。前提都是 LP 写成标准形 $\max c^\top x$，$Ax\le b$，$x\ge0$（见 [[LP Standard Form]]）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 可行域 | Feasible Region | 满足全部约束的点；是凸多面体，可能为空 |
| 不可行 | Infeasible | 可行域为空，只由**约束**决定 |
| 无界 | Unbounded | 可行域里目标可以无限变好，由约束**和目标**共同决定 |
| 辅助 LP | Auxiliary LP | 加一个变量 $z$，用来判断原 LP 是否可行 |

## 1. 不可行只看约束，无界还要看目标
例子：约束 $x_1-x_2\le1$，$x_1,x_2\ge0$。可行域沿 $x_2$ 方向无限延伸。

| 目标 | 结果 | 原因 |
| --- | --- | --- |
| $\max\ x_1+x_2$ | **无界** | 取 $x_1=x_2=k$，目标 $2k\to\infty$ |
| $\max\ x_1-2x_2$ | 最优值 $1$，在 $(1,0)$ | $x_1\le1+x_2$，所以 $x_1-2x_2\le1-x_2\le1$ |

同一个可行域，换目标就从无界变成有界（课程 slide「Unbounded to Bounded」）。所以"可行域无界"≠"LP 无界"。

## 2. 用辅助 LP 判断可行
原约束 $Ax\le b$，$x\ge0$。加一个**不限正负**的新变量 $z$，在每个约束左边都加上它：
$$\max\ z\quad\text{s.t.}\quad a_i^\top x+z\le b_i\ (\text{每个 }i),\quad x\ge0.$$

- 辅助 LP **总是可行**：取 $x=0$，$z=\min_i b_i$（可以是负数）。
- 原 LP 可行 ⟺ 辅助 LP 有一个 $z\ge0$ 的可行解。（有 $z\ge0$ 时，$a_i^\top x\le b_i-z\le b_i$；反过来，原 LP 的可行点配 $z=0$ 就行。）
- 所以：辅助 LP 的最优值 $\ge0$，**或者辅助 LP 无界**，原 LP 都可行；最优值 $<0$，原 LP 不可行。

例子：$x_1+x_2\le1$ 和 $x_1+x_2\ge3$（标准形写成 $-x_1-x_2\le-3$）。辅助 LP 的两个约束相加得 $2z\le-2$，所以最优值 $z^*=-1<0$，原 LP **不可行**。

```mermaid
flowchart TD
    L["LP：max c^T x，Ax ≤ b，x ≥ 0"] --> F{"辅助 LP：max z<br/>有 z ≥ 0 的解吗？"}
    F -->|"没有（最优 z < 0）"| INF["Infeasible"]
    F -->|"有"| D{"dual 可行吗？"}
    D -->|"不可行"| UNB["Unbounded"]
    D -->|"可行"| OPT["有最优解<br/>且等于 dual 最优值"]
```

## 3. 用 dual 判断无界
由 [[Weak and Strong Duality|弱对偶]]：primal 无界 ⟹ dual 不可行。反过来不成立：dual 不可行时，primal 可能无界，也可能不可行。所以课程的判断步骤是：

1. 先确认 primal **可行**（上一节的辅助 LP）。
2. 再看 dual：dual **不可行** ⟹ primal 无界；dual 可行 ⟹ primal 有最优解（强对偶）。

例子：$\max\ x_1+x_2$，$x_1-x_2\le1$，$x\ge0$。$x=0$ 可行。dual 是 $\min\ y$，约束 $y\ge1$（$x_1$ 列）和 $-y\ge1$（$x_2$ 列），$y\ge0$；$y\ge1$ 和 $y\le-1$ 不能同时成立，dual 不可行，所以 primal **无界**。和第 1 节的结论一致。

以上三个例子都用 `scipy.optimize.linprog`（SciPy 1.17）跑过，状态分别是 unbounded、optimal（值 1）、infeasible，辅助 LP 的最优值是 $-1$。

## Gotchas
- **辅助 LP 的 $z$ 不限正负**。如果限制 $z\ge0$，它就不一定总可行，方法失效。
- 辅助 LP 本身可能**无界**（原 LP 可行时，$z$ 可能可以无限变大）。这种情况也说明原 LP 可行，不要误判。
- "dual 不可行 ⟹ primal 无界"**必须先确认 primal 可行**；primal 和 dual 可以同时不可行，见 [[Weak and Strong Duality]] 的组合表。
- 判断前先把 $\ge$ 约束乘 $-1$ 变成 $\le$，否则辅助变量的加法方向会错。

## Connections
- [[Linear Programming]]：三种结局
- [[LP Duality]]、[[Weak and Strong Duality]]
- [[Simplex Algorithm]]：实际求解时，第一阶段（Phase I）也是用辅助 LP 找初始可行顶点

## Sources
- CS6515 讲课 LP2: Geometry（Infeasible Example、Unbounded Example、Unbounded to Bounded、Infeasible?）与 LP3: Duality（Unbounded LP、Check Unbounded、Weak Duality - Part 2）
- DPV, *Algorithms*, [Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf) §7.1（infeasible / unbounded）、§7.4（duality）
