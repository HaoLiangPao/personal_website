---
title: Complementary Slackness
tags:
  - CS
type: concept
source: omscs
Status: seed
draft: true
---
## Definition
**互补松弛（complementary slackness）**：设 $x^*,y^*$ 分别是标准形 primal 和 dual 的最优解，则
- 若 $x_j^*>0$，则 dual 的第 $j$ 个约束**取等**；
- 若 $y_i^*>0$，则 primal 的第 $i$ 个约束**取等**。

等价地：每对"变量–对应约束"中，**至少有一个是紧的**。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 互补松弛 | Complementary Slackness | 最优解的变量与对偶约束不能同时松 |
| 紧 | Tight | 约束取等号 |
| 松 | Slack | 约束严格不等 |

## 推导
弱对偶的证明链在最优时必须是**等号**：
$$c^\top x^*\ \le\ (A^\top y^*)^\top x^*\ =\ y^{*\top}Ax^*\ \le\ y^{*\top}b,\quad\text{且两端相等}.$$
- 第一个不等号取等：$\big(A^\top y^*-c\big)^\top x^*=0$。每一项 $(A^\top y^*-c)_j\,x^*_j\ge0$，和为 0，所以每一项都是 0。即 $x_j^*>0\Rightarrow(A^\top y^*)_j=c_j$。
- 最后一个不等号取等：$y^{*\top}(b-Ax^*)=0$，同理 $y_i^*>0\Rightarrow(Ax^*)_i=b_i$。

## 例子
$x^*=(100,300)$，$y^*=(0,5,1)$（见 [[LP Duality]]）：
- $x_1^*=100>0$ ⟹ dual 约束 1 取等：$y_1+y_3=0+1=1$ ✓
- $x_2^*=300>0$ ⟹ dual 约束 2 取等：$y_2+y_3=5+1=6$ ✓
- primal 约束 1（$x_1\le200$）不紧（$100<200$）⟹ $y_1=0$ ✓

## 用途
- **验证**：给定一个候选 primal 解，用互补松弛反推 dual，检验是否可行，从而证明最优。
- **设计近似算法**：松弛的互补松弛是原始-对偶（primal-dual）算法的思想基础，这里不展开。

## 对应关系
```mermaid
flowchart LR
    X["x_j > 0"] -->|"推出"| T1["dual 第 j 个约束取等"]
    Y["y_i > 0"] -->|"推出"| T2["primal 第 i 个约束取等"]
    S1["dual 第 j 个约束松"] -->|"推出"| Z1["x_j = 0"]
    S2["primal 第 i 个约束松"] -->|"推出"| Z2["y_i = 0"]
```

## Gotchas
- 只对**两个都最优**的解成立；对一般可行解没有这个结论。
- 反过来，满足互补松弛 + 双方可行 ⟹ 两者都最优。

## Connections
- [[LP Duality]]、[[Weak and Strong Duality]]

## Sources
- 推导自 DPV, *Algorithms*, [Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf) §7.4 中的对偶不等式；结论是标准结果，未逐字对照教材
