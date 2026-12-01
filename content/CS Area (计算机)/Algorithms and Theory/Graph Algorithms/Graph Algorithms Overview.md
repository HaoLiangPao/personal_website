---
title: Graph Algorithms Overview
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
CS6515 **图算法（Graph Algorithms）** 部分的原子笔记总览：讲课 GR1–GR4、MF1–MF5，加上 DP3 的两个最短路算法。课程把这些算法当作 **black box**：解题时只能改造输入、调用黑盒、再处理输出，**不能修改黑盒内部**。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 黑盒 | Black Box | 课程允许直接调用的算法，输入、输出、运行时间都固定 |
| 邻接表 | Adjacency List | 课程默认的图表示 |
| $n$、$m$ | $|V|$、$|E|$ | 顶点数、边数 |
| 归约到图问题 | Reduction to a Graph Problem | 把原问题建成图，用黑盒解 |

## 学习路线
```mermaid
flowchart LR
    A["DFS<br/>pre / post"] --> B["边分类<br/>判环"]
    B --> C["拓扑排序"]
    C --> D["SCC"]
    D --> E["2SAT"]
    A --> F["BFS"]
    F --> G["Dijkstra"]
    G --> H["Bellman-Ford<br/>Floyd-Warshall"]
    D --> I["Markov Chain<br/>PageRank"]
    J["Cut Property"] --> K["Kruskal / Prim"]
    L["Max-Flow"] --> M["残量网络<br/>Ford-Fulkerson"]
    M --> N["Max-Flow Min-Cut"]
    N --> O["Edmonds-Karp"]
    N --> P["图像分割"]
    M --> Q["带下界的流"]
```

## 一、遍历与连通性（GR1）
- [[Depth-First Search]]
- [[DFS Edge Classification]]
- [[Topological Sort]]
- [[Strongly Connected Components]]
- [[Breadth-First Search]]

## 二、2SAT（GR2）
- [[2SAT]]（放在 `NP and LP/` 目录；课程版本的"剥 sink SCC"算法在笔记里单独一节）

## 三、最短路（GR1 + DP3）
- [[Dijkstra Algorithm]]
- [[Bellman-Ford Algorithm]]
- [[Floyd-Warshall Algorithm]]
- [[Shortest Path Algorithms Comparison]]

## 四、最小生成树（GR3）
- [[Minimum Spanning Tree]]
- [[Cut Property]]
- [[Kruskal Algorithm]]
- [[Prim Algorithm]]

## 五、马尔可夫链与 PageRank（GR4）
- [[Markov Chain]]
- [[PageRank]]

## 六、最大流（MF1–MF5）
- [[Max-Flow Problem]]
- [[Residual Network]]
- [[Ford-Fulkerson Algorithm]]
- [[Max-Flow Min-Cut Theorem]]
- [[Edmonds-Karp Algorithm]]
- [[Image Segmentation via Min-Cut]]
- [[Max-Flow with Demands]]
- LP 视角：[[Max-Flow Min-Cut as LP Duality]]

## 课程 black box 速查
| 黑盒 | 输入要求 | 主要输出 | 时间 |
| --- | --- | --- | --- |
| DFS | 图（可选起点） | ccnum、prev、pre、post | $O(n+m)$ |
| 拓扑排序 | DAG | order（source → sink） | $O(n+m)$ |
| SCC | 有向图 | 元图（DAG，sink → source）+ 最后一次 DFS 的输出 | $O(n+m)$ |
| BFS | 图、起点 | dist（边数）、prev | $O(n+m)$ |
| Dijkstra | 图、起点、**非负**边权 | dist、prev | $O((n+m)\log n)$ |
| Bellman-Ford | 图、起点、边权 | dist（第 $n-1$ 轮）、prev、iter（0..n） | $O(nm)$ |
| Floyd-Warshall | 图、边权 | dist[][]（第 $n$ 轮）、iter（0..n） | $O(n^3)$ |
| Kruskal | 连通无向图、边权 | MST 的 $n-1$ 条边 | $O(m\log n)$ |
| Prim | 连通无向图、边权 | prev（MST 的父节点） | $O(m\log n)$ |
| Ford-Fulkerson | 有向图、**正整数**容量、$s,t$ | flow、最大流值 $C$ | $O(mC)$ |
| Edmonds-Karp | 有向图、**正**容量、$s,t$ | flow、$C$ | $O(nm^2)$ |
| 2-SAT | CNF，每子句 ≤ 2 literal | 赋值或 NO（+ SCC 的输出） | $O(n+m)$ |

PageRank、图像分割、带下界的流不在黑盒清单里；它们是讲课内容，考选择题时按讲课的构造回答。

## 解图论题的规则（来自课程的 Graph Theory Guidance）
- 不写伪代码，用文字描述：改造输入 → 调用哪个黑盒、传什么、用它的哪个输出 → 怎么处理输出。
- 不能在黑盒运行中加计数器、跳过边；要"忽略某些边"就先建子图（复制、反转、建子图都算 $O(n+m)$）。
- 运行时间写**最紧的最坏界**：$O(n+m)$ 不能写成 $O(n^2)$；图是树时 $m=n-1$ 可以化简。
- Exam 5 没有 free-response，这些规则主要用来判断选择题里"哪种做法合法、多快"。

## Connections
- 课程总页：[[CS6515 Graduate Algorithms]]
- 相邻部分：[[NP and LP Overview]]（2SAT 在 P 里、3SAT 是 NP-complete；最大流是 LP）

## Sources
- CS6515 讲课 GR1–GR4、MF1–MF5、DP3（Ed Lessons）
- CS6515 Ed：Usable Black Boxes for Graphs、Graph Theory Guidance（课程保密材料，本页保持草稿）
- DPV, *Algorithms*, [Ch. 3–5](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap3.pdf)、[Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf)
