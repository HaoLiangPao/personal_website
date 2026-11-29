---
title: Markov Decision Problem (MDP)
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - MDP
  - Markov Decision Process
  - 马尔可夫决策过程
draft: false
---

## Definition
**马尔可夫决策过程 (Markov Decision Process, MDP)** 是对"智能体在环境里连续做决策"的数学建模：环境处于某个状态，智能体选一个动作，环境按概率转移到下一个状态并给出奖励。课程讲义叫它 Markov Decision *Problem*，本站标题沿用这个叫法。它是 [[Reinforcement Learning]] 的基础模型。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 状态集 | State set, $S$ | 所有可能状态 |
| 动作集 | Action set, $A$ | 所有可能动作 |
| 转移函数 | Transition function, $P(s'\mid s,a)$ | 在 $s$ 做 $a$ 后转到 $s'$ 的概率；本站旧笔记里写作 $T[s,a,s']$ |
| 奖励函数 | Reward function, $R(s,a)$ | 在 $s$ 做 $a$ 得到的（期望）奖励；也有写成 $R(s,a,s')$ 的版本 |
| 折扣因子 | Discount factor, $\gamma$ | 未来奖励的权重 |
| 策略 | Policy, $\pi(s)$ | 每个状态选什么动作 |
| 最优策略 | Optimal policy, $\pi^*$ | 期望回报最大的策略 |
| 马尔可夫性 | Markov property | 下一状态和奖励只依赖当前状态和动作，与更早的历史无关 |

## 形式化定义
一个 MDP 是一个五元组 $\langle S, A, P, R, \gamma\rangle$。转移函数是概率分布：对每个 $(s,a)$，所有可能的下一个状态的概率之和为 1。

**马尔可夫性**：

$$\Pr(s_{t+1}, r_{t+1} \mid s_t, a_t, s_{t-1}, a_{t-1}, \ldots) = \Pr(s_{t+1}, r_{t+1} \mid s_t, a_t)$$

这条性质约束的是**状态的设计**：状态必须包含决策所需的全部信息。如果只看一张截图无法判断速度，那"位置"就不是马尔可夫状态，需要把几帧叠起来（DQN 就这么做）。

**目标**：找策略 $\pi$，使期望回报 $\mathbb{E}_\pi\left[\sum_{k\ge0}\gamma^k r_{t+k+1}\right]$ 最大。得到这个最优策略的两个经典动态规划算法是 [[Policy Iteration]] 和 [[Value Iteration]]，它们的基础是 [[Bellman Equation]]。

## 例子：设备保养
- 状态：$W$（正常）、$B$（故障）。动作：`run`（继续生产）、`repair`（维修）。折扣 $\gamma=0.9$。

```mermaid
flowchart LR
    W["W 正常"] -->|"run: 概率 0.9，奖励 +10"| W
    W -->|"run: 概率 0.1，奖励 +10"| B["B 故障"]
    W -->|"repair: 概率 1，奖励 0"| W
    B -->|"run: 概率 1，奖励 0"| B
    B -->|"repair: 概率 0.8，奖励 -5"| W
    B -->|"repair: 概率 0.2，奖励 -5"| B
```
每个 $(s,a)$ 的出边概率之和为 1。短视的策略"一直 run"在 $W$ 状态期望回报只有 52.6（因为设备坏了就再也修不好），而最优策略是"$W$ 时 run、$B$ 时 repair"，$W$ 状态的期望回报是 85.2。具体怎么算见 [[Bellman Equation]]。

## Model-based Learning
现实里 $P$ 和 $R$ 一般事先不知道，所以上面的动态规划不能直接用。智能体需要先学习环境：把它的"一生"看成一串经验元组 $\langle s, a, s', r\rangle$，和监督回归里的训练样本很像。

#todo add transition matrixs

有了足够多的数据，就能用观察到的频率构造 $P$ 和 $R$ 的近似，再把它当成真实的 $P$、$R$ 去跑 policy / value iteration。这叫 **model-based learning**。

## Model Free Learning
相反，**model-free** 方法不去显式建模，直接从数据中学出策略或价值，不经过把数据转换成转移表这一步。典型的是 [[Q-Learning]]。[[Dyna-Q]] 则把两者结合：用真实经验学模型，再用模型生成模拟经验来更新 Q 表。

#todo add robot experinment here

## Gotchas
- 奖励函数是设计者给的，它决定了"最优"的含义；奖励写错会得到钻空子的策略，见 [[Reward Shaping]]。
- 马尔可夫性是对**状态表示**的要求。观测不完整时（部分可观测），需要 POMDP，或者把历史编码进状态。
- 折扣因子不只是数学便利：它决定智能体多有远见，$\gamma$ 越小越短视。
- 有限 MDP 里，最优**价值**函数是唯一的，但最优**策略**可以有多个。

## Connections
- [[Reinforcement Learning]]、[[Bellman Equation]]
- [[Q-Learning]]、[[Dyna-Q]]、[[Multi Agent Reinforcement Learning]]

## Sources
- Sutton & Barto, [*Reinforcement Learning: An Introduction*](http://incompleteideas.net/book/the-book-2nd.html), 2nd ed.：Ch. 3（有限 MDP）、§4.3 Policy Iteration、§4.4 Value Iteration
