---
title: Acceptance Test-Driven Development
tags:
  - CS
  - Software Engineering
  - Testing
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Acceptance Test-Driven Development（ATDD，验收测试驱动开发）和 TDD 类似，但驱动开发的是**验收测试**：在实现功能之前，不同视角的人（客户/业务、开发、测试）一起写出验收测试。Agile Alliance 的描述：这些验收测试代表用户的视角，既是一种需求，说明系统将如何工作，也是验证系统是否按预期工作的手段；有些团队会把它们自动化。

产生验收测试的协作讨论常被称为 **Three Amigos**（三个视角）。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 验收测试驱动开发 | ATDD（Acceptance Test-Driven Development） | 实现前先由多方一起写出验收测试 |
| 验收测试 | Acceptance Test | 以例子或使用场景描述产品行为的正式说明 |
| 三个视角 | Three Amigos | 业务、开发、测试三方一起审视一项工作 |
| 用实例说明需求 | Specification by Example | ATDD 的别名之一，强调用例子表达需求 |
| 故事测试驱动开发 | Story Test-Driven Development | ATDD 的另一个别名 |
| 双循环 | Double Loop | 外层验收测试循环包着内层单元测试循环 |

## Three Amigos

| 视角 | 问的问题（Agile Alliance） |
| --- | --- |
| Business | 我们要解决什么问题？ |
| Development | 可以怎样构建方案来解决它？ |
| Testing | 那这种情况呢？可能会发生什么？ |

这个词由 George Dinwiddie 在 2009 年这样使用。常见的坑：只限三个人（有其他相关方就该叫上）；扩大成全组会议（本意是用尽量小的群体覆盖必要视角）；变成固定仪式，而不是“讨论一项工作时该有哪些视角”的提醒。也叫 Story Kick-Off 或 the Triad。

## The Double Loop

```mermaid
flowchart TD
    S[用户故事 + 例子] --> AT["写一个验收测试<br/>外循环：红"]
    AT --> U["写一个单元测试<br/>内循环：红"]
    U --> C["写代码让它通过<br/>内循环：绿"]
    C --> RF[重构]
    RF --> Q{"验收测试<br/>通过了吗？"}
    Q -->|还没有| U
    Q -->|通过| DONE["这个例子完成<br/>取下一个例子"]
```

Cucumber 对“自动化”这一步的描述就是这个双循环：一次取一个例子，把它连到系统上当测试；它会失败，因为行为还没实现；然后开发实现代码，**需要时用内部组件更低层的例子来引导**。Dan North 也描述过同样的演变：一开始场景的各个片段用 mock 实现，随着应用的实现逐步换成真实的类，场景完成时它们就成了端到端的功能测试。

## ATDD, BDD, TDD, SDD Compared

| | TDD | ATDD | BDD | Spec-Driven Development |
| --- | --- | --- | --- | --- |
| 驱动什么 | 一个单元的下一小步 | 一个功能/故事 | 一个功能/故事，以及更底层的行为 | AI agent 的实现 |
| 谁参与写 | 开发者 | 业务、开发、测试 | 业务、开发、测试 | 开发者（常和产品一起）+ AI |
| 产物 | 单元测试 | 验收测试 | 可执行规格（Given-When-Then 场景） | 规格、计划、任务清单 |
| 语言 | 代码 | 表格、例子、代码 | 接近自然语言的场景 | 自然语言 + 模板 |
| 相关笔记 | [[Test-Driven Development]] | 本篇 | [[Behavior-Driven Development]] | [[Spec-Driven Development]] |

Agile Alliance 指出，ATDD 也被叫作 Story Test Driven Development、Specification by Example 或 BDD，不同的名字强调了方法上的一些差别，但结果相似。

## Examples

### From acceptance criteria to a failing acceptance test

故事（示意）：作为知识库管理员，我希望长文档被切成有重叠的块，这样落在块边界附近的段落也能被搜到。

三方讨论后的验收标准：

```text
1. 10,000 字符的文档，块大小 1,000、重叠 200 → 每块不超过 1,000 字符，相邻块共享 200 字符
2. 把所有块去掉重叠后拼回去，必须和原文完全一样（不丢、不重复）
3. 每条记录带上 doc_id 和从 0 开始连续的 chunk_index
4. 空文档不产生任何记录
```

在写实现之前，先把它们写成验收测试，测的是**服务的公开入口**，不是界面：

```python
"""Acceptance criteria agreed with product and QA (three amigos), written before the code."""
from ingest import ingest_document

DOC = "".join(chr(ord("a") + i % 26) for i in range(10_000))   # a 10,000-character document

def test_long_document_becomes_overlapping_chunks_that_reassemble_to_the_original():
    records = ingest_document("doc-42", DOC, size=1000, overlap=200)

    assert [r["chunk_index"] for r in records] == list(range(len(records)))
    assert all(r["doc_id"] == "doc-42" for r in records)
    assert all(len(r["text"]) <= 1000 for r in records)
    for prev, nxt in zip(records, records[1:]):           # neighbours share 200 characters
        assert prev["text"][-200:] == nxt["text"][:200]
    rebuilt = records[0]["text"] + "".join(r["text"][200:] for r in records[1:])
    assert rebuilt == DOC                                  # nothing lost, nothing duplicated

def test_empty_document_produces_no_records():
    assert ingest_document("doc-0", "") == []
```

### Running the loops

在 pytest 9.2 上实际运行的结果：

```text
outer loop RED     2 failed                 （ingest_document 还没实现）
inner loop         5 passed                 （chunk_text 的单元测试，来自 TDD 笔记里的会话）
outer loop GREEN   2 passed                 （ingest_document 调用 chunk_text 组装记录）
13 records; last chunk length 400
```

内循环的单元测试负责切分逻辑的各种边界情况（见 [[Test-Driven Development]]）；外循环的验收测试只检查用户关心的结果：不丢内容、能拼回原文、记录格式对。验收测试里第 2 条“拼回原文”是一个性质（property），不需要预先算出 13 个块的内容，见 [[Test Oracle]]。

## Gotchas

- **工具不是重点。** Agile Alliance 指出 ATDD 常和 Fit/FitNesse、Cucumber 等工具绑定，最大的风险是工具妨碍了这项实践的真正目的：开发和产品负责人之间关于需求的对话。
- **不要通过界面测。** ATDD 倾向于为功能测试专门提供接口，Agile Alliance 认为通过真实界面测试效果更差。
- 验收测试不是越多越好：业务规则的各种组合放在单元层更便宜，验收层只放能说明规则的代表性例子，见 [[Test Pyramid]]。
- Kent Beck 在 2003 年的书里提到过 ATDD，但认为不现实；后来随着 Fit/FitNesse 流行才被广泛接受。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Related
- [[Behavior-Driven Development]]
- [[Example Mapping]]
- [[Test-Driven Development]]
- [[End-to-End Test]]

## Sources

- [Agile Alliance — Acceptance Test Driven Development](https://agilealliance.org/glossary/atdd/)
- [Agile Alliance — Three Amigos](https://agilealliance.org/glossary/three-amigos/)
- [Cucumber — Behaviour-Driven Development](https://cucumber.io/docs/bdd/)
- [Dan North — Introducing BDD](https://dannorth.net/blog/introducing-bdd/)
