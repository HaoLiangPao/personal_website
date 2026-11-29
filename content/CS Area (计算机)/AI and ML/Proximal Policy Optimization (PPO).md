---
title: Proximal Policy Optimization (PPO)
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - PPO
draft: false
---
## Definition
**PPO (Proximal Policy Optimization)** 是一类策略梯度算法：每次收集一批数据后，用一个**带裁剪的代理目标函数**对同一批数据做多轮小批量更新，同时限制新策略不要偏离旧策略太远。它保留了信赖域方法（TRPO）的稳定性，但只需要一阶优化，实现简单（Schulman 等，2017）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 策略梯度 | Policy Gradient | 直接对策略参数 $\theta$ 求梯度，提高带来高回报的动作的概率 |
| 概率比 | Probability ratio, $r_t(\theta)$ | $\pi_\theta(a_t\mid s_t)/\pi_{\theta_\text{old}}(a_t\mid s_t)$ |
| 优势 | Advantage, $\hat A_t$ | 这个动作比该状态下的平均水平好多少，见 [[Bellman Equation]] |
| 裁剪 | Clipping | 把 $r_t$ 限制在 $[1-\epsilon,1+\epsilon]$ |
| 代理目标 | Surrogate objective | 用旧策略采样的数据近似新策略的性能 |
| 广义优势估计 | GAE, Generalized Advantage Estimation | 用 $\lambda$ 在偏差与方差之间权衡的优势估计 |
| 熵奖励 | Entropy bonus | 在目标里鼓励策略保持随机，维持探索 |
| Actor-Critic | Actor-Critic | actor 输出策略，critic 估计价值 |

## 核心：裁剪目标
旧策略采样，新策略更新。令 $r_t(\theta)=\dfrac{\pi_\theta(a_t\mid s_t)}{\pi_{\theta_\text{old}}(a_t\mid s_t)}$，则：

$$L^{\text{CLIP}}(\theta)=\hat{\mathbb{E}}_t\Bigl[\min\bigl(r_t(\theta)\hat A_t,\ \text{clip}(r_t(\theta),1-\epsilon,1+\epsilon)\hat A_t\bigr)\Bigr]$$

论文里 $\epsilon=0.2$。更新开始时 $\theta=\theta_\text{old}$，所以 $r_t=1$。裁剪和 $\min$ 合起来的效果：

| 优势 | 概率比 | 目标 | 梯度 | 含义 |
| --- | --- | --- | --- | --- |
| $\hat A_t>0$（好动作） | $r_t>1+\epsilon$ | 被裁剪成 $(1+\epsilon)\hat A_t$ | 为 0 | 这个动作已经提高得够多了，不再推 |
| $\hat A_t>0$ | $r_t<1-\epsilon$ | 保留 $r_t\hat A_t$ | 不为 0 | 概率比还低，继续提高 |
| $\hat A_t<0$（坏动作） | $r_t<1-\epsilon$ | 被裁剪成 $(1-\epsilon)\hat A_t$ | 为 0 | 已经压得够低，不再推 |
| $\hat A_t<0$ | $r_t>1+\epsilon$ | 保留 $r_t\hat A_t$ | 不为 0 | 概率比还高，继续降低 |

用 $\min$ 取较小者让它成为未裁剪目标的**悲观下界**：只在"裁剪让目标变差"时才让裁剪生效。

## 完整流程（论文算法 1）
```mermaid
flowchart TD
    A["N 个并行 actor 各用 π_old 跑 T 步"] --> B["计算每步优势 Â_t（GAE）"]
    B --> C["在 N×T 个样本上构造 L"]
    C --> D["小批量 SGD 或 Adam，训练 K 轮"]
    D --> E["θ_old ← θ"]
    E --> A
```
实际使用的总目标，在裁剪项之外加上价值损失和熵奖励（论文式 9）：

$$L_t(\theta)=\hat{\mathbb{E}}_t\bigl[L^{\text{CLIP}}_t(\theta)-c_1L^{VF}_t(\theta)+c_2S[\pi_\theta](s_t)\bigr]$$

$L^{VF}$ 是价值网络的平方误差，$S$ 是熵，$c_1$、$c_2$ 是系数。**只有策略和价值共用网络参数时才需要这个合并目标**；分开的两个网络可以分别优化。

### 优势：GAE
优势的估计用 TD 误差 $\delta_t=r_t+\gamma V(s_{t+1})-V(s_t)$：

$$\hat A_t^{\text{GAE}(\gamma,\lambda)}=\sum_{l=0}^{\infty}(\gamma\lambda)^l\,\delta_{t+l}$$

$\lambda$ 控制偏差与方差的权衡（Schulman 等，2015）：

| $\lambda$ | 估计 | 偏差 | 方差 |
| --- | --- | --- | --- |
| 0 | $\delta_t$（单步 TD） | 较高，$V$ 不准时有偏 | 低 |
| 1 | $\sum_l\gamma^l r_{t+l}-V(s_t)$（蒙特卡洛式） | 低（与 $V$ 的精度无关） | 高 |

## 例子：为什么要限制更新
假设一个动作在旧策略下概率是 0.10，优势为正。梯度推它的概率，新策略下涨到 0.13，$r=1.3>1.2$，超出 $1+\epsilon$，这一项的梯度变成 0。如果没有裁剪，这个动作的概率会被一直推高，策略一次更新就可能偏离到旧数据不再适用的地方，性能反而崩掉。论文在 MuJoCo 连续控制任务上的消融实验里，**不加裁剪也不加惩罚**的平均归一化得分是 $-0.39$（比随机策略还差），$\epsilon=0.2$ 的裁剪是 $0.82$。

## Gotchas
- **PPO 是同策略 (on-policy) 的。** 每批数据只用 $K$ 轮就丢掉，之后用新策略重新采样；它不像 [[Deep Q-Network (DQN)]] 那样有回放缓冲。
- **裁剪不是严格的信赖域。** 它只是让梯度停止的一种启发式，$r_t$ 仍可能略微超出 $[1-\epsilon,1+\epsilon]$。
- **有界连续动作。** 策略通常输出无界的高斯分布。如果用 $\tanh$ 把动作压到 $(-1,1)$，动作的概率密度就变了，必须用变量替换公式乘上雅可比行列式的逆来修正 $\log\pi$（SAC 论文附录 C 给出了这个修正）。否则概率比 $r_t$ 算错。另一种常见做法是策略输出不压缩，只在送入环境前把动作裁剪到范围内，概率比仍用未裁剪的动作计算。
- $\epsilon$、$K$、小批量大小、学习率、$\lambda$ 都是需要调的超参数；论文里 $\epsilon$ 取 0.1、0.2、0.3 的得分就不同（0.76、0.82、0.70）。

## Connections
- 前置：[[Bellman Equation]]（优势函数）、[[Reinforcement Learning]]
- 对比：[[Deep Q-Network (DQN)]]（离散动作的价值类方法）
- 相关：[[Multi-Agent PPO (MAPPO)]]（PPO 的多智能体版本）、[[Multi Agent Reinforcement Learning]]、[[Reward Shaping]]

## Sources
- Schulman et al., [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347), 2017：式 (7)(9)(11)(12)、算法 1、表 1（$\epsilon=0.2$、归一化得分）
- Schulman et al., [High-Dimensional Continuous Control Using Generalized Advantage Estimation](https://arxiv.org/abs/1506.02438), 2015：式 (16)–(18)
- Haarnoja et al., [Soft Actor-Critic](https://arxiv.org/abs/1801.01290), 2018，附录 C（tanh 压缩与变量替换）
