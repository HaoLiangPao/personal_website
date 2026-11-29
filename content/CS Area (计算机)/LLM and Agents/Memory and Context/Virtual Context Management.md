---
title: Virtual Context Management
tags:
  - LLM
  - Agent
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Virtual Context Management（虚拟上下文管理）是 MemGPT 论文（Packer 等，2023）提出的技术，借鉴操作系统的分层内存：操作系统通过在快的内存和慢的磁盘之间搬运数据，让程序“看起来”有比物理内存更多的内存；MemGPT 让 **LLM 自己通过函数调用，在有限的上下文和外部存储之间搬运信息**，从而“看起来”有比上下文窗口更长的上下文。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 主上下文 | Main Context | 提示 token，类比内存（RAM） |
| 外部上下文 | External Context | 上下文窗口之外的信息，类比磁盘 |
| 工作上下文 | Working Context | 主上下文里固定大小、可读写的一块，存关键事实 |
| 先进先出队列 | FIFO Queue | 滚动的消息历史 |
| 回忆存储 | Recall Storage | 保存所有消息的数据库 |
| 档案存储 | Archival Storage | 保存任意长度文本的读写数据库 |
| 内存压力警告 | Memory Pressure Warning | 上下文接近上限时提示 agent 保存重要信息 |
| 递归摘要 | Recursive Summary | 被移出的消息累计形成的摘要 |

## Architecture

```mermaid
flowchart TB
    subgraph Main["主上下文（提示 token，类比内存）"]
        SI["系统指令<br/>只读：控制流程、各层记忆的用法、函数说明"]
        WC["工作上下文<br/>读写，只能通过函数修改<br/>用户的关键事实、偏好"]
        FQ["FIFO 队列<br/>滚动的消息历史<br/>第一条是被移出消息的递归摘要"]
    end
    subgraph External["外部上下文（类比磁盘）"]
        RS[("Recall storage<br/>全部消息")]
        AS[("Archival storage<br/>任意长度的文本")]
    end
    QM["队列管理器"] --> FQ
    QM --> RS
    LLM((LLM)) --> FE["函数执行器<br/>解析输出里的函数调用"]
    FE -->|写入 / 搜索| AS
    FE -->|搜索| RS
    FE -->|编辑| WC
    Main --> LLM
```

## How Eviction Works

论文描述的流程：

1. 新消息到来，队列管理器把它追加到 FIFO 队列，拼接提示 token，触发推理，并把输入和输出都写进 recall storage。
2. 提示 token 超过**警告阈值**（例如上下文窗口的 70%）时，插入一条“内存压力”系统消息，提醒 LLM 用函数把队列里的重要信息存进工作上下文或 archival storage。
3. 超过**清空阈值**（例如 100%）时，队列管理器移出一部分消息（例如上下文窗口的 50%），并用已有的递归摘要和被移出的消息生成新的递归摘要。被移出的消息不再在上下文里，但永久保存在 recall storage，可以用函数检索。
4. LLM 可以在输出里请求“心跳”（`request heartbeat=true`），立即进行下一次推理，把多个函数调用串起来，做多步检索。

## Examples

### A memory-pressure sequence（示意）

```text
[system]   Memory pressure: 72% of context used. Save anything important.
[assistant] working_context_append("User prefers answers in Chinese with English terms.")
[assistant] archival_memory_insert("Project uses SQS FIFO between ingest and worker; decided 2025-03-04.")
[system]   Queue flushed: 40 messages evicted. Recursive summary updated.
[user]     What did we decide about the queue last month?
[assistant] archival_memory_search("queue decision")  →  "Project uses SQS FIFO between ingest and worker; decided 2025-03-04."
```

函数名是示意，表达的是论文里的三类操作：编辑工作上下文、写入和搜索档案存储、搜索回忆存储。

## Compared with Other Techniques

| | 压缩（Compaction） | 结构化笔记 | 虚拟上下文管理 |
| --- | --- | --- | --- |
| 谁决定保留什么 | 总结步骤 | agent 自己写笔记 | agent 用函数主动搬运，系统在压力下提醒 |
| 旧内容去哪了 | 被摘要替代 | 笔记文件 | recall storage 永久保存，可检索 |
| 主要来源 | Anthropic 的上下文工程文章 | 同左 | MemGPT 论文 |

见 [[Long-Horizon Context Management]]。

## Gotchas

- 记忆管理完全由 LLM 自己决定，它可能存错、漏存，或把不重要的信息挤进工作上下文。
- 论文强调**让模型知道上下文的限制**是自我编辑机制能工作的关键，所以提示里要有 token 使用情况的警告，检索也要分页，避免一次检索就把上下文塞满。
- 递归摘要每压缩一次就丢一次细节；需要原文时要去 recall storage 检索。

## Connections

### Part of
- [[Memory and Context/index|Memory and Context]]

### Related
- [[Long-Horizon Context Management]]
- [[Agent Memory Types]]
- [[Context Rot]]

## Sources

- [Packer et al. — MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)
