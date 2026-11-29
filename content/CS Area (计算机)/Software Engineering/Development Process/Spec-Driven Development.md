---
title: Spec-Driven Development
tags:
  - CS
  - Software Engineering
  - LLM
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Spec-Driven Development（SDD，规格驱动开发）是 AI 编程里出现的新说法，定义还在变化。Thoughtworks 的 Birgitta Böckeler 在 2025 年 10 月的总结是：**在用 AI 写代码之前先写一份“规格”（spec），规格成为人和 AI 共同的事实来源**（documentation first）。

她给出的“规格”定义：一份（或一组相关的）**结构化、面向行为**的文档，用自然语言描述软件功能，用来指导 AI coding agent。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 规格驱动开发 | SDD（Spec-Driven Development） | 先写规格，再让 AI 按规格实现 |
| 规格 | Spec | 面向行为、结构化的自然语言功能描述 |
| 规格优先 | Spec-first | 先写好规格，用于当前任务 |
| 规格锚定 | Spec-anchored | 任务完成后保留规格，用于后续演进和维护 |
| 规格即源码 | Spec-as-source | 人只编辑规格，不碰代码 |
| 记忆库 | Memory Bank | 跨所有会话都适用的上下文文档，如规则文件、产品和代码库说明 |
| 宪章 | Constitution | Spec Kit 里“始终适用”的高层原则文件 |

## Three Levels

```mermaid
flowchart LR
    F["Spec-first<br/>为一个任务写规格<br/>任务结束后规格可丢"] --> A["Spec-anchored<br/>规格保留下来<br/>随功能一起演进"]
    A --> S["Spec-as-source<br/>规格是主要源文件<br/>代码由规格生成，人不改代码"]
```

Böckeler 发现：她看到的所有 SDD 方法都是 spec-first，但不是都追求 spec-anchored 或 spec-as-source；规格以后怎么维护，常常没有说清楚。

## Spec vs Memory Bank

她特别区分了两种文档：

| | 规格（Spec） | 记忆库（Memory Bank） |
| --- | --- | --- |
| 内容 | 某个功能要做什么 | 规则文件、产品和代码库的整体描述 |
| 适用范围 | 只在创建或修改这个功能的任务里相关 | 这个代码库里所有的 AI 会话都相关 |
| 工具里的名字 | 需求、设计、任务文件 | Kiro 叫 steering，Spec Kit 叫 constitution |

记忆库的通用概念见 [[Agent Instruction Files]]。

## Three Tools

| 工具 | 流程 | 特点（Böckeler 2025 年 9 月试用时） |
| --- | --- | --- |
| Kiro | Requirements → Design → Tasks，各一个 markdown 文件 | 最轻量；需求是用户故事加验收标准。现在的文档说 `requirements.md` 使用 [[EARS]] 写法，并提供 Requirements-First 和 Design-First 两种流程，以及不设审批关口的 Quick Spec |
| Spec Kit（GitHub） | Constitution → Specify → Plan → Tasks（→ Implement） | 最可定制；所有产物放进工作区；大量使用清单跟踪待澄清问题和违反宪章的地方；每个规格建一个分支 |
| Tessl Framework | 规格即源码的探索 | 当时在私测；规格和代码文件一一对应，生成的代码顶部标注 `// GENERATED FROM SPEC - DO NOT EDIT` |

Spec Kit 当前 README 的最小流程（在 agent 的对话里逐个运行，每一步都先审查结果再继续）：

```text
/speckit-constitution Create principles focused on code quality, testing, and maintainability.
/speckit-specify Build a photo organizer with albums grouped by date and a tile preview of each album.
/speckit-plan Use Vite with vanilla JavaScript. Keep images local and store metadata in SQLite.
/speckit-tasks
/speckit-implement
/speckit-converge
```

宪章每个项目建一次，其余步骤每个功能重复；实现和收敛（converge）重复进行，直到收敛报告 `Converged`。

```mermaid
flowchart LR
    C["Constitution<br/>项目原则（一次）"] --> SP["Specify<br/>要做什么、为什么"]
    SP --> PL["Plan<br/>技术方案"]
    PL --> T["Tasks<br/>任务清单，标出可并行项"]
    T --> I["Implement"]
    I --> CV["Converge"]
    CV -->|未收敛| I
```

## Examples

### What a spec looks like

Spec Kit 的规格模板要求：按优先级排列的用户故事，每个故事可以**独立测试**；Given-When-Then 的验收场景；边界情况；编号的功能需求（`FR-###`，用 “System MUST”）；把不清楚的地方显式标成 `[NEEDS CLARIFICATION: …]`；以及可度量的成功标准（`SC-###`）。按这个模板写的一个片段（内容是示意）：

```markdown
### User Story 1 - Find passages near chunk boundaries (Priority: P1)

**Independent Test**: Index one long document and search for a sentence that
crosses a chunk boundary.

**Acceptance Scenarios**:
1. **Given** a 10,000-character document is indexed, **When** I search for a sentence
   that spans two chunks, **Then** the document is returned.

### Edge Cases
- What happens when the document is empty?

### Functional Requirements
- **FR-001**: System MUST split documents into chunks of at most 1,000 characters.
- **FR-002**: System MUST overlap consecutive chunks by 200 characters.
- **FR-003**: System MUST reject documents larger than [NEEDS CLARIFICATION: size limit not specified]

### Success Criteria
- **SC-001**: 95% of boundary-spanning test sentences are found in the top 5 results.
```

### Which tasks can run in parallel

Spec Kit 的任务模板用 `[P]` 标记“可以并行”：**改不同的文件、彼此没有依赖**。任务按阶段组织：先是项目初始化，再是“基础”阶段（所有故事都依赖它，完成前不能开始任何故事），然后每个用户故事一个阶段，每个阶段结束有一个“这个故事可以独立工作和测试”的检查点。按模板写的示意：

```text
Phase 1: Setup
- [ ] T001 Create project structure per implementation plan
- [ ] T002 [P] Configure linting and formatting tools

Phase 2: Foundational (blocks all stories)
- [ ] T003 Setup index mapping and migrations
- [ ] T004 [P] Setup error handling and logging

Phase 3: User Story 1 (P1)
- [ ] T005 [P] [US1] Contract test for POST /ingest in tests/contract/test_ingest.py
- [ ] T006 [P] [US1] Integration test for chunk search in tests/integration/test_search.py
- [ ] T007 [P] [US1] Implement chunker in src/ingest/chunker.py
- [ ] T008 [US1] Implement ingest service in src/ingest/service.py (depends on T007)
Checkpoint: User Story 1 works and is testable on its own
```

模板还要求：如果规格要求写测试，测试任务要**先写、先确认失败**，再实现。这和 [[Test-Driven Development]]、[[Acceptance Test-Driven Development]] 一致。

## Observations and Risks

Böckeler 试用后的观察（她强调这些工具变化很快）：

- **一种流程难以适配所有规模。** 她让 Kiro 修一个小 bug，需求文档把它变成了 4 个用户故事、16 条验收标准；用 Spec Kit 做一个 3 到 5 点的故事也显得过重。
- **审查 markdown 还是审查代码？** Spec Kit 生成了大量重复、冗长的 markdown，她宁愿审查代码。
- **虚假的控制感。** 即使有这么多文件、模板和清单，agent 仍常常不按指令做：一次它把“现有类的描述”当成新规格又生成了一遍，造成重复；另一次又过度执行了宪章里的某一条。
- **功能规格和技术规格难以分开。** 什么时候该停留在功能层、什么时候写技术细节，常常不清楚。
- **规格即源码要吸取模型驱动开发（MDD）的教训。** MDD 在业务应用里没有流行起来；LLM 去掉了一部分开销，但代价是不确定性：同一份规格多次生成的代码并不相同。

## Gotchas

- SDD 借用了 BDD 的 Given-When-Then 和 ATDD 的“先定验收标准”，不同之处在于读者是 AI agent。
- 规格和代码会**漂移**：spec-anchored 要求有人维护规格，否则规格会变成过时的“记忆”，见 [[Memory Freshness]]。
- 小改动用完整流程会得不偿失；先判断问题的大小和清晰度，见 [[Service Tiers and Engineering Practices]]。
- 规格写得再细，也要有独立的验证，见 [[Agent Verification Loop]]。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Builds on
- [[Behavior-Driven Development]]
- [[Acceptance Test-Driven Development]]
- [[EARS]]

### Related
- [[Agent Instruction Files]]
- [[Architecture Decision Record]]

## Sources

- [Birgitta Böckeler — Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
- [GitHub Spec Kit — README](https://github.com/github/spec-kit)
- [Spec Kit — spec template](https://github.com/github/spec-kit/blob/main/templates/spec-template.md)
- [Spec Kit — tasks template](https://github.com/github/spec-kit/blob/main/templates/tasks-template.md)
- [Kiro — Feature Specs](https://kiro.dev/docs/specs/feature-specs/)
