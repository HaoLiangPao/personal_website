---
title: DORA Capabilities
tags:
  - CS
  - Software Engineering
  - DevOps
  - LLM
type: concept
source: reading
Status: seed
draft: true
---

## Definition

DORA Capabilities（DORA 能力）是 DORA 研究识别出的、能提升软件交付表现和组织表现的**工作方式**，涵盖技术（如测试自动化、持续集成）、流程（如小批量工作）和文化（如学习型文化）。DORA 把研究中最稳固的结论整理成 **DORA Core Model**：能力 → 软件交付表现 → 组织目标和个人幸福感。

2025 年，DORA 发布了 *State of AI-assisted Software Development* 报告和配套的 **DORA AI Capabilities Model**，专门研究哪些能力能放大 AI 的正面作用。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 能力 | Capability | 能提升交付表现的工作方式 |
| 核心模型 | DORA Core Model | 能力、指标和结果之间最稳固的关系 |
| 放大器 | Amplifier | DORA 对 AI 作用的概括：放大已有的优势和问题 |
| AI 能力模型 | DORA AI Capabilities Model | 七个能放大 AI 收益的能力 |
| 平台工程 | Platform Engineering | 内部平台提供自动化、安全的标准路径 |
| 小批量 | Working in Small Batches | 缩短前置时间、加快反馈 |

## AI Is an Amplifier

2025 年报告（近 5,000 名技术人员的调查，加上 100 多小时的定性数据）的核心结论：**AI 不会修好一个团队，它会放大团队已有的东西**。强的团队更强、更高效；有问题的团队会发现问题被凸显和加剧。

```mermaid
flowchart LR
    AI[AI 采用] --> V["变更量和速度 ↑"]
    V --> Q{"控制系统强吗？<br/>自动化测试、成熟的版本控制、<br/>快速反馈"}
    Q -->|强| G["吞吐 ↑，产品表现 ↑"]
    Q -->|弱| U["不稳定性 ↑"]
```

报告的发现：

- AI 采用与**软件交付吞吐**和**产品表现**正相关（和前一年不同），但与**交付稳定性**仍是负相关。
- DORA 的解释：AI 加速开发，但这种加速会暴露下游的薄弱环节。**没有强的控制系统，比如强的自动化测试、成熟的版本控制实践和快速的反馈循环，变更量的增加会导致不稳定。** 松耦合架构、反馈快的团队有收益；紧耦合、流程慢的团队几乎没有收益。
- 90% 的受访者在工作中使用 AI，超过 80% 认为它提升了生产力；但 30% 对 AI 生成的代码几乎或完全不信任。
- 以用户为中心是 AI 成功的前提：AI 指向一个清晰的问题时才最有用。
- 平台工程是基础：90% 的组织至少采用了一个平台，内部平台的质量和释放 AI 价值的能力直接相关。
- 报告用聚类分析得出七种团队画像，从“基础薄弱”到“和谐的高绩效者”。

## The Seven AI Capabilities

DORA 能力目录里标为 AI 相关的七项：

| 能力 | 目录里的描述（摘要） |
| --- | --- |
| Clear and communicated AI stance | 模糊带来风险；清晰的政策为实验提供心理安全 |
| Healthy data ecosystems | 高质量、易获取、统一的内部数据会显著放大 AI 的收益 |
| AI-accessible internal data | 把 AI 连到内部文档和代码库，让它从通用助手变成专门的专家 |
| Version control | 可复现、可追溯，在 AI 加快变更速度时是关键的安全网 |
| Working in small batches | 缩短前置时间、加快反馈，抵消 AI 加速开发带来的不稳定风险 |
| User-centric focus | 关注用户需求，确保被 AI 加速的团队朝正确方向快速前进 |
| Platform engineering | 平台提供自动化、安全的路径，让 AI 的收益在组织内规模化 |

报告建议领导者从这里开始：明确并传达 AI 政策；**把 AI 连到内部上下文**；优先打好基础实践；**加固安全网**；投资内部平台；关注最终用户。

## Selected Core Capabilities

目录里和测试、交付关系最直接的几项：

| 能力 | 描述（摘要） |
| --- | --- |
| Test automation | 构建可靠的自动化测试套件，在整个交付生命周期做各种测试 |
| Continuous integration | 持续集成的常见错误、度量方法和改进方式 |
| Continuous delivery | 让部署成为可随时进行、可靠、低风险的过程 |
| Trunk-based development | 用主干开发避免合并冲突 |
| Loosely coupled teams | 从紧耦合架构逐步走向面向服务的架构 |
| Documentation quality | 准确、组织良好、以用户为中心的内部文档 |
| Monitoring and observability | 构建理解和调试生产系统的工具 |

## Examples

### A team self-check（示意）

把七项 AI 能力变成团队可以回答的问题：

```text
AI stance           团队知道哪些代码和数据可以交给 AI、哪些不行吗？有书面政策吗？
Data / internal     agent 能读到我们的架构文档、ADR、运行手册吗？它们是最新的吗？
Version control     AI 的改动是不是小的、可回退的提交？有没有分支保护和必需检查？
Small batches       一次 PR 改多少行？AI 生成的大改动有没有被拆小？
User focus          每个任务都能说出它为哪个用户解决什么问题吗？
Platform            有没有标准的 CI、测试环境、部署流水线让 AI 的改动走同一条路？
Safety nets         自动化测试能抓住回归吗？（用变异测试检查测试本身的质量）
```

## Gotchas

- 这些是**相关性**研究的结论，DORA 强调要结合自己团队的上下文使用。
- “AI 提高了生产力”的自我报告和“交付稳定性下降”可以同时成立：速度上去了，但下游没跟上。
- 能力需要在具体的应用或服务上改进和衡量，见 [[DORA Metrics]]。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Related
- [[DORA Metrics]]
- [[Organizational Knowledge for Agents]]
- [[Agent Verification Loop]]
- [[GitHub Branch Protection]]

## Sources

- [DORA — Capability catalog](https://dora.dev/capabilities/)
- [DORA — Research program](https://dora.dev/research/)
- [DORA — AI Capabilities Model](https://dora.dev/ai/capabilities-model/)
- [Google Cloud — Announcing the 2025 DORA Report](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)
