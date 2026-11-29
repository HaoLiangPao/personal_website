---
title: Reinforcement Learning
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - RL
  - 强化学习
draft: false
---
## Definition
**强化学习 (Reinforcement Learning, RL)** 研究智能体如何通过与环境交互来学会做决策：它没有人告诉它"正确答案"，只能在行动之后收到一个标量**奖励**，目标是让**长期累计奖励**最大。它和监督学习的区别在于：反馈是**评价性**的（这个动作带来了多少回报），不是**指导性**的（这个动作应该是什么），而且奖励往往**延迟**，当前动作的好坏要很多步以后才看得出来。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 智能体 | Agent | 做决策、被训练的一方 |
| 环境 | Environment | 智能体之外的一切，接收动作并给出新状态和奖励 |
| 状态 | State, $s$ | 环境当前的描述，决策依据 |
| 动作 | Action, $a$ | 智能体能做的选择 |
| 奖励 | Reward, $r$ | 每一步环境给出的标量反馈 |
| 回报 | Return, $G_t$ | 从 $t$ 时刻起的折扣奖励之和，真正要最大化的量 |
| 策略 | Policy, $\pi$ | 从状态到动作（或动作概率）的映射 |
| 价值函数 | Value Function | 在某状态（或状态加动作）下，按某策略继续走所能得到的期望回报 |
| 模型 | Model | 对环境转移和奖励的估计，$P$ 和 $R$ |
| 同策略 / 异策略 | On-policy / Off-policy | 学习的数据是否来自正在优化的那个策略 |
| 探索与利用 | Exploration / Exploitation | 尝试新动作，还是用已知最好的动作 |

## 交互循环
```mermaid
flowchart LR
    A["智能体<br/>策略 π"] -->|"动作 a_t"| E["环境"]
    E -->|"新状态 s_t+1 和奖励 r_t+1"| A
```
每一步：智能体按策略选动作，环境转移到新状态并给出奖励，如此循环直到回合结束。环境通常用 [[Markov Decision Problem (MDP)]] 来建模；价值函数满足 [[Bellman Equation]]。

回报定义为折扣奖励之和：

$$G_t = r_{t+1} + \gamma r_{t+2} + \gamma^2 r_{t+3} + \cdots = r_{t+1} + \gamma G_{t+1}$$

智能体优化的是**期望回报**，不是眼前这一步的奖励。折扣因子 $\gamma\in[0,1]$ 越小越短视；$\gamma=0$ 时只看下一步奖励。

## 方法的分类
```mermaid
flowchart TD
    RL["强化学习方法"] --> V["基于价值<br/>学 Q，再取 argmax"]
    RL --> P["基于策略<br/>直接优化 π"]
    RL --> AC["Actor-Critic<br/>策略加价值估计"]
    RL --> M["基于模型<br/>先学 P 和 R 再规划"]
    V --> V1["Q-Learning, SARSA, DQN"]
    P --> P1["策略梯度"]
    AC --> AC1["A2C, PPO"]
    M --> M1["Dyna-Q"]
```
| 类别 | 学什么 | 代表 | 笔记 |
| --- | --- | --- | --- |
| 动态规划（已知模型） | 价值函数或策略，用 Bellman 方程迭代求解 | Value Iteration、Policy Iteration | [[Value Iteration]]、[[Policy Iteration]] |
| 基于价值 | $Q(s,a)$，行动时取最大的动作 | Q-Learning、SARSA、DQN | [[Q-Learning]]、[[SARSA]]、[[Deep Q-Network (DQN)]] |
| 基于策略 / Actor-Critic | 直接优化 $\pi_\theta$，可配一个价值估计当 critic | 策略梯度、PPO | [[Proximal Policy Optimization (PPO)]] |
| 基于模型 | 先估计 $P$、$R$，再用模型规划或生成模拟经验 | Dyna-Q | [[Dyna-Q]] |
| 多智能体 | 多个智能体同时学习，环境对每个都是非平稳的 | MAPPO、VDN | [[Multi Agent Reinforcement Learning]]、[[Value-Decomposition Networks (VDN)]]、[[Multi-Agent PPO (MAPPO)]] |

## 三条主线问题
- **探索与利用**：只用当前最好的动作会错过更优解；加入随机探索（如 $\epsilon$-greedy）并随时间衰减。见 [[Exploration vs Exploitation]] 和 [[Q-Learning]] 的 Exploration 一节。
- **信用分配 (Credit Assignment)**：奖励延迟时，要判断是之前哪些动作造成了它。折扣、TD 学习和优势估计都在处理这个问题。
- **奖励设计**：奖励写得不好，智能体会钻空子。[[Reward Shaping]] 讨论怎样加辅助奖励而不改变最优策略。

## Gotchas
- 回报不等于奖励；价值函数依赖于**策略**，不只依赖奖励。
- 函数近似、自举和异策略三者同时出现时训练可能发散，这就是**致命三元组 (Deadly Triad)**，见 [[Deep Q-Network (DQN)]]。
- 同样的算法在不同随机种子下结果可能差别很大，评估时要多次运行。

## Connections
- 环境建模：[[Markov Decision Problem (MDP)]]、[[Bellman Equation]]
- 动态规划：[[Value Iteration]]、[[Policy Iteration]]
- 时序差分：[[Temporal-Difference Learning]]
- 基于价值：[[Q-Learning]]、[[SARSA]]、[[Dyna-Q]]、[[Deep Q-Network (DQN)]]
- 探索：[[Exploration vs Exploitation]]
- 策略优化：[[Proximal Policy Optimization (PPO)]]
- 奖励设计：[[Reward Shaping]]
- 多智能体：[[Multi Agent Reinforcement Learning]]

## Playground
[Gymnasium](https://gymnasium.farama.org/) 是 OpenAI Gym 的维护分支，是常用的强化学习环境接口。

## 待整理的原有草稿
### How to improve it
#### Dyna
##### Vectorization

##### Batch Update
minimize the loss information...
1. how the size of the batch are affecting the results

## Sources
- Sutton & Barto, [*Reinforcement Learning: An Introduction*](http://incompleteideas.net/book/the-book-2nd.html), 2nd ed.：Ch. 1（交互循环、与监督学习的区别）、Ch. 3（回报与价值函数）
- [Gymnasium 文档](https://gymnasium.farama.org/)
