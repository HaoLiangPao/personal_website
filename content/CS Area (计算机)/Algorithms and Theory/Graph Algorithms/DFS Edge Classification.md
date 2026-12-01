---
title: DFS Edge Classification
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
在有向图上跑完 [[Depth-First Search]] 后，每条边 $z\to w$ 恰好属于四类之一：**树边、后向边、前向边、横跨边**。只看两端的 pre / post 就能分类。最重要的结论：**图有环 ⟺ DFS 有后向边**。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 树边 | Tree Edge | DFS 沿它发现了新顶点 |
| 后向边 | Back Edge | 指向祖先 |
| 前向边 | Forward Edge | 指向非子节点的后代 |
| 横跨边 | Cross Edge | 指向既非祖先也非后代的、已经结束的顶点 |
| 有向无环图 | DAG (Directed Acyclic Graph) | 没有有向环的有向图 |

## 分类表（边 $z\to w$）
| 类型 | 区间关系 | post 关系 |
| --- | --- | --- |
| 树边 / 前向边 | $w$ 的区间嵌在 $z$ 里面：$\text{pre}(z)<\text{pre}(w)<\text{post}(w)<\text{post}(z)$ | $\text{post}(z)>\text{post}(w)$ |
| 后向边 | $z$ 的区间嵌在 $w$ 里面：$\text{pre}(w)<\text{pre}(z)<\text{post}(z)<\text{post}(w)$ | $\text{post}(z)<\text{post}(w)$ |
| 横跨边 | 不相交，$w$ 先结束：$\text{pre}(w)<\text{post}(w)<\text{pre}(z)<\text{post}(z)$ | $\text{post}(z)>\text{post}(w)$ |

**只有后向边**让 post 变大。这条是 [[Topological Sort]] 和 [[Strongly Connected Components]] 的基础。

```mermaid
flowchart TD
    Q{"边 z→w：w 的区间<br/>在 z 里面？"} -->|是| T["树边 / 前向边<br/>post(z) > post(w)"]
    Q -->|否| Q2{"z 的区间<br/>在 w 里面？"}
    Q2 -->|是| B["后向边<br/>post(z) < post(w)<br/>⇒ 有环"]
    Q2 -->|否| C["横跨边<br/>post(z) > post(w)"]
```

## 例子
沿用 [[Depth-First Search]] 的图（A 1/16, B 2/15, C 3/12, D 4/11, E 5/10, F 6/9, G 7/8, H 13/14），脚本分类结果：

| 边 | 类型 | 为什么 |
| --- | --- | --- |
| $C\to A$ | 后向 | A 是 C 的祖先 ⟹ 环 $A\to B\to C\to A$ |
| $E\to D$、$G\to F$ | 后向 | 两个 2-环 |
| $H\to F$ | 横跨 | F 在 H 开始之前（9 < 13）就结束了 |
| 其余 | 树边 | |

这个例子没有前向边。加一条 $A\to C$ 就会出现前向边（C 已经被 B 发现，是 A 的后代但不是子节点）。

## 有环 ⟺ 有后向边
- ⟸：后向边 $z\to w$ 加上树里从 $w$ 到 $z$ 的路径，就是一个环。
- ⟹：设环上 pre 最小的顶点是 $w$。环上其他点都从 $w$ 可达，且在 Explore($w$) 期间被发现，都是 $w$ 的后代；环上指向 $w$ 的那条边从后代指向祖先，是后向边。

所以判环是 $O(n+m)$：跑一次 DFS，检查有没有边满足 $\text{post}(z)<\text{post}(w)$。

## Gotchas
- 无向图的 DFS 只有树边和后向边。
- 横跨边总是从后结束的指向先结束的（post 大 → post 小），不会反过来；反过来的话 $w$ 在 $z$ 还没结束时就会被发现，成了树边。
- 前向边和树边在 post 关系上一样，选择题里经常把它们放在一起。

## Connections
- [[Depth-First Search]]、[[Topological Sort]]、[[Strongly Connected Components]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 GR1（slide 8 Types of Edges、slide 9 Cycles）
- DPV, *Algorithms*, [Ch. 3](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap3.pdf) §3.3.1（Types of edges）、§3.3.2（Property: A directed graph has a cycle iff its DFS reveals a back edge）
- 例子用脚本 `~/.cache/cs6515-graph/verify.py` 分类过
