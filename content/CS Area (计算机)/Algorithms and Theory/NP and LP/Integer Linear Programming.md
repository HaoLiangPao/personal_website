---
title: Integer Linear Programming
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - ILP
draft: true
---
## Definition
**ILP（整数线性规划）**：和 [[Linear Programming]] 一样有线性约束 $Ax\le b$，但要求变量 $x$ 取**整数**。判定/搜索版本：给定 $Ax\le b$，找满足它的整数向量 $x$，没有就 NO。LP 在 P 里，**ILP 是 [[NP-Complete]]**。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 整数线性规划 | Integer Linear Programming (ILP) | 变量取整数的 LP |
| 松弛 | Relaxation | 去掉整数限制，得到 LP |
| 0/1 规划 | 0-1 ILP | 变量只取 0 或 1 |
| 整数性间隙 | Integrality Gap | ILP 最优值与 LP 松弛最优值的比 |

## LP 与 ILP 的距离
| | LP | ILP |
| --- | --- | --- |
| 变量 | 实数 | 整数 |
| 可行域 | 凸多面体，最优在顶点 | 多面体内的格点，不凸 |
| 复杂度 | P | NP-complete |

```mermaid
flowchart LR
    ILP["ILP<br/>NP-hard"] -->|"去掉整数性"| LPR["LP 松弛<br/>多项式可解"]
    LPR -->|"舍入"| APP["近似解"]
    APP --> ILP2["可行的整数解"]
```
这是 [[LP Relaxation and Rounding]] 的出发点。

## 为什么 NP-hard
ZOE → ILP：[[Zero-One Equations]] 的 $Ax=\mathbf 1$，$x\in\{0,1\}$ 改写成：
- $0\le x_i\le 1$，对每个 $i$；
- 每个等式 $a^\top x=1$ 拆成 $a^\top x\le1$ 与 $-a^\top x\le-1$。

得到的 ILP 有整数解 ⟺ ZOE 有解。

## 在 NP 里
证书是整数向量 $x$；代入检查 $Ax\le b$。需要说明证书的比特长度是多项式的，这是一个标准结果（解的大小有多项式上界），课程不要求证明。

## Gotchas
- **LP 无整数解时，ILP 无解；LP 有解时，ILP 不一定有**。LP 松弛给出界，不给答案。
- 对 LP 最优解直接四舍五入可能不可行，也可能很差。见 [[LP Relaxation and Rounding]]。
- 有些结构的 LP 自动有整数最优解（如最大流、二部匹配），这类约束矩阵叫"全幺模"，不要求展开。

## Connections
- [[Linear Programming]]、[[LP Standard Form]]
- [[Zero-One Equations]]、[[Reduction Tree of NP-Complete Problems]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1 与 §8.3（ZOE → ILP）
