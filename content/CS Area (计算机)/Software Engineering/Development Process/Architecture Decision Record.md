---
title: Architecture Decision Record
tags:
  - CS
  - Software Engineering
  - Architecture
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Architecture Decision Record（ADR，架构决策记录）是一份**很短的文本文件**，记录一个架构上重要的决定，以及它的背景和后果。这个做法来自 Michael Nygard 2011 年的文章 *Documenting Architecture Decisions*：只为“架构上重要”的决定写 ADR，即影响**结构、非功能特性、依赖、接口或构建技术**的决定。

一个项目的全部 ADR 构成**决策日志（decision log）**。AWS 的指南说：成员先浏览各个 ADR 的标题了解项目背景，再阅读具体 ADR 深入了解实现和设计选择。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 架构决策 | AD（Architectural Decision） | 针对架构上重要的需求、有理由的设计选择 |
| 架构重要需求 | ASR（Architecturally Significant Requirement） | 对架构和质量有可度量影响的需求 |
| 架构决策记录 | ADR（Architecture Decision Record） | 记录一个决策的短文档 |
| 决策日志 | Decision Log | 一个项目全部 ADR 的集合 |
| 取代 | Superseded | 被新的 ADR 替换，旧的保留并标注 |
| 考虑过的选项 | Considered Options | MADR 模板里列出的备选方案 |

## Why

Nygard 的出发点：新人面对一个过去的决定，如果不理解它的理由和后果，只有两种选择：

- **盲目接受**：如果背景已经变了，本该重新考虑的决定会被保留；这种决定积累多了，团队会不敢改任何东西。
- **盲目改掉**：可能在不知不觉中破坏项目的价值，例如那个决定其实是为了一个还没被测试过的非功能需求。

他的结论是：两者都应该避免，所以把决定和理由写下来。

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Proposed: 负责人起草
    Proposed --> Proposed: 评审后有待办，修改
    Proposed --> Accepted: 团队同意
    Proposed --> Rejected: 团队拒绝（写明理由）
    Accepted --> Superseded: 新 ADR 被接受
    Accepted --> Deprecated: 不再适用
```

AWS 指南描述的流程：每个 ADR 有一个负责人；评审会议开头留 10 到 15 分钟让大家安静读文档、加评论；评审结果是接受、需要修改或拒绝。**被接受的 ADR 是不可变的**：有了新认识，就写一个新的 ADR，被接受后把旧的标为 Superseded。被拒绝的也要写明理由，避免以后重复讨论。代码评审时如果发现改动违反了某个 ADR，评审者附上 ADR 的链接，请作者修改。

## Templates

| 模板 | 结构 |
| --- | --- |
| Nygard | Title、Context、Decision、Status、Consequences |
| MADR | Context and Problem Statement、Considered Options、Decision Outcome；完整模板还有决策驱动因素、各选项的优缺点等。MADR 4.0.0 于 2024-09-17 发布，提供 full 和 minimal 两种模板 |
| Y-statement | 一句话写完一个决定 |

Nygard 对各部分的要求：

- **Title**：短名词短语，如 “ADR 1: Deployment on Ruby on Rails 3.0.10”。
- **Context**：起作用的各种力量，包括技术、政治、社会和项目自身的因素，它们之间往往有张力。语言保持中立，只陈述事实。
- **Decision**：用完整的句子和主动语态写：“We will …”。
- **Status**：proposed、accepted；被改变或推翻时标为 deprecated 或 superseded，并指向替代者。
- **Consequences**：应用决定之后的情况，**所有后果都要写**，不只是好的。
- 整份文档一到两页，像是在和未来的开发者对话。编号顺序递增，**编号不复用**。

Y-statement 的短格式：

```text
In the context of <use case/user story>, facing <concern>
we decided for <option> to achieve <quality>, accepting <downside>.
```

长格式多了被放弃的选项和额外理由：“…we decided for `<option>` and neglected `<other options>`, to achieve …, accepting …, because `<additional rationale>`.”

## Examples

### A Nygard-style ADR（示意）

```markdown
# ADR 5: Store document chunks in Amazon OpenSearch

## Status
Accepted (2025-03-04). Supersedes ADR 2.

## Context
Search must combine keyword matching with vector similarity. We expect about
2 million chunks in the first year. The team already operates PostgreSQL, but
nobody has run a vector index at this size. ADR 2 chose PostgreSQL with pgvector
before hybrid ranking became a requirement.

## Decision
We will store chunks, their embeddings and metadata in an Amazon OpenSearch
Service index and use its hybrid (keyword + k-NN) queries.

## Consequences
- Hybrid ranking is available without writing our own score fusion.
- We now operate a second datastore; backups and access policies must be set up.
- The embedding dimension is fixed in the index mapping; changing the embedding
  model means re-indexing every document.
```

### The same decision as a Y-statement

```text
In the context of company-wide document search, facing the need to combine keyword
and vector ranking, we decided for Amazon OpenSearch and neglected PostgreSQL with
pgvector, to achieve hybrid ranking without custom score fusion, accepting a second
datastore to operate.
```

### MADR's own example

```markdown
# Use Plain JUnit5 for advanced test assertions

## Context and Problem Statement
How to write readable test assertions for advanced tests?

## Considered Options
* Plain JUnit5
* Hamcrest
* AssertJ

## Decision Outcome
Chosen option: "Plain JUnit5", because it is a standard framework and the features
of the other frameworks do not outweigh the drawback of adding a new dependency.
```

### Where the files live

```text
doc/arch/adr-001.md                          Nygard 原文的约定
docs/decisions/0005-use-opensearch.md        MADR 的约定：NNNN-title-with-dashes.md
```

## Allowed Values

| 状态 | 含义 |
| --- | --- |
| Proposed | 已起草，等待评审 |
| Accepted | 团队已同意；此后不可修改 |
| Rejected | 被拒绝，并写明理由 |
| Deprecated | 不再适用 |
| Superseded | 被新的 ADR 取代，指向新 ADR |

AWS 指南按 Richards 和 Ford 的说法，列出应该写 ADR 的决定类型：结构（如微服务）、非功能需求（安全、高可用、容错）、依赖（组件耦合）、接口（API 和发布的契约）、构建技术（库、框架、工具、流程）。

## Gotchas

- ADR 写的是**一个**决定；把多个决定塞进一份会让“取代”关系变得混乱。
- 不要回头改已接受的 ADR，即使发现写错了，也用新的 ADR 取代它，这样历史才可信。
- 一个 ADR 的后果，常常成为后续 ADR 的背景（Nygard）。
- 对 AI agent 来说，ADR 正是“从代码里推导不出来”的那类知识：代码说明系统现在是什么样，ADR 说明为什么是这样、放弃了什么，见 [[Organizational Knowledge for Agents]]。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Related
- [[C4 Model]]
- [[Spec-Driven Development]]
- [[Vector Database]]

## Sources

- [Michael Nygard — Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [ADR GitHub organization — Architectural Decision Records](https://adr.github.io/)
- [ADR Templates](https://adr.github.io/adr-templates/)
- [MADR — Markdown Architectural Decision Records](https://adr.github.io/madr/)
- [AWS Prescriptive Guidance — ADR process](https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html)
