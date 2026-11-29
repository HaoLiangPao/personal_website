---
title: 3SAT to Independent Set
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**3SAT → Independent Set**：把一个 [[3SAT]] 公式 $f$（$m$ 个子句）变成图 $G$ 与目标 $g=m$，使得 $f$ 可满足 ⟺ $G$ 有大小 $\ge m$ 的 [[Independent Set]]。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 子句 gadget | Clause gadget | 每个子句一个小团（triangle / edge / 点） |
| 互补边 | Complement edge | 连接 $x$ 与 $\bar x$ 对应的顶点 |
| 目标 | Goal $g=m$ | 每个子句恰好挑一个顶点 |

## 构造
1. 对每个子句，为其中每个 literal 建一个顶点，子句内的顶点**两两连边**。3 个 literal 是三角形，2 个是一条边，1 个是单点。
2. 对不同子句里的**互补** literal（$x$ 与 $\bar x$），在对应顶点之间连边。
3. 目标 $g=m$（子句数）。

### 例子
$f=(x_1\lor x_2\lor x_3)\land(\bar x_1\lor\bar x_2)\land(\bar x_3)$，$m=3$，$g=3$。
```mermaid
graph LR
    subgraph C1["子句 1"]
        a1["x1"] --- a2["x2"]
        a2 --- a3["x3"]
        a1 --- a3
    end
    subgraph C2["子句 2"]
        b1["¬x1"] --- b2["¬x2"]
    end
    subgraph C3["子句 3"]
        c1["¬x3"]
    end
    a1 -.互补.- b1
    a2 -.互补.- b2
    a3 -.互补.- c1
```
一个大小为 3 的独立集：$c_1$（$\bar x_3$）、$b_2$（$\bar x_2$）、$a_1$（$x_1$）。对应赋值 $x_1=T,x_2=F,x_3=F$，每个子句都满足。

## 正确性
- **$f$ 可满足 ⟹ 有 IS 大小 $m$**：每个子句选一个为真的 literal 的顶点。同一子句内只选一个，不会违反团内的边；不同子句选的两个 literal 都为真，不可能互补，所以不会违反互补边。
- **有 IS 大小 $\ge m$ ⟹ $f$ 可满足**：每个子句的顶点两两连边，最多选一个，$m$ 个子句最多 $m$ 个顶点，所以**恰好每个子句选一个**。把选中的 literal 设为真；互补顶点之间有边，不会同时选中，所以赋值一致；没被选的变量任意赋值。每个子句都有一个真 literal，$f$ 可满足。
- $h$：IS 里选中的 literal 设为真。

## 复杂度
顶点数最多 $3m$，需要检查所有 literal 对是否互补，$O(m^2)$。

## Gotchas
- **目标必须是 $m$**，不是变量数 $n$。
- 同一个子句里的顶点都要连边（保证每个子句最多选一个）；不同子句之间只连互补边。
- 如果 literal $x$ 在多个子句里出现，每次出现都是**独立**的顶点。

## Connections
- [[Independent Set]]、[[3SAT]]
- 下一步：[[Independent Set to Vertex Cover and Clique]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.3 "3SAT → INDEPENDENT SET"
