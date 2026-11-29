---
title: Bellman Equation
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Bellman Optimality Equation
  - 贝尔曼方程
draft: false
---
## Definition
**贝尔曼方程 (Bellman Equation)** 把一个状态的价值写成"眼前的奖励加上后继状态的（折扣）价值"，把一个关于整条未来轨迹的量，变成只和相邻状态有关的递推关系。强化学习里几乎所有算法都在近似求解它：动态规划是精确求解，TD 和 Q-learning 是用采样去逼近。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 状态价值 | State value, $v_\pi(s)$ | 从 $s$ 出发、之后按策略 $\pi$ 行动的期望回报 |
| 动作价值 | Action value, $q_\pi(s,a)$ | 在 $s$ 先做 $a$、之后按 $\pi$ 行动的期望回报 |
| 优势函数 | Advantage, $A_\pi(s,a)$ | $q_\pi(s,a)-v_\pi(s)$：这个动作比该状态下的平均水平好多少 |
| 贝尔曼期望方程 | Bellman Expectation Equation | 给定固定策略 $\pi$ 的价值满足的方程 |
| 贝尔曼最优方程 | Bellman Optimality Equation | 最优价值满足的方程，含 $\max$ |
| 回溯 | Backup | 用后继状态的价值来更新当前状态的价值 |
| 自举 | Bootstrapping | 用已有的估计去更新估计 |

## 方程
符号：$p(s',r\mid s,a)$ 是在 $s$ 做 $a$ 后转到 $s'$ 并得到奖励 $r$ 的联合概率，$\gamma$ 是折扣因子。

**期望方程**（固定策略 $\pi$）：

$$v_\pi(s)=\sum_a \pi(a\mid s)\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma v_\pi(s')\bigr]$$

$$q_\pi(s,a)=\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\sum_{a'}\pi(a'\mid s')\,q_\pi(s',a')\Bigr]$$

**最优方程**：

$$v_*(s)=\max_a\sum_{s',r}p(s',r\mid s,a)\bigl[r+\gamma v_*(s')\bigr]$$

$$q_*(s,a)=\sum_{s',r}p(s',r\mid s,a)\Bigl[r+\gamma\max_{a'}q_*(s',a')\Bigr]$$

两者的关系：$v_*(s)=\max_a q_*(s,a)$；知道 $q_*$ 之后，贪心地取 $\arg\max_a q_*(s,a)$ 就是最优策略。

```mermaid
flowchart TD
    S["状态 s"] -->|"按策略选 a"| A["动作 a"]
    A -->|"环境给出 r 和 s'"| N["后继状态 s'"]
    N -.->|"v(s') 折扣后回传"| S
```
期望方程对动作按 $\pi$ 求加权平均；最优方程把这个平均换成 $\max$。

## 例子：算出来的最优值
沿用 [[Markov Decision Problem (MDP)]] 里的设备保养 MDP，$\gamma=0.9$。

先看固定策略"一直 `run`"（期望方程）。$B$ 状态下 `run` 永远停在 $B$ 且奖励为 0，所以 $v(B)=0$：

$$v(W)=10+0.9\,(0.9\,v(W)+0.1\cdot 0)\;\Rightarrow\; v(W)=\frac{10}{1-0.81}\approx 52.6$$

再看最优方程。解得 $v_*(W)\approx 85.16$，$v_*(B)\approx 68.68$。逐个动作验证：

| 状态 | 动作 | $q_*(s,a)$ 的计算 | 值 |
| --- | --- | --- | --- |
| $W$ | `run` | $10+0.9(0.9\times85.16+0.1\times68.68)$ | **85.16** |
| $W$ | `repair` | $0+0.9\times85.16$ | 76.65 |
| $B$ | `run` | $0+0.9\times68.68$ | 61.81 |
| $B$ | `repair` | $-5+0.9(0.8\times85.16+0.2\times68.68)$ | **68.68** |

每个状态取最大的一行，正好等于 $v_*$，所以最优策略是"$W$ 时 `run`，$B$ 时 `repair`"。注意 $B$ 状态下 `repair` 先付出 $-5$ 的代价，但因为能回到会赚钱的 $W$，总价值远高于"一直 run"的 0。

## 怎么求解
最优方程里有 $\max$，是非线性的，没有一般的闭式解。常用迭代法：

- **[[Value Iteration]]**：把最优方程当更新规则，反复 $v_{k+1}(s)\leftarrow\max_a\sum p\,[r+\gamma v_k(s')]$，直到收敛。上面的例子从全 0 开始：第 1 轮 $(W,B)=(10,0)$，第 2 轮 $(18.1, 2.2)$，第 3 轮 $(24.86, 8.43)$，逐渐逼近 $(85.16, 68.68)$。
- **[[Policy Iteration]]**：交替做"策略评估"（解期望方程）和"策略改进"（对价值取贪心）。

这两种都需要知道 $p$。没有模型时，用采样代替期望：

| 方程 | 采样版本 | 算法 |
| --- | --- | --- |
| 期望方程（$v_\pi$） | $V(s)\leftarrow V(s)+\alpha[r+\gamma V(s')-V(s)]$ | [[Temporal-Difference Learning]]（TD(0)） |
| 期望方程（$q_\pi$） | 目标用实际选的下一个动作 $a'$ | [[SARSA]] |
| 最优方程（$q_*$） | 目标用 $\max_{a'}Q(s',a')$ | [[Q-Learning]]、[[Deep Q-Network (DQN)]] |

## Gotchas
- 有限 MDP 里，最优方程对 $v_*$ 有**唯一解**；但这个方程是每个状态一条的方程组，状态多时不可能直接求解。
- 价值函数依赖于策略：$v_\pi$ 不是"状态本身的好坏"，换了策略就变。
- 学习时用 $\max$（Q-learning）和用实际动作（SARSA）是**异策略与同策略**的区别，在有探索时两者学到的东西不同。
- $\gamma=1$ 只在回合一定会结束的任务里才保证回报有限。

## Connections
- [[Reinforcement Learning]]、[[Markov Decision Problem (MDP)]]
- 精确求解：[[Value Iteration]]、[[Policy Iteration]]
- 采样近似：[[SARSA]]、[[Q-Learning]]、[[Deep Q-Network (DQN)]]
- 优势函数用在：[[Proximal Policy Optimization (PPO)]]
- [[Dyna-Q]]：用学到的模型反复做 Bellman 回溯

## Sources
- Sutton & Barto, [*Reinforcement Learning: An Introduction*](http://incompleteideas.net/book/the-book-2nd.html), 2nd ed.：式 (3.14)（$v_\pi$ 的 Bellman 方程）、(3.19)(3.20)（最优方程）、§4.3 Policy Iteration、§4.4 Value Iteration、§11.3
- 文中的设备保养例子是本站自拟，数值由 value iteration 迭代求得并逐项代回验证
