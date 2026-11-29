---
title: Software Development Lifecycle
tags:
  - CS
  - Software Engineering
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Software Development Lifecycle（SDLC，软件开发生命周期）是开发团队设计和构建高质量软件时遵循的过程。AWS 的说法强调它的目标：**通过提前规划降低项目风险**，让软件满足客户期望；而且每个阶段都有明确的交付物，让所有相关方看得见进展。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 软件开发生命周期 | SDLC（Software Development Lifecycle） | 从计划到维护的一组阶段 |
| 软件需求规格 | SRS（Software Requirement Specification） | 计划阶段收集需求后写成的文档 |
| 瀑布模型 | Waterfall | 各阶段依次进行，前一阶段的结果是后一阶段的输入 |
| 迭代模型 | Iterative | 先实现一小部分需求，再逐个版本增强 |
| 螺旋模型 | Spiral | 迭代的小循环加上瀑布的线性顺序，突出风险分析，每个阶段做原型 |
| 敏捷 | Agile | 把各阶段放进很多短周期，每次只交付小的增量 |
| 开发安全运维一体化 | DevSecOps | 在开发的每个阶段都加入安全测试 |
| 应用生命周期管理 | ALM（Application Lifecycle Management） | 从构想到退役，比 SDLC 范围更大 |
| 生产环境 | Production | 客户实际使用的那份软件 |

## Phases

```mermaid
flowchart LR
    P[Plan<br/>计划] --> D[Design<br/>设计] --> I[Implement<br/>实现] --> T[Test<br/>测试] --> Dep[Deploy<br/>部署] --> M[Maintain<br/>维护]
    M -->|新的需求和问题| P
    I <-.->|很多团队写完就测，常并行| T
```

| 阶段 | AWS 描述的主要活动 | 典型产出（示意） |
| --- | --- | --- |
| Plan | 成本收益分析、排期、资源估算和分配；向客户、内外部专家、管理者收集需求，写成软件需求规格 | 需求文档、计划 |
| Design | 分析需求，找出最佳方案：考虑复用现有模块、做技术选型、确定开发工具，以及怎样融入现有 IT 基础设施 | 架构图、技术选型记录 |
| Implement | 编码；把需求拆成每天能完成的小任务 | 代码 |
| Test | 自动化和手工测试结合，检查缺陷，确认满足客户需求；因为很多团队写完代码马上就测，测试阶段常与实现并行 | 测试结果 |
| Deploy | 把最新构建从构建/测试环境搬到生产环境：打包、环境配置、安装。构建环境和生产环境分开，客户在软件更新期间仍能继续使用 | 线上版本 |
| Maintain | 修缺陷、处理客户问题、管理变更；监控性能、安全和用户体验，寻找改进点 | 修复和改进 |

## Models

```mermaid
flowchart TB
    subgraph W["Waterfall：一次走完"]
        W1[Plan] --> W2[Design] --> W3[Implement] --> W4[Test] --> W5[Deploy]
    end
    subgraph A["Iterative / Agile：多次短循环"]
        A1["迭代 1<br/>计划→设计→实现→测试"] --> A2["迭代 2<br/>同样的阶段"] --> A3["迭代 3 ..."]
    end
```

| 模型 | 优点（AWS） | 缺点（AWS） |
| --- | --- | --- |
| Waterfall | 给项目管理带来纪律，每个阶段结束都有看得见的产出 | 一个阶段完成后几乎没有改动空间，改动会影响交付时间、成本和质量；最适合任务易于安排、需求能准确预先定义的小项目 |
| Iterative | 需求可以在迭代之间变化，风险容易识别和管理 | 反复循环可能导致范围变化、低估资源 |
| Spiral | 适合需要频繁变更的大型复杂项目 | 对范围有限的小项目来说成本高 |
| Agile | 快速循环让团队在复杂项目里尽早发现和解决问题，并在整个周期里持续获得客户和相关方的反馈 | 过度依赖客户反馈可能导致范围过度变化，甚至让项目中途终止 |

## Security in the Lifecycle

传统做法里安全测试和开发分开，安全团队往往在软件建好后才发现问题。**DevSecOps** 把安全测试放进每个阶段：开发、安全、运维三方协作，让代码审查、架构分析、渗透测试成为开发工作的一部分。

## Examples

### One feature through the six phases（示意）

```text
需求：内部文档搜索支持“按部门过滤”

Plan       和产品、测试一起列出例子和规则，写成验收标准；估算：约 2 周
Design     C4 容器图上标出改动的服务；ADR：部门信息放进索引的元数据字段，而不是查询时再关联
Implement  按切片实现：① 索引写入部门字段 ② 查询 API 支持 department 参数 ③ 前端下拉框
Test       单元测试过滤逻辑；集成测试真实索引的过滤查询；一条端到端测试走完整搜索
Deploy     先对 5% 流量开启（canary），观察错误率和延迟
Maintain   监控过滤查询的延迟；收到“部门改名后搜不到”的反馈 → 新需求回到 Plan
```

## How the Phases Map to Other Notes

| 阶段 | 相关笔记 |
| --- | --- |
| Plan | [[Example Mapping]]、[[EARS]]、[[Spec-Driven Development]] |
| Design | [[C4 Model]]、[[Architecture Decision Record]]、[[Design for Testability]] |
| Implement | [[Test-Driven Development]]、[[Acceptance Test-Driven Development]] |
| Test | [[Test Pyramid]]、[[Risk-Based Test Design]]、[[Mutation Testing]] |
| Deploy | [[Canary Deployment]]、[[Blue-Green Deployment]]、[[Production Readiness Review]] |
| Maintain | [[Observability]]、[[DORA Metrics]] |

## Allowed Values

| 名称 | 范围 |
| --- | --- |
| Software development lifecycle | 只包括软件组件的开发和测试 |
| Systems development lifecycle | 也叫 SDLC，范围更大：软件、硬件、人员和流程，包括培训、变更管理制度等 |
| Application lifecycle management | 应用从构想、设计开发、测试、生产、支持到最终下线的全过程 |

## Gotchas

- 阶段不是严格的先后关系：敏捷在每个迭代里都走一遍所有阶段，AWS 也指出测试常和实现并行。
- **AI 加快了实现阶段，但不会自动加快其余阶段。** DORA 2025 报告的核心结论是：AI 加速开发，但这种加速会暴露下游的薄弱环节；没有强的自动化测试、成熟的版本控制和快速反馈，变更量增加会带来不稳定，见 [[DORA Capabilities]]。
- “SDLC”这个缩写有两种意思（软件 / 系统开发生命周期），读文档时要看上下文。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Related
- [[DORA Metrics]]
- [[Service Tiers and Engineering Practices]]

## Sources

- [AWS — What is SDLC?](https://aws.amazon.com/what-is/sdlc/)
- [Google Cloud — Announcing the 2025 DORA Report](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)
