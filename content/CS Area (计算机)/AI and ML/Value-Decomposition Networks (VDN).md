---
title: Value-Decomposition Networks (VDN)
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - VDN
  - 值分解网络
draft: false
---
## Definition
**VDN (Value-Decomposition Networks)** 是合作多智能体强化学习里的一种值分解方法：假设团队的联合动作价值函数可以写成各智能体个体价值之和，用**共享的团队奖励**通过这个求和端到端训练，每个智能体只需要自己的局部观测就能行动。它同时解决独立学习的"虚假奖励"和完全集中方法的"指数动作空间"两个问题（Sunehag 等，2017）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 值分解 | Value Decomposition | 把团队价值拆成个体价值 |
| 团队价值 | Team / joint Q, $Q_{tot}$ | 联合观测历史和联合动作的价值 |
| 个体价值 | Individual Q, $\tilde Q_i$ | 只依赖智能体 $i$ 自己的局部观测历史和动作 |
| 虚假奖励 | Spurious reward | 来自队友（不可见）行为的奖励，让智能体误以为自己的动作有效 |
| 懒惰智能体 | Lazy agent | 一个智能体学会了有效策略，另一个被"劝退" |
| 集中训练，分散执行 | CTDE | 训练时用联合奖励，执行时各自独立 |
| 权重共享 | Weight sharing | 各智能体共用网络参数 |

## 机制
联合动作价值被近似为各智能体个体价值的和：

$$Q\bigl((h_1,\dots,h_d),(a_1,\dots,a_d)\bigr)\approx\sum_{i=1}^{d}\tilde Q_i(h_i,a_i)$$

其中 $h_i$ 是智能体 $i$ 的观测历史，$\tilde Q_i$ 只依赖它自己的局部信息。

```mermaid
flowchart LR
    O1["智能体 1 局部观测"] --> Q1["个体 Q̃1"]
    O2["智能体 2 局部观测"] --> Q2["个体 Q̃2"]
    Q1 --> S["求和 Q_tot"]
    Q2 --> S
    R["团队奖励 r"] -->|"TD 误差，梯度穿过求和"| S
```
**训练**：用团队奖励 $r$ 对 $Q_{tot}=\sum_i\tilde Q_i$ 做 Q-learning 的 TD 更新，梯度反向传播穿过求和，传给每个 $\tilde Q_i$。$\tilde Q_i$ 是**隐式**学出来的，不需要为智能体 $i$ 单独设计奖励，也不要求它是任何特定奖励下的真实动作价值。

**执行**：每个智能体对自己的 $\tilde Q_i$ 贪心选动作，等价于一个中央仲裁者最大化总和 $\sum_i\tilde Q_i$ 来选联合动作。所以学习需要一些集中（共享奖励、联合更新），部署时各智能体可以独立。

## 例子
两个智能体各有 push 和 idle 两个动作。设训练后：

| 动作 | $\tilde Q_1$ | $\tilde Q_2$ |
| --- | --- | --- |
| push | 4 | 5 |
| idle | 1 | 2 |

- 各自贪心：智能体 1 选 push（4 > 1），智能体 2 选 push（5 > 2）。
- 联合最优：$Q_{tot}(\text{push},\text{push})=4+5=9$ 是四种组合里的最大值。两者一致，所以不需要在执行时做 $2^2$ 种联合动作的搜索；$d$ 个智能体时，只需 $d$ 次各自的 $\arg\max$，不是 $|A|^d$。

## 解决什么问题
| 问题 | 独立学习 | 完全集中 | VDN |
| --- | --- | --- | --- |
| 虚假奖励 | 有 | — | 通过分解，把团队奖励归因到个体价值上 |
| 联合动作空间 | 不涉及 | 指数增长 | 每个智能体只学自己的动作空间 |
| 懒惰智能体 | 可能 | 可能 | 与权重共享、角色信息等搭配可以缓解 |
| 可分散执行 | 是 | 否 | 是 |

论文指出，单独的值分解在某些任务里仍会出现懒惰智能体，加上权重共享和角色信息后才能完美学会；这些组合是论文的经验结论。

## 局限：加法表达不了的情形
VDN 假设价值可以相加，所以一个动作的价值如果**依赖队友的动作**，求和就表示不了。例如搬箱子：只有两者**同时** push 才得到 $+10$，其他组合都是 0。要用 $Q_1+Q_2$ 表示：

$$\begin{aligned}Q_1(p)+Q_2(p)&=10,\quad Q_1(p)+Q_2(i)=0,\\ Q_1(i)+Q_2(p)&=0,\quad Q_1(i)+Q_2(i)=0\end{aligned}$$

把第一式减去第二式，得 $Q_2(p)-Q_2(i)=10$；把第三式减去第四式，得 $Q_2(p)-Q_2(i)=0$。两个结论互相**矛盾**，所以没有任何 $Q_1$、$Q_2$ 能精确表示这个收益。

**QMIX** 是针对这个局限的扩展：用一个混合网络把 $Q_a$ 组合成 $Q_{tot}$，不是简单求和，而是只要求 $Q_{tot}$ 对每个 $Q_a$ **单调不减**：

$$\frac{\partial Q_{tot}}{\partial Q_a}\ge0$$

这样全局 argmax 仍等于各个体 argmax，分散执行仍成立；QMIX 的混合网络通过限制权重为正来保证这一点，并能在训练时使用全局状态。上面的搬箱子收益 $Q_{tot}=10\cdot\min(\tilde Q_1,\tilde Q_2)$（取 $\tilde Q(p)=1,\tilde Q(i)=0$）是一个单调函数；QMIX 要求的正是这类单调关系，而不是求和。

## Gotchas
- **加法是强假设。** 它让分散执行成立，代价是只能表示"可加"的团队价值。
- **个体 $\tilde Q_i$ 没有独立的物理意义。** 它只在求和后才对应团队价值，不要把它当作"智能体 $i$ 的真实价值"来解读或比较。
- **依赖权重共享时要求智能体同质。** 异质智能体需要角色信息。
- 与 [[Deep Q-Network (DQN)]] 类似，它是基于价值的方法，只适用于离散动作。

## Connections
- [[Multi Agent Reinforcement Learning]]（难点与整体框架）
- [[Q-Learning]]、[[Deep Q-Network (DQN)]]（VDN 的个体网络是 DQN 风格）
- [[Multi-Agent PPO (MAPPO)]]（基于策略的另一条路线）
- [[Bellman Equation]]、[[Temporal-Difference Learning]]

## Sources
- Sunehag et al., [Value-Decomposition Networks For Cooperative Multi-Agent Learning](https://arxiv.org/abs/1706.05296), 2017：摘要、§3（分解公式、训练与执行）、独立学习和集中方法的问题
- Rashid et al., [QMIX: Monotonic Value Function Factorisation for Deep Multi-Agent Reinforcement Learning](https://arxiv.org/abs/1803.11485), ICML 2018：单调性约束（式 1）、正权重混合网络
- 例子和"加法表达不了"的推导是本站自拟
