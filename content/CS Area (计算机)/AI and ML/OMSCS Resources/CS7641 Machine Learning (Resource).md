---
title: CS7641 Machine Learning (Resource)
tags:
  - CS
  - OMSCS
type: resource
source: omscs
Status: seed
draft: true
aliases:
  - CS7641 Resource
---
## 这是什么
OMSCS CS7641 (Machine Learning) 的学习笔记和三次大作业报告的索引。它不是概念笔记，而是**指向原始材料的入口**，并说明哪些内容应该提炼成原子笔记。总览见 [[Machine Learning]]。

> [!warning] 学术诚信
> 作业报告和代码属于课程评分材料，**只存放在存档里，不要发布到网站，也不要把实现细节写进公开笔记**。从中提炼的原子笔记只写概念本身，实验数据和结论只作为"我当时观察到什么"的参考。

## 材料位置
路径相对于 `4. Archives (存档)/CS7641-ML/`。

| 材料 | 位置 | 内容 |
| --- | --- | --- |
| 课程笔记：监督学习 | `Supervised Learning.md` | 决策树、集成、SVM（间隔、软间隔、核函数）、线性回归、神经网络（感知机、反向传播、限制偏置和偏好偏置）、KNN（维度灾难）、AdaBoost、计算学习理论 |
| 课程笔记：无监督学习 | `Unsupervised Learning.md` | 随机优化（爬山、模拟退火、遗传算法）、聚类（SLC、K-means、软聚类、EM）、聚类三性质、特征选择（Filtering / Wrapping）、Boosting |
| 课程总览 | `Machine Learning.md` | 监督、无监督、强化学习的结构，归纳偏置 |
| Hypothesis Quiz | `Hypothesis Quiz.md` | 论文阅读作业：找出论文要填的研究空白 (gap) |
| 题集 | `Problem Set/` | 2024 夏季题集及个人答案 |
| 作业 1 / 2 / 3 | `Assignments/`、`Overleaf/` | 备份、补充说明、README，以及完整 LaTeX 源码和图 |
| 图 | `img/` | SVM、AdaBoost、K-means、遗传算法、退火等示意图 |

## 作业概览
| 作业 | 主题 | 算法 | 数据集 | 源码 |
| --- | --- | --- | --- | --- |
| A1 | 监督学习对比 | 神经网络、KNN、SVM、AdaBoost | Wine Quality、Adult Census Income | `Overleaf/A1-Supervised-Learning/` |
| A2 | 随机优化 | RHC、SA、GA、MIMIC；神经网络权重优化 | TSP、Knapsack；权重优化对比反向传播 | `Overleaf/A2-Randomized-Optimization/` |
| A3 | 无监督与降维 | K-Means、EM；PCA、ICA、随机投影、t-SNE | Wine、Adult | `Overleaf/A3-Unsupervised-Learning-and-DR/` |

## 我当时的主要观察（供提炼概念时参考）
- **A1**：Wine 上神经网络最好、SVM 最差；Adult 上 Boosting 最好、KNN 最差。Boosting 偏好很浅的弱学习器，学习率越低越不容易过拟合。SVM 的关键是核函数，这两个数据集上 RBF 一直最优。
- **A2**：GA 的适应度最高，但评估次数和耗时最多；SA 用较少评估拿到接近的结果，效率最高；RHC 容易卡在局部最优；MIMIC 在复杂问题上评估次数少但每次迭代更贵。权重优化里反向传播仍然最准，GA 是优化类算法里最好的但最慢。
- **A3**：两个数据集的最佳聚类数都是 2，说明数据集本身不太适合做无监督对比。PCA 和 ICA 让聚类指标变好，t-SNE 能揭示隐藏结构但需要小心解读；降维通常让神经网络收敛更快，但准确率不一定提高；把聚类标签当特征会带来过拟合。
- **我当时总结的改进点**：超参数不能一次只调一个（要用网格搜索）；数据预处理会限制训练上限；A3 沿用 A1 的未调优超参数，引入了干扰。

## 对应到现有笔记
- 通用：[[Machine Learning]]、[[Deep Learning]]、[[Data Normalization]]
- 旅行商问题：[[Traveling Salesman Problem]]（A2 的优化问题，已有理论侧笔记）
- 这门课覆盖的大部分概念在知识库里还没有原子笔记，清单见 [[OMSCS 原子笔记建议清单]]。

## 链接
- 课程 RL 部分：[[CS7642 Reinforcement Learning (Resource)]]
- 深度学习：[[CS7643 Deep Learning (Resource)]]
