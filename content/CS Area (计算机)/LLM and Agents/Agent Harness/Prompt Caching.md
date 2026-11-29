---
title: Prompt Caching
tags:
  - LLM
  - Agent
type: concept
source: experience
Status: seed
draft: true
---

## Definition

Prompt Caching（提示缓存）让 API 记住一段**提示前缀**（prefix）的处理结果。下一次请求如果以完全相同的前缀开头，就从缓存接着处理，这部分按很低的「读缓存」价格计费。

对智能体来说它几乎是必需的：[[Agent Loop]] 每一轮都重发整段对话，只有末尾一小段是新的，前面全是重复内容。有了缓存，智能体的成本主要由**调用次数 × 上下文长度 × 读缓存单价**决定，而不是你打了多少字。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 提示缓存 | Prompt Caching | 缓存提示前缀，重复使用时便宜、快 |
| 前缀 | Prefix | 从请求开头到某个位置的全部内容，按 tools → system → messages 的顺序 |
| 缓存断点 | Cache Breakpoint | 用 `cache_control` 标记的位置，缓存只在断点处写入 |
| 自动缓存 | Automatic Caching | 在请求顶层放一个 `cache_control`，断点自动跟到最后一个可缓存块 |
| 缓存写入 | Cache Write | 第一次处理并存下前缀，比普通输入贵 |
| 缓存命中 / 读取 | Cache Hit / Read | 复用已有前缀，按基础输入价的一小部分计费 |
| 存活时间 | TTL (Time To Live) | 缓存条目的有效期，默认 5 分钟，可选 1 小时 |
| 回看窗口 | Lookback Window | 在断点处没命中时，往回最多检查 20 个块找已有条目 |
| 缓存失效 | Cache Invalidation | 前缀里某处改变，导致从那里往后的缓存都用不上 |

## Examples

### 请求：开启自动缓存

官方文档的例子（Python SDK，节选）。顶层的 `cache_control` 就是开关：

```python
response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    cache_control={"type": "ephemeral"},   # 自动缓存，默认 5 分钟 TTL
    system="You are an AI assistant tasked with analyzing literary works. ...",
    messages=[{"role": "user", "content": "Analyze the major themes in 'Pride and Prejudice'."}],
)
print(response.usage.model_dump_json())
```

要用 1 小时 TTL：`{"type": "ephemeral", "ttl": "1h"}`。

### 响应：`usage` 里的三类输入

这个知识库的一次真实会话里，某一次模型调用的 `usage`（节选）：

```jsonc
{
  "input_tokens": 2,                      // 最后一个断点之后的部分：不缓存，按原价
  "cache_creation_input_tokens": 2691,    // 这次新写入缓存的部分：上一轮之后新增的内容
  "cache_read_input_tokens": 52148,       // 从缓存读取的前缀：之前的全部对话
  "output_tokens": 639,
  "cache_creation": {
    "ephemeral_1h_input_tokens": 2691,    // 写入用的是 1 小时 TTL
    "ephemeral_5m_input_tokens": 0
  }
}
```

这次请求实际送进模型的输入是 `2 + 2691 + 52148 = 54841` 个 token，其中 95% 来自缓存。官方公式：`总输入 = cache_read + cache_creation + input_tokens`。注意 `input_tokens` **不是**总输入，只是断点之后的那一小段。

两个字段都是 0，说明这次没缓存，常见原因是提示短于最小可缓存长度。

### 算一笔账：调用次数的影响比你想的大

下面的脚本模拟一个会话：固定部分（系统提示、工具定义、CLAUDE.md）20K token，每轮新增 2K。价格取 Opus 5.5 标价，缓存写入按 1 小时 TTL。

```python
BASE = 20_000        # system prompt + 工具定义 + CLAUDE.md
PER_TURN = 2_000     # 每轮新增：模型输出 + 工具结果
PRICE_IN, PRICE_W1H, PRICE_READ = 4.00, 8.00, 0.20   # USD / 百万 token

def run(calls):
    ctx, read, write, fresh = BASE, 0, 0, 0
    for i in range(calls):
        fresh += ctx                       # 无缓存：整段按原价重读
        if i == 0:
            write += ctx                   # 第一次：整段写入缓存
        else:
            read += ctx - PER_TURN         # 已缓存的前缀：按读缓存价
            write += PER_TURN              # 新增部分：写入缓存
        ctx += PER_TURN
    no_cache = fresh * PRICE_IN / 1e6
    cached = (read * PRICE_READ + write * PRICE_W1H) / 1e6
    return ctx, fresh, no_cache, cached

for n in (10, 50, 200):
    ctx, total, a, b = run(n)
    print(f"{n:>3} 次调用  末轮上下文 {ctx/1e3:>4.0f}K  累计输入 {total/1e6:6.2f}M  "
          f"无缓存 ${a:7.2f}  有缓存 ${b:6.2f}")
```

实际输出（Python 3.13.9，只算输入，不含输出 token）：

```text
 10 次调用  末轮上下文   40K  累计输入   0.29M  无缓存 $   1.16  有缓存 $  0.35
 50 次调用  末轮上下文  120K  累计输入   3.45M  无缓存 $  13.80  有缓存 $  1.61
200 次调用  末轮上下文  420K  累计输入  43.80M  无缓存 $ 175.20  有缓存 $ 12.02
```

调用次数从 50 增加到 200（4 倍），累计输入却增加了 12.7 倍：上下文越来越长，每次调用又都要把它重读一遍，总量按平方增长。缓存把单价降到了原来的约 1/14，但平方增长还在。

### 真实会话：一个会话做太多事

这个知识库的一次审核会话，13 天里先后做了 6 个领域的审核和其他杂事。下表是主线程数据，按 message id 去重，不含子代理：

| 模型 | 调用次数 | 读缓存 | 写缓存（1h） | 未缓存输入 | 输出 | 按标价折算 |
| --- | --- | --- | --- | --- | --- | --- |
| Sonnet 5.5 | 287 | 130.3M | 3.19M | 584 | 0.61M | 约 $32 |
| Opus 5.5 | 182 | 87.5M | 2.07M | 370 | 0.34M | 约 $41 |
| 合计 | 469 | **217.8M** | 5.26M | 954 | 0.95M | **约 $73** |

- 未缓存输入一共不到 1000 token：花费几乎全部来自重读缓存。
- 同样的 token 如果都不走缓存，按原价算大约 $638。
- 最大上下文约 93 万 token。会话后期哪怕只做一件小事，每一步都要背着这 93 万重读一次。
- 「按标价折算」只用于比较。订阅用户不按 token 付费，但用量额度同样受这些 token 影响。

## Allowed Values

### `cache_control`

| 字段 | 取值 | 含义 | 默认 |
| --- | --- | --- | --- |
| `type` | `"ephemeral"` | 目前唯一的类型 | — |
| `ttl` | `"5m"` / `"1h"` | 缓存存活时间 | `"5m"` |
| 位置 | 请求顶层 | 自动缓存，断点跟随最后一个可缓存块 | — |
| 位置 | 单个内容块上 | 显式断点，一个请求最多 4 个（自动缓存占其中 1 个） | — |

### 价格倍数（相对基础输入价）

| 类别 | 倍数 | Opus 5.5 | Sonnet 5.5 |
| --- | --- | --- | --- |
| 基础输入 | 1× | $4 / MTok | $2 / MTok |
| 写缓存，5 分钟 TTL | 1.25× | $5 | $2.50 |
| 写缓存，1 小时 TTL | 2× | $8 | $4 |
| 读缓存（命中与刷新） | 标准 0.1×；Opus 5.5、Sonnet 5.5 为 0.05×；Fable 5.1、5.2 和 Mythos 5.1、5.2 为 0.025× | $0.20 | $0.10 |
| 输出 | 不受缓存影响 | $20 | $10 |

价格会变，以官方 Pricing 页面为准（取自 2026-11-29）。这些倍数和 Batch 折扣等其他计价因素可以叠加。

### 最小可缓存长度（Claude API）

| 最小长度 | 模型（节选） |
| --- | --- |
| 512 token | Opus 5.5、Sonnet 5.5、Haiku 5.5、Opus 5、Fable 5 / 5.1 / 5.2 |
| 1,024 token | Opus 4.8、Sonnet 5、Sonnet 4.6 |
| 2,048 token | Opus 4.7 |
| 4,096 token | Opus 4.6、Haiku 4.5 |

短于下限的提示即使标了 `cache_control` 也不会缓存，而且**不报错**。

### 什么改动会让缓存失效

缓存按 tools → system → messages 分层，某一层变了，这一层和后面所有层都失效（节选自官方表格）：

| 改动 | tools | system | messages |
| --- | --- | --- | --- |
| 修改工具定义（名称、描述、参数） | ✘ | ✘ | ✘ |
| 开关 web search 或 citations | ✓ | ✘ | ✘ |
| 切换 fast 和标准速度 | ✓ | ✘ | ✘ |
| 修改 `tool_choice` | ✓ | ✓ | ✘ |
| 增删图片 | ✓ | ✓ | ✘ |
| 修改 thinking 参数 | 视模型 | 视模型 | ✘ |

## 缓存怎么匹配

```mermaid
flowchart LR
    T[tools 工具定义] --> S[system 系统提示]
    S --> M1[历史消息]
    M1 --> BP["断点：写入一个缓存条目"]
    BP --> N[断点之后：按原价]
```

- **只在断点写入**：标记一个块，就写入一条「从开头到这个块」的前缀哈希，前面的位置不会各写一条。
- **读取时往回找**：断点处没命中，就一块一块往前查有没有之前请求写下的条目，最多查 20 个位置。
- 所以断点要放在**跨请求保持不变的最后一个块**上。放在每次都变的内容（如时间戳）上，每次都会重新写入，永远命中不了。

官方举的增长对话例子：

| 轮次 | 块数 | 断点位置 | 结果 |
| --- | --- | --- | --- |
| 1 | 10 | 第 10 块 | 没有旧条目，写入第 10 块 |
| 2 | 15 | 第 15 块 | 往回找到第 10 块，命中；只处理第 11 到 15 块，写入第 15 块 |
| 3 | 35 | 第 35 块 | 只查第 35 到 16 块，第 15 块的条目刚好在窗口外，**没命中** |

一轮新增超过 20 个块时，要在中间多放一个断点。

## Gotchas

- **TTL 从请求开始时算起。** 一个响应流式输出了 4 分钟，5 分钟 TTL 下，下一次请求必须在它结束后约 1 分钟内发出才能命中。每次命中会免费刷新有效期。
- **离开太久，回来第一条消息很贵。** 间隔超过缓存有效期，整段上下文要重新写入。在 93 万 token 的会话里，这一下就是 93 万 token 的写入。
- **改工具定义会让所有缓存失效。** 会话中途增减 MCP 工具、切换某些模式，都可能触发整段重建。
- **一个话题一个会话，是最有效的省钱办法。** 缓存只降低单价，解决不了「上下文越长、每次调用越贵」的问题。上下文很长时，把结论写进文件，然后开新会话。
- **1M 上下文按标准价计费**（Claude 4.6 及之后的模型，Haiku 5.5 除外）：90 万 token 的请求和 9 千 token 的请求单价相同。它不会在长度上额外罚你，但总量照样随长度增长。
- **统计会话记录时要去重。** Claude Code 的 JSONL 会话记录里，一次模型调用会按内容块拆成多行，每行带着同一份 `usage`。上面那个会话按行累加会得到 1034 次调用、读缓存 4.74 亿，按 message id 去重后才是 469 次和 2.18 亿。我最初就是这样算错的。
- **Claude Code 里可以直接看缓存情况。** 它的会话统计里有一行 `Prompt cache (main)`，显示命中率、未命中次数、缓存冷热和当前 TTL，只统计主对话，不含子代理。

## Connections

### Part of
- [[Agent Harness/index|Agent Harness]]

### Related
- [[Agent Loop]]：每一轮都重发整段上下文
- [[Long-Horizon Context Management]]：压缩、笔记、开新会话
- [[Context Rot]]：长上下文不仅贵，回忆也会变差
- [[Context Engineering]]

## Sources

- [Claude Platform — Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)：机制、TTL、价格倍数、最小长度、失效表、回看窗口、`usage` 字段
- [Claude Platform — Pricing](https://platform.claude.com/docs/en/about-claude/pricing)：Opus 5.5 / Sonnet 5.5 单价、长上下文计价
- [Claude Code — Manage costs effectively](https://code.claude.com/docs/en/costs)：长上下文与缓存未命中、`Prompt cache (main)` 统计行
- 本机 Claude Code 会话记录（真实 `usage` 和会话统计）
