---
title: Kruskal Algorithm
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**Kruskal 算法**：求 [[Minimum Spanning Tree]] 的贪心算法。把边按权重从小到大排序，依次考虑；**加进来不成环就加**。用并查集判断成环，总共 $O(m\log n)$。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 并查集 | Union-Find / Disjoint Set Union | 维护连通分量；find 查所属分量，union 合并 |
| 按秩合并 | Union by Rank | 小树挂到大树下，find 为 $O(\log n)$ |
| 森林 | Forest | 若干棵不相交的树 |

## 算法（课程 GR3 slide 5–6）
```text
Kruskal(G, w):
  sort E by weight, increasing           # O(m log m) = O(m log n)
  X = ∅
  for v in V: makeset(v)
  for e = (v, w) in sorted E:
    if find(v) ≠ find(w):                # 不同分量 ⇒ 不成环
      X = X ∪ {e}
      union(v, w)
  return X
```
**时间**：排序 $O(m\log m)$，因为 $m\le n^2$，$\log m\le2\log n$，所以是 $O(m\log n)$；$2m$ 次 find 和 $n-1$ 次 union，每次 $O(\log n)$。总共 **$O(m\log n)$**。

**正确性**：加入边 $e=(v,w)$ 时，取 $S$ = $v$ 所在的当前分量。当前已选的边 $X$ 没有跨过这个割，而 $e$ 是跨过它的最轻边（更轻的边都已考虑过，要么在 $X$ 里，要么成环，都不跨割）。由 [[Cut Property]]，$X\cup\{e\}$ 仍是某个 MST 的一部分。

## 例子（脚本跑过）
图见 [[Minimum Spanning Tree]]。按权重排序后逐条处理：

| 边 | 权 | 动作 |
| --- | --- | --- |
| AB | 1 | 加入 |
| CD | 2 | 加入 |
| BC | 3 | 加入（$\{A,B\}$ 和 $\{C,D\}$ 合并） |
| EF | 3 | 加入 |
| AC | 4 | 跳过：A、C 已连通 |
| BD | 5 | 跳过 |
| DE | 6 | 加入，已有 $n-1=5$ 条边 |
| CE、DF | 7、8 | 跳过 |

总权重 $1+2+3+3+6=15$。

```mermaid
flowchart LR
    A ===|1| B
    B ===|3| C
    C ===|2| D
    D ===|6| E
    E ===|3| F
```

## Gotchas
- 课程 black box：输入连通无向图和边权，输出 `edges[]`（$n-1$ 条 MST 边），$O(m\log n)$。
- 中间状态是**森林**，不一定连通；Prim 的中间状态始终是一棵树。
- 并列权重的处理顺序会影响选出哪一个 MST，但不影响总权重。
- 不连通的图上跑 Kruskal 得到的是最小生成**森林**。

## Connections
- [[Minimum Spanning Tree]]、[[Cut Property]]、[[Prim Algorithm]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 GR3（slide 5–7、10：Kruskal's Algorithm、Kruskal's Analysis、Kruskal's Correctness、Cut Property: Kruskal's）
- DPV, *Algorithms*, [Ch. 5](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap5.pdf) §5.1.3–5.1.4（并查集）
- 例子的处理顺序用脚本 `~/.cache/cs6515-graph/verify.py` 跑过
