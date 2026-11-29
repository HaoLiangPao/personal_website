---
title: Applied Machine Learning
tags:
  - CS
  - MachineLearning
type: howto
source: reading
Status: growing
draft: true
---

## Purpose

用“案例记录证据、原子笔记解释方法、下一场检索迁移条件”积累机器学习经验。这一组保持 draft: true，只在本地 Obsidian 使用，尚未发布到网站。

## Key Terms

| 中文 | English | 用途 |
| --- | --- | --- |
| 导航页 | Map of Content / MOC | 按问题找案例和方法 |
| 案例 | Case Study | 保存做过什么、什么没用、证据与局限 |
| 原子笔记 | Atomic Note | 独立解释一个可复用概念 |

```mermaid
flowchart LR
    A[新问题的数据画像] --> B[检索相似案例]
    B --> C[提出候选方法]
    C --> D[固定验证并实验]
    D --> E[记录正负结果]
    E --> F[补充有条件的方法笔记]
    F --> B
```

## Retrieve by Problem

| 新问题的特征 | 先读 | 检查什么 |
| --- | --- | --- |
| 小表格二分类、类别和缺失 | [[Titanic Competition Case Study]]、[[Random Forest]] | 类别比例、简单基线；先比较再定模型 |
| 不确定一个字段是否有用 | [[Feature Engineering]]、[[Feature Ablation]] | 相同折、单组改动、模型依赖和负结果 |
| 有同客户/同家庭/重复实体 | [[Cross-Validation]]、[[Data Leakage]] | 预测新实体还是旧实体新行；按目标切分 |
| 想使用群组标签均值 | [[Target Encoding]] | 折内拟合、内部交叉拟合、未知组回退；本项目尚未实测 |
| 想组织可重现训练 | [[Machine Learning Pipeline]] | 每折完整流程、稳定实验 ID、数据与版本记录 |

## Cases and New Experiments

- [[Titanic Competition Case Study]]：2026-11-19 学习收尾；14 个已登记配置，包含最后三版本地实验。
- [[Machine Learning Case Study Template]]：复制后创建下一场案例。

开始新实验前先写任务、metric、行数、缺失、类别基数、时间/群组与预测时信息；只选 2–3 个有证据动机的方法。复用的是条件和验证方法，不是无条件复制 Titanic 的 Title。

## Sources

- 本组笔记引用的一手运行证据与官方来源，详见案例和概念页。
