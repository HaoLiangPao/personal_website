---
title: Proving NP-Completeness
tags:
  - CS
  - OMSCS
type: howto
source: omscs
Status: growing
draft: true
---
## Definition
证明一个新问题 $B$ 是 [[NP-Complete]] 有固定的两步：**(1) $B\in NP$；(2) 从某个已知 NPC 问题 $A$ 归约到 $B$**。这篇是做题模板。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 验证器 | Verifier | 检查证书的多项式算法 |
| 源问题 | Source problem | 已知 NPC，归约的起点 |
| 构造 | Construction | 定义实例映射 $f$ |
| 正确性 | Correctness | 双向"有解 ⟺ 有解" |

## 模板
```mermaid
flowchart TD
    S0["0. 明确 B 的输入、输出、NO 的含义"] --> S1["1. B 在 NP 里<br/>证书是什么？验证怎么做？为什么多项式？"]
    S1 --> S2["2. 选源问题 A（已知 NPC）<br/>尽量选同领域"]
    S2 --> S3["3. 构造 f：A 的实例 → B 的实例<br/>构造 h：B 的解 → A 的解"]
    S3 --> S4["4a. A 有解 ⟹ f(A) 有解"]
    S3 --> S5["4b. f(A) 有解 ⟹ A 有解（用 h）"]
    S3 --> S6["5. f, h 是多项式时间"]
    S4 & S5 & S6 --> S7["结论：A ≤p B，所以 B 是 NP-hard，加上 B∈NP，B 是 NPC"]
```

## 一个完整示例：Vertex Cover 是 NP-complete
**输入/输出**：图 $G=(V,E)$、预算 $b$；输出 $S\subseteq V$，$|S|\le b$，且每条边至少一个端点在 $S$ 中；无则 NO。

1. **在 NP 里**：证书 = $S$。检查 $|S|\le b$，再遍历每条边看一端点在不在 $S$：$O(n+m)$。
2. **源问题**：[[Independent Set]]（已知 NPC，同为图问题）。
3. **构造**：$f(G,g)=(G,\ n-g)$（图不变，预算 $b=n-g$）。解映射 $h(S)=V\setminus S$。
4. **正确性**：$T$ 是独立集 ⟺ $V\setminus T$ 是点覆盖。故 $G$ 有大小 $\ge g$ 的独立集 ⟺ $G$ 有大小 $\le n-g$ 的点覆盖。两个方向都成立。
5. **时间**：$O(1)$ 改参数，$h$ 是 $O(n)$ 的补集运算。

结论：Vertex Cover 是 NPC。（完整版本见 [[Independent Set to Vertex Cover and Clique]]。）

## 选源问题的启发式
| 如果 B 是… | 先考虑的源问题 |
| --- | --- |
| 逻辑/约束类 | [[SAT]]、[[3SAT]] |
| 图上选点（集合类） | [[Independent Set]]、[[Clique]]、[[Vertex Cover]] |
| 经过每个点（路径类） | [[Rudrata Path and Cycle]] |
| 带数字的求和/等式 | [[Subset Sum]]、[[Zero-One Equations]] |
| 匹配/分配 | [[3D Matching]] |
| 整数不等式组 | [[Integer Linear Programming]] |

**最重要的决定是选哪个源问题。** 选和 B 同领域的，归约会简单得多；图问题经 SAT 绕一圈往往很复杂。如果题目点明了源问题，必须用它。

## 常见失误
- 方向反了（把 B 归约到 A）。见 [[Polynomial-Time Reduction]]。
- 忘记证明 $B\in NP$。没有这一步只能说 NP-hard。
- 只证单向。
- 构造不是多项式时间，或输出数字位数指数级。
- 输入中允许的情形没覆盖（例如 [[3SAT]] 的 "至多 3 个 literal" 包含 1、2、3 个）。

## Connections
- [[Reduction Tree of NP-Complete Problems]]
- 经典归约示例：[[SAT to 3SAT]]、[[3SAT to Independent Set]]、[[3SAT to Subset Sum]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.2–8.3
- 课程复习页：[[CS6515 Graduate Algorithms]]（NP 证明写法）
