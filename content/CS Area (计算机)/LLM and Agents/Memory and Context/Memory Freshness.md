---
title: Memory Freshness
tags:
  - LLM
  - Agent
type: concept
source: reading
Status: seed
draft: true
---

> [!note] 这是综合稿
> “记忆新鲜度”不是某篇文献里的固定术语。下面的原则来自几个来源的共同做法：Anthropic 的上下文工程文章、CoALA、LangGraph、*Generative Agents*、AGENTS.md、Kiro 的 steering 文档、MCP 规范，以及 Claude Code 的记忆文档。每条都标出了来源。

## Definition

Memory Freshness（记忆新鲜度）指：**agent 记住的东西是否仍然和事实来源一致**。过时的记忆比没有记忆更危险，因为 agent 会很有把握地照着错的信息做事，例如运行一个已经被改名的测试命令、按旧的部署流程操作，或者把工单发给已经解散的团队。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 事实来源 | Source of Truth | 一条信息最权威、最新的出处，如代码、配置、工单系统 |
| 过时 | Stale | 记忆和事实来源不再一致 |
| 来源记录 | Provenance | 记忆从哪来、什么时候、依据什么 |
| 指纹 | Fingerprint / Digest | 来源内容的哈希，用来判断它是否变过 |
| 存活时间 | TTL（Time to Live） | 一条缓存信息多久后视为过期 |
| 作用域优先 | Scope Precedence | 冲突时更具体的范围优先 |

## Where Staleness Comes From

| 来源 | 例子 |
| --- | --- |
| 代码变化 | Makefile 里的 `test` 目标改名为 `check` |
| 流程变化 | 换了新的 DevOps 团队，部署工具和配置方式都变了 |
| 组织变化 | 仓库迁移到新组织，团队名、代码负责人变了 |
| 文档漂移 | 规格和代码不再一致，见 [[Spec-Driven Development]] |
| 缓存 | 工具列表、检索索引是某个时间点的快照 |

## Six Practices

```mermaid
flowchart TD
    Q[agent 想用一条记忆] --> D{"能从事实来源<br/>直接读到吗？"}
    D -->|能| JIT["即时读取，不依赖记忆"]
    D -->|不能| P{"有来源记录吗？"}
    P -->|没有| H["当作线索，<br/>行动前先核实"]
    P -->|有| F{"来源变了吗？<br/>或超过 TTL？"}
    F -->|没变| USE[使用]
    F -->|变了| RE["标记过时：<br/>重新核实、更新或删除"]
```

1. **能读就别记。** Anthropic 介绍的编程工具用 glob、grep 即时读取文件，避开了过时索引的问题。Claude Code 的自动记忆也明确**不保存能从代码库推导出来的东西**，比如架构、文件路径。代码、配置、工单状态这类会变的信息，优先在用的时候去读。Kiro 的 steering 文件也支持用 `#[[file:<relative_file_name>]]` 引用工作区里的实时文件，文档的说法是用它让 steering 保持最新：说明文件里放“去哪里看”，而不是复制一份内容。
2. **记下来源。** 写入时保存出处、时间，最好再加一个来源内容的指纹。*Generative Agents* 的反思会带上所依据记忆的指针，也是同样的思路。
3. **设置过期时间。** MCP 协议（2026-07-28 版本）的工具列表响应里带有 `ttlMs` 字段，告诉客户端这份列表可以缓存多久。
4. **冲突时更具体的范围优先，并且要定期清理矛盾。** AGENTS.md 的约定是 agent 读目录树里**最近的**那个文件；Kiro 在全局和工作区的 steering 冲突时优先工作区。Claude Code 的文档提醒：两条指令互相矛盾时，模型可能随便选一条，所以要定期检查并删除过时或冲突的指令。
5. **留出更新和删除的路径。** CoALA 指出删除和修改记忆研究得很少；LangGraph 提到集合式记忆要求模型会删改已有条目。没有删除路径的记忆只会越积越多、越来越旧。
6. **行动前核实。** 把记忆当作假设而不是事实：例如在运行测试命令之前，先确认它存在。见 [[Agent Verification Loop]]。

## Examples

### Detecting a stale memory

接 [[Agent Memory Lifecycle]] 里的玩具记忆库：写入“测试命令是 make test”时，同时记下 `repo/Makefile` 的指纹；之后有人把 `test` 目标改成了 `check`。实际运行结果：

```python
print("stale before change:", store.stale())
open("repo/Makefile", "w").write("check:\n\tpytest -q\n")   # someone renames the target
print("stale after change: ", store.stale())
```

```text
stale before change: []
stale after change:  ['test-command']
```

### A memory entry with provenance（示意）

```yaml
key: test-command
fact: "Run the tests with: make test"
source: repo/Makefile
source_digest: 3f9a1c0b7e21
written_at: 2025-03-04T10:12:00Z
written_by: agent (verified by running the command once)
expires_after: 30d
```

### An MCP tool list with a TTL

MCP 架构文档里 `tools/list` 响应的节选（协议版本 2026-07-28）：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "complete",
    "tools": [
      {
        "name": "weather_current",
        "title": "Weather Information",
        "description": "Get current weather information for any location worldwide",
        "inputSchema": {
          "type": "object",
          "properties": { "location": { "type": "string" } },
          "required": ["location"]
        }
      }
    ],
    "ttlMs": 300000,
    "cacheScope": "public"
  }
}
```

`ttlMs: 300000` 表示这份列表可以缓存 5 分钟。

## Allowed Values

| 信息类型 | 建议的做法 |
| --- | --- |
| 代码、配置、命令 | 即时读取；记忆里只存“去哪里找” |
| 工单、事故、CI 状态 | 通过工具实时查询 |
| 架构决定的理由 | 存在 [[Architecture Decision Record]] 里，有版本和状态 |
| 个人或团队偏好 | 可以记忆，但要能被纠正和删除 |
| 从经历推断的结论 | 记下依据，定期复核 |

## Gotchas

- 过时的说明文件常常不会报错，只会让 agent“自信地做错”。
- 记忆的修改要可审计：谁在什么时候根据什么改了它。
- 给 agent 写入长期规则（程序记忆）的权限要谨慎，CoALA 认为这比写入事实和经历风险更大，见 [[Agent Memory Types]]。

## Connections

### Part of
- [[Memory and Context/index|Memory and Context]]

### Related
- [[Agent Memory Lifecycle]]
- [[Agent Instruction Files]]
- [[Organizational Knowledge for Agents]]
- [[Cache Invalidation]]

## Sources

- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Claude Code — Memory](https://docs.claude.com/en/docs/claude-code/memory)
- [AGENTS.md](https://agents.md/)
- [Kiro — Steering](https://kiro.dev/docs/steering/)
- [Model Context Protocol — Architecture](https://modelcontextprotocol.io/docs/learn/architecture)
- [Sumers et al. — CoALA](https://arxiv.org/abs/2309.02427)
- [LangChain — Memory overview (LangGraph)](https://docs.langchain.com/oss/python/concepts/memory)
- [Park et al. — Generative Agents](https://arxiv.org/abs/2304.03442)
