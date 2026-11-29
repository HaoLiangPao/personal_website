---
title: Titanic Competition Case Study
tags:
  - CS
  - MachineLearning
  - Kaggle
  - CaseStudy
type: howto
source: reading
Status: growing
draft: true
---

## Problem and Evidence

这是本人在 Kaggle Titanic 生存预测上的学习案例，记录实际运行与负结果，供未来检索相似问题。**学习阶段于 2026-11-19 收尾**；不表示 Kaggle 比赛结束。最后三版只做本地验证，尚无云端成绩。

数据画像：891 行训练、418 行测试，二分类，accuracy 越高越好；342 位生还、549 位未生还。Age 缺失 177/891，Cabin 缺失 687/891。既有数值也有类别字段，家庭/同票乘客可能相关；随机行分层 CV 不能证明对全新家庭的泛化能力。

最简单多数类基线约 61.62%。数据来自 Kaggle 官方 zip，SHA256 为 `bb1bda464cc6819d412b41d34be69fd89d26b372dc24c09421c3dbca1b0dbe9f`。原始数据、预测 CSV、账号凭据不保存在知识库。实验一手证据在本机 `Kaggle_Competitions/titanic_poc/experiment_records.json` 与各 ID 文档；这里只存脱离乘客身份的汇总。

## Key Terms

| 中文 | English | 本案含义 |
| --- | --- | --- |
| 准确率 | Accuracy | 预测对的乘客比例 |
| 称谓 | Title | 从 Name 提取 Mr/Mrs/Miss/Master 等 |
| 家庭人数 | FamilySize | SibSp + Parch + 1 |
| 输入表示 | Representation | 数值家庭人数或家庭规模类别 |

## What We Ran

基础 B = Pclass、Sex、Age、Fare。LR 是 Logistic Regression，RF 是 Random Forest。LR max_iter=1000、random_state=42；RF 为 300 棵树、max_depth=5、min_samples_leaf=5、random_state=42。每折预处理在 sklearn Pipeline 内学习，Titanic 没有调用仓库根目录另一个回归包 ml_pipeline。

```mermaid
flowchart LR
    A[多数类参照] --> B[四字段逻辑回归]
    B --> C[Cabin与家庭表示]
    C --> D[固定随机森林比较]
    D --> E[Title最后一轮]
    E --> F[记录经验并收尾]
```

表中单次为种子 42 的分层五折；重复为种子 42–46 各一次五折均分，再平均。旧算法/特征未全部做重复验证。云端分数与本地不是同一批数据。

| ID / 连续编号 | 特征方案 | 单次五折 | 重复5×5折 | Kaggle |
| --- | --- | ---: | ---: | --- |
| TIT-BL-001 (T00) | 永远预测训练折的多数类 | 61.62% | 未做 | 未提交 |
| TIT-LR-001 (T01) | 四项基础特征 | 78.56% | 78.86% | 0.75837 |
| TIT-LR-002 (T02) | 四项基础特征 + Cabin 甲板 | 79.68% | 未做 | 未提交 |
| TIT-LR-003 (T03) | 四项基础特征 + SibSp/Parch | 79.01% | 未做 | 未提交 |
| TIT-LR-004 (T04) | 四项基础特征 + Cabin + SibSp/Parch | 79.80% | 未做 | 未提交 |
| TIT-LR-005 (T05) | 四项基础特征 + FamilySize | 79.23% | 79.37% | 未提交 |
| TIT-LR-006 (T06) | 四项基础特征 + Cabin + FamilySize | 79.68% | 79.86% | 0.76076 |
| TIT-RF-001 (T07) | 四项基础特征 | 82.49% | 81.93% | 0.77751 |
| TIT-RF-002 (T08) | 四项基础特征 + FamilySize | 82.71% | 82.15% | 0.77990 |
| TIT-RF-003 (T09) | 四项基础特征 + Cabin + FamilySize | 82.16% | 81.62% | 未提交 |
| TIT-RF-004 (T10) | 四项基础特征 + Cabin + SibSp/Parch | 81.48% | 81.64% | 未提交 |
| TIT-RF-005 (T11) | 四项基础特征 + Title | 83.05% | 82.58% | 未提交 |
| TIT-RF-006 (T12) | 四项基础特征 + Title + FamilySize | 83.28% | 83.25% | 未提交 |
| TIT-RF-007 (T13) | 四项基础特征 + Title + FamilySizeGroup | 83.16% | 83.21% | 未提交 |

## Final Feature Comparison

Title 规则事先固定：Mr/Mrs/Miss/Master 保留，Ms/Mlle→Miss，Mme→Mrs，其他称谓→Rare，无法解析→Unknown；没有按验证得分搜索合并规则，也没有推断姓氏族裔。FamilySizeGroup 用 1、2、3–4、5+ 四档**替代**数值家庭人数。

- T07→T11：基础上加 Title，重复 CV 81.93%→82.58%，约 +0.65 个百分点。
- T08→T12：已有 FamilySize 再加 Title，82.15%→83.25%，约 +1.10 个百分点；五组种子均分全部提高。
- T11→T12：已有 Title 再加 FamilySize，82.58%→83.25%，约 +0.67 个百分点。
- T12→T13：家庭人数分组为 83.21%，比数值版低约 0.04 个百分点；不认为分组有额外收益。

这些是固定配置下整个方案的表现。RF 默认 max_features=sqrt，独热列数变化也影响特征采样；不能把结果解释为某个字段的因果效应。重复划分共享样本、此前已有多次选模，因此不声称统计显著，也不保证公榜提高。

## Useful Results and Negative Results

| 经验 | 支撑实验 | 可迁移条件与边界 |
| --- | --- | --- |
| 在同一划分上比较线性与树模型有价值 | T01 / T07 | RF 在当前表格中更好；不推出树永远比线性好 |
| 同一特征取决于模型和其他特征 | T01→T02 单次改善；T08→T09 重复下降 | Cabin 不能泛称“有用”或“无用”；LR 这一对没有完整重复验证 |
| 提取结构信号可比直接记忆姓名更稳妥 | T11 / T12 | Title 是低基数称谓；不能直接要求新数据也有此字段 |
| 更复杂的表示未必更好 | T12 / T13 | 分组未优于数值，不再搜索分组阈值 |
| 公榜小升幅不够证明稳定收益 | T07 / T08 | 0.77751→0.77990 仅净多预测对1人，418行中1人约0.239个百分点 |
| 家庭输入方式的某些旧对照有混杂 | T08 / T09 / T10 | 还同时涉及 Cabin；不能把全部差异归于合成 FamilySize |

## Public Solutions Reviewed

2026-11-07 阅读了 Gunes Evitan 的 Advanced Feature Engineering Notebook 和 Yassine Ghouzam 的历史 Top 4% Notebook 代码。前者页面展示公榜 0.83732，包含 Title、票号频次、家庭规模、甲板、家庭/票号生还率与五折 RF 概率平均；后者包含 Title、家庭规模分组、甲板、票号前缀和软投票。

前者在做 CV 前，直接用整个训练集的 Survived 计算家庭/票号统计，再回填训练行；这会污染本地验证。它的公榜展示分数与其 CV 有效性是两个问题。可学习结构特征与群组建模思路，但不能照抄全标签统计。[[Target Encoding]] 因此进入知识库，**并没有成为本案已复现的成功方法**。

## Closeout and Reuse

较优本地配置为 **TIT-RF-006 / T12**；较优已提交配置仍为 **TIT-RF-002 / T08，0.77990**。已记录的 T08 排名 3271/10428 是 **2026-09-30T14:46:36 UTC** 的历史快照，不是当前排名。本案未做最后三版云端提交、Target Encoding、集成或新家庭分组留出验证。

停止原因：已经完成基线→模型比较→特征增量→重复验证→经验整理的学习闭环，继续追榜的边际学习收益有限，按用户决定转向下一场。

下次遇到“小表格二分类、类别/缺失字段、可能有相关实体”，先检索本案例，复用验证和消融设计。遇到时间序列或回归时，重新选择切分和 metric，不能沿用 Titanic accuracy。用 [[Machine Learning Case Study Template]] 开新案例。

## Connections

### Methods actually used
- [[Random Forest]]
- [[Feature Engineering]]
- [[Feature Ablation]]
- [[Cross-Validation]]
- [[Machine Learning Pipeline]]

### Audit lessons and untried methods
- [[Data Leakage]]
- [[Target Encoding]]

## Sources

来源检查（2026-11-19）：Kaggle 普通 HTTP 链接探测对比赛页和两个 Notebook 都返回 404；已登录 Kaggle API 的 competition / kernels 列表仍能检索到相同 slug 与标题。本轮重新确认了元数据存在，代码审阅日期仍为 2026-11-07，不把元数据检查写成重新复现。其余方法笔记的 scikit-learn 官方链接探测返回 200。

- 一手运行记录：仓库 `titanic_poc/experiment_records.json`、`titanic_poc/experiments/<ID>.md`、`.local/titanic/closeout_2026-11-19.json`；最后一轮运行日期 2026-11-19。
- [Titanic 官方任务与滚动榜说明](https://www.kaggle.com/competitions/titanic)
- [Advanced Feature Engineering Notebook](https://www.kaggle.com/code/gunesevitan/titanic-advanced-feature-engineering-tutorial/notebook)（阅读代码，未本机复现）
- [历史 Top 4% Ensemble Notebook](https://www.kaggle.com/code/yassineghouzam/titanic-top-4-with-ensemble-modeling/notebook)（阅读代码，历史名次标题）
- [scikit-learn：Common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html)
