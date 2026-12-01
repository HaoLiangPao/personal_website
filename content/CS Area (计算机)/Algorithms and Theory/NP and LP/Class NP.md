---
title: Class NP
tags:
  - CS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**NP** 是所有"YES 实例有一个**短证书（certificate）**，且证书能在多项式时间内被**验证**"的判定问题的集合。NP 不是 "Not Polynomial"，而是 **N**ondeterministic **P**olynomial time。

形式上：判定问题 $L\in NP$，当且仅当存在多项式时间的验证器 $V$ 和多项式 $p$，使得
$$x\in L \iff \exists c,\ |c|\le p(|x|),\ V(x,c)=\text{accept}.$$

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 证书 / 见证 | Certificate / Witness | 能证明 YES 的"答案"，如一个满足赋值 |
| 验证器 | Verifier | 检查证书是否合法的多项式时间算法 |
| 非确定性算法 | Nondeterministic Algorithm | 假想的、每步都能"猜对"的算法 |
| 搜索问题 | Search Problem | DPV 里 NP 的定义对象 |

## 猜测与验证
```mermaid
flowchart LR
    I["实例 x"] --> G["猜一个证书 c<br/>（非确定性）"]
    G --> V["验证器 V(x, c)<br/>多项式时间"]
    V -->|接受| Y["YES"]
    V -->|拒绝| N["这次猜测失败"]
```
"非确定性"的字面意思：一台假想的机器可以在每一步猜到对的分支。**与现实无关**，只是一种等价的刻画——NP 的两种定义（验证器 / 非确定性图灵机多项式时间）是等价的。

## 例子：几种问题的证书与验证
| 问题 | 证书 | 验证 |
| --- | --- | --- |
| [[SAT]] | 一个真值赋值 | 代入每个子句，$O(\text{公式长度})$ |
| [[Clique]] | 一组顶点 $S$ | 检查 $\lvert S\rvert\ge g$ 且两两有边，$O(n^2)$ |
| [[Subset Sum]] | 一个下标子集 | 求和后与 $t$ 比较 |
| [[Rudrata Path and Cycle]] | 一个顶点排列 | 检查每点出现一次、相邻有边 |
| 合数判定 | 一个非平凡因子 | 做一次除法 |
| $k$-Coloring（课程例子） | 每个顶点的颜色 | 检查每条边两端颜色不同、只用了 $k$ 种，$O(n+m)$ |
| MST 的 search 版（课程例子） | 一棵生成树 | 检查是树、总重 $\le$ 目标；它其实在 P 里（Kruskal） |
| [[Knapsack NP-Completeness\|Knapsack]] search 版 | 一个物品子集 | 重量 $\le B$、价值 $\ge g$ |

## 课程的定义：search problem
CS6515 按 DPV Ch. 8 的说法，把 NP 定义成 **search problem** 的类：给实例 $I$，要么输出一个解 $S$，要么在无解时输出 NO；并且存在一个关于 $\lvert I\rvert$ 多项式时间的验证算法 $V(I,S)$，$S$ 是解时返回 true。这和上面的判定版定义只差"返回解"还是"返回 YES"：search 版的解就是判定版的证书。考试里写"某问题在 NP"，就是给出这个 $V$ 并说明运行时间。

- **优化版一般不在 NP**：Max IS、Max Clique、优化版 Knapsack 给你一个解，无法在多项式时间确认它是最优的。加上目标参数 $g$ 或 $b$ 的 search 版才在 NP 里。

## 为什么 NP 很大
几乎所有你想得到的"搜索某个结构"的问题都在 NP 里。DPV 的观察：给定一个数学命题，"找它的一个证明"也是 NP 问题，因为写得足够详细的证明可以被机械地逐行检查。这也是人们相信 $P\ne NP$ 的原因之一，见 [[P vs NP]]。

## Gotchas
- **在 NP 里不代表难**：$P\subseteq NP$，每个多项式时间可解的问题都在 NP 里（验证时忽略证书，直接解）。
- **"验证快"不对称**：YES 实例有短证书，NO 实例不一定有。"这个图里**没有**大小 $\ge g$ 的独立集"是否有短证书，不知道——这类问题属于 co-NP，是否 NP = co-NP 也是开放问题。
- 证书必须**多项式长**，否则读它就超时。
- 证明某问题在 NP 里，就是写出证书并说明验证器是多项式时间。这是 [[Proving NP-Completeness]] 的第一步。

## Connections
- [[Class P]]、[[NP-Hard]]、[[NP-Complete]]、[[P vs NP]]
- [[Halting Problem]]：NP-hard 但不在 NP 的例子

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1（search problem 的定义）、§8.2（"NP stands for nondeterministic polynomial time"）
- CS6515 讲课 NP1: Definitions（Search Problems、SAT in NP、Colorings in NP、MST in NP、Knapsack Search in NP）
