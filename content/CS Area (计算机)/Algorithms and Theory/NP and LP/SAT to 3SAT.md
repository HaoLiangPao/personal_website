---
title: SAT to 3SAT
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**SAT → 3SAT** 把任意 CNF 公式转成每个子句至多 3 个 literal 的等价（保持可满足性）公式。做法：把长子句用**新变量**拆成一条链。它证明 [[3SAT]] 是 [[NP-Complete]]。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 长子句 | Long clause | 超过 3 个 literal 的子句 |
| 辅助变量 | Auxiliary variable | 归约新引入的变量 $y_i$ |
| 链 | Chain | 把长子句拆成首尾相连的短子句 |
| 保持可满足性 | Equisatisfiable | 原公式可满足 ⟺ 新公式可满足 |

## 构造
子句 $(a_1\lor a_2\lor\cdots\lor a_k)$，$k>3$，替换为 $k-2$ 个子句（引入 $k-3$ 个新变量 $y_1,\dots,y_{k-3}$）：
$$(a_1\lor a_2\lor y_1)\land(\bar y_1\lor a_3\lor y_2)\land\cdots\land(\bar y_{k-3}\lor a_{k-1}\lor a_k)$$
$k\le3$ 的子句保持不变。

### 例子，$k=5$
$(a_1\lor a_2\lor a_3\lor a_4\lor a_5)\ \Longrightarrow\ (a_1\lor a_2\lor y_1)\land(\bar y_1\lor a_3\lor y_2)\land(\bar y_2\lor a_4\lor a_5)$

```mermaid
flowchart LR
    C1["(a1 ∨ a2 ∨ y1)"] -->|"y1 = 真则要求下一个"| C2["(¬y1 ∨ a3 ∨ y2)"]
    C2 -->|"y2 = 真则要求下一个"| C3["(¬y2 ∨ a4 ∨ a5)"]
```
直觉：$y_i$ 像"接力棒"。前面的子句如果没靠 $a$ 满足，就必须把 $y$ 设为真，把"任务"传给下一个子句。

## 正确性
- **原子句可满足 ⟹ 新子句可满足**：设 $a_i$ 为真。把 $y_1,\dots,y_{i-2}$ 设为真，$y_{i-1},\dots$ 设为假。每个含 $y_j$（$j\le i-2$）的子句被 $y_j$ 满足；$a_i$ 所在子句被 $a_i$ 满足；后面的子句被 $\bar y_j$ 满足。
- **新子句可满足 ⟹ 原子句可满足**（用反证）：若所有 $a_i$ 都为假，第一个子句强迫 $y_1$ 为真，第二个强迫 $y_2$ 为真……最后强迫 $y_{k-3}$ 为真，最后一个子句 $(\bar y_{k-3}\lor a_{k-1}\lor a_k)$ 就不满足。矛盾。
- 解映射 $h$：丢掉辅助变量 $y_i$ 的取值，其余变量赋值原样返回。

## 复杂度
每个长度 $k$ 的子句变成 $k-2$ 个子句，总大小线性增长，归约是多项式（线性）时间。

## Gotchas
- 3SAT 在课程里是"至多 3 个"；$k=1,2$ 不用处理。
- 辅助变量对每个长子句**各自独立**，不能共享。
- 恰好 3 个 literal 的版本需要把短子句补齐（重复 literal 或加辅助变量），这里不展开。

## Connections
- [[SAT]]、[[3SAT]]、[[Reduction Tree of NP-Complete Problems]]
- 下一步：[[3SAT to Independent Set]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.3 SAT → 3SAT
