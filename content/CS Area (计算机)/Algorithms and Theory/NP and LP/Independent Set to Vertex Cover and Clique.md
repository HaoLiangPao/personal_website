---
title: Independent Set to Vertex Cover and Clique
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
这篇讲两条简单但常考的归约：**Independent Set → Vertex Cover**（取补集）和 **Independent Set → Clique**（取补图）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 补集 | Complement set $V\setminus S$ | 图里不在 $S$ 中的顶点 |
| 补图 | Complement graph $\bar G$ | 同样顶点，边与原图互补 |

## IS → Vertex Cover
**$S$ 是独立集 ⟺ $V\setminus S$ 是点覆盖。**

证明：$S$ 是独立集 ⟺ 没有一条边两端都在 $S$ ⟺ 每条边至少有一端不在 $S$ ⟺ $V\setminus S$ 覆盖所有边。

| | |
| --- | --- |
| $f(G,g)$ | $(G,\ b=n-g)$ |
| $h$ | 返回 $V\setminus S$ |
| 正确性 | $G$ 有大小 $\ge g$ 的 IS ⟺ $G$ 有大小 $\le n-g$ 的 VC |
| 时间 | $O(1)$ 改参数 + $O(n)$ 取补 |

### 例子
路径 a–b–c–d，$n=4$，$g=2$。IS $\{a,c\}$ ⟹ VC $\{b,d\}$：边 ab、bc、cd 都有端点在 $\{b,d\}$ 里。

## IS → Clique
**$S$ 是 $G$ 的独立集 ⟺ $S$ 是 $\bar G$ 的团。**

| | |
| --- | --- |
| $f(G,g)$ | $(\bar G,\ g)$ |
| $h$ | 原样返回 $S$ |
| 正确性 | $S$ 内无边（在 $G$ 中）⟺ $S$ 内两两有边（在 $\bar G$ 中） |
| 时间 | $O(n^2)$ 构造补图 |

```mermaid
flowchart LR
    G["G 与 g"] -->|"补集 V∖S, 预算 n−g"| VC["Vertex Cover"]
    G -->|"补图 Ḡ, 目标 g"| CL["Clique"]
    VC -->|"同样的补集"| G
    CL -->|"再取补图"| G
```

## Gotchas
- **参数换算**：IS 要 $\ge g$，VC 要 $\le n-g$；Clique 的 $g$ 不变。
- 反方向（VC → IS、Clique → IS）也成立，所以这三个问题**互相等价**。
- 这些归约对**搜索版本**同样成立：$h$ 就是取补集。

## Connections
- [[Independent Set]]、[[Vertex Cover]]、[[Clique]]
- 上游：[[3SAT to Independent Set]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.3 与习题 8.7（V−C 与团的关系）
