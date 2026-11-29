---
title: Reward Shaping
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Potential-Based Reward Shaping
  - 奖励塑形
draft: false
---
## Definition
**奖励塑形 (Reward Shaping)** 是在环境原有奖励之外再加一项辅助奖励，给智能体更密集的反馈，让它更快学会。风险在于：加错了会改变"最优"的含义，智能体学会的是辅助奖励，不是你真正想要的目标。**基于势函数的塑形 (Potential-Based Shaping)** 是已知能保证最优策略不变的那一类。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 塑形奖励 | Shaping reward, $F$ | 加在原奖励 $R$ 上的辅助项，实际训练用 $R+F$ |
| 势函数 | Potential function, $\Phi$ | 给每个状态打一个"潜力分"，如负的到目标距离 |
| 策略不变性 | Policy invariance | 加了塑形后，最优策略和原来一样 |
| 奖励钻空子 | Reward hacking | 智能体利用奖励设计的漏洞，刷到高分却没完成目标 |
| 稀疏奖励 | Sparse reward | 只有到达目标时才有奖励，初期几乎学不到信号 |

## 为什么需要它
奖励稀疏时，随机探索很难碰到目标，智能体学不到东西。塑形给每一步一点信号。但朴素的塑形很容易出问题。Ng 等人的原论文里就有一个例子：训练智能体骑自行车到目标点，如果"朝目标骑"得奖励但"远离目标"不扣分，智能体学会了在原地骑小圆圈，因为每次转到朝向目标的那一段都能拿到正奖励。

## 为什么圈会被奖励
| | 靠近一步 | 远离一步 | 绕一圈（靠近再远离）净得 |
| --- | --- | --- | --- |
| 朴素塑形 | $+1$ | $0$ | $+1$，可无限重复 |
| 势函数塑形（$\Phi=-\text{距离}$，$\gamma=1$） | $+1$ | $-1$ | $0$ |

```mermaid
flowchart LR
    A["距离 2"] -->|"靠近: +1"| B["距离 1"]
    B -->|"远离: 0（朴素）或 -1（势函数）"| A
```
朴素塑形下，在两个状态间来回走一圈净赚 $+1$，智能体的最优做法变成"刷分"而不是到达目标。

## 基于势函数的塑形
**定理（Ng, Harada & Russell, 1999）**：令塑形奖励为

$$F(s,a,s')=\gamma\,\Phi(s')-\Phi(s)$$

其中 $\Phi$ 是任意以状态为输入的实数函数。那么：

- **充分性**：每个在塑形后 MDP（奖励为 $R+F$）里最优的策略，在原 MDP 里也最优，反之亦然。
- **必要性**：如果 $F$ 不是这种形式，则存在某些转移函数和奖励函数，使得塑形后的最优策略在原 MDP 里不最优。这是个较弱的反面结论：它说的是"在不了解 $P$ 和 $R$ 时，只有这种形式能保证安全"。

**直观**：沿一条轨迹把折扣塑形奖励加起来，中间项会两两抵消（望远镜求和）：

$$\sum_{t=0}^{T-1}\gamma^t F(s_t,a_t,s_{t+1})=\gamma^T\Phi(s_T)-\Phi(s_0)$$

所以塑形只给回报加了一个只与起点和终点有关的量。起点是同一个，终点的势取同一个值（通常终止状态取 0），所有策略都被加上同一个常数，**相对排序不变**。注意求和必须带折扣 $\gamma^t$，不带折扣时 $\gamma=1$ 才成立。

**Q 值会变，策略不变**：塑形后的最优 Q 值等于原来的减去 $\Phi(s)$，即 $Q'_*(s,a)=Q_*(s,a)-\Phi(s)$。所以最优动作（对 $a$ 取 $\arg\max$）不变。

### 例子：网格世界
目标状态距离为 0，取 $\Phi(s)=-\text{距离}(s)$，$\gamma=1$：

- 从距离 3 走到 2：$F=\Phi(2)-\Phi(3)=-2-(-3)=+1$
- 从距离 2 走到 3：$F=-1$
- 一条从距离 $d$ 走到目标的轨迹，无论中间怎么绕，塑形总和都是 $\Phi(0)-\Phi(d)=d$，是常数。

$\gamma<1$ 时，同样的 $\Phi$ 给出 $F=\gamma\Phi(s')-\Phi(s)$：从距离 3 走到 2 是 $-0.9\times2+3=1.2$（$\gamma=0.9$）。

## Gotchas
- **只有势函数形式有保证。** 常见的"离中线越近奖励越高""速度越快奖励越高"之类的奖励一般不是势函数差分，可能改变最优策略。它们不一定不能用，只是没有保证，需要实验检验。
- **策略不变不等于学得更快。** 定理只说最优解不变；势函数选得不好，学习速度可能没提升甚至更慢。
- **势函数不一定要手写。** S&B 在章末注释里指出，Wiewiora (2003) 证明势函数塑形等价于给价值函数一个初始近似。
- **终止状态的处理。** $\gamma=1$ 时，Ng 等人的定理只要求非终止状态上 $F$ 取势函数形式；实践中常把终止状态的势取 0。
- 奖励缩放和裁剪（如 DQN 把奖励裁剪到 $[-1,1]$）是另一回事，它改变了奖励的相对大小，不属于势函数塑形。

## Connections
- [[Reinforcement Learning]]、[[Markov Decision Problem (MDP)]]
- 价值回溯：[[Bellman Equation]]
- 用奖励塑形的算法：[[Q-Learning]]、[[Proximal Policy Optimization (PPO)]]

## Sources
- Ng, Harada & Russell, [Policy invariance under reward transformations: Theory and application to reward shaping](https://people.eecs.berkeley.edu/~russell/papers/icml99-shaping.pdf), ICML 1999：Theorem 1、自行车例子
- Sutton & Barto, [*Reinforcement Learning: An Introduction*](http://incompleteideas.net/book/the-book-2nd.html), 2nd ed.：章末注释 17.4（对 Wiewiora 2003 的说明）
- 网格世界的数值是本站自拟，按定理公式代入计算
