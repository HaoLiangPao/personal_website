---
title: Agent Memory Types
tags:
  - LLM
  - Agent
type: concept
source: reading
Status: seed
draft: true
---

## Definition

LLM 本身是**无状态**的：两次调用之间不保留任何信息。Agent 要做多步任务、跨会话学习，就需要自己组织记忆。CoALA 框架（*Cognitive Architectures for Language Agents*，Sumers 等，2023）借用认知科学的分类，把 agent 的信息分进几个记忆模块：**短期的工作记忆（working memory）**，以及三种**长期记忆**：情景记忆（episodic）、语义记忆（semantic）、程序记忆（procedural）。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 工作记忆 | Working Memory | 当前决策周期里随时可用的信息：输入、目标、检索到的知识 |
| 情景记忆 | Episodic Memory | 过去的经历：事件、轨迹、做过的事 |
| 语义记忆 | Semantic Memory | 关于世界和自己的事实与知识 |
| 程序记忆 | Procedural Memory | 怎么做事：模型权重里的隐性知识，以及 agent 代码和提示里的显性规则 |
| 短期 / 长期记忆 | Short-term / Long-term Memory | 限于一个对话线程 / 跨线程、跨会话 |
| 命名空间 | Namespace | 长期记忆的分组方式，常含用户或组织 ID |
| 档案 / 集合 | Profile / Collection | 一份持续更新的文档 / 很多条独立的记忆 |

## CoALA's View

```mermaid
flowchart TB
    subgraph LTM["长期记忆"]
        P["程序记忆<br/>LLM 权重 + agent 代码 / 提示"]
        S["语义记忆<br/>事实和知识"]
        E["情景记忆<br/>过去的经历"]
    end
    WM["工作记忆<br/>当前目标、观察、检索结果"]
    WM -->|推理：读写工作记忆| WM
    LTM -->|检索：读入| WM
    WM -->|学习：写入| LTM
    WM <-->|grounding：与外部环境交互| ENV["外部环境<br/>工具、用户、其他 agent"]
```

CoALA 的几个要点：

- **工作记忆**是连接各部分的中枢：每次调用 LLM 时，输入由工作记忆的一部分组装而成，输出再被解析回工作记忆。
- **检索**把长期记忆读进工作记忆；**推理**读写工作记忆；**学习**把信息写进长期记忆。
- **情景记忆**可以是输入输出对、事件流、过去的轨迹；规划时取回来，帮助推理。
- **语义记忆**：检索增强生成（RAG）可以看作从语义记忆里检索；agent 也可以把推理得到的新知识写进去。
- **程序记忆**有两种形式：模型权重里的隐性知识，和 agent 代码里的显性知识。它必须由设计者初始化。论文特别指出：**写入程序记忆（让 agent 改自己的代码或规则）比写入情景或语义记忆风险大得多**，容易引入 bug，或让 agent 偏离设计者的意图。

## Human Memory Analogy

Lilian Weng 的综述把人的记忆和 agent 对应起来：

| 人的记忆 | 对应到 agent |
| --- | --- |
| 感官记忆（几秒钟的感官印象） | 对原始输入学到的 embedding 表示 |
| 短期 / 工作记忆（容量小、时间短） | 上下文里的 in-context learning，受上下文窗口长度限制 |
| 长期记忆：外显（情景、语义）和内隐（程序） | 外部向量存储，查询时通过快速检索访问 |

LangGraph 文档用一张表说明三种长期记忆：

| 类型 | 存什么 | 人的例子 | agent 的例子 |
| --- | --- | --- | --- |
| Semantic | 事实 | 在学校学到的东西 | 关于用户的事实 |
| Episodic | 经历 | 做过的事 | agent 过去的动作 |
| Procedural | 指令 | 本能或运动技能 | agent 的系统提示 |

## Short-term vs Long-term

LangGraph 的区分：

- **短期记忆**限于一个对话线程，作为 agent 状态的一部分管理，例如对话历史。
- **长期记忆**跨线程、跨会话，存在自定义的**命名空间**里，任何线程都可以取回。

## Two Shapes of Semantic Memory

| 形状 | 做法 | 难点 |
| --- | --- | --- |
| Profile（档案） | 一份持续更新的 JSON 文档，记录一个用户、组织或实体的关键信息 | 每次更新要把旧档案交给模型生成新版本或补丁；档案变大后容易出错 |
| Collection（集合） | 很多条范围窄的记忆文档，不断新增 | 模型要能删除或更新已有条目，有的模型倾向于过度新增，有的倾向于过度更新；还要能在集合里搜索；单条记忆不容易表达彼此之间的关系 |

## Examples

### One coding agent, three kinds of memory（示意）

```text
Semantic   "订单服务使用 PostgreSQL 15；测试命令是 make test；代码负责人是 @payments-team"
Episodic   "2025-03-04：给 orders 表加索引时迁移超时，改成 CREATE INDEX CONCURRENTLY 后成功"
Procedural "改数据库结构之前，先写迁移脚本并在 staging 上运行"
```

### Profile vs collection（示意）

```json
{
  "namespace": ["team-a", "orders-service"],
  "key": "profile",
  "value": {
    "language": "Python 3.12",
    "test_command": "make test",
    "deploy": "CI on merge to main, canary 10% for 30 min",
    "owners": ["@payments-team"]
  }
}
```

```json
[
  {"key": "m-101", "value": {"fact": "Migrations must use CREATE INDEX CONCURRENTLY", "source": "incident 2025-03-04"}},
  {"key": "m-102", "value": {"fact": "Staging database is reset every Sunday", "source": "runbook"}}
]
```

### How coding-agent artifacts map to memory types

这是我的对照，不是 CoALA 原文：

| 记忆类型 | 软件项目里的常见载体 |
| --- | --- |
| Semantic | 架构文档、[[Architecture Decision Record]]、规格、API 文档、RAG 检索的文档库 |
| Episodic | 过去的事故复盘、PR 讨论、会话记录、agent 的运行轨迹 |
| Procedural | 项目说明文件（如 AGENTS.md）、skill、提示模板、工作流定义 |

## Gotchas

- “语义记忆”是心理学术语，指存储事实和知识；“语义搜索”是用 embedding 按含义检索的技术。LangGraph 文档特别提醒二者不同。
- 让 agent 自己修改程序记忆（例如改自己的规则文件）风险最高，应该有人审查，见 [[Agent Instruction Files]]。
- 记忆不是越多越好，取回时仍受上下文限制，见 [[Agent Memory Lifecycle]]。

## Connections

### Part of
- [[Memory and Context/index|Memory and Context]]

### Related
- [[Agent Memory Lifecycle]]
- [[Virtual Context Management]]
- [[Embedding]]
- [[Vector Database]]

## Sources

- [Sumers et al. — Cognitive Architectures for Language Agents (CoALA)](https://arxiv.org/abs/2309.02427)
- [LangChain — Memory overview (LangGraph)](https://docs.langchain.com/oss/python/concepts/memory)
- [Lilian Weng — LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)
