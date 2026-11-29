---
title: EARS
tags:
  - CS
  - Software Engineering
type: concept
source: reading
Status: seed
draft: true
---

## Definition

EARS（Easy Approach to Requirements Syntax，简易需求语法）是一种**轻度约束**文字需求的写法：用少量关键字标出需求的各个子句，子句总是按固定顺序出现。它由 Alistair Mavin 和 Rolls-Royce 的同事在分析喷气发动机控制系统的适航法规时提出，2009 年首次发表。

EARS 官方说明里列出的使用者包括 Airbus、Bosch、Dyson、Honeywell、Intel、NASA、Rolls-Royce、Siemens。AI 编程工具 Kiro 的 `requirements.md` 也用 EARS 写需求。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 简易需求语法 | EARS（Easy Approach to Requirements Syntax） | 用固定子句顺序写需求的方法 |
| 前置条件 | Precondition（While） | 需求生效的状态 |
| 触发事件 | Trigger（When） | 引起响应的事件 |
| 系统名 | System Name | 承担需求的系统 |
| 系统响应 | System Response（shall） | 系统必须做的事 |
| 可选特性 | Optional Feature（Where） | 只在带有某特性的产品里成立 |
| 非期望行为 | Unwanted Behaviour（If / Then） | 对不希望发生的情况的响应 |

## Generic Syntax

```mermaid
flowchart LR
    W["While 前置条件<br/>零个或多个"] --> E["when 触发事件<br/>零个或一个"]
    E --> S["the 系统名<br/>恰好一个"]
    S --> R["shall 系统响应<br/>一个或多个"]
```

规则：一条需求有零个或多个前置条件、零个或一个触发、一个系统名、一个或多个系统响应。

## Allowed Values

| 模式 | 关键字 | 模板 | 官方例子 |
| --- | --- | --- | --- |
| Ubiquitous（始终成立） | 无 | The `<system name>` shall `<system response>` | The mobile phone shall have a mass of less than XX grams. |
| State driven（状态驱动） | While | While `<precondition(s)>`, the `<system name>` shall `<system response>` | While there is no card in the ATM, the ATM shall display “insert card to begin”. |
| Event driven（事件驱动） | When | When `<trigger>`, the `<system name>` shall `<system response>` | When “mute” is selected, the laptop shall suppress all audio output. |
| Optional feature（可选特性） | Where | Where `<feature is included>`, the `<system name>` shall `<system response>` | Where the car has a sunroof, the car shall have a sunroof control panel on the driver door. |
| Unwanted behaviour（非期望行为） | If, Then | If `<trigger>`, then the `<system name>` shall `<system response>` | If an invalid credit card number is entered, then the website shall display “please re-enter credit card details”. |
| Complex（组合） | 多个 | While `<precondition(s)>`, When `<trigger>`, the `<system name>` shall `<system response>` | While the aircraft is on ground, when reverse thrust is commanded, the engine control system shall enable reverse thrust. |

## Examples

### Rewriting vague requirements（示意）

```text
模糊：系统要能处理大文件。
EARS：If a file larger than 50 MB is uploaded, then the ingestion service shall reject it
      with the error code FILE_TOO_LARGE.

模糊：同步要及时。
EARS：When a document is deleted in SharePoint, the sync service shall remove it from
      the search index within 15 minutes.

模糊：维护期间不要丢数据。
EARS：While the search index is in maintenance mode, the ingestion service shall queue
      new documents instead of writing them to the index.
```

数字（50 MB、15 分钟）是示意值；把模糊的“大”“及时”换成可检查的数字，正是 EARS 想解决的问题。

### Kiro's form

Kiro 文档里的 EARS 形式：

```text
WHEN [condition/event]
THE SYSTEM SHALL [expected behavior]

WHEN a user submits a form with invalid data
THE SYSTEM SHALL display validation errors next to the relevant fields
```

### From EARS to a test

EARS 的子句和 Given-When-Then 几乎一一对应（这是我的对照，不是 EARS 官方内容）：

```text
While <precondition>   →  Given <precondition>
When <trigger>         →  When <trigger>
the system shall <x>   →  Then <x>
```

所以一条写好的 EARS 需求，通常可以直接变成一个 [[Behavior-Driven Development]] 场景或一条验收测试。

## Gotchas

- EARS 解决的是**写法**的歧义，不保证需求本身正确或完整；需求是否对，仍要靠 [[Example Mapping]] 这样的对话。
- 每条需求只写一个系统名；一句话里出现两个“shall”主体，通常应该拆成两条。
- 用“shall”写的是必须满足的要求；“should”“may”之类的软性词会让测试无法判断。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Used by
- [[Spec-Driven Development]]

### Related
- [[Behavior-Driven Development]]
- [[Acceptance Test-Driven Development]]

## Sources

- [Alistair Mavin — EARS: The Easy Approach to Requirements Syntax](https://alistairmavin.com/ears/)
- [Kiro — Feature Specs](https://kiro.dev/docs/specs/feature-specs/)
