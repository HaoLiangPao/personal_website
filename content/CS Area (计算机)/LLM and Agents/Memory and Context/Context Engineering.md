---
title: Context Engineering
tags:
  - LLM
  - Agent
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Context Engineering（上下文工程）是**在模型推理时，挑选和维护最合适的一组 token** 的一套策略，包括提示词之外所有可能进入上下文的信息。Anthropic 把它看作提示工程（prompt engineering）的自然延伸：提示工程关心怎样写好指令，尤其是系统提示；上下文工程关心整个上下文的状态，包括系统指令、工具、MCP、外部数据和对话历史。

区别在于时机：写提示是一次性的任务，而 agent 在循环里运行，会不断产生新的信息，所以**每一步决定传给模型什么，都是一次新的上下文工程**。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 上下文工程 | Context Engineering | 每一步挑选进入上下文的信息 |
| 提示工程 | Prompt Engineering | 写好、组织好给模型的指令 |
| 注意力预算 | Attention Budget | 模型处理上下文的有限“注意力” |
| 合适的高度 | Right Altitude | 系统提示既不僵硬也不空泛 |
| 即时检索 | Just-in-time Retrieval | 只保存轻量标识，用到时再用工具加载内容 |
| 推理前检索 | Pre-inference Retrieval | 推理之前就把可能相关的内容检索进来，如基于 embedding 的检索 |
| 渐进披露 | Progressive Disclosure | 一步步探索，逐层发现需要的上下文 |

## Guiding Principle

Anthropic 的总结：**找到最小的一组高信号 token，让期望结果出现的可能性最大。** 原因是上下文是有限资源，而且有边际收益递减，见 [[Context Rot]]。

```mermaid
flowchart LR
    PE["Prompt engineering<br/>写好一份系统提示"] --> CE["Context engineering<br/>每一步重新挑选：<br/>系统提示、工具、例子、<br/>检索结果、历史消息"]
    CE --> GOAL["目标：最小的高信号 token 集合"]
```

## Anatomy of Effective Context

| 组成部分 | Anthropic 的建议 |
| --- | --- |
| 系统提示 | 语言清晰直接，处在“合适的高度”；用 XML 标签或 Markdown 标题分节；写**完整描述期望行为所需的最少信息**（最少不等于最短）；先用最小提示测试，再根据失败补充 |
| 工具 | 像设计良好的代码里的函数：自包含、对错误健壮、用途清楚；功能尽量不重叠；参数描述明确；返回节省 token 的信息。如果人类工程师都说不清某个场景该用哪个工具，agent 也做不到 |
| 例子 | 继续推荐 few-shot；但不要把一长串边界情况塞进提示，而是挑选**多样、典型**的例子 |
| 对话历史 | 随任务增长，需要压缩或清理，见 [[Long-Horizon Context Management]] |

“合适的高度”介于两种失败之间：

```mermaid
flowchart LR
    A["太僵硬<br/>在提示里硬编码复杂的 if-else 逻辑<br/>脆弱、难维护"] --- M["合适的高度<br/>具体到能指导行为<br/>又灵活到给模型启发"] --- B["太空泛<br/>只有高层指导<br/>或错误地假设对方知道背景"]
```

## Retrieval Strategies

| 策略 | 做法 | 取舍 |
| --- | --- | --- |
| 推理前检索 | 预先用 embedding 等方式检索相关内容放进上下文 | 快；但索引可能过时 |
| 即时检索 | 只保存文件路径、查询、链接等轻量标识，需要时用工具加载 | 上下文更干净，能读到最新内容；但探索比读预先算好的数据慢，需要好的工具和启发式，否则会浪费上下文、走死路 |
| 混合 | 一部分预先放入，其余让 agent 自己探索 | Anthropic 的编程工具就是这样：说明文件一开始直接放进上下文，文件内容用 glob、grep 这类工具即时读取，避开了过时索引的问题 |

即时检索还有一个好处：**元数据本身就是信号**。同样叫 `test_utils.py`，放在 `tests/` 下和放在 `src/core_logic/` 下意义不同；文件夹层次、命名规范、时间戳都能帮助 agent 判断该怎样使用一个信息，并逐层建立理解（渐进披露）。

## Examples

### Curated vs dumped context（示意）

```text
任务：给订单 API 增加“按状态过滤”

塞满的上下文                              挑选过的上下文
- 整个代码库拼成一个大文件                 - 项目说明文件：构建和测试命令、代码约定
- 400 条从各处收集来的规则                 - 这个任务的规格：验收标准 3 条
- 最近 3 个月的所有 PR 描述                - 路径：src/orders/api.py、tests/orders/
- 所有 MCP 服务器的全部工具               - 相关 ADR 的链接：ADR 12 分页方式
                                           - 只启用需要的工具：读写文件、跑测试
```

右边的上下文更小，但每一项都和任务直接相关；agent 需要更多信息时，可以按路径或链接自己去读。

## Gotchas

- **更多上下文不等于更好**，见 [[Context Rot]]。
- 推理前建好的索引会过时；需要最新状态的信息（代码、工单）更适合即时读取，见 [[Memory Freshness]]。
- 工具太多本身就占上下文，而且让 agent 难以选择；精简到最小可用的工具集。

## Connections

### Part of
- [[Memory and Context/index|Memory and Context]]

### Related
- [[Context Rot]]
- [[Long-Horizon Context Management]]
- [[Prompt Engineering]]
- [[Organizational Knowledge for Agents]]

## Sources

- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Anthropic — Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Anthropic — Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
