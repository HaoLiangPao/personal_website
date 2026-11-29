---
title: Rudrata Path and Cycle
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Hamiltonian Path
  - Hamiltonian Cycle
  - Rudrata Cycle
  - Rudrata Path
draft: true
---
## Definition
**Rudrata Cycle（哈密顿回路）**：在图 $G$ 里找一个经过**每个顶点恰好一次**的回路，没有就 NO。**Rudrata Path** 是路径版本；**Rudrata (s,t)-Path** 指定起点 $s$、终点 $t$。三者都是 [[NP-Complete]]。DPV 用 Rudrata（一位克什米尔诗人，他研究过骑士走遍棋盘的问题）命名，文献里通常叫 Hamiltonian。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 哈密顿回路 | Hamiltonian / Rudrata Cycle | 每个顶点恰好经过一次的回路 |
| 哈密顿路径 | Rudrata Path | 每个顶点恰好经过一次的路径，端点任意 |
| 欧拉回路 | Euler Cycle | 每条**边**恰好经过一次，在 P 里 |

## Euler vs Rudrata：差一个字，天壤之别
| | Euler | Rudrata |
| --- | --- | --- |
| 覆盖 | 每条**边**一次 | 每个**顶点**一次 |
| 复杂度 | P（连通 + 度数条件，线性时间） | NP-complete |

DPV 指出：路径 vs 回路的差别是表面的，决定难度的是"边 vs 点"。

## Rudrata (s,t)-Path ↔ Rudrata Cycle
**(s,t)-Path → Cycle**（DPV §8.3）：在 $G$ 上加新顶点 $x$ 和两条新边 $\{s,x\},\{x,t\}$，得到 $G'$。
```mermaid
graph LR
    s((s)) --- G["G 的其余部分"]
    G --- t((t))
    s --- x((x 新点))
    x --- t
```
- $G$ 有 $s\to t$ 的 Rudrata 路径 ⟹ 加上 $t\to x\to s$ 得到 $G'$ 的回路。
- $G'$ 有 Rudrata 回路 ⟹ $x$ 只有 $s,t$ 两个邻居，回路必然经过 $s-x-t$；删掉 $x$ 的两条边就得到 $G$ 的 $(s,t)$-路径。
- 方向：Path → Cycle。因此 Cycle 不比 Path 简单。

## 在 NP 里
证书是顶点排列；检查每个顶点出现一次且相邻对有边（回路还要首尾有边）：$O(n)$（邻接矩阵）。

## Gotchas
- 回路版本要首尾相连；路径版本不要。
- Rudrata Cycle 在课程里一般不当源问题用；路径类问题"可用但少见"。
- 做 TSP 的 NP-hard 证明用 [[Rudrata Cycle to TSP]]。

## Connections
- [[Traveling Salesman Problem]]
- [[Zero-One Equations]]：DPV 里 ZOE → Rudrata Cycle 的源头

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1 与 §8.3
