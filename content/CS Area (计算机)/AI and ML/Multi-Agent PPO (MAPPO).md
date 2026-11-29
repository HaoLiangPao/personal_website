---
title: Multi-Agent PPO (MAPPO)
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - MAPPO
  - IPPO
draft: false
---
## Definition
**MAPPO (Multi-Agent PPO)** 是把 [[Proximal Policy Optimization (PPO)]] 用到合作多智能体任务上的做法：每个智能体的策略只看局部观测，但训练时的**价值函数可以使用全局信息**，也就是 CTDE 结构。Yu 等人（2022）发现，只要按几条实现细节调好，这个简单的做法在四个常用多智能体基准上，往往能追平甚至超过 QMIX、MADDPG 等专门的离策略算法。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 集中式价值函数 | Centralized value function, $V_\phi(s)$ | 输入包含全局信息的价值网络，只在训练时使用 |
| 独立 PPO | IPPO, Independent PPO | 策略和价值函数都只用局部输入 |
| 参数共享 | Parameter sharing | 同质智能体共用策略和价值函数的参数 |
| 价值归一化 | Value normalization | 用价值目标的滑动均值和标准差把目标标准化 |
| 训练轮数 | Training epochs | 同一批数据重复训练的次数 |
| 小批量 | Mini-batch | 把一批数据切开分别做梯度更新 |
| 全局状态 | Global state | 比单个智能体观测更完整的状态信息 |

## 机制
MAPPO 的结构与单智能体 PPO 几乎相同：学一个策略 $\pi_\theta(a_i\mid o_i)$ 和一个价值函数 $V_\phi(s)$，两个独立的网络。价值函数只用来减小方差，只在训练时用，所以它可以输入执行时拿不到的全局信息。

| | 策略输入 | 价值函数输入 |
| --- | --- | --- |
| **MAPPO** | 局部观测 $o_i$ | 全局信息 |
| **IPPO** | 局部观测 $o_i$ | 局部观测 $o_i$ |

```mermaid
flowchart TD
    subgraph 执行["执行阶段"]
        A1["智能体 i 的局部观测 o_i"] --> P["共享策略 π_θ"]
        P --> D["动作 a_i"]
    end
    subgraph 训练["训练阶段才有"]
        G["全局状态"] --> V["价值函数 V_φ"]
        V -->|"优势估计 GAE"| U["PPO 裁剪目标更新 π_θ"]
    end
```
同质智能体（观测和动作空间相同）共用同一套策略和价值函数参数；训练目标仍是 PPO 的裁剪目标，优势用 GAE 估计。设定是**合作**的：所有智能体共享一个团队奖励。

## 五条实践建议
论文用消融实验找出了影响最大的五个因素：

| 因素 | 建议 | 论文的依据 |
| --- | --- | --- |
| 价值归一化 | 使用，稳定价值学习 | 价值目标会随回报剧烈变化；归一化"从不损害训练"，在回报范围从 $-200$ 到 0 的 Spread 环境里至关重要 |
| 价值函数输入 | 同时包含局部的智能体特有特征和全局特征，并避免不必要地增大维度 | 把所有局部观测拼接的全局状态维度大，在智能体多的地图上效果差；只含环境共有信息的状态则缺少局部信息 |
| 训练数据使用 | 难任务最多 10 轮、简单任务 15 轮；尽量不切分小批量 | 多智能体里重复使用数据太多会让性能下降；论文用至多 2 个小批量，大多数情况不切 |
| PPO 裁剪 | 裁剪比例 $\epsilon$ 保持在 0.2 以下，在稳定和收敛速度间调 | $\epsilon=0.2,0.3,0.5$ 常导致次优 |
| 批大小 | 用大批量拿到最好的性能，再调小来优化样本效率 | 存在一个临界批大小，低于它性能差 |

论文推测，训练轮数和裁剪范围小一点之所以有益，是因为它们限制了每次更新中策略的变化，缓解了多智能体里的**非平稳性**，见 [[Multi Agent Reinforcement Learning]]。这与单智能体连续控制的常见做法正好相反：那里常见做法是把批次切成约 32 或 64 个小批量，训练几十轮，并取 $\epsilon=0.2$。

## 结果
在四个合作测试平台上评估：多智能体粒子世界 (MPE)、StarCraft 多智能体挑战 (SMAC)、Google Research Football、Hanabi。

- 在 MPE、SMAC、Football、Hanabi 上，MAPPO 的最终回报和样本效率与离策略基线（QMIX、MADDPG、VDN 等）相比，往往有竞争力或更优，且几乎不需要调超参数或专门的算法修改。
- 不使用全局信息的 IPPO 在许多环境里也相当好，只是在某些任务里最终回报略低于 MAPPO。
- 论文是在合作设定下做的实验。

## Gotchas
- **只适用于合作设定。** 论文只考虑共享奖励；竞争和混合设定需要别的处理。
- **仍是同策略。** 每批数据用完就丢，样本效率要靠上面的实现细节保证，不像离策略方法（如 [[Value-Decomposition Networks (VDN)]]，它沿用 DQN 的经验回放和目标网络）那样用回放缓冲。
- **参数共享要求智能体同质。** 论文里除 MPE 的 Comm 任务外，所有基准的智能体都是同质的；Comm 中没有使用参数共享。
- **全局状态的设计很关键。** 简单拼接所有观测不一定有效，需要把全局特征和智能体特有特征合起来，且控制维度。
- 对单智能体 PPO 有用的超参数（批次切分、训练轮数）不能直接搬过来。

## Connections
- [[Proximal Policy Optimization (PPO)]]（单智能体基础）、[[Bellman Equation]]（优势函数）
- [[Multi Agent Reinforcement Learning]]、[[Value-Decomposition Networks (VDN)]]
- [[Reinforcement Learning]]

## Sources
- Yu et al., [The Surprising Effectiveness of PPO in Cooperative Multi-Agent Games](https://arxiv.org/abs/2103.01955), NeurIPS 2022：§3.1–3.3（Dec-POMDP、MAPPO 与 IPPO、参数共享）、§4（结果）、§5（五条建议）
