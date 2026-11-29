---
title: OMSCS 原子笔记建议清单
tags:
  - CS
  - OMSCS
type: gap
Status: seed
draft: true
---
## 怎么用这份清单
根据 [[CS7641 Machine Learning (Resource)]]、[[CS7642 Reinforcement Learning (Resource)]]、[[CS7643 Deep Learning (Resource)]]、[[CS7646 Machine Learning for Trading (Resource)]] 四份资料整理。已核对知识库现有笔记，下面只列**还不存在**的概念。

- 每一项是一篇 `type: concept` 的原子笔记，用 `Template/CS Concept.md` 的结构。
- "来源"指出从哪份存档材料提炼，**只提炼概念，不搬运作业内容**。
- 方框勾选表示已建，已建的带链接；未建的不用 `[[ ]]`，避免产生悬空链接。

## 现有笔记需要先扩充
| 笔记 | 现状 | 建议 |
| --- | --- | --- |
| [[Machine Learning]] | 只有一句话 | 补监督 / 无监督 / 强化学习的结构，归纳偏置，作为 ML 区入口（来源：存档 `Machine Learning.md`） |
| [[Transformers]] | 37 行 | 补自注意力、位置编码、与 RNN 对比（来源：CS7643 A3 对比） |
| [[Reinforcement Learning]] | 已扩充（2026-11-19） | 补了交互循环、方法分类、三条主线问题 |
| [[Markov Decision Problem (MDP)]] | 已扩充（2026-11-19） | 补了形式化定义、马尔可夫性、带数值的例子 |
| [[Multi Agent Reinforcement Learning]] | 已扩充（2026-11-19） | 补了设定、CTDE、四个难点及对应做法、算法一览 |

## 优先级 1：被多门课反复用到的基础概念
这些是后面所有笔记的前置，先建。

**通用 ML**
- [ ] Bias-Variance Tradeoff
- [ ] Overfitting（含 learning curve 和 validation curve 的读法）
- [ ] Cross-Validation
- [ ] Hyperparameter Tuning（网格搜索为什么优于逐个调参）
- [ ] Inductive Bias（含 Restriction Bias 与 Preference Bias）
- [ ] Gradient Descent
- [ ] Backpropagation
- [ ] Curse of Dimensionality

**强化学习**
- [x] Bellman Equation → [[Bellman Equation]]
- [x] Value Iteration → [[Value Iteration]]
- [x] Policy Iteration → [[Policy Iteration]]
- [x] Temporal-Difference Learning → [[Temporal-Difference Learning]]
- [x] SARSA → [[SARSA]]（对比 [[Q-Learning]]：on-policy 与 off-policy）
- [x] Exploration vs Exploitation → [[Exploration vs Exploitation]]

## 优先级 2：算法笔记（每个都有明确的"何时用"）
**监督学习（CS7641 A1）**
- [ ] Decision Tree
- [ ] Support Vector Machine
- [ ] Kernel Function
- [ ] K-Nearest Neighbors
- [ ] AdaBoost（Boosting）
- [ ] Bagging
- [ ] Neural Network（感知机、激活函数）

**随机优化（CS7641 A2）**
- [ ] Randomized Hill Climbing
- [ ] Simulated Annealing
- [ ] Genetic Algorithm
- [ ] MIMIC

**无监督与降维（CS7641 A3）**
- [ ] K-Means Clustering
- [ ] Expectation Maximization（高斯混合模型）
- [ ] Principal Component Analysis
- [ ] Independent Component Analysis
- [ ] Random Projection
- [ ] t-SNE
- [ ] Clustering Evaluation Metrics（Silhouette、Calinski-Harabasz、Davies-Bouldin、ARI、V-Measure 放进同一篇做对照表）
- [ ] Feature Selection（Filtering 与 Wrapping）

**深度强化学习（CS7642 P2–P4）**
- [x] Deep Q-Network (DQN) → [[Deep Q-Network (DQN)]]
- [ ] Policy Gradient
- [x] Proximal Policy Optimization (PPO) → [[Proximal Policy Optimization (PPO)]]
- [ ] Generalized Advantage Estimation（已在 PPO 笔记里讲了公式，可再拆成独立笔记）
- [x] Reward Shaping → [[Reward Shaping]]
- [ ] Curriculum Learning
- [x] Value Decomposition Network (VDN) → [[Value-Decomposition Networks (VDN)]]
- [x] MAPPO → [[Multi-Agent PPO (MAPPO)]]
- [ ] Function Approximation and the Deadly Triad
- [ ] POMDP
- [ ] Options and Hierarchical RL

**序列模型与语音（CS7643）**
- [ ] Recurrent Neural Network
- [ ] LSTM
- [ ] Attention Mechanism
- [ ] Seq2Seq
- [ ] Self-Supervised Learning（遮盖重建）
- [ ] Character Error Rate
- [ ] Transfer Learning and Fine-Tuning

**量化交易（CS7646）**
- [ ] Martingale Betting Strategy
- [ ] Sharpe Ratio
- [ ] Portfolio Optimization（含有效前沿）
- [ ] Capital Asset Pricing Model
- [ ] Market Impact
- [ ] Backtesting（样本内与样本外）
- [ ] Random Tree Learner（对比普通决策树）

## 优先级 3：problem 笔记（真实踩过的坑，用 `CS Problem` 模板）
这类笔记最能体现你的经验，也不涉及作业答案。

- [ ] PPO 在 tanh 压缩动作后为什么要加雅可比修正（RL P2）
- [ ] 强化学习实验结果不可复现：要固定的不只是代码的随机种子，还有环境的（RL P2）
- [ ] 多智能体训练结果好坏的诊断：除总分外加"掉落物"和"有效动作"指标（RL P3）
- [ ] 课程学习里后面阶段的 bug 导致整条流水线重训（RL P4）
- [ ] 在单一赛道训练的策略为什么对曲率过拟合（RL P4）
- [ ] 沿用前一次作业的未调优超参数，会让对比实验混入干扰（ML A3）
- [ ] 数据集自身不适合无监督对比：最佳聚类数都是 2，红白葡萄酒合并成噪声（ML A3）

## 建议的建立顺序
1. 先扩充上面 5 篇已有的薄笔记，让 ML 区有入口。
2. 优先级 1 全部（14 篇），它们是其余笔记的前置。
3. 按你接下来想复习的方向，从优先级 2 里选一组：RL 一组（DQN → PPO → Reward Shaping）和随机优化一组（RHC → SA → GA）最自洽，原始材料也最完整。
4. 做完一组后，用 `atomic-note-review` 对这一批做事实核对和补充。

## 备注
- CS6035（信息安全）在存档里有 70 多篇 CTF 解题笔记，和上面这些不同类，没有包含在这份清单里。知识库的 Security 区已有一些相关概念（如 Binary Exploitation、ROP），可以另做一轮。
- 存档里 Overleaf 目录下的 PDF 和图片较大（共约 53 MB），Obsidian Git 的自动备份会把它们提交进仓库。
