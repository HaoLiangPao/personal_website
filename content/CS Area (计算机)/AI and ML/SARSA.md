---
title: SARSA
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Sarsa
  - On-policy TD Control
draft: false
---
## Definition
**SARSA** 是一种**同策略 (on-policy)** 的时序差分控制算法：用"实际选出的下一个动作"的 Q 值来更新当前的 Q 值。名字来自它用到的五元组 $(S_t, A_t, R_{t+1}, S_{t+1}, A_{t+1})$。它和 [[Q-Learning]] 只差一处：目标里用的是实际选的 $A_{t+1}$，不是 $\max_{a'}$。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 同策略 | On-policy | 学习的是正在执行（含探索）的那个策略的价值 |
| 异策略 | Off-policy | 学习的目标策略和行为策略可以不同 |
| 时序差分 | Temporal Difference, TD | 用后继估计更新当前估计，见 [[Temporal-Difference Learning]] |
| TD 误差 | TD error, $\delta_t$ | 目标与当前估计之差 |
| 行为策略 | Behavior policy | 实际用来选动作的策略，如 $\epsilon$-greedy |
| Expected SARSA | Expected SARSA | 目标用下一状态动作价值的期望，不是采样出的一个 |

## 更新规则
$$Q(S_t,A_t)\leftarrow Q(S_t,A_t)+\alpha\bigl[R_{t+1}+\gamma\,Q(S_{t+1},A_{t+1})-Q(S_t,A_t)\bigr]$$

若 $S_{t+1}$ 是终止状态，$Q(S_{t+1},\cdot)=0$。对比：

| 算法 | TD 目标 | 学到的是 |
| --- | --- | --- |
| SARSA | $R+\gamma\,Q(S',A')$，$A'$ 是实际选的 | 带探索的行为策略的价值（同策略） |
| [[Q-Learning]] | $R+\gamma\max_{a'}Q(S',a')$ | 贪心策略的价值（异策略） |
| Expected SARSA | $R+\gamma\sum_{a'}\pi(a'\mid S')Q(S',a')$ | 当前策略的价值，方差比 SARSA 低 |

```mermaid
flowchart LR
    A["在 S 按 ε-greedy 选 A"] --> B["执行 A，得到 R 和 S'"]
    B --> C["在 S' 按同一策略选 A'"]
    C --> D["Q(S,A) ← Q(S,A) + α·(R + γQ(S',A') − Q(S,A))"]
    D --> E["S ← S'，A ← A'"]
    E --> B
```
动作 $A'$ 在更新**之前**就选好了，下一步真的会执行它；这是 SARSA 和 Q-learning 在流程上的区别。

## 例子：一步更新的差别
设 $\alpha=0.5$，$\gamma=0.9$，在 [[Markov Decision Problem (MDP)]] 的设备保养例子里观察到一次转移：在 $B$ 做 repair，得到 $R=-5$，到达 $W$。当前估计 $Q(B,\text{repair})=0$，$Q(W,\text{run})=20$，$Q(W,\text{repair})=10$。

- 如果因为 $\epsilon$-greedy 的探索，下一步**实际选了 repair**：
  - SARSA：目标 $=-5+0.9\times10=4$，$Q(B,\text{repair})\leftarrow0+0.5(4-0)=\mathbf{2.0}$
  - Q-learning：目标 $=-5+0.9\times\max(20,10)=13$，$Q\leftarrow0+0.5(13-0)=\mathbf{6.5}$
- 如果下一步选了 run，两者目标相同，更新结果也相同。

SARSA 把"我可能会随机选到差动作"算进了价值里；Q-learning 假设之后总是选最好的。

## 例子：Cliff Walking
Sutton & Barto 的例 6.6：网格世界里，走到悬崖格得 $-100$ 并回到起点，其余每步 $-1$，用 $\epsilon=0.1$ 的 $\epsilon$-greedy。

- Q-learning 学到最优路径，沿悬崖边走。但行为策略有 10% 的随机性，所以训练时偶尔会掉下悬崖，**在线表现较差**。
- SARSA 把探索的风险算进价值里，学到一条更长但离悬崖更远的安全路径，在线表现更好。
- 如果逐渐降低 $\epsilon$，两者都会渐近收敛到最优策略。

## 收敛
在通常的步长条件下，只要**所有状态动作对被无限次访问**，且**策略在极限下收敛到贪心策略**，SARSA 以概率 1 收敛到最优策略和最优动作价值（用 $\epsilon=1/t$ 的 $\epsilon$-greedy 就能做到）。见 [[Exploration vs Exploitation]]。

## Gotchas
- 同策略意味着**探索策略本身会影响学到的值**；只想要最终的最优策略而不在乎训练期间的风险时，Q-learning 更直接。
- 不能像 [[Deep Q-Network (DQN)]] 那样用大回放缓冲：回放里的数据来自旧策略，不符合同策略的前提。
- 更新时 $A'$ 必须是之后真正执行的那个动作，否则就变成了别的算法。
- 步长 $\alpha$ 和探索率 $\epsilon$ 都要调；$\epsilon$ 固定不降时，最终学到的是"带 $\epsilon$ 随机性"的策略，不是最优策略。

## Connections
- [[Q-Learning]]（异策略对照）、[[Bellman Equation]]（它采样的是期望方程）
- [[Exploration vs Exploitation]]、[[Policy Iteration]]（SARSA 可以看成采样版的广义策略迭代）
- [[Reinforcement Learning]]

## Sources
- Sutton & Barto, [*Reinforcement Learning: An Introduction*](http://incompleteideas.net/book/the-book-2nd.html), 2nd ed.：§6.4 Sarsa（式 6.7、算法框、收敛条件）、Example 6.6 Cliff Walking、§6.6 Expected Sarsa、§6.5 Q-learning（式 6.8）
- 一步更新的数值是本站自拟
