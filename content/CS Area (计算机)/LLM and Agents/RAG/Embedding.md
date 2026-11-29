---
title: Embedding
tags:
  - CS
  - LLM
  - RAG
type: concept
source: work
Status: seed
draft: true
---

## Definition

Embedding（嵌入）是把真实世界的对象（文本、图片、音频等）转换成数值向量的表示。意思相近的对象，在向量空间里距离更近。机器学习模型无法直接理解原始信息，需要数值输入，embedding 模型就负责把信息编码成这样的向量。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 嵌入 / 向量表示 | Embedding | 对象的数值向量表示 |
| 向量 | Vector | 一串数值，表示多维空间里的一个点 |
| 维度 | Dimension | 向量的长度，由模型决定 |
| 嵌入模型 | Embedding Model | 把数据转换成向量的模型 |
| 语义搜索 | Semantic Search | 按含义而不是关键词匹配来搜索 |
| 相似度 / 距离 | Similarity / Distance | 衡量两个向量有多近，如余弦相似度、欧氏距离、点积 |
| 文本块 | Chunk | 把长文档切成的小段，每段单独做 embedding |
| 检索增强生成 | RAG（Retrieval-Augmented Generation） | 先检索外部知识，再让 LLM 参考它生成答案 |

## How It Is Used

```mermaid
flowchart LR
    subgraph Ingestion["写入阶段（文档 ingestion）"]
        D[文档] --> C["切分成 chunk"] --> E1[Embedding 模型] --> V1["向量 + 元数据"] --> DB[("向量数据库")]
    end
    subgraph Query["查询阶段"]
        Q[用户问题] --> E2[同一个 Embedding 模型] --> V2[查询向量] --> S{"相似度搜索"}
        DB --> S
        S --> T["最相近的 chunk"] --> LLM["LLM 参考这些内容生成回答"]
    end
```

AWS 对 RAG 的描述：先把外部数据（来自 API、数据库、文档仓库，格式可以是文件、数据库记录或长文本）用 embedding 模型转换成数值表示，存进向量数据库，形成 LLM 可以访问的知识库；查询时，用户问题也被转换成向量，与向量数据库匹配，取回相关内容，再连同问题一起交给 LLM。

## Practical Rules

- **维度必须一致**：向量数据库的字段要声明维度（如 OpenSearch 的 `knn_vector` 必须有 `dimension`），它必须等于模型输出的维度。
- **同一个模型**：文档和查询的向量要由同一个（或兼容的）模型生成，否则距离没有意义。这是通用的设计原则，所以更换模型通常意味着重新生成所有向量。
- **距离度量要匹配**：索引里选的相似度（`l2`、`cosinesimil`、`innerproduct` 等）应与模型训练或推荐使用的度量一致。
- **切分策略影响质量**：chunk 的大小和重叠会影响检索效果，详见 RAG 笔记里的切分。

## What to Look for in the Code

- 调用哪个 embedding 模型？通过什么服务（托管模型 API、自部署、OpenSearch 内部的 ML 模型）？
- 向量维度是多少？在哪里配置，和索引映射是否一致？
- 文档怎么切分：按字符数、段落还是语义？chunk 大小和重叠是多少？
- 每个 chunk 除向量外还存了什么元数据（来源文档、位置、修改时间、权限）？
- 批量调用有没有限流、重试？失败的文档怎么办？
- 模型换版本时，旧向量怎么处理？

## Gotchas

- 向量不可读，也无法被直接编辑，调试时要靠回查原文片段。
- 不同模型的向量不能混用在同一个索引里比较。
- 向量搜索返回“最相近的”，不保证“正确”，需要评估检索质量。

## Connections

### Stored in
- [[Vector Database]]
- [[Amazon OpenSearch Service]]

### Source data
- [[Amazon S3]]

### Part of
- [[Document Pipelines]]

## Sources

- [AWS — What are embeddings in machine learning?](https://aws.amazon.com/what-is/embeddings-in-machine-learning/)
- [AWS — What is Retrieval-Augmented Generation (RAG)?](https://aws.amazon.com/what-is/retrieval-augmented-generation/)
- [OpenSearch — k-NN vector field type](https://docs.opensearch.org/latest/mappings/supported-field-types/knn-vector/)
