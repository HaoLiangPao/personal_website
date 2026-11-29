---
title: Context Rot
tags:
  - LLM
  - Agent
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Context Rot（上下文腐化）指：**上下文窗口里的 token 越多，模型从中准确回忆信息的能力越低**。Anthropic 引用“大海捞针”（needle-in-a-haystack）类基准测试的研究来说明这个现象，并指出它出现在所有模型上，只是有的模型下降得平缓一些。

所以上下文应被当作**有限、且边际收益递减**的资源。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 上下文腐化 | Context Rot | 上下文越长，回忆准确度越低 |
| 大海捞针测试 | Needle-in-a-Haystack | 把一条信息藏在长文本里，看模型能否找到 |
| 注意力预算 | Attention Budget | 每增加一个 token 都会消耗的有限注意力 |
| 上下文污染 | Context Pollution | 无关或过时的信息占据上下文 |
| 位置编码插值 | Position Encoding Interpolation | 让模型处理比训练时更长序列的技术 |

## Why It Happens

Anthropic 给出的解释：

- **注意力的结构**：Transformer 让每个 token 都能关注其他所有 token，n 个 token 有 n² 个两两关系。上下文变长，模型捕捉这些关系的能力被摊薄。
- **训练分布**：训练数据里短序列比长序列多，模型对长上下文里的依赖关系经验更少、专门的参数更少。
- **位置编码插值**：这类技术让模型能处理比训练时更长的序列，但对 token 位置的理解会有所下降。

结果是一个**梯度**，不是悬崖：模型在长上下文下依然很强，但检索信息和长程推理的精确度会下降。

```mermaid
flowchart LR
    N["上下文 token 数 ↑"] --> P["两两关系 n² ↑<br/>注意力被摊薄"]
    P --> R["信息检索和长程推理的精确度 ↓"]
    R --> M["应对：挑选内容、压缩、记笔记、子 agent"]
```

## Examples

### Where the same fact is easier to find（示意）

```text
同一条事实：“测试命令是 make check”

A. 放在 40 行的项目说明文件的第 5 行            → 容易被用到
B. 埋在 3,000 行的说明文件第 2,140 行，
   周围是过时的规则和互相矛盾的旧命令           → 可能被忽略，或被旧命令“覆盖”
C. 不放进上下文，说明文件里写“测试命令见 Makefile”，
   agent 需要时读取 Makefile                     → 用一次工具调用换来最新、最短的上下文
```

### Testing your own agent（设计示意）

```text
变量：上下文总长度（例如 5k / 50k / 150k tokens），事实所在位置（开头 / 中间 / 结尾）
步骤：把一条事实插入无关的长文本 → 提问 → 记录答对率
结果：一张“长度 × 位置”的准确率表，帮助决定说明文件和检索结果放多长
```

## Gotchas

- **更大的上下文窗口不能消除它。** Anthropic 认为在可预见的未来，各种大小的上下文窗口都会受到上下文污染和信息相关性问题的影响。
- 工具定义也占上下文：一次性加载很多工具的全部定义，会挤占真正的任务信息，也让 agent 难以选择。
- 过时、矛盾的信息比单纯的冗长更糟，它会把模型引向错误的答案，见 [[Memory Freshness]]。

## Connections

### Part of
- [[Memory and Context/index|Memory and Context]]

### Mitigated by
- [[Context Engineering]]
- [[Long-Horizon Context Management]]
- [[Virtual Context Management]]

## Sources

- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
