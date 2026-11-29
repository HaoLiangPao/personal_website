---
title: 3SAT
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**3SAT**：[[SAT]] 的特殊情形，要求每个子句**至多 3 个** literal。仍是 [[NP-Complete]]。它是最常用的归约起点，因为子句形状固定，便于设计 gadget。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 子句宽度 | Clause width | 子句里 literal 个数 |
| 恰好 3SAT | Exact 3SAT / 3-CNF-SAT | 每个子句恰好 3 个 literal，也是 NPC |
| gadget | Gadget | 归约里用来模拟某个结构的小组件 |

## 输入输出
- **输入**：CNF，每个子句至多 3 个 literal；$n$ 个变量、$m$ 个子句。
- **输出**：满足赋值，或 NO。
- "至多 3 个"允许 1、2、3 个 literal。"恰好 3 个"是另一个版本（Exact 3SAT），也是 NPC，但在课程里要看题目用的是哪个。

## 为什么是 NPC
[[SAT to 3SAT]] 把任意 SAT 实例多项式时间转成 3SAT 实例；3SAT 又显然在 NP 里。

## 为什么 3 是分界线
- 2SAT 在 P 里（线性时间，见 [[2SAT]]）。
- 3SAT 起就是 NPC，且更大的 $k$ 也是。
- 这是复杂度理论里常见现象：一个参数从 2 变到 3，难度从多项式跳到 NPC。**为什么**：2SAT 的子句是"一个推出一个"，3SAT 的子句是"三选一"，无法拆成蕴含，详见 [[2SAT vs 3SAT]]。
- 注意：3SAT 是**可解**的（暴力 $2^n$），只是没有已知多项式算法；NP-complete 不等于不可解。

## 在公式族里的位置
```mermaid
flowchart LR
    S2["2SAT<br/>P"] -->|"子句宽度 2 → 3"| S3["3SAT<br/>NP-complete"]
    SAT["SAT"] -->|"归约：拆长子句"| S3
    S3 -->|"作为源问题"| IS["Independent Set"]
    S3 -->|"作为源问题"| SSS["Subset Sum"]
```

## Connections
- 作为源问题：[[3SAT to Independent Set]]、[[3SAT to Subset Sum]]
- DPV 里 3SAT → 3D Matching 见 [[Reduction Tree of NP-Complete Problems]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1 与 §8.3
