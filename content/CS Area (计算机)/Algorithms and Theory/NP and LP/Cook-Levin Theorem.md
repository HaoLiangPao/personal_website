---
title: Cook-Levin Theorem
tags:
  - CS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**Cook-Levin 定理**：[[SAT]]（布尔可满足性）是 [[NP-Complete]] 的。这是历史上**第一个** NP-complete 问题。它证明了 NPC 问题存在，之后所有 NPC 证明都是从它（或从它推出的问题）出发做归约。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 计算过程表 | Tableau | 把机器每一步的格局排成二维格子 |
| 非确定性图灵机 | Nondeterministic Turing Machine (NTM) | NP 的机器模型 |
| 格局 | Configuration | 某一时刻的状态、磁带内容与读写头位置 |
| 见证 | Witness | NTM 接受时选择的那条计算路径 |

## 证明思路（草图）
任取 $L\in NP$，设有多项式时间非确定性图灵机 $M$，在输入 $x$ 上至多运行 $p(|x|)$ 步。构造一个布尔公式 $\varphi_x$，使得 **$M$ 接受 $x$ ⟺ $\varphi_x$ 可满足**。

```mermaid
flowchart TD
    A["输入 x 与机器 M"] --> B["画 p×p 的 tableau<br/>第 t 行 = 第 t 步的格局"]
    B --> C["每个格子、每个可能符号<br/>一个布尔变量"]
    C --> D["子句：每格恰好一个符号"]
    C --> E["子句：第 0 行 = 初始格局"]
    C --> F["子句：相邻行满足 M 的转移规则"]
    C --> G["子句：某格出现接受状态"]
    D & E & F & G --> H["φ_x 的大小 O(p²)<br/>可在多项式时间内写出"]
```
- 因为 TM 的每一步只局部改变格局，"相邻两行是合法转移"只需要检查固定大小的窗口，所以子句数是多项式的。
- 公式规模是 $O(p(|x|)^2)$，归约本身是多项式时间的。
- 于是每个 $L\in NP$ 都 $\le_p$ SAT。再加上 SAT 本身在 NP 里（证书是赋值），得到 SAT 是 NPC。

## 历史
- Stephen Cook 在 1971 年发表 "The complexity of theorem proving procedures"（STOC）。
- Leonid Levin 独立地研究了"universal search problems"，论文发表于 1973 年。
- Richard Karp 1972 年的 "Reducibility among combinatorial problems" 用归约一口气证明了 21 个问题是 NPC，让这个理论真正流行起来。

## Gotchas
- 这是一个"元"证明：它不针对某个具体问题，而是对**所有** NP 问题统一构造。以后证明新问题 NPC 时，**不需要**再这样做，只需要从已知 NPC 问题归约（见 [[Proving NP-Completeness]]）。
- 课程里一般只要求你知道 Cook-Levin 的**结论**，不要求完整证明。

## Connections
- [[SAT]]、[[3SAT]]、[[NP-Complete]]
- [[Reduction Tree of NP-Complete Problems]]

## Sources
- Wikipedia: [Cook–Levin theorem](https://en.wikipedia.org/wiki/Cook%E2%80%93Levin_theorem)（历史与证明概要）
- Wikipedia: [Karp's 21 NP-complete problems](https://en.wikipedia.org/wiki/Karp%27s_21_NP-complete_problems)
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.3 开头（"why all other search problems reduce to them"）
