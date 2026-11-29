---
title: Deep Q-Network (DQN)
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - DQN
draft: false
---
## Definition
**DQN (Deep Q-Network)** 用神经网络 $Q(s,a;\theta)$ 来近似 [[Q-Learning]] 里的 Q 表，使它能处理状态空间太大、无法用表格存储的问题（如图像输入）。直接把 Q-learning 和神经网络结合会训练不稳定，DQN 的贡献是用**经验回放**和**目标网络**两个技巧让它能稳定训练，在 49 款 Atari 游戏上达到了与职业游戏测试员相当的水平（Mnih 等，*Nature*, 2015）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 经验回放 | Experience Replay | 把经历存起来，训练时随机抽样重复使用 |
| 回放缓冲 | Replay Buffer / Memory | 保存最近 $N$ 条 $(s,a,r,s')$ 的容器 |
| 目标网络 | Target Network, $\theta^-$ | 参数每隔 $C$ 步才从在线网络复制一次的冻结副本，用来算 TD 目标 |
| TD 目标 | TD target, $y$ | $r+\gamma\max_{a'}Q(s',a';\theta^-)$ |
| 在线网络 | Online network, $\theta$ | 被梯度更新的网络 |
| 致命三元组 | Deadly Triad | 函数近似、自举、异策略三者并存时可能发散 |
| 帧堆叠 | Frame stacking | 把最近几帧叠起来作为输入，恢复速度等信息 |

## 机制
训练的是一个回归问题：让在线网络的预测 $Q(s,a;\theta)$ 靠近目标 $y$：

$$L(\theta)=\mathbb{E}_{(s,a,r,s')}\Bigl[\bigl(r+\gamma\max_{a'}Q(s',a';\theta^-)-Q(s,a;\theta)\bigr)^2\Bigr]$$

```mermaid
flowchart LR
    ENV["环境"] -->|"存入 (s,a,r,s')"| BUF["回放缓冲"]
    BUF -->|"随机抽小批量"| TRAIN["最小化 L(θ)"]
    NET["在线网络 θ"] --> TRAIN
    TARGET["目标网络 θ⁻"] -->|"提供 TD 目标"| TRAIN
    TRAIN -->|"梯度更新"| NET
    NET -.->|"每 C 步复制"| TARGET
    NET -->|"ε-greedy 选动作"| ENV
```
**两个关键技巧**：

1. **经验回放**：连续的经历高度相关，直接按时间顺序训练会让梯度被相邻样本带偏。随机抽样打破相关性，并让每条经历被多次使用，提高数据效率。因为回放里的数据来自旧策略，学习必须是**异策略**的，Q-learning 满足这一点。
2. **目标网络**：如果 TD 目标也用正在更新的 $\theta$ 算，每次更新都会同时移动预测和目标，像追自己的尾巴。目标网络把目标固定住 $C$ 步，让回归问题暂时稳定。

## 例子：Nature 论文里的 Atari 设置
下面这些是 Mnih 等人论文里对 Atari 的具体配置（不同任务会调整）：

| 项目 | 论文设置 |
| --- | --- |
| 输入 | 4 帧预处理后的 $84\times84$ 灰度图堆叠 |
| 奖励 | 裁剪到 $[-1,1]$（正数记 $+1$，负数记 $-1$），使不同游戏可共用超参数 |
| 折扣 | $\gamma=0.99$ |
| 探索 | $\epsilon$-greedy，$\epsilon$ 在前 100 万帧从 1.0 线性降到 0.1，之后固定 0.1 |
| 回放缓冲 | 最近 100 万帧 |
| 优化 | RMSProp，小批量大小 32 |

## 为什么还是不稳定
DQN 同时具备致命三元组的三个要素：神经网络（函数近似）、TD 目标（自举）、$\max$ 加回放（异策略）。Sutton & Barto 指出三者同时出现时有不稳定和发散的风险，去掉其中任意一个就能避免。回放和目标网络是缓解手段，**不是消除**。

## 常见改进
- **Double DQN**：Q-learning 的 $\max$ 在估计有噪声时会系统性高估动作价值。Double DQN 用在线网络**选**动作、目标网络**评估**它：$y=r+\gamma Q\bigl(s',\arg\max_{a'}Q(s',a';\theta);\theta^-\bigr)$。van Hasselt 等人的实验显示，DQN 在部分 Atari 游戏上有明显的高估（见 Sources）。
- **Dueling DQN**：网络分成两路，分别估计状态价值和动作优势，再合成 $Q$（Wang 等，2016）。

## Gotchas
- DQN 只能处理**离散动作**：它每一步要对所有动作取 $\max$。连续动作（如方向盘角度）要用策略类方法，如 [[Proximal Policy Optimization (PPO)]]。
- 回放缓冲太小，样本多样性不够；太大，里面全是过时的旧策略数据。
- 目标网络更新太频繁起不到稳定作用，太慢则学习变慢。
- 奖励裁剪让不同游戏可共用超参数，但丢失了奖励大小的信息，对需要区分大小奖励的任务不合适。

## Connections
- [[Q-Learning]]（表格版）、[[Dyna-Q]]（另一种提高数据效率的方法）
- [[Bellman Equation]]（TD 目标来自最优方程）
- [[Convolutional Neural Network (CNN)]]（Atari 的特征提取）
- [[Reinforcement Learning]]

## Sources
- Mnih et al., [Human-level control through deep reinforcement learning](https://www.nature.com/articles/nature14236), *Nature* 518, 2015（配置、经验回放、目标网络、$\epsilon$ 退火、奖励裁剪）；早期版本见 [arXiv:1312.5602](https://arxiv.org/abs/1312.5602)
- van Hasselt et al., [Deep Reinforcement Learning with Double Q-learning](https://arxiv.org/abs/1509.06461), 2015
- Wang et al., [Dueling Network Architectures for Deep Reinforcement Learning](https://arxiv.org/abs/1511.06581), 2015
- Sutton & Barto, [*Reinforcement Learning: An Introduction*](http://incompleteideas.net/book/the-book-2nd.html), 2nd ed.：§11.3 The Deadly Triad
