---
title: Policy Iteration
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - 策略迭代
draft: false
---
## Definition
**Policy Iteration（策略迭代）** 是在已知 MDP 模型时求最优策略的动态规划算法：反复做两件事，**策略评估**（算出当前策略的价值函数）和**策略改进**（对这个价值函数取贪心得到新策略），直到策略不再变化。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 策略评估 | Policy Evaluation | 求固定策略 $\pi$ 的 $v_\pi$（解期望方程） |
| 策略改进 | Policy Improvement | 对 $v_\pi$ 取贪心，得到更好的策略 |
| 贪心策略 | Greedy policy | 每个状态选 $\arg\max_a$ 的动作 |
| 策略改进定理 | Policy Improvement Theorem | 对 $v_\pi$ 贪心得到的新策略不会比 $\pi$ 差 |
| 策略稳定 | Policy stable | 改进一轮后策略没有任何变化 |
| 广义策略迭代 | GPI, Generalized Policy Iteration | 评估和改进交替进行的一般框架 |

## 流程
```mermaid
flowchart LR
    P0["任意初始策略 π"] --> E["策略评估: 求 v_π"]
    E --> I["策略改进: π ← 对 v_π 取贪心"]
    I --> S{"策略变了吗?"}
    S -->|"是"| E
    S -->|"否"| O["停止: π 是最优策略"]
```
1. **评估**：对当前策略 $\pi$ 反复做期望回溯，直到价值变化小于阈值 $\theta$：

$$v(s)\leftarrow\sum_{s',r}p(s',r\mid s,\pi(s))\bigl[r+\gamma\,v(s')\bigr]$$

2. **改进**：

$$\pi'(s)=\arg\max_a\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma\,v_\pi(s')\bigr]$$

3. 如果 $\pi'=\pi$，停止；否则回到第 1 步。每次评估都从上一个策略的价值开始，这通常明显加快评估的收敛。

**为什么有效**：策略改进定理保证每次得到的新策略不比旧策略差；除非已经最优，否则严格更好。有限 MDP 只有有限个确定性策略，所以这个过程在**有限次**迭代内收敛到最优策略和最优价值。

## 例子：设备保养 MDP
沿用 [[Markov Decision Problem (MDP)]] 的例子，$\gamma=0.9$，初始策略是"一直 run"。

**迭代 1**
- 评估：$v(B)=0$（永远停在故障里），$v(W)=10/(1-0.81)=52.63$。
- 改进：各动作的值如下。

| 状态 | run | repair | 新动作 |
| --- | --- | --- | --- |
| $W$ | 52.63 | $0.9\times52.63=47.37$ | run |
| $B$ | $0+0.9\times0=0$ | $-5+0.9(0.8\times52.63)=32.89$ | **repair** |

**迭代 2**
- 评估新策略（$W$: run，$B$: repair）：解得 $v(W)=85.16$，$v(B)=68.68$。
- 改进：$W$ 的 run $85.16$ 对 repair $76.65$；$B$ 的 repair $68.68$ 对 run $61.81$。策略不变，停止。

只用了 2 轮评估。这个结果和 [[Value Iteration]] 收敛到的 $v_*$ 一致，也和 [[Bellman Equation]] 里逐项验证的结果一致。

## 和 Value Iteration 的关系
Value Iteration 相当于把策略评估截断成只做一次扫描，再立刻改进。介于两者之间还有"评估几次扫描再改进"的各种变体，统称截断的策略迭代，它们在折扣有限 MDP 上都收敛到最优策略。这种评估与改进交替的结构就是 **GPI**；S&B 在 §4.6 指出，几乎所有强化学习方法都可以用 GPI 来描述。

## Gotchas
- **每轮评估代价高。** 评估本身是迭代计算，需要多次扫描；也可以把期望方程当作线性方程组直接求解，但状态多时代价很大。
- **需要模型。** 同 [[Value Iteration]]。
- **平局要一致处理。** 改进时如果有多个动作同样好，必须有固定的打破平局的规则，否则策略可能在等价的动作间来回变化，永远"不稳定"。

## Connections
- [[Value Iteration]]、[[Bellman Equation]]
- [[Markov Decision Problem (MDP)]]、[[Reinforcement Learning]]
- 采样版本：[[SARSA]]、[[Q-Learning]]

## Sources
- Sutton & Barto, [*Reinforcement Learning: An Introduction*](http://incompleteideas.net/book/the-book-2nd.html), 2nd ed.：§4.2 Policy Improvement、§4.3 Policy Iteration（算法框、有限次收敛）、§4.6 Generalized Policy Iteration
- 数值例子是本站自拟，评估部分解线性方程，改进部分逐项代入
