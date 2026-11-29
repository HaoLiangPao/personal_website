---
title: Temporal-Difference Learning
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - TD Learning
  - TD(0)
  - 时序差分学习
draft: false
---
## Definition
**时序差分学习 (Temporal-Difference Learning, TD)** 是不需要环境模型、也不必等回合结束就能更新价值估计的方法：每走一步，就用"这一步的奖励加上下一状态的当前估计"去修正当前状态的估计。它把蒙特卡洛的**从经验中学习**和动态规划的**自举 (bootstrapping)** 结合了起来。[[SARSA]]、[[Q-Learning]]、[[Deep Q-Network (DQN)]] 都是 TD 方法。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 自举 | Bootstrapping | 用已有的估计去更新估计 |
| TD 目标 | TD target | $R_{t+1}+\gamma V(S_{t+1})$ |
| TD 误差 | TD error, $\delta_t$ | TD 目标与当前估计之差 |
| 蒙特卡洛 | Monte Carlo, MC | 等回合结束，用实际回报更新 |
| 动态规划 | Dynamic Programming, DP | 用模型对所有后继状态做期望回溯 |
| 预测 | Prediction / Policy evaluation | 估计固定策略的价值 |
| 步长 | Step size, $\alpha$ | 每次向目标靠近多少 |

## TD(0) 的更新
$$V(S_t)\leftarrow V(S_t)+\alpha\bigl[\underbrace{R_{t+1}+\gamma V(S_{t+1})}_{\text{TD 目标}}-V(S_t)\bigr]$$

方括号里的差就是 TD 误差：

$$\delta_t=R_{t+1}+\gamma V(S_{t+1})-V(S_t)$$

它来自 [[Bellman Equation]] 的期望方程：$v_\pi(s)=\mathbb{E}_\pi[R_{t+1}+\gamma v_\pi(S_{t+1})\mid S_t=s]$。DP 对这个期望用模型算出来；TD 只用**采样到的一个后继**去逼近它，再用当前估计 $V(S_{t+1})$ 顶替真值 $v_\pi(S_{t+1})$。

## 三类方法的对比
| | 动态规划 | 蒙特卡洛 | TD |
| --- | --- | --- | --- |
| 需要环境模型 | 是 | 否 | 否 |
| 自举 | 是 | 否 | 是 |
| 目标 | 对所有后继求期望 | 整条轨迹的实际回报 $G_t$ | 一步奖励加后继的估计 |
| 什么时候更新 | 每次扫描 | 回合结束后 | **每一步** |
| 能用于没有终点的任务 | 能 | 不能（需要回合结束） | 能 |

```mermaid
flowchart LR
    S["状态 S_t"] -->|"动作，得到 R"| N["状态 S_t+1"]
    N -->|"V(S_t+1) 作为估计"| T["TD 目标 R + γV(S_t+1)"]
    T -->|"δ = 目标 − V(S_t)"| U["更新 V(S_t)"]
```

**偏差与方差**：MC 的目标 $G_t$ 是 $v_\pi$ 的无偏样本，但包含从 $t$ 到结束的所有随机性，方差大；TD 的目标只含一步的随机性，方差小，但里面的 $V(S_{t+1})$ 不准时目标有偏。这就是 GAE 里 $\lambda=0$（单步 TD）与 $\lambda=1$（MC 式）两端的取舍，见 [[Proximal Policy Optimization (PPO)]]。

## 例子 1：开车回家
这是 Sutton & Barto 的例 6.1。每天预测回家还要多久，奖励是每一段路花的时间，不折扣（$\gamma=1$）。

| 状态 | 已用时间 | 预测剩余时间 $V$ |
| --- | --- | --- |
| 离开办公室 | 0 | 30 |
| 上车，下雨 | 5 | 35 |
| 驶出高速 | 20 | 15 |
| 次干道，跟着卡车 | 30 | 10 |
| 进入家附近的街 | 40 | 3 |
| 到家 | 43 | 0 |

用 $\alpha=1$ 看各方法建议对每个状态的预测改多少：

| 状态 | TD：目标 $R+V(S')$ | TD 的修正 | MC：实际剩余时间 | MC 的修正 |
| --- | --- | --- | --- | --- |
| 离开办公室 | $5+35=40$ | $+10$ | 43 | $+13$ |
| 上车，下雨 | $15+15=30$ | $-5$ | 38 | $+3$ |
| 驶出高速 | $10+10=20$ | $+5$ | 23 | $+8$ |
| 次干道 | $10+3=13$ | $+3$ | 13 | $+3$ |
| 进入街道 | $3+0=3$ | $0$ | 3 | $0$ |

MC 必须等到家（第 43 分钟）才能改任何一个预测；TD 在驶出高速、发现比预想慢的那一刻就能开始修正。如果半路堵在高速上，TD 当场就能提高总时长的预测，不必等到到家。

## 例子 2：一步 TD(0)
沿用 [[Markov Decision Problem (MDP)]] 的设备保养例子，$\gamma=0.9$，$\alpha=0.5$，策略是"一直 run"。当前估计 $V(W)=20$。观察到在 $W$ 做 run，得到 $R=10$，下一状态仍是 $W$：

$$\delta=10+0.9\times20-20=8,\qquad V(W)\leftarrow20+0.5\times8=24$$

这个策略下真实的 $v(W)$ 是 52.63（见 [[Bellman Equation]]），估计在向它靠近。

## 从预测到控制
TD 预测只估计固定策略的价值。把它用在 $Q(s,a)$ 上，再让策略对 $Q$ 贪心，就是 TD **控制**：

| 控制算法 | TD 目标里的下一个动作价值 |
| --- | --- |
| [[SARSA]] | 实际选的 $Q(S',A')$ |
| [[Q-Learning]] | $\max_{a'}Q(S',a')$ |

## Gotchas
- **收敛有条件。** 对固定策略，TD(0) 收敛到 $v_\pi$：用常数小步长时是在均值意义下，用满足通常随机逼近条件的衰减步长时以概率 1 收敛。S&B 指出，TD 和 MC 谁收敛得更快、数据利用更高效，没有理论证明；经验上在随机任务里 TD 通常比常数步长的 MC 更快。
- **自举会传播错误。** 目标里含有自己的估计，估计不准时会带偏；与函数近似、异策略同时使用时可能发散，见 [[Deep Q-Network (DQN)]] 里的致命三元组。
- **步长太大让估计抖动，太小学得慢。**
- TD(0) 是最简单的一步版本；还有 $n$ 步 TD 和 TD($\lambda$) 把多步奖励混合起来，在 [[Proximal Policy Optimization (PPO)]] 的 GAE 里能看到类似的权衡。

## Connections
- [[Bellman Equation]]（TD 是对期望方程的采样）、[[Value Iteration]]、[[Policy Iteration]]（需要模型的对照）
- [[SARSA]]、[[Q-Learning]]、[[Dyna-Q]]、[[Deep Q-Network (DQN)]]
- [[Exploration vs Exploitation]]、[[Reinforcement Learning]]

## Sources
- Sutton & Barto, [*Reinforcement Learning: An Introduction*](http://incompleteideas.net/book/the-book-2nd.html), 2nd ed.：§6.1 TD Prediction（式 6.2、6.5，例 6.1 Driving Home）、§6.2 Advantages of TD Prediction Methods（收敛与速度的说明）
- Schulman et al., [High-Dimensional Continuous Control Using Generalized Advantage Estimation](https://arxiv.org/abs/1506.02438), 2015：式 (17)(18)（$\lambda=0$ 与 $\lambda=1$ 的偏差和方差）
- 例 2 的数值是本站自拟
