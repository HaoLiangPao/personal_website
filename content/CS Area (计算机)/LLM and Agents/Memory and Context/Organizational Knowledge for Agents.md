---
title: Organizational Knowledge for Agents
tags:
  - LLM
  - Agent
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Organizational Knowledge for Agents（面向 agent 的组织知识）指：把公司特有的知识，包括流程、产品、系统、决定、负责人，**准确、及时地**提供给 AI agent。DORA 能力目录里两项 AI 能力的描述正好说明了它的价值：把 AI 连到内部文档和代码库，能让它**从通用助手变成专门的专家**（AI-accessible internal data）；高质量、易获取、统一的内部数据会显著放大 AI 的收益（Healthy data ecosystems）。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 事实来源系统 | System of Record | 某类信息的权威系统，如 Jira 之于工单 |
| 检索增强生成 | RAG（Retrieval-Augmented Generation） | 先检索文档，再让模型参考它生成 |
| 模型上下文协议 | MCP（Model Context Protocol） | 把工具和数据源接给 AI 应用的开放协议 |
| MCP 主机 / 客户端 / 服务器 | MCP Host / Client / Server | AI 应用 / 维持一个连接的组件 / 提供上下文的程序 |
| 工具 / 资源 / 提示 | Tools / Resources / Prompts | MCP 的三种核心原语 |
| AI 可访问的内部数据 | AI-accessible Internal Data | DORA 的一项 AI 能力 |

## Knowledge Types and Mechanisms

不同的知识变化速度不同，适合的接入方式也不同（这张表是综合整理）：

| 知识 | 例子 | 接入方式 |
| --- | --- | --- |
| 稳定的工作约定 | 构建、测试命令；代码风格 | [[Agent Instruction Files]]，始终加载 |
| 产品意图和领域 | 产品给谁用、核心概念 | 产品说明文档（如 Kiro 的 `product.md`）、[[Spec-Driven Development]] 的规格 |
| 决定和理由 | 为什么选这个数据库 | [[Architecture Decision Record]] |
| 架构 | 有哪些服务、怎么通信 | [[C4 Model]] 图和结构说明 |
| 大量文档 | wiki、手册、过去的设计文档 | RAG：embedding + 向量检索，见 [[RAG/index\|RAG]] |
| 实时状态 | 工单、事故、CI 结果、仪表盘 | 通过工具实时查询，例如 MCP 服务器 |
| 经验 | 过去的事故复盘、PR 讨论 | 可检索的历史，相当于情景记忆，见 [[Agent Memory Types]] |

```mermaid
flowchart LR
    subgraph Src["公司知识"]
        A[说明文件 / 规范]
        B[规格 / ADR / 架构图]
        C[wiki / 手册]
        D["Jira / CI / 监控"]
    end
    A -->|始终加载| CTX[agent 的上下文]
    B -->|按任务读取| CTX
    C -->|RAG 检索| CTX
    D -->|"MCP 工具，用时查询"| CTX
```

## MCP in One Picture

MCP 采用客户端-服务器架构：**MCP 主机**（一个 AI 应用）为每个 **MCP 服务器**创建一个 **MCP 客户端**，每个客户端维持与对应服务器的专用连接。服务器可以在本地运行（通常用 STDIO 传输，只服务一个客户端），也可以远程运行（通常用 Streamable HTTP，服务很多客户端）。

```mermaid
flowchart LR
    H["MCP Host<br/>AI 应用"] --> C1[MCP Client 1] --> S1["MCP Server：工单系统<br/>远程"]
    H --> C2[MCP Client 2] --> S2["MCP Server：本地文件<br/>STDIO"]
    H --> C3[MCP Client 3] --> S3["MCP Server：数据库"]
```

协议分两层：**数据层**基于 JSON-RPC 2.0，定义消息结构和核心原语；**传输层**负责连接、消息分帧和授权。三种核心原语：

| 原语 | 是什么 | 例子 |
| --- | --- | --- |
| Tools | AI 应用可以调用、执行动作的函数 | 文件操作、API 调用、数据库查询 |
| Resources | 提供上下文信息的数据源 | 文件内容、数据库记录、API 响应 |
| Prompts | 帮助组织与模型交互的可复用模板 | 系统提示、few-shot 例子 |

每种原语都有发现方法（`*/list`），以及读取（`resources/read`、`prompts/get`）或执行（`tools/call`）的方法。MCP 文档的例子：一个关于数据库的 MCP 服务器，可以提供查询数据库的**工具**、包含数据库 schema 的**资源**，以及带有使用这些工具的 few-shot 例子的**提示**。

## Examples

### A team knowledge map（示意）

```text
问题                              去哪里找                         agent 怎样接入
怎么跑测试？                        AGENTS.md                         始终加载
为什么用 OpenSearch？               docs/decisions/0005-*.md          按需读取
导入管道有哪些组件？                docs/architecture/containers.md   按需读取
这个错误以前出现过吗？              事故复盘 wiki                      RAG 检索
PROJ-123 的验收标准是什么？         Jira                              MCP 工具，实时查询
main 分支现在是绿的吗？             CI 系统                           MCP 工具，实时查询
这个目录归谁管？                    CODEOWNERS                        按需读取
```

### Discovering tools over MCP

客户端发出 `tools/list` 请求，服务器返回工具列表，每个工具有名称、描述和输入的 JSON Schema（节选自 MCP 架构文档，协议版本 2026-07-28）：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "name": "calculator_arithmetic",
        "title": "Calculator",
        "description": "Perform mathematical calculations including basic arithmetic, trigonometric functions, and algebraic operations",
        "inputSchema": {
          "type": "object",
          "properties": {
            "expression": { "type": "string", "description": "Mathematical expression to evaluate (e.g., '2 + 3 * 4', 'sin(30)', 'sqrt(16)')" }
          },
          "required": ["expression"]
        }
      }
    ],
    "ttlMs": 300000
  }
}
```

## Gotchas

- **复制的知识会过时，查询的知识是新的。** 能实时查询的状态（工单、CI、监控）不要复制进说明文件或记忆，见 [[Memory Freshness]]。
- **工具也占上下文。** 一次性接入很多 MCP 服务器，所有工具的定义都要进入上下文，见 [[Context Rot]]。
- **权限跟着用户走。** agent 能读到的内部数据，应该不超过使用它的人能读到的范围。
- DORA 2023 年的研究发现，高质量的文档会放大技术能力的作用；文档本身的质量，是 agent 知识质量的上限。

## Connections

### Part of
- [[Memory and Context/index|Memory and Context]]

### Related
- [[Agent Instruction Files]]
- [[Memory Freshness]]
- [[DORA Capabilities]]
- [[Architecture Decision Record]]
- [[Embedding]]

## Sources

- [DORA — Capability catalog](https://dora.dev/capabilities/)
- [DORA — Research program](https://dora.dev/research/)
- [Model Context Protocol — Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)
- [Anthropic — Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Kiro — Steering](https://kiro.dev/docs/steering/)
