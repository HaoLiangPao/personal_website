---
title: Multi Agent Reinforcement Learning
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - MARL
  - 多智能体强化学习
draft: false
---
## Definition
**多智能体强化学习 (Multi-Agent Reinforcement Learning, MARL)** 研究多个智能体在同一个环境里同时学习。每个智能体只能看到自己的局部观测、只控制自己的动作，但环境的变化和奖励取决于**所有智能体的联合动作**。它在单智能体 [[Reinforcement Learning]] 之上多出四个难点：环境对每个智能体是非平稳的、团队奖励难以归因、联合动作空间指数增长、以及多个稳定解之间的选择。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 联合动作 | Joint action | 所有智能体动作的组合 $\mathbf a=(a_1,\dots,a_n)$ |
| 去中心化部分可观测 MDP | Dec-POMDP | 合作多智能体的标准模型：共享奖励，每个智能体只有局部观测 $o_i$ |
| 集中训练，分散执行 | CTDE, Centralized Training with Decentralized Execution | 训练时可用全局信息，执行时每个智能体只用自己的观测 |
| 独立学习 | Independent Learning, IQL / IPPO | 每个智能体把其他智能体当作环境的一部分，各学各的 |
| 非平稳性 | Non-stationarity | 其他智能体的策略在变，所以环境对自己来说不是固定的 |
| 信用分配 | Credit Assignment | 把团队奖励归因到每个智能体的贡献 |
| 懒惰智能体 | Lazy agent | 一个智能体学会了有用的策略，另一个因探索会拖累团队而停止学习 |
| 值分解 | Value Decomposition | 把团队价值拆成各智能体的个体价值 |
| 参数共享 | Parameter Sharing | 同类智能体用同一套网络参数 |
| 均衡 | Equilibrium | 没有智能体能单方面通过改变策略获益的状态 |

## 设定
多智能体问题按奖励结构分三类：

| 类别 | 奖励 | 例子 |
| --- | --- | --- |
| 合作 | 所有智能体共享同一个团队奖励 | 一起完成任务的机器人团队 |
| 竞争 | 一方所得即另一方所失（零和） | 两人棋类 |
| 混合 | 既合作又竞争 | 两支队伍对抗，队内合作 |

合作情形的标准模型是 Dec-POMDP：状态 $s$、每个智能体的局部观测 $o_i=O(s;i)$、联合动作 $\mathbf A$、共享奖励 $R(s,\mathbf A)$。每个智能体的策略是 $\pi_\theta(a_i\mid o_i)$，大家共同最大化折扣累计奖励。下面的 [[Value-Decomposition Networks (VDN)]] 和 [[Multi-Agent PPO (MAPPO)]] 都是针对这一设定。

## 三种训练思路
| 思路 | 做法 | 问题 |
| --- | --- | --- |
| 完全集中 | 一个中央控制器学联合动作 | 联合动作空间随智能体数量**指数增长**；执行时也需要集中 |
| 完全独立 | 每个智能体只用自己的观测和团队奖励学 | 环境非平稳；会收到来自队友行为的**虚假奖励信号** |
| **CTDE** | 训练时用全局信息（如集中式 critic 或混合网络），执行时只用局部观测 | 要设计怎样把全局信息用于训练 |

```mermaid
flowchart LR
    subgraph 训练["训练阶段: 可用全局信息"]
        G["全局状态 / 所有智能体的观测与动作"] --> C["集中式 critic 或混合网络"]
    end
    subgraph 执行["执行阶段: 只用局部观测"]
        O1["智能体 1: 观测 o1 → 动作 a1"]
        O2["智能体 2: 观测 o2 → 动作 a2"]
    end
    C -.->|"训练信号"| O1
    C -.->|"训练信号"| O2
```
CTDE 是现在最主要的范式：训练时的额外信息只是帮助学习，部署时不需要它。

## 四个难点与常见做法

### 1. 非平稳性
单智能体 Q-learning 假设环境转移固定。多智能体里，其他智能体的策略也在更新，所以对某一个智能体来说转移概率 $P(s'\mid s,a)$ 在变，违反 Markov 假设，Q-learning 的收敛前提不再成立。MADDPG 的论文还引用前人的观察：经验回放也因此不能直接用，因为旧样本是在别的智能体旧策略下产生的。

**例子**：两个机器人合作搬箱子，只有两者**同时** push 才得到共享奖励 $+10$，否则为 0。设智能体 2 以概率 $p$ push，则对智能体 1：

$$Q_1(\text{push})=10p,\qquad Q_1(\text{idle})=0$$

智能体 2 的策略从随机探索（$p\approx0.1$，$Q_1(\text{push})\approx1$）学到几乎总是 push（$p\approx1$，$Q_1(\text{push})\approx10$）时，智能体 1 的"同一个动作"的价值从 1 变到 10。它看到的环境并没有固定下来。

常见做法：
- **CTDE + 集中式 critic**：**MADDPG** 的出发点是，如果知道所有智能体的动作，转移概率 $P(s'\mid s,a_1,\dots,a_N,\pi_1,\dots,\pi_N)$ 就不随策略的变化而变化，即环境是平稳的。所以它给每个智能体一个 critic，输入所有智能体的观测和动作；actor 只用局部观测，执行时只用 actor。
- **联合经验回放**：存联合转移 $(s,\mathbf a,\mathbf r,s')$，让 critic 看到完整上下文。
- **限制每次更新的幅度**：[[Multi-Agent PPO (MAPPO)]] 的作者推测，更少的训练轮数和更小的裁剪范围能限制策略的变化，从而缓解非平稳性。
- **对手建模**：显式学习其他智能体的策略模型。

### 2. 信用分配
合作任务里的团队奖励只反映联合结果，单个智能体无法判断自己的动作有没有贡献。独立学习者会收到**来自队友行为的虚假奖励**；还可能出现**懒惰智能体**：一个智能体学会了有效策略后，另一个智能体的探索会破坏团队奖励，于是它被"劝退"，只剩一个智能体在干活。

做法：
- **值分解**：把团队价值拆成个体价值之和，见 [[Value-Decomposition Networks (VDN)]]；**QMIX** 用单调的混合网络，满足 $\partial Q_{tot}/\partial Q_a\ge0$，能表示比求和更丰富的函数。
- **反事实基线 (COMA)**：把当前联合动作的结果与"保持其他智能体动作不变、只把本智能体的动作边缘化掉"的结果比较，得到这个智能体的贡献。

### 3. 规模
联合动作数是 $|A|^n$。每个智能体有 6 个动作时：

| 智能体数 $n$ | 联合动作数 $6^n$ |
| --- | --- |
| 2 | 36 |
| 5 | 7,776 |
| 10 | 60,466,176 |

完全集中的方法因此不可行。做法：
- **参数共享**：同类智能体用同一套参数，各自仍按自己的观测行动。MAPPO 的论文在智能体同质的环境里都用了它。
- **值分解**：每个智能体的网络只看局部观测，总规模随 $n$ 线性增长。
- **均场近似 (Mean Field RL)**：把一个智能体与整个群体的交互，近似成它与群体"平均效果"的交互。
- 图神经网络和注意力机制：让智能体学习该关注哪些其他智能体，只处理局部交互。

### 4. 均衡选择
竞争或混合设定里可能有多个稳定点，要选出收敛到哪个：
- **自博弈 (Self-Play)**：让智能体与自己的副本对战。一般不保证收敛到 Nash 均衡。
- **虚拟博弈 (Fictitious Play)**：每个智能体对其他智能体**历史的平均策略**做最佳响应。
- **帕累托最优 (Pareto Optimality)**：寻找没人能在不伤害他人的前提下变得更好的解。

纯合作设定下这一点不突出：所有智能体共享同一个奖励，目标一致。

## 算法一览
| 算法 | 类型 | 要点 | 笔记 |
| --- | --- | --- | --- |
| IQL | 独立学习 | 每个智能体各学一个 Q 函数 | [[Q-Learning]] 的直接多智能体版本 |
| VDN | 值分解 | 团队 Q 等于个体 Q 之和 | [[Value-Decomposition Networks (VDN)]] |
| QMIX | 值分解 | 单调混合网络，混合时可用全局状态 | 见 VDN 笔记的"局限" |
| MADDPG | CTDE actor-critic | 每个智能体一个集中式 critic，连续动作 | |
| COMA | CTDE actor-critic | 反事实基线解决信用分配 | |
| MAPPO | CTDE actor-critic | PPO 加集中式价值函数 | [[Multi-Agent PPO (MAPPO)]] |

## Gotchas
- 只看团队总奖励无法判断一个算法为什么好或不好；除了总分，可以另加诊断指标来解释行为。
- 参数共享要求智能体同质（相同的观测和动作空间）；角色不同时要加角色信息，或不共享参数。
- 独立学习不一定差：MAPPO 的论文里，不使用全局信息的 IPPO 在多个测试环境里也与 QMIX 等方法相当，不要一开始就上复杂的 CTDE。

## Connections
- 前置：[[Reinforcement Learning]]、[[Markov Decision Problem (MDP)]]
- 单智能体基础：[[Q-Learning]]、[[Deep Q-Network (DQN)]]、[[Proximal Policy Optimization (PPO)]]
- 算法：[[Value-Decomposition Networks (VDN)]]、[[Multi-Agent PPO (MAPPO)]]
- 奖励设计：[[Reward Shaping]]

## Sources
- Lowe et al., [Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments](https://arxiv.org/abs/1706.02275), 2017（非平稳性、回放缓冲、CTDE、集中式 critic）
- Sunehag et al., [Value-Decomposition Networks For Cooperative Multi-Agent Learning](https://arxiv.org/abs/1706.05296), 2017（虚假奖励、懒惰智能体、集中式方法的指数动作空间）
- Rashid et al., [QMIX](https://arxiv.org/abs/1803.11485), ICML 2018（单调性约束、联合动作空间指数增长）
- Foerster et al., [Counterfactual Multi-Agent Policy Gradients](https://arxiv.org/abs/1705.08926), AAAI 2018（反事实基线、信用分配）
- Yang et al., [Mean Field Multi-Agent Reinforcement Learning](https://arxiv.org/abs/1802.05438), ICML 2018（均场近似）
- Yu et al., [The Surprising Effectiveness of PPO in Cooperative Multi-Agent Games](https://arxiv.org/abs/2103.01955), NeurIPS 2022（Dec-POMDP 定义、IPPO 对 MAPPO、参数共享）
- 自博弈、虚拟博弈、帕累托最优、图神经网络和注意力的简述是常见定义，未逐篇核对原文
