---
title: Agent Loop
tags:
  - LLM
  - Agent
type: concept
source: experience
Status: seed
draft: true
---

## Definition

Agent Loop（智能体循环）是智能体的基本运行方式：**模型提出要调用的工具，harness 执行工具，再把结果交回模型**，如此往复，直到模型给出最终答案。模型自己不执行任何东西，它只输出一个结构化的调用请求。Anthropic 的说法是：智能体通常就是「在循环里根据环境反馈使用工具的 LLM」。

你发一条消息，背后可能是几十次模型调用：每调一次工具，就要再向模型发一次请求，而且**每次请求都带着到目前为止的整段对话**。这一点决定了智能体的成本结构（见 [[Prompt Caching]]）。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 智能体循环 | Agent Loop / Agentic Loop | 调模型 → 调工具 → 回填结果，重复到结束 |
| 智能体外壳 | Agent Harness | 模型以外的那一层：提供工具、管理上下文、执行循环。Claude Code 就是一个 harness |
| 轮 | Turn | 循环走一遍：模型输出一次，如果含工具调用就执行并回填 |
| 停止原因 | Stop Reason | API 响应里的 `stop_reason` 字段，循环靠它决定继续还是退出 |
| 工具调用块 | Tool Use Block | 模型输出里的 `tool_use`：工具名 + JSON 参数 |
| 工具结果块 | Tool Result Block | harness 回填的 `tool_result`，用 `tool_use_id` 对应到调用 |
| 上下文压缩 | Compaction | 上下文快满时，把较早的历史总结成摘要以腾出空间 |

## Examples

### 一个能运行的最小循环

下面用一个假模型代替真实 API，只为演示循环的形状和 `messages` 的增长。字段名（`stop_reason`、`tool_use`、`tool_result`、`tool_use_id`）和 Messages API 一致。

```python
import json

def fake_model(messages):
    """前两轮请求工具，第三轮给出答案。返回值模仿 Messages API 的字段。"""
    n_results = sum(1 for m in messages if m["role"] == "user" and isinstance(m["content"], list))
    if n_results == 0:
        return {"stop_reason": "tool_use", "content": [
            {"type": "tool_use", "id": "toolu_01", "name": "run_tests", "input": {}}]}
    if n_results == 1:
        return {"stop_reason": "tool_use", "content": [
            {"type": "tool_use", "id": "toolu_02", "name": "read_file", "input": {"path": "stock.py"}}]}
    return {"stop_reason": "end_turn", "content": [
        {"type": "text", "text": "reserve() 没检查库存下限，已定位。"}]}

TOOLS = {
    "run_tests": lambda: "1 failed: test_reserve_negative_stock",
    "read_file": lambda path: "def reserve(qty): stock -= qty",
}

messages = [{"role": "user", "content": "为什么库存测试挂了？"}]
turn = 0
while True:
    turn += 1
    resp = fake_model(messages)                          # 每一轮都把整个 messages 发出去
    messages.append({"role": "assistant", "content": resp["content"]})
    size = len(json.dumps(messages, ensure_ascii=False))
    print(f"turn {turn}: stop_reason={resp['stop_reason']:<8} 发送了 {len(messages)-1} 条消息，当前 messages {size} 字符")
    if resp["stop_reason"] != "tool_use":
        break
    results = []
    for block in resp["content"]:
        if block["type"] == "tool_use":
            out = TOOLS[block["name"]](**block["input"])
            results.append({"type": "tool_result", "tool_use_id": block["id"], "content": out})
    messages.append({"role": "user", "content": results})  # 工具结果以 user 消息回填

print("final:", messages[-1]["content"][0]["text"])
```

实际输出（Python 3.13.9）：

```text
turn 1: stop_reason=tool_use 发送了 1 条消息，当前 messages 153 字符
turn 2: stop_reason=tool_use 发送了 3 条消息，当前 messages 416 字符
turn 3: stop_reason=end_turn 发送了 5 条消息，当前 messages 632 字符
final: reserve() 没检查库存下限，已定位。
```

要点：用户只问了一句，模型被调用了 3 次，第 3 次发送的内容是第 1 次的 4 倍多。真实会话里，工具结果是整个文件或整段命令输出，增长要快得多。

### 真实会话里的比例

这个知识库的一次审核会话（2026-11-16 到 11-29，跨了 13 天）：

| 指标 | 数值 |
| --- | --- |
| 我发的消息 | 约 20 条 |
| 主线程的模型调用 | 469 次 |
| 最大上下文 | 约 93 万 token |

数据来自本机 `~/.claude/projects/` 下的会话记录（JSONL），按 message id 去重后统计，不含子代理的调用。平均一条消息背后有二十多次模型调用。

## Allowed Values

### `stop_reason`（Messages API）

| 取值 | 含义 | 循环怎么处理 |
| --- | --- | --- |
| `tool_use` | 模型请求调用客户端工具 | 执行工具、回填 `tool_result`，继续循环 |
| `end_turn` | 模型给出了最终回答 | 退出 |
| `max_tokens` | 输出达到 `max_tokens` 上限被截断 | 退出（或调高上限后重试） |
| `stop_sequence` | 命中自定义停止序列 | 退出 |
| `refusal` | 模型拒绝 | 退出 |
| `pause_turn` | 服务端工具（如 web search）的内部循环达到迭代上限 | 把这次响应原样带上再发一次，让模型继续 |

以上是 *How tool use works* 页面列出的取值，不一定是全集。

### Agent SDK 的结束状态（`ResultMessage.subtype`）

Claude Agent SDK（Claude Code 的编程接口）替你跑循环，结束时返回一个 `ResultMessage`：

| `subtype` | 含义 | 有 `result` 文本吗 |
| --- | --- | --- |
| `success` | 正常完成 | 有 |
| `error_max_turns` | 达到 `max_turns` 上限 | 没有 |
| `error_max_budget_usd` | 达到 `max_budget_usd` 预算上限 | 没有 |
| `error_during_execution` | 执行中出错（如请求被取消） | 没有 |
| `error_max_structured_output_retries` | 结构化输出重试用完仍不合格 | 没有 |

`max_turns` 和 `max_budget_usd` 默认都不限制。

## 循环的机制

```mermaid
sequenceDiagram
    participant U as 用户
    participant H as Harness
    participant M as 模型
    participant T as 工具
    U->>H: 一条消息
    loop stop_reason 是 tool_use
        H->>M: 整段 messages（系统提示、工具定义、历史、上次结果）
        M-->>H: tool_use 块
        H->>T: 执行（读文件、跑命令……）
        T-->>H: 输出
        H->>H: 作为 tool_result 追加进 messages
    end
    H->>M: 整段 messages
    M-->>H: stop_reason 是 end_turn，返回文字
    H-->>U: 最终回答
```

Claude Code 文档把一次任务描述成三个交织的阶段：**收集上下文 → 采取行动 → 验证结果**。问一个代码问题可能只需要第一阶段；修一个 bug 会反复走完三个阶段。用户随时可以打断，插入新的指示。

```mermaid
flowchart LR
    A[收集上下文] --> B[采取行动]
    B --> C[验证结果]
    C -->|没通过| A
    C -->|通过| D[回答用户]
    U[用户打断] -.-> A
```

### 上下文里有什么

每次请求都会带上下面这些。只有对话历史会越积越多，其他部分基本是固定成本：

| 来源 | 什么时候加载 | 对上下文的影响 |
| --- | --- | --- |
| 系统提示 | 每次请求 | 固定，较小 |
| 说明文件（如 CLAUDE.md） | 会话开始 | 每次请求都带全文（有缓存） |
| 工具定义 | 每次请求（部分工具按需加载） | 固定 |
| Skill 描述 | 会话开始 | 只有简短描述，正文用到时才加载 |
| 对话历史 | 逐轮累积 | 持续增长：提示、回答、工具输入和输出 |

## Gotchas

- **成本大致是「调用次数 × 上下文长度」。** 每轮都重发整段历史，长会话里随手问一句也要为整段历史付费。缓存能把重复部分的价格降下来，但降不到零，见 [[Prompt Caching]]。
- **压缩会丢掉早期指示。** 上下文接近上限时会自动压缩成摘要，会话开头说过的规则可能被概括掉。长期有效的规则应该写进说明文件（[[Agent Instruction Files]]），因为说明文件每次请求都会重新加载。
- **`max_turns` 要多算一轮。** 每个带工具调用的轮次算一轮，最后的纯文字回答还要再算一轮。少算的话，任务以 `error_max_turns` 结束，拿不到最终回答。
- **并行工具调用。** 一轮里模型可以同时请求多个工具。Agent SDK 会并发执行只读工具（Read、Glob、Grep），会修改状态的工具按顺序执行。
- **子代理只交回结论。** 把子任务交给子代理，主循环的上下文只增加一段摘要，不会增加子任务的全部过程。
- **统计会话记录时要去重。** Claude Code 的 JSONL 记录会把一次模型调用拆成多行（每个内容块一行），每行带着同一份 `usage`。按行累加会把调用次数和 token 数多算一倍以上，要按 message id 去重。

## Connections

### Part of
- [[Agent Harness/index|Agent Harness]]

### Related
- [[Prompt Caching]]：循环为什么贵、怎么省
- [[LLM Agent]]
- [[Context Engineering]]：每一轮该往上下文里放什么
- [[Long-Horizon Context Management]]：压缩、笔记、子代理
- [[Context Rot]]：上下文越长，回忆越差
- [[Agent Verification Loop]]：循环里的「验证」阶段

## Sources

- [Claude Platform — How tool use works](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works)：循环形状、`stop_reason` 取值、服务端循环
- [Claude Code — How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)：三个阶段、harness 的定义、压缩
- [Claude Agent SDK — How the agent loop works](https://code.claude.com/docs/en/agent-sdk/agent-loop)：轮次、`ResultMessage` 子类型、上下文构成表、并行工具
- [Anthropic — Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- 本机 Claude Code 会话记录（真实会话统计）
