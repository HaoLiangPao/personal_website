---
title: Long-Horizon Context Management
tags:
  - LLM
  - Agent
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Long-Horizon Context Management（长任务的上下文管理）处理这样的任务：agent 要连续工作几十分钟到几小时，动作序列的 token 总量**超过一个上下文窗口**，例如大型代码库迁移或综合性的研究项目。Anthropic 介绍了三种直接应对上下文污染的技术：**压缩（compaction）**、**结构化笔记（structured note-taking）**和**子 agent 架构（sub-agent architectures）**。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 压缩 | Compaction | 接近上限时总结对话，用摘要开始新的上下文 |
| 工具结果清理 | Tool Result Clearing | 删除历史里旧的工具调用原始结果，最轻量的压缩 |
| 结构化笔记 | Structured Note-taking | agent 把笔记写到上下文之外，之后再读回来 |
| 智能体记忆 | Agentic Memory | Anthropic 对结构化笔记的另一种叫法 |
| 子 agent | Sub-agent | 用干净的上下文处理一个专门任务，只返回精简总结 |

## Three Techniques

```mermaid
flowchart TB
    subgraph C["Compaction 压缩"]
        C1["上下文快满"] --> C2["总结：保留架构决定、未解决的 bug、实现细节<br/>丢掉冗余的工具输出"] --> C3["新上下文 = 摘要 + 最近访问的文件"]
    end
    subgraph N["Structured note-taking 结构化笔记"]
        N1["工作中定期写笔记<br/>NOTES.md、待办清单"] --> N2[("上下文之外的存储")] --> N3["之后读回来，接着做"]
    end
    subgraph S["Sub-agents 子 agent"]
        S1["主 agent：高层计划"] --> S2["子 agent：干净上下文<br/>可能用掉数万 token 深入探索"]
        S2 --> S3["只返回精简总结<br/>通常 1,000-2,000 token"] --> S1
    end
```

| 技术 | 做法 | 什么时候最合适（Anthropic） |
| --- | --- | --- |
| Compaction | 把接近上限的对话总结后，用摘要开启新的上下文窗口 | 需要大量来回对话、保持对话连贯的任务 |
| Structured note-taking | agent 定期把笔记写到上下文之外，之后取回 | 有明确里程碑的迭代式开发 |
| Sub-agents | 专门的子 agent 用干净的上下文做深入的技术工作，主 agent 负责综合 | 复杂的研究和分析，并行探索有回报 |

压缩的要点：先**最大化召回**，确保所有相关信息都被保留，再迭代提高精确度、去掉多余内容。最安全、最轻量的一种是**工具结果清理**：一个工具在很早以前被调用过，agent 不需要再看到它的原始结果。

Anthropic 的例子：Claude 玩宝可梦时，在数千步里维护精确的记录，比如“过去 1,234 步一直在 1 号道路训练，皮卡丘已经升了 8 级，目标是 10 级”；上下文重置后读自己的笔记继续，能完成多小时的训练和探索。

## Examples

### A progress note file（示意）

```markdown
# NOTES.md — migration of billing service to the new queue

## Done
- [x] Producer writes to the new queue behind a feature flag (PR #412)
- [x] Consumer is idempotent on message_id (test: tests/consumer/test_dedup.py)

## In progress
- [ ] Backfill of 2024 invoices: stopped at invoice_id 81,200 (script: scripts/backfill.py)

## Decisions
- Keep the old queue for 2 weeks after cutover (ADR 14)

## Open questions
- Does finance need the old CSV export? Asked on 2025-03-04, no answer yet.
```

### What a compaction summary should keep

本笔记所在的这套笔记，就是在一次很长的整理会话里写的：会话超出上下文后被压缩成摘要，再从摘要继续。摘要保留的内容大致是：

```text
- 用户的长期偏好（双语术语表、要配图、要有来源、新笔记默认 draft）
- 已完成的工作和改过的文件路径
- 待办和下一步
- 出过的错误和修复方法
- 关键的验证命令
```

被丢掉的是：每一次工具调用的原始输出。

## Gotchas

- **压缩过头会丢掉微妙但关键的信息**，而这些信息的重要性往往要到后面才显现。
- 笔记也会过时：笔记里写“测试命令是 X”，而 X 已经被改名，就成了错误的记忆，见 [[Memory Freshness]]。
- 子 agent 的总结是有损的；需要细节时，让子 agent 把细节写进文件，主 agent 再按需读取。

## Connections

### Part of
- [[Memory and Context/index|Memory and Context]]

### Related
- [[Context Rot]]
- [[Virtual Context Management]]
- [[Agent Memory Lifecycle]]

## Sources

- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
