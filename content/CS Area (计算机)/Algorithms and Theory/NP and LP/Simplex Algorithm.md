---
title: Simplex Algorithm
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Simplex
draft: true
---
## Definition
**Simplex（单纯形法）**：在 [[LP Standard Form|标准形]] LP 的可行域上，**从一个顶点走到相邻顶点**，每步目标值不降，直到没有更好的邻居为止。因为可行域是凸的，**局部最优的顶点就是全局最优**。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 顶点 | Vertex | 恰好 $n$ 个约束取等的可行点 |
| 邻居 | Neighbor | 共享 $n-1$ 个紧约束的顶点 |
| 紧约束 | Tight Constraint | 在该点取等号的约束 |
| 局部坐标 | Local Coordinates | 以当前顶点为原点重写 LP |
| 退化 | Degenerate Vertex | 超过 $n$ 个约束同时紧 |
| 初始顶点 | Starting Vertex | 算法的起点 |

## 在二维里的样子
以 [[Linear Programming]] 的例子 $\max x_1+6x_2$：
```mermaid
flowchart LR
    A["(0,0)<br/>目标 0"] -->|"沿 x2 方向"| B["(0,300)<br/>目标 1800"]
    B -->|"沿 x1 方向"| C["(100,300)<br/>目标 1900<br/>邻居更差，停止"]
```
- $(0,0)$ 的邻居是 $(200,0)$（值 200）和 $(0,300)$（值 1800）；走到更高的 $(0,300)$。
- $(0,300)$ 的邻居是 $(0,0)$（0）和 $(100,300)$（1900）；走到 $(100,300)$。
- $(100,300)$ 的邻居 $(200,200)$ 值 1600、$(0,300)$ 值 1800，都更差，停止，最优值 1900。

## $n$ 维里的做法
1. **当前顶点** $u$：恰好 $n$ 个紧约束。若在原点，目标系数就是"沿某坐标轴增长的收益"：全部 $\le0$ 就最优，否则选一个系数为正的方向走。
2. **一般顶点**：把坐标换到 $u$ 的局部坐标（让 $u$ 成为原点），LP 变成同样形状，再检查。
3. **移动**：沿选定方向走直到碰到第一个新的约束，得到邻居顶点。
4. 若所有局部目标系数都 $\le0$，**停止，当前顶点最优**。

## 三个关键问题
| 问题 | 回答 |
| --- | --- |
| 起点怎么找？ | 若 $b\ge0$，原点就是顶点。否则把"找初始可行顶点"本身化为另一个 LP（DPV §7.6.3）。 |
| 会不会绕圈？ | 退化顶点上可能多个步骤目标值不变，需要特殊处理（如 Bland's rule）。 |
| 要走多少步？ | 每步多项式，但步数最坏可以指数（Klee-Minty 立方体，遍历所有顶点）；实践中通常很少。 |

## 复杂度
- 每一步是多项式时间。
- **最坏情形指数**：Klee 和 Minty（1972）构造的立方体让 simplex 遍历所有顶点；类似构造也适用于 Bland's rule 等多种枢轴规则。
- 但实践中很快，是最广泛使用的 LP 算法之一。
- 多项式时间算法：椭圆法、内点法，见 [[Linear Programming]]。

## Gotchas
- **Simplex 不是多项式时间算法**，但 LP 属于 P（靠别的算法）。这是常见混淆。
- 无界 LP：simplex 会沿某方向一直走不碰到约束，要检测出来并报告 unbounded。
- 不可行 LP：在"找起点"这一步暴露。
- 在最大流的 LP 上，DPV 指出 simplex 的一步相当于在残量网络里选一条 $s$–$t$ 路径（§7.2）。

## Connections
- [[Linear Programming]]、[[LP Standard Form]]、[[LP Duality]]

## Sources
- DPV, *Algorithms*, [Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf) §7.1 与 §7.6
- Wikipedia: [Klee–Minty cube](https://en.wikipedia.org/wiki/Klee%E2%80%93Minty_cube)
