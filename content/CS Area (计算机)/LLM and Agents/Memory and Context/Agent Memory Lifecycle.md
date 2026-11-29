---
title: Agent Memory Lifecycle
tags:
  - LLM
  - Agent
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Agent Memory Lifecycle（记忆的生命周期）描述一条记忆从产生到消失要经过的环节：**写入**（何时、由谁决定记什么）、**存储**（怎样组织）、**取回**（怎样从很多记忆里挑出相关的几条）、**更新和遗忘**（怎样修改和删除）。每个环节的设计选择，决定了记忆是帮忙还是添乱。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 在线写入 | Hot-path Writing | agent 在回应之前、运行过程中决定记什么 |
| 后台写入 | Background Writing | 由单独的后台任务整理和写入记忆 |
| 反思 | Reflection | 把多条观察综合成更高层的结论，并作为新记忆存下 |
| 新近度 | Recency | 最近被访问的记忆得分更高 |
| 重要度 | Importance | 区分琐事和核心记忆的分数 |
| 相关度 | Relevance | 与当前情境的相似程度 |
| 遗忘 | Unlearning / Forgetting | 修改或删除已有记忆 |
| 来源 | Provenance | 记忆从哪里来、依据是什么 |

## The Lifecycle

```mermaid
flowchart LR
    O[观察 / 对话 / 工具结果] --> W{"写入方式"}
    W -->|在线| HP["运行中马上写<br/>立即可用，但增加延迟"]
    W -->|后台| BG["之后统一整理<br/>不影响响应，但有延迟"]
    HP & BG --> ST[("存储<br/>命名空间 + 键 + JSON 文档<br/>附来源和时间")]
    ST --> RF["反思<br/>综合成更高层的结论"] --> ST
    Q[当前任务] --> RT["取回<br/>新近度 + 重要度 + 相关度"]
    ST --> RT --> CTX[放进上下文]
    ST --> UP["更新 / 删除<br/>研究较少的一环"]
```

## Write: Hot Path or Background

LangGraph 文档对比的两种方式：

| | 在线写入（hot path） | 后台写入（background） |
| --- | --- | --- |
| 优点 | 实时更新，新记忆马上可用；可以告诉用户“我记住了” | 不增加响应延迟；记忆管理和应用逻辑分开；可以专注地整理 |
| 缺点 | 可能需要一个新工具来决定记什么；思考记什么会增加延迟；agent 要同时兼顾记忆和主任务，影响记忆的数量和质量 | 要决定多久写一次：太少，其他线程拿不到新信息；何时触发也要设计 |
| 例子 | LangGraph 提到 ChatGPT 用一个 `save_memories` 工具按用户消息决定是否存入记忆 | 定时任务、cron、或由用户手动触发 |

**反思**是一种特殊的写入。*Generative Agents* 论文（Park 等，2023）里，只有原始观察的 agent 难以概括：被问“最想和谁共度一小时”时，它选了见面最多的人，而不是兴趣最相投的人。加入反思后，当最近事件的重要度之和超过阈值（论文里是 150），agent 就从最近的记忆里提出问题、归纳几条高层结论，并**带上所依据的记忆的指针**一起存下。CoALA 也提到类似的做法：Reflexion 让 LLM 反思失败的尝试，把教训（例如“厨房里没有洗碗机”）存为语义知识，供后续使用。

## Store

LangGraph 把长期记忆存成 JSON 文档，每条记忆在一个**命名空间**（类似文件夹）下有一个**键**（类似文件名）。命名空间常包含用户或组织 ID，方便分组和隔离；也支持跨命名空间的内容过滤和语义搜索。LangGraph 文档里的例子：

```python
namespace = (user_id, application_context)
store.put(
    namespace,
    "a-memory",
    {
        "rules": [
            "User likes short, direct language",
            "User only speaks English & python",
        ],
        "my-key": "my-value",
    },
)
item = store.get(namespace, "a-memory")
items = store.search(namespace, filter={"my-key": "my-value"}, query="language preferences")
```

## Retrieve: Recency, Importance, Relevance

*Generative Agents* 的取回函数给每条记忆打三个分：

| 分数 | 论文里的实现 |
| --- | --- |
| 新近度 | 指数衰减，按距离上次被取回的游戏小时数计算，衰减因子 0.995 |
| 重要度 | 记忆创建时让 LLM 打 1 到 10 分：刷牙、铺床是 1，分手、被大学录取是 10。例子：“打扫房间”得 2，“约喜欢的人出去”得 8 |
| 相关度 | 记忆文本和查询的 embedding 之间的余弦相似度 |

三个分数各自用 min-max 归一化到 [0, 1]，再加权求和：

```text
score = α_recency · recency + α_importance · importance + α_relevance · relevance
```

论文里所有 α 都设为 1，按总分排序，取能放进上下文窗口的前几条。

## Examples

### A toy memory store

下面是一个不依赖任何框架的小实现，用来说明命名空间、三项打分和来源记录。相关度用词重叠（Jaccard）**代替** embedding 相似度，只是为了让例子能离线运行。代码在 Python 3.13 上实际运行过。

```python
import hashlib, re
from dataclasses import dataclass

def words(s): return set(re.findall(r"[a-z]+", s.lower()))
def digest(path): return hashlib.sha256(open(path, "rb").read()).hexdigest()[:12]

@dataclass
class Memory:
    namespace: tuple          # who/what the memory belongs to, e.g. ("team-a", "repo-x")
    key: str
    text: str
    importance: int           # 1-10, scored when the memory is written
    last_access_h: float      # hours since the memory was last retrieved
    source: str = ""          # provenance: where the fact came from
    source_digest: str = ""   # fingerprint of the source when the memory was written

class MemoryStore:
    def __init__(self): self.items = {}

    def put(self, m: Memory): self.items[(m.namespace, m.key)] = m

    def search(self, namespace, query, top_k=2, decay=0.995):
        cands = [m for (ns, _), m in self.items.items() if ns == namespace]
        def norm(xs):
            lo, hi = min(xs), max(xs)
            return [0.0 if hi == lo else (x - lo) / (hi - lo) for x in xs]
        recency = norm([decay ** m.last_access_h for m in cands])
        importance = norm([m.importance for m in cands])
        q = words(query)   # stand-in for embedding similarity: word overlap (Jaccard)
        relevance = norm([len(q & words(m.text)) / len(q | words(m.text)) for m in cands])
        scored = sorted(zip(cands, recency, importance, relevance),
                        key=lambda x: x[1] + x[2] + x[3], reverse=True)
        return [(m.key, round(r + i + v, 2)) for m, r, i, v in scored[:top_k]]

    def stale(self):
        """Memories whose source changed after they were written."""
        return [m.key for m in self.items.values()
                if m.source and digest(m.source) != m.source_digest]
```

```python
ns = ("team-a", "repo-x")
store = MemoryStore()
store.put(Memory(ns, "test-command", "Run the tests with make test", importance=8,
                 last_access_h=2, source="repo/Makefile", source_digest=digest("repo/Makefile")))
store.put(Memory(ns, "deploy-window", "Deploy only on weekdays before 3 pm", importance=9, last_access_h=300))
store.put(Memory(ns, "lunch", "The team likes the noodle place downstairs", importance=2, last_access_h=1))

print("query: how do I run the tests ->", store.search(ns, "how do I run the tests"))
```

```text
query: how do I run the tests -> [('test-command', 2.85), ('lunch', 1.27)]
```

第一条是对的。第二条“午饭去哪吃”排进了前二，原因是它**最近刚被访问**（新近度满分），而查询里的 “the” 又带来一点词重叠。这说明三项等权相加时，新近度可以把无关的记忆拉上来；实际系统需要调权重、设相关度下限，或者只在相关的命名空间里搜。来源记录（`source`、`source_digest`）的用法见 [[Memory Freshness]]。

## Update and Forget

- CoALA 指出，现有研究大多关注“新增”记忆，**修改和删除（一种“遗忘”）研究得很少**。
- LangGraph 提到，档案式记忆每次更新都要把旧档案交给模型；集合式记忆则要求模型会删改已有条目，而模型常常倾向于只新增或过度修改。

## Gotchas

- 写入的时候就要记下**来源和时间**，否则以后无法判断它是否过时。
- 命名空间是隔离的边界：不同用户、不同项目的记忆混在一起，既会降低相关度，也可能泄露信息。
- 反思得到的结论是推断，不是事实；保存它所依据的记忆指针，才能回头核实。

## Connections

### Part of
- [[Memory and Context/index|Memory and Context]]

### Related
- [[Agent Memory Types]]
- [[Memory Freshness]]
- [[Embedding]]

## Sources

- [LangChain — Memory overview (LangGraph)](https://docs.langchain.com/oss/python/concepts/memory)
- [Park et al. — Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442)
- [Sumers et al. — Cognitive Architectures for Language Agents (CoALA)](https://arxiv.org/abs/2309.02427)
