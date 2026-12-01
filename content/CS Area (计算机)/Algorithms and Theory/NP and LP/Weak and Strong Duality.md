---
title: Weak and Strong Duality
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**弱对偶（weak duality）**：primal 与 dual 的任意一对可行解满足 $c^\top x\le b^\top y$。**强对偶（strong duality）**：若 primal 有有限的最优值，则 dual 也有，且两者**相等**（DPV 称 *duality theorem*）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 弱对偶 | Weak Duality | 可行解之间的不等式 |
| 强对偶 | Strong Duality | 最优值相等 |
| 对偶间隙 | Duality Gap | $b^\top y-c^\top x$，最优时为 0 |
| 无界 | Unbounded | 目标可无限改善 |

## 弱对偶的证明
设 $x$ 是 primal 的可行解（$Ax\le b,x\ge0$），$y$ 是 dual 的可行解（$A^\top y\ge c,y\ge0$）：
$$c^\top x\ \le\ (A^\top y)^\top x\ =\ y^\top(Ax)\ \le\ y^\top b.$$
第一个 $\le$ 用到 $x\ge0$ 与 $A^\top y\ge c$；最后一个用到 $y\ge0$ 与 $Ax\le b$。

**推论**：若找到 $x,y$ 使 $c^\top x=b^\top y$，则两者都最优。

```mermaid
flowchart LR
    A["primal 可行值<br/>越大越好"] --> L["c^T x"]
    L -->|"≤（弱对偶）"| U["b^T y"]
    U --> B["dual 可行值<br/>越小越好"]
    L -. "最优时重合（强对偶）" .- U
```

## 强对偶
定理：若 LP 有有界最优值，则它的 dual 也有，且最优值相等。DPV 指出证明可以从 simplex 算法的结束条件自然推出，类似最大流最小割定理。

## Primal × Dual 的可能组合
| primal \ dual | 最优 | 不可行 | 无界 |
| --- | --- | --- | --- |
| **最优** | 可能，且值相等 | 不可能 | 不可能 |
| **不可行** | 不可能 | **可能（两个都不可行）** | 可能 |
| **无界** | 不可能 | 可能 | 不可能 |

规则：
- 一个无界 ⟹ 另一个不可行（弱对偶：若 primal 无界，没有 dual 可行解能做上界）。
- 一个有最优值 ⟹ 另一个也有最优值，值相等。
- "两个都不可行"是可能的，"两个都无界"不可能。
- 实际判断一个 LP 是否无界：先用辅助 LP 确认 primal 可行，再看 dual 是否可行，见 [[Checking LP Feasibility and Unboundedness]]。

## Gotchas
- 弱对偶的方向取决于 primal 是 max：**max 的值 ≤ min 的值**。
- 强对偶要求 primal **有最优解**，不是只"可行"。
- ILP 没有强对偶：整数最优值与 LP 松弛的最优值之间可以有间隙（整数性间隙），见 [[LP Relaxation and Rounding]]。

## Connections
- [[LP Duality]]、[[Complementary Slackness]]、[[Max-Flow Min-Cut as LP Duality]]

## Sources
- DPV, *Algorithms*, [Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf) §7.4（Figure 7.9 与 "Duality theorem"）
