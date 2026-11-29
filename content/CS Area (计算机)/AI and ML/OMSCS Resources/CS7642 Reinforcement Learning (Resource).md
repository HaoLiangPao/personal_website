---
title: CS7642 Reinforcement Learning (Resource)
tags:
  - CS
  - OMSCS
type: resource
source: omscs
Status: seed
draft: true
aliases:
  - CS7642 Resource
---
## 这是什么
OMSCS CS7642 (Reinforcement Learning) 的期末复习指南、四个项目的报告和视频脚本的索引。概念总览见 [[Reinforcement Learning]]。

> [!warning] 学术诚信
> 项目报告和代码属于课程评分材料，只存放在存档里，不要发布。提炼成公开笔记时只写概念和通用方法。

## 材料位置
路径相对于 `4. Archives (存档)/CS7642-RL/`。

| 材料 | 位置 | 内容 |
| --- | --- | --- |
| 期末复习指南 | `Final Preparation.md` | 约 4.8 万字，按模块组织：概念、定义、公式、例子、易错点、测验。是本课最适合提炼原子笔记的一份 |
| 项目 3 | `Project3.md`、`Project3 Paper.md`、`Project 3 Video Script.md` | Overcooked 多智能体项目的笔记、论文稿、视频脚本 |
| 项目 2 | `Project 2 Video Script.md`、`Project 2 Regrade Request.md` | LunarLander 视频脚本和重审申请 |
| 项目 4 | `Project 4 draft.md`、`Project 4 Paper.md`、`Project 4 Script.md` | DeepRacer 草稿、论文、答辩脚本 |
| 四个项目的 LaTeX 源码 | `Overleaf/Project1` … `Project4` | 完整报告源码、bib、结果图 |

### 期末复习指南的模块
1. MDP、回报、Bellman 方程
2. TD 学习
3. 规划方法（动态规划）
4. 奖励塑形 (Reward Shaping)
5. 探索
6. 泛化、函数近似、致命三元组 (Deadly Triad)
7. POMDP
8. Options、SMDP、分层强化学习
9. 博弈论
10. 深度强化学习

## 项目概览
| 项目 | 主题 | 方法 | 源码 |
| --- | --- | --- | --- |
| P1 | 交通控制 MDP | Value Iteration、Policy Iteration、SARSA、Q-Learning；奖励、终止条件、流量模式对最优策略的影响 | `Overleaf/Project1/` |
| P2 | LunarLander | 随机基线、DQN、PPO；截断状态处理、激活函数、学习率、clip 参数、更新轮数 | `Overleaf/Project2/` |
| P3 | Overcooked-AI 多智能体 | 集中式 DQN、VDN、MAPPO；课程学习 (curriculum learning)、奖励塑形、参数共享、微调 | `Overleaf/Project3/` |
| P4 | AWS DeepRacer | CNN + PPO；训练加速、离散动作空间、奖励塑形、微调；障碍避让和 head-to-bot | `Overleaf/Project4/` |

## 我踩过的坑（可以各自写成 problem 笔记）
- **P2**：PPO 的 actor 输出高斯分布，用 `tanh` 压缩到 [-1, 1] 后概率密度变了，需要加雅可比修正。PPO 在不同运行之间结果波动，原因是只固定了代码的随机种子，没有固定环境的随机种子。
- **P3**：多智能体的难点是非平稳性、均衡选择和信用分配。除了总得分，还加了"掉落物品数"和"有效动作数"两个诊断指标，用来解释一个算法为什么好或不好。
- **P4**：图像输入加部分可观测让信用分配更难；仿真渲染拖慢 rollout；在单一赛道上训练的策略对曲率过拟合；课程学习里后面赛道的 bug 可能要求从头重训；还有 sim2real 的现实差距。

## 对应到现有笔记
已有：[[Markov Decision Problem (MDP)]]、[[Q-Learning]]、[[Dyna-Q]]、[[Multi Agent Reinforcement Learning]]、[[Convolutional Neural Network (CNN)]]、[[Reinforcement Learning]]。

这些笔记大多较薄，复习指南里的内容可以直接补充它们。缺失的概念（PPO、DQN、SARSA、Policy Iteration、Reward Shaping、POMDP、Options 等）见 [[OMSCS 原子笔记建议清单]]。

## 链接
- [[CS7641 Machine Learning (Resource)]]
- [[CS7643 Deep Learning (Resource)]]
