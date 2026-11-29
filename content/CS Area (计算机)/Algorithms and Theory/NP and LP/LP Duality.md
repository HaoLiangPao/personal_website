---
title: LP Duality
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Duality
  - Dual LP
draft: true
---
## Definition
每个 [[Linear Programming|LP]]（称为 **primal**）都有一个镜像 LP（**dual**）：primal 的**每个约束**对应 dual 的**一个变量**，primal 的**每个变量**对应 dual 的**一个约束**，max 变 min。dual 的任何可行解都是 primal 目标的**上界**，且两者的最优值相等（见 [[Weak and Strong Duality]]）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 原问题 | Primal | 原来的 LP |
| 对偶问题 | Dual | 镜像 LP |
| 对偶变量 | Dual Variable | 与 primal 约束一一对应 |
| 影子价格 | Shadow Price | 对偶变量的经济含义：约束放宽一单位值多少 |

## 标准形下的对偶
| Primal | Dual |
| --- | --- |
| $\max\ c^\top x$ | $\min\ b^\top y$ |
| $Ax\le b$ | $A^\top y\ge c$ |
| $x\ge0$ | $y\ge0$ |

约束矩阵转置，$b$ 与 $c$ 对调，max 变 min，$\le$ 变 $\ge$。**对偶的对偶是原问题。**

## 例子
Primal：$\max\ x_1+6x_2$，约束 $x_1\le200$，$x_2\le300$，$x_1+x_2\le400$，$x\ge0$。

Dual（3 个约束 → 3 个变量 $y_1,y_2,y_3$）：
$$\min\ 200y_1+300y_2+400y_3\quad\text{s.t.}\quad y_1+y_3\ge1,\ \ y_2+y_3\ge6,\ \ y\ge0.$$

- Primal 的可行解 $x=(100,300)$：目标 $100+1800=1900$。
- Dual 的可行解 $y=(0,5,1)$：约束 $0+1\ge1$ ✓，$5+1\ge6$ ✓；目标 $0+1500+400=1900$。
- 两者相等，所以两个都是**最优**——这是最优性的**证书**，不需要再检查别的点。

## 一般形式的对偶规则（primal 为 max）
| Primal（max） | Dual（min） |
| --- | --- |
| 约束 $\le$ | 变量 $\ge0$ |
| 约束 $\ge$ | 变量 $\le0$ |
| 约束 $=$ | 变量**无符号限制** |
| 变量 $\ge0$ | 约束 $\ge$ |
| 变量 $\le0$ | 约束 $\le$ |
| 变量无符号限制 | 约束 $=$ |

DPV 也点明：等式约束对应的 dual 变量不必非负，因为等式的有效性在乘以任何实数后保持。最保险的做法：先转 [[LP Standard Form]] 再用标准形公式。

## 对偶的用途
1. **最优性证书**：给出 primal 和 dual 的可行解且目标值相等 ⟹ 都是最优。
2. **给出界**：任何 dual 可行解是 primal 最优值的上界；解 min 问题时，dual 给下界。
3. **理论**：最大流-最小割、零和博弈的 minimax 定理都是对偶的特例，见 [[Max-Flow Min-Cut as LP Duality]]。
4. **近似算法**：分析里常用 dual 变量作为下界，见 [[LP Relaxation and Rounding]]。

## 对偶与解的状态
见 [[Weak and Strong Duality]] 里的 primal × dual 组合表。

## Primal 与 Dual 的对应
```mermaid
flowchart LR
    subgraph P["Primal：max c^T x"]
        PC["第 i 个约束"]
        PV["第 j 个变量"]
    end
    subgraph D["Dual：min b^T y"]
        DV["第 i 个变量 y_i"]
        DC["第 j 个约束"]
    end
    PC <--> DV
    PV <--> DC
```

## Gotchas
- **primal 是 max 才有"$\le$ ↔ $y\ge0$"**。如果 primal 是 min，先取负变成 max，或套相反的表。
- dual 变量的个数 = primal 的**约束**个数，不是变量个数。
- 对偶不是"换个方法解"，它给出的是对同一个最优值的**另一个视角**。

## Connections
- [[Weak and Strong Duality]]、[[Complementary Slackness]]
- [[Linear Programming]]、[[Simplex Algorithm]]

## Sources
- DPV, *Algorithms*, [Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf) §7.4（定义、例子 $(100,300)$ 与 $(0,5,1)$）
