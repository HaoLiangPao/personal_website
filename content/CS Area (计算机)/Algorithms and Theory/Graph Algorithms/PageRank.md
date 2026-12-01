---
title: PageRank
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**PageRank**：给网页图上每个页面一个"重要性"分数，定义为**随机冲浪者（random surfer）** 这个[[Markov Chain]]的**平稳分布** $\pi$。直觉：被很多重要页面链接的页面更重要。阻尼因子（damping factor）$\alpha$ 让链变成遍历的，从而 $\pi$ 唯一存在。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 网页图 | Webgraph | 顶点是页面，边 $x\to y$ 表示 $x$ 链接到 $y$ |
| 出链 / 入链 | Out-links / In-links | $\text{Out}(x)$、$\text{In}(x)$ |
| 随机冲浪者 | Random Surfer | 以概率 $\alpha$ 沿随机出链走，以概率 $1-\alpha$ 跳到随机页面 |
| 阻尼因子 | Damping Factor $\alpha$ | $0<\alpha\le1$；**课程里 $\alpha$ 是"跟随链接"的概率** |
| 汇点页面 | Sink Node | 没有出链的页面 |

## 从定义到马尔可夫链（课程 GR4 slide 14–23）
**排名的递归定义**：
$$\pi(x)=\sum_{y\in\text{In}(x)}\frac{\pi(y)}{|\text{Out}(y)|}.$$
$y$ 把自己的分数平均分给它链接的页面。这正是**简单随机游走**（每步沿一条随机出链走）的平稳分布方程 $\pi P=\pi$，其中 $P(y,x)=1/|\text{Out}(y)|$。

**问题**（slide 23）：网页图一般不是遍历的，有 sink 页面、有多个 SCC，平稳分布可能不存在唯一的。

## 随机冲浪者（slide 24–28；截图核对过 24、26，27–28 的说法来自标准结论，未逐帧核对）
从页面 $y$ 出发：
- 以概率 **$\alpha$**：沿 $y$ 的一条随机出链走；
- 以概率 **$1-\alpha$**：跳到**均匀随机**的任意页面（"Random 按钮"）。

转移矩阵（$N$ 个页面）：
$$P(y,z)=\begin{cases}\dfrac{\alpha}{|\text{Out}(y)|}+\dfrac{1-\alpha}{N}&\vec{yz}\in E\\[2mm]\dfrac{1-\alpha}{N}&\text{otherwise}\end{cases}$$

**汇点页面**（slide 26）：$y$ 没有出链时，"以概率 $\alpha$ 沿出链走"无法执行。两种处理：① 加自环；② **随机跳转**，即当作链接到所有页面（课程说常用的是这个）。

**遍历**（slide 27）：$\alpha<1$ 时每个状态到任何状态都有正概率（包括自己），链强连通且非周期，所以有唯一的 $\pi$。

**求 $\pi$**（slide 28）：从任意分布出发反复乘 $P$（幂迭代），收敛到 $\pi$；$\alpha$ 越小收敛越快，但越偏离原始链接结构。

```mermaid
flowchart LR
    Y["页面 y"] -->|"概率 α<br/>均匀选一条出链"| L["y 的出链邻居"]
    Y -->|"概率 1-α<br/>Random 按钮"| R["任意页面<br/>各 1/N"]
```

## 例子（脚本跑过）
4 个页面：$A\to B,\ A\to C,\ B\to C,\ C\to A$，$D$ 没有出链（sink），$\alpha=0.85$。

```mermaid
flowchart LR
    A --> B
    A --> C
    B --> C
    C --> A
    D["D (sink)"]
```
| 汇点处理 | $\pi(A)$ | $\pi(B)$ | $\pi(C)$ | $\pi(D)$ |
| --- | --- | --- | --- | --- |
| 随机跳转（课程常用） | 0.3693 | 0.2046 | 0.3785 | 0.0476 |
| 自环 | 0.2908 | 0.1611 | 0.2980 | 0.2500 |

- 随机跳转那一行：解特征向量、幂迭代 50 次、`networkx.pagerank(alpha=0.85)` 三种方法结果一致。
- $D$ 没有入链。随机跳转时 $D$ 那一行是均匀的 $1/4$，所以 $\pi(D)=\frac{1-\alpha}{N}\,(1-\pi(D))+\frac14\pi(D)$，解得 $\pi(D)=0.0375/0.7875\approx0.0476$，和表里一致。
- 自环让 $D$ 变成"陷阱"，分数被高估到 0.25：这就是课程说随机跳转更常用的原因。

## Gotchas
- **$\alpha$ 的方向**：课程里 $\alpha$ 是跟随链接的概率，$1-\alpha$ 是随机跳转。有些资料反过来用 $\alpha$ 表示跳转概率（或叫 teleportation probability），做题先看定义。
- $\alpha=1$ 就是原来的简单随机游走，可能不遍历；$\alpha$ 取 0 则 $\pi$ 是均匀分布，和链接无关。原始论文用 0.85（未深入，见 Sources）。
- PageRank 是 $\pi$（行向量，$\pi P=\pi$），不是 $P$ 的某一行。
- PageRank 不在课程的 black box 清单里，考试主要考概念：为什么要阻尼、sink 怎么处理、遍历的条件。题库 subtopic「Markov chains & PageRank」有 9 道练习题（2026-11-30 补）。

## Connections
- [[Markov Chain]]、[[Strongly Connected Components]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 GR4（slide 14–28：PageRank、Webgraph、First Idea、Problem 1、Second Idea、Problem 2、Rank Definition、Random Walk、Stationary Distribution、Problems、Random Surfer、Transition Matrix、Sink Nodes、Ergodic、Finding Pi）
- Brin & Page 1998, *The Anatomy of a Large-Scale Hypertextual Web Search Engine*（阻尼因子 0.85；未深入）
- Langville & Meyer, *Google's PageRank and Beyond*（汇点处理、收敛速度与 $\alpha$ 的关系；未深入）
- 例子用 numpy 特征向量、幂迭代和 `networkx.pagerank` 三种方法核对
