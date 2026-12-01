---
title: 2SAT
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**2SAT**：[[SAT]] 的特殊情形，每个子句**至多 2 个 literal**。与 [[3SAT]] 不同，它在 [[Class P]] 里，可以**线性时间**解决。关键观察：一个 2 literal 的子句等价于**两条蕴含**，于是整个公式变成一张**有向图**，可满足性就变成图的可达性问题。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 蕴含 | Implication $a\to b$ | $a$ 为真则 $b$ 必为真，等价于 $\bar a\lor b$ |
| 蕴含图 | Implication Graph | 顶点是 $2n$ 个 literal，边是蕴含 |
| 强连通分量 | Strongly Connected Component (SCC) | 互相可达的顶点集 |
| 缩点图 | Condensation | 每个 SCC 缩成一点，得到 DAG |
| 拓扑序 | Topological Order | DAG 顶点的一个线性排序，边都从前指向后 |
| 斜对称 | Skew-symmetry | 有边 $a\to b$ 就有边 $\bar b\to\bar a$ |

## 第一步：子句变成两条边
$$(a\lor b)\ \equiv\ (\bar a\to b)\ \land\ (\bar b\to a)$$
读法：如果 $a$ 为假，$b$ 就必须为真；如果 $b$ 为假，$a$ 就必须为真。

**蕴含图**：为每个变量 $x$ 建两个顶点 $x$ 和 $\bar x$；每个子句 $(a\lor b)$ 加两条边 $\bar a\to b$ 和 $\bar b\to a$。$n$ 个变量、$m$ 个子句，图有 $2n$ 个顶点、$2m$ 条边。单 literal 子句 $(a)$ 视为 $(a\lor a)$，得到边 $\bar a\to a$。

**斜对称**：有 $u\to v$ 就有 $\bar v\to\bar u$（每个子句同时产生这两条边）。所以 $u$ 能到达 $v$ ⟺ $\bar v$ 能到达 $\bar u$。

## 例子 1：不可满足
$f=(x\lor y)(x\lor\bar y)(\bar x\lor y)(\bar x\lor\bar y)$。四个子句产生 8 条边，其中 4 条构成一个环：

```mermaid
flowchart LR
    X["x"] -->|"(¬x ∨ y)"| Y["y"]
    Y -->|"(¬x ∨ ¬y)"| NX["¬x"]
    NX -->|"(x ∨ ¬y)"| NY["¬y"]
    NY -->|"(x ∨ y)"| X
```
$x\to y\to\bar x\to\bar y\to x$，四个 literal 在同一个强连通分量里，包括 $x$ 和 $\bar x$。含义：$x$ 为真 ⟹ $\bar x$ 为真，矛盾；$x$ 为假 ⟹ $x$ 为真，矛盾。所以不可满足。

## 核心定理（Aspvall-Plass-Tarjan, 1979）
> 2SAT 公式**可满足** ⟺ 没有任何变量 $x$ 使得 $x$ 和 $\bar x$ 在蕴含图的**同一个 SCC** 里。

### 证明：必要性（⟹，若同一 SCC 则不可满足）
同一个 SCC 里的 literal 互相可达，所以在**任何**满足赋值里取值相同（真的 literal 沿边只能推出真）。$x$ 与 $\bar x$ 不可能取值相同，所以无满足赋值。

### 证明：充分性（⟸，构造赋值）
设没有变量与其否定在同一个 SCC。对缩点图（DAG）取一个拓扑序。**规则**：literal $\ell$ 取真 ⟺ $\ell$ 所在的 SCC 在拓扑序里**排在** $\bar\ell$ 所在 SCC **之后**（更靠近"汇"）。因为 $\ell$ 与 $\bar\ell$ 在不同 SCC，这条规则对每个变量给出确定且一致的取值（一真一假）。

**每个子句都被满足**：反证。若某条边 $a\to b$（来自某个子句）出现 $a$ 真、$b$ 假：
- $a$ 真：$\text{comp}(\bar a)<\text{comp}(a)$
- 边 $a\to b$：$\text{comp}(a)\le\text{comp}(b)$
- $b$ 假：$\text{comp}(b)<\text{comp}(\bar b)$
- 斜对称给出边 $\bar b\to\bar a$：$\text{comp}(\bar b)\le\text{comp}(\bar a)$

串起来：$\text{comp}(\bar a)<\text{comp}(a)\le\text{comp}(b)<\text{comp}(\bar b)\le\text{comp}(\bar a)$，自相矛盾。所以不存在"真 → 假"的边，每个蕴含都成立，等价地每个子句都成立。$\blacksquare$

## 算法
```mermaid
flowchart TD
    A["构造蕴含图<br/>2n 个顶点, 2m 条边"] --> B["求 SCC<br/>Tarjan / Kosaraju, 线性时间"]
    B --> C{"某个 x 与 ¬x<br/>在同一个 SCC?"}
    C -->|是| NO["不可满足"]
    C -->|否| D["缩点, 得到 DAG 的拓扑序"]
    D --> E["按规则赋值<br/>SCC 在拓扑序后的 literal 取真"]
    E --> YES["输出满足赋值"]
```
**时间 $O(n+m)$**：建图线性，SCC 线性（一两趟 DFS），拓扑序可以是 SCC 算法的副产品（Tarjan 按逆拓扑序产出 SCC，Kosaraju 按拓扑序产出）。

## 课程版本（GR2 slide 5、9–14，截图核对过 slide 5 和 11）
课程讲的是**一个个剥 sink SCC** 的写法，和上面"按拓扑序一次性赋值"等价：

1. **简化输入**（slide 5）：有单 literal 子句 $(a_i)$ 时，令 $a_i=T$，删掉含 $a_i$ 的子句，再从其余子句里删掉 $\bar a_i$；重复，直到每个子句恰好 2 个 literal（出现空子句则不可满足）。
2. 建蕴含图 $G$，求 [[Strongly Connected Components]]。若某个 $x_i$ 与 $\bar x_i$ 在同一个 SCC，输出"不可满足"。
3. **Key fact**：若所有 $x_i,\bar x_i$ 都在不同 SCC，则 **$S$ 是 sink SCC ⟺ $\bar S$ 是 source SCC**（$\bar S$ 是把 $S$ 里每个 literal 取反得到的集合，靠斜对称）。
4. 取一个 sink SCC $S$，令 $S$ 里的 literal 全为真（于是 $\bar S$ 全为假），把 $S$ 和 $\bar S$ 从图里删掉，重复直到图空。

为什么不会出错：$S$ 是 sink，里面的 literal 设为真不会通过任何边"推出"假的 literal（没有出边）；$\bar S$ 是 source，里面设为假的 literal 不被任何真 literal 指向（没有入边）。所以每次删掉的部分里没有"真 → 假"的边。

课程 SCC black box 的元图本来就是**按 sink → source 排列**的，所以"依次取 sink SCC"就是按它给的顺序走一遍。两种写法给出的赋值可能不同，但都是合法的满足赋值。

## 例子 2：可满足，并构造赋值
$f=(x\lor y)(\bar x\lor y)(\bar y\lor z)$。边：$\bar x\to y,\ \bar y\to x$；$x\to y,\ \bar y\to\bar x$；$y\to z,\ \bar z\to\bar y$。

```mermaid
flowchart LR
    NZ["¬z"] --> NY["¬y"]
    NY --> X["x"]
    NY --> NX["¬x"]
    X --> Y["y"]
    NX --> Y
    Y --> Z["z"]
```
没有环，每个 literal 自成一个 SCC，$x$ 与 $\bar x$ 不在同一个 SCC，所以可满足。一个拓扑序：$\bar z,\bar y,\bar x,x,y,z$（$x$ 与 $\bar x$ 之间没有路径，谁在前都是合法拓扑序）。
- $z$ 在 $\bar z$ 之后 ⟹ $z=T$；$y$ 在 $\bar y$ 之后 ⟹ $y=T$；$x$ 在 $\bar x$ 之后 ⟹ $x=T$（若取另一个顺序则 $x=F$，同样合法）。
代入检查：$x=T,y=T,z=T$ 满足三个子句。

## 一个更直观的算法（为什么不用回溯）
选一个未赋值变量 $x$，令 $x=T$ 并做**单位传播**：每个子句 $(a\lor b)$ 若 $a$ 被设为假，$b$ 被**强制**为真，继续传播。
- 若无矛盾：**可以锁定，永远不用回头改**。因为传播过程中碰到的子句都已被满足，没碰到的子句是原公式的一部分，只含未赋值变量；原公式若可满足，这些子句也可满足。
- 若有矛盾：改试 $x=F$；两个都矛盾 ⟹ 不可满足。
每个变量最多传播两次，每次 $O(m)$，总共 $O(nm)$，已经是多项式。这个论证在 3SAT 上失效，见 [[2SAT vs 3SAT]]。

## Gotchas
- 顶点是 **literal**（$2n$ 个），不是变量。
- 必须加**两条**边（$\bar a\to b$ 和 $\bar b\to a$），否则丢失斜对称，充分性证明就不成立。
- "不可满足"的判据是 **$x$ 与 $\bar x$ 同一 SCC**，不是"图里有环"。有环但环里没有互补 literal 仍然可满足（例如 $x\to y\to x$）。
- 2SAT 的**优化版本**（最大化满足的子句数，Max-2SAT）是困难问题，不要混淆。

## Connections
- [[SAT]]、[[3SAT]]、[[2SAT vs 3SAT]]、[[Horn-SAT]]
- 用到的图算法：[[Strongly Connected Components]]、[[Topological Sort]]、[[Depth-First Search]]；总览 [[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 GR2（slide 1–14：SAT Notation … Proof of Claim (Satisfiability)）
- Wikipedia: [2-satisfiability](https://en.wikipedia.org/wiki/2-satisfiability)（SCC 判据与赋值构造，Aspvall–Plass–Tarjan 1979；回溯版本见 Even–Itai–Shamir）
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1（2SAT 在 P 里，3SAT 是 NP-complete）
- 充分性的证明链是我按拓扑序整理的，与 Wikipedia 的论证一致但写法不同
