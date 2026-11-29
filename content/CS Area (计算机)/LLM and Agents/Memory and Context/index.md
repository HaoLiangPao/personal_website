---
title: Memory and Context
tags:
  - LLM
  - Agent
type: concept
source: reading
Status: seed
draft: true
---

AI agent 对公司流程、产品和代码了解得越深、越准、越新，写代码的效率和能达到的上限就越高。这组笔记讲**通用的概念**：模型一次能看到什么（上下文），跨会话能记住什么（记忆），以及怎样让这些知识保持正确。

## General Concepts First, Products Later

| | 通用概念（这组笔记） | 具体产品（以后单独写） |
| --- | --- | --- |
| 回答的问题 | 有哪几种记忆？怎样写入、读取、保持新鲜？上下文为什么会“变差”？ | 某个工具把说明文件放在哪、何时加载、大小上限、用什么命令 |
| 变化速度 | 慢，来自论文和多个工具的共同做法 | 快，随版本更新 |
| 类比 | “数据库索引”这个概念 | PostgreSQL 的 `CREATE INDEX` 语法 |

具体产品（Claude Code、Codex、Kiro 等）在这组笔记里只作为例子出现，等通用概念稳定后，再分别写成细化的笔记。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 上下文窗口 | Context Window | 模型一次推理能看到的全部 token |
| 上下文工程 | Context Engineering | 决定每一步把哪些信息放进上下文 |
| 记忆 | Memory | 跨步骤、跨会话保存并能取回的信息 |
| 增强型 LLM | Augmented LLM | 加上检索、工具和记忆的 LLM |
| 检索 | Retrieval | 把外部信息读进上下文 |
| 新鲜度 | Freshness | 记忆是否仍与事实来源一致 |

## The Big Picture

Anthropic 把 agent 系统的基本构件称为**增强型 LLM**：一个加上了**检索、工具和记忆**的 LLM，模型自己生成搜索查询、选择工具、决定保留什么信息。

```mermaid
flowchart LR
    subgraph CW["上下文窗口（每一步重新组装）"]
        SP[系统提示 / 说明文件]
        TK[当前任务 / 规格]
        RT[检索到的文档]
        TR[工具调用结果]
        MH[对话历史 / 摘要]
    end
    CW --> LLM((LLM))
    LLM -->|调用| Tools["工具<br/>文件、搜索、Jira、CI……"]
    Tools --> TR
    LLM -->|写入| MEM[("长期记忆<br/>事实、经历、规则")]
    MEM -->|读取| CW
    DOCS[("文档库 / 向量索引")] -->|检索| RT
    FILES["说明文件<br/>AGENTS.md 等"] --> SP
```

## Notes in This Area

| 主题 | 笔记 |
| --- | --- |
| 怎样挑选放进上下文的信息 | [[Context Engineering]] |
| 为什么上下文越长效果越差 | [[Context Rot]] |
| 任务超过一个上下文窗口怎么办 | [[Long-Horizon Context Management]]、[[Virtual Context Management]] |
| 记忆有哪几种 | [[Agent Memory Types]] |
| 记忆怎样写入、存储、取回、遗忘 | [[Agent Memory Lifecycle]] |
| 怎样让记忆保持正确 | [[Memory Freshness]] |
| 项目里的说明文件 | [[Agent Instruction Files]] |
| 公司知识怎样接给 agent | [[Organizational Knowledge for Agents]] |
| 怎样确认 agent 做对了 | [[Agent Verification Loop]] |

## Reading Order

1. [[Context Engineering]] → [[Context Rot]]：先理解上下文是稀缺资源。
2. [[Agent Memory Types]] → [[Agent Memory Lifecycle]] → [[Memory Freshness]]：记忆的种类、流程和维护。
3. [[Long-Horizon Context Management]] → [[Virtual Context Management]]：长任务。
4. [[Agent Instruction Files]] → [[Organizational Knowledge for Agents]]：落到项目和公司。
5. [[Agent Verification Loop]]：最后用验证闭环。

## Connections

- [[RAG/index|RAG]]：把大量文档变成可检索的知识。
- [[Development Process/index|Development Process]]：规格、ADR、架构图是 agent 的重要知识来源。
- [[Testing/index|Software Testing]]：测试是 agent 判断对错的主要依据。

## Sources

- [Anthropic — Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
