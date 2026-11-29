---
title: Development Process
tags:
  - CS
  - Software Engineering
type: concept
source: reading
Status: seed
draft: true
---

开发流程（Development Process）回答“从一个新需求到线上稳定运行，中间按什么顺序做什么”。它不是一条单一的流水线，而是**几层不同时间尺度的循环套在一起**：外层以天或周计（需求、设计、发布），内层以分钟计（写一个测试、让它通过）。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 软件开发生命周期 | SDLC（Software Development Lifecycle） | 计划、设计、实现、测试、部署、维护等阶段的总称 |
| 验收标准 | Acceptance Criteria | 判断一个需求“做完了”的可检查条件 |
| 外循环 / 内循环 | Outer Loop / Inner Loop | 外层用验收测试驱动一个功能，内层用单元测试驱动每一小步 |
| 切片 | Slice | 一个能独立交付、独立测试的小功能单元 |
| 架构决策 | Architectural Decision | 影响结构、非功能特性、依赖、接口或构建方式的决定 |
| 交付表现 | Software Delivery Performance | 用吞吐和不稳定性衡量交付做得怎样 |

## The Whole Flow

```mermaid
flowchart TD
    N[新需求] --> D["发现：一起举例子<br/>Example Mapping / Three Amigos"]
    D --> S["写成规格：验收标准<br/>Given-When-Then / EARS / Spec"]
    S --> A["架构：C4 图 + ADR<br/>只先定下改起来昂贵的事"]
    A --> R["风险 → 测试策略<br/>Risk-Based Test Design"]
    R --> P["切片和排序<br/>先定契约，再并行"]
    P --> L
    subgraph L["每个切片"]
        AT["外循环：验收测试（红）"] --> TDD["内循环：TDD<br/>红 → 绿 → 重构"]
        TDD --> AT2["验收测试变绿"]
    end
    L --> CI["CI：测试、静态检查<br/>可选：变异测试"]
    CI --> DEP["部署：Canary / Blue-Green"]
    DEP --> OPS["运行：可观测性、DORA 指标"]
    OPS -->|反馈| D
```

## Two Orders, Two Scales

一种顺序是“先确定输入输出，再穷举边界情况，然后从单元测试一路测到大型服务”；另一种是“先画架构图、做技术选型、排先后和并行，再进入测试驱动的开发”。两者不冲突，只是**尺度不同**：

| 尺度 | 做什么 | 对应笔记 |
| --- | --- | --- |
| 整个功能（天到周） | 弄清要做什么、怎么切、哪些决定一旦做了就难改 | [[Example Mapping]]、[[Spec-Driven Development]]、[[C4 Model]]、[[Architecture Decision Record]] |
| 一个切片（小时到天） | 先写验收测试，再实现 | [[Acceptance Test-Driven Development]]、[[Behavior-Driven Development]] |
| 一小步（分钟） | 写一个测试、看它失败、让它通过、重构 | [[Test-Driven Development]] |

“先列出输入输出和边界情况”正是 Kent Beck 在 Canon TDD 里写的第一步：**测试清单（Test List）**。而“从单元测试到大型服务”描述的是测试**范围**，不是时间顺序：单元测试的循环以分钟计，跨服务的端到端测试只在关键路径上保留少量，见 [[Test Pyramid]]。

AI 写代码时有一个值得注意的观察。Thoughtworks 的 Birgitta Böckeler 做了一个小规模实验，让 agent 在自己的循环里严格做 TDD，结果设计质量没有更好。她让模型分析运行记录后得到的假设是：**先把整体设计（架构、数据类型、边界情况、契约）想清楚再写代码**的那些运行，数据模型更好，边界情况更全。样本很小，不能当结论，但它支持这样的组合：**人先定设计和验收标准，agent 按切片实现，再用独立的测试验证**，见 [[Agent Verification Loop]]。

## Which Note Answers Which Question

| 问题 | 笔记 |
| --- | --- |
| 生命周期有哪些阶段和模型？ | [[Software Development Lifecycle]] |
| 怎么和产品、测试一起把需求问清楚？ | [[Example Mapping]]、[[Acceptance Test-Driven Development]] |
| 需求怎么写才能直接变成测试？ | [[Behavior-Driven Development]]、[[EARS]] |
| 给 AI 写规格是怎么回事？ | [[Spec-Driven Development]] |
| 架构图画什么、画到多细？ | [[C4 Model]] |
| 技术选型怎么记录？ | [[Architecture Decision Record]] |
| 代码怎么写才好测？ | [[Design for Testability]] |
| 测试本身靠不靠得住？ | [[Mutation Testing]]、[[Tautological Test]] |
| 什么时候能上线？ | [[Production Readiness Review]]、[[Twelve-Factor App]] |
| 多大的系统需要做哪些事？ | [[Service Tiers and Engineering Practices]] |
| 交付做得好不好，怎么衡量？ | [[DORA Metrics]]、[[DORA Capabilities]] |

## Reading Order

1. [[Software Development Lifecycle]]：先建立全局。
2. [[Test-Driven Development]] → [[Behavior-Driven Development]] → [[Acceptance Test-Driven Development]] → [[Example Mapping]]：从内循环到外循环。
3. [[EARS]] → [[Spec-Driven Development]]：需求的写法，以及给 AI 写的规格。
4. [[C4 Model]] → [[Architecture Decision Record]] → [[Design for Testability]]：设计。
5. [[Production Readiness Review]] → [[Twelve-Factor App]] → [[Service Tiers and Engineering Practices]]：上线和取舍。
6. [[DORA Metrics]] → [[DORA Capabilities]]：衡量和改进。

## Connections

- [[Testing/index|Software Testing]]：测试层级、Oracle、风险驱动的测试设计。
- [[Memory and Context/index|Memory and Context]]：规格、ADR、说明文件也是 AI agent 了解项目的“记忆”。

## Sources

- [Kent Beck — Canon TDD](https://tidyfirst.substack.com/p/canon-tdd)
- [Birgitta Böckeler — TDD inside the agent loop: theater or actual value?](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html)
- [AWS — What is SDLC?](https://aws.amazon.com/what-is/sdlc/)
- [Cucumber — Behaviour-Driven Development](https://cucumber.io/docs/bdd/)
