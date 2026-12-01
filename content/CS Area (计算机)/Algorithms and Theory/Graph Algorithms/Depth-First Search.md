---
title: Depth-First Search
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**深度优先搜索（Depth-First Search, DFS）**：从一个顶点出发，沿一条路一直走到不能再走，再回退（backtrack）换下一条边。整张图跑一遍是 $O(n+m)$。CS6515 的图算法几乎都建立在它的两个副产品上：**连通分量编号**（ccnum）和**前序 / 后序时间戳**（pre / post）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 邻接表 | Adjacency List | 每个顶点一个链表，存它的邻居；课程默认的图表示 |
| 探索 | Explore | DFS 的递归子程序：标记已访问，递归访问所有未访问的邻居 |
| 前序号 / 后序号 | pre / post number | 第一次进入、最后一次离开顶点时的时钟值 |
| 连通分量号 | ccnum | 无向图里，同一个连通分量的顶点编号相同 |
| 父节点 | prev | DFS 树里把它发现的那个顶点 |
| DFS 森林 | DFS Forest | 所有树边组成的森林 |

## 算法（课程 GR1 的写法）
```text
DFS(G):
  cc = 0; clock = 1
  for v in V: visited[v] = false
  for v in V:
    if not visited[v]:
      cc = cc + 1
      Explore(v)

Explore(z):
  ccnum[z] = cc
  pre[z] = clock; clock++
  visited[z] = true
  for (z, w) in E:
    if not visited[w]:
      prev[w] = z
      Explore(w)
  post[z] = clock; clock++
```
每个顶点进出各一次，每条边看一次（无向图看两次），所以是 $O(n+m)$。时钟一共走到 $2n$。

## 例子：有向图上的 pre / post
图：$A\to B,\ B\to C,\ B\to H,\ C\to A,\ C\to D,\ D\to E,\ E\to D,\ E\to F,\ F\to G,\ G\to F,\ H\to F$。按字母序从 $A$ 开始，邻居也按字母序：

```mermaid
flowchart LR
    A["A 1/16"] --> B["B 2/15"]
    B --> C["C 3/12"]
    B --> H["H 13/14"]
    C -.->|back| A
    C --> D["D 4/11"]
    D --> E["E 5/10"]
    E -.->|back| D
    E --> F["F 6/9"]
    F --> G["G 7/8"]
    G -.->|back| F
    H -.->|cross| F
```
实线是树边，虚线标了边的类型（见 [[DFS Edge Classification]]）。结果用脚本跑过：

| 顶点 | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| pre | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 13 |
| post | 16 | 15 | 12 | 11 | 10 | 9 | 8 | 14 |

## 输出怎么用
| 输出 | 无向图 | 有向图 |
| --- | --- | --- |
| ccnum | 连通分量，直接可用 | **不是** SCC；只说明从哪次外层循环被发现 |
| prev | 从起点到任意可达点的一条路径（不一定最短） | 同左 |
| pre / post | 很少用 | 判环、[[Topological Sort]]、[[Strongly Connected Components]] |

**区间性质（parenthesis property）**：任意两个顶点的区间 $[\text{pre},\text{post}]$ 要么嵌套，要么不相交。$u$ 是 $v$ 的祖先 ⟺ $[\text{pre}(v),\text{post}(v)]\subset[\text{pre}(u),\text{post}(u)]$。

## Gotchas
- 有向图里，从 $v$ 出发 Explore 到的是**从 $v$ 可达**的点，不是"和 $v$ 连通"的点。有向图的连通性要用 SCC。
- 课程的 black box 规则：DFS 只能当黑盒用，输入、输出可以改造，**不能在运行中加计数器或跳过某些边**。要"忽略某些边"，就先建一个子图再跑。
- 起点不同、邻居顺序不同，pre / post 会不同；题目给了字母序就按字母序。
- 运行时间写 $O(n+m)$，不要写成 $O(n^2)$（课程要求最紧的最坏界）。

## Connections
- [[DFS Edge Classification]]、[[Topological Sort]]、[[Strongly Connected Components]]
- 对比：[[Breadth-First Search]]（按层访问，给出最短边数）
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 GR1（slide 3–7：Undirected Graphs、Exploring Undirected Graphs、DFS: Paths、DFS on Directed Graphs、Directed DFS: Example）
- DPV, *Algorithms*, [Ch. 3](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap3.pdf) §3.2–3.3
- 例子的 pre / post 用脚本 `~/.cache/cs6515-graph/verify.py` 核对过
