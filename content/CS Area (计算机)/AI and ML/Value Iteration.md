---
title: Value Iteration
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 价值迭代
draft: false
---
## Definition
**Value Iteration（价值迭代）** 是在已知 MDP 模型（$p$ 和奖励）时求最优策略的动态规划算法：把 [[Bellman Equation]] 的最优方程直接当成更新规则，反复扫描所有状态，让价值函数收敛到 $v_*$，最后对它取贪心策略。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 扫描 | Sweep | 对所有状态各更新一次 |
| 回溯 | Backup | 用后继状态的价值更新当前状态 |
| 终止阈值 | Threshold, $\theta$ | 一次扫描中价值的最大变化小于它就停止 |
| 贪心策略 | Greedy policy | 对当前价值函数取 $\arg\max_a$ 得到的策略 |
| 策略评估 | Policy evaluation | 计算固定策略的价值 |

## 更新规则
对所有状态 $s$ 反复做：

$$v_{k+1}(s)=\max_a\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_k(s')\bigr]$$

任意初始 $v_0$ 都收敛到 $v_*$（折扣有限 MDP）。终止后输出贪心策略：

$$\pi(s)=\arg\max_a\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v(s')\bigr]$$

实际中不会迭代到精确收敛，而是在一次扫描里最大变化 $\Delta<\theta$ 时停止。

```mermaid
flowchart TD
    A["初始化 v 为任意值，终止状态为 0"] --> B["扫描所有状态: v(s) ← max_a 期望回溯"]
    B --> C{"本轮最大变化 Δ < θ ?"}
    C -->|"否"| B
    C -->|"是"| D["输出贪心策略 π(s)"]
```

## 例子：设备保养 MDP
沿用 [[Markov Decision Problem (MDP)]] 的例子，$\gamma=0.9$，从 $v_0=(0,0)$ 开始，每轮用上一轮的值更新两个状态：

| 轮数 $k$ | $v_k(W)$ | $v_k(B)$ | 此时的贪心策略 |
| --- | --- | --- | --- |
| 0 | 0 | 0 | |
| 1 | 10.00 | 0.00 | $W$: run，$B$: repair |
| 2 | 18.10 | 2.20 | $W$: run，$B$: repair |
| 3 | 24.86 | 8.43 | $W$: run，$B$: repair |
| 5 | 36.32 | 19.84 | $W$: run，$B$: repair |
| 收敛 | 85.16 | 68.68 | $W$: run，$B$: repair |

两个观察：

- 价值要很多轮才收敛（第 5 轮 $W$ 只有最终值的 43%，$B$ 只有 29%），但**贪心策略在第 1 轮就已经是最优的**。这说明策略往往比价值先稳定，也是 policy iteration 和"截断的策略评估"能工作的原因。
- 价值从终点奖励向前传播：$B$ 状态下 repair 要先付 $-5$，只有当 $W$ 的价值被 $+10$ 的奖励抬高后，repair 才显得划算。

第 1 轮的一个具体计算：$B$ 状态 repair 的值 $=-5+0.9(0.8\times10+0.2\times0)=2.2$，大于 run 的 $0+0.9\times0=0$。

## 和 Policy Iteration 比较
| | Value Iteration | [[Policy Iteration]] |
| --- | --- | --- |
| 每轮做什么 | 一次扫描，同时合并评估和改进 | 先把策略评估到收敛，再改进 |
| 更新里的动作 | 对动作取 $\max$ | 按当前策略的动作 |
| 中间产物 | 价值函数（不一定对应某个策略） | 一个完整的策略序列 |
| 外层迭代次数 | 多 | 少 |
| 每轮代价 | 低 | 高（含一个完整评估） |

两者都是**广义策略迭代**的特例：评估和改进交替进行，不同在于每次评估做多深。

## Gotchas
- **需要模型。** 必须知道 $p$ 和奖励，否则无法做期望回溯；没有模型时要用 [[Q-Learning]] 这类采样方法，或者 [[Dyna-Q]] 先学出模型。
- **S&B 的伪代码是原地更新**（in-place）：扫描中后面的状态立刻用到前面刚更新的值。上面的表是"每轮都用上一轮的值"的同步版本。两种方式收敛到同一个 $v_*$，中间值不同。
- 阈值 $\theta$ 越大停得越早、价值越粗糙；它决定价值的精度，不直接决定策略是否最优，所以最后一步要输出贪心策略，并按任务需要选择 $\theta$。
- 每轮扫描要遍历所有状态和动作，状态数大时代价高，这是它只适用于小规模、表格型问题的原因。

## Connections
- [[Bellman Equation]]（它的更新规则就是最优方程）
- [[Policy Iteration]]、[[Q-Learning]]（采样版本）、[[Dyna-Q]]
- [[Reinforcement Learning]]、[[Markov Decision Problem (MDP)]]

## Sources
- Sutton & Barto, [*Reinforcement Learning: An Introduction*](http://incompleteideas.net/book/the-book-2nd.html), 2nd ed.：§4.4 Value Iteration（式 4.10、算法框、终止条件）、§4.6 Generalized Policy Iteration
- 表中数值是本站自拟的例子，由同步 value iteration 计算
