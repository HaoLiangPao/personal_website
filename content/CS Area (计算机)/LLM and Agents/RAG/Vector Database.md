---
title: Vector Database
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

Vector Database（向量数据库）存储和检索作为高维点的向量，并提供高效的最近邻（nearest-neighbor）查找。它通常由 k-NN 索引驱动，用 HNSW、IVF 等算法构建，并在此之上提供数据管理、容错、认证和查询引擎等数据库能力。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 向量数据库 | Vector Database | 存储并按相似度检索向量的数据库 |
| k 近邻 | k-NN | 找出离查询向量最近的 k 个向量 |
| 近似最近邻 | ANN | 用近似算法加速最近邻搜索 |
| 分层可导航小世界图 | HNSW（Hierarchical Navigable Small World） | 常用的基于图的 ANN 算法 |
| 倒排文件索引 | IVF（Inverted File Index） | 另一类常见的 ANN 索引 |
| 混合搜索 | Hybrid Search | 关键词（如 BM25）与向量得分结合 |
| 数据注入 | Data Hydration | 把数据转成向量并导入向量数据库的过程 |
| 元数据过滤 | Metadata Filtering | 搜索向量时再按元数据条件筛选 |

## Why Not Just a k-NN Index

AWS 的说法：只在裸 k-NN 索引上构建应用，需要大量额外的专业知识和工程来使用、调优和落地；好的向量数据库提供数据管理、容错、安全特性和查询引擎，使开发者可以在 k-NN 搜索的同时对元数据做搜索和过滤，还可以用混合相关性评分，把 BM25 之类的词频模型和向量得分结合。

```mermaid
flowchart LR
    A[数据: 文本/图片/文档] --> B[Embedding 模型] --> C["向量 + 元数据"]
    C --> D[("向量数据库<br/>k-NN 索引 + 数据管理")]
    Q[查询] --> E[查询向量] --> D
    D --> R["按距离排序的结果<br/>可叠加元数据过滤、混合评分"]
```

## Common Options on AWS

- **Amazon OpenSearch Service**：AWS 将其作为 Amazon Bedrock 推荐的向量数据库，支持混合、语义、多模态、对话式搜索，见 [[Amazon OpenSearch Service]]。
- **PostgreSQL 的 pgvector 扩展**：Amazon Aurora PostgreSQL 和 RDS for PostgreSQL 支持，用来在已有数据库里存储 embedding 并做相似度搜索。
- 其他存储也有向量能力，选型取决于数据已在哪里、规模和团队熟悉度。

## How Search Works

- 查询向量与索引里的向量比较，用距离函数（如余弦）对结果按相似度排序。
- **精确搜索**逐个计算，结果精确但数据大时变慢；**近似搜索（ANN）**用图或聚类等结构减少计算，换取速度，结果可能不是真正的最近邻。
- 召回率（recall）、延迟和内存是互相牵制的三件事，在 HNSW 之类的算法里通过参数调整。

## What to Look for in the Code

- 用的是哪一种向量数据库，以及索引的距离度量和 ANN 方法？
- 写入路径：先删旧再写新，还是覆盖？文档 ID 与向量 ID 的对应关系？
- 查询路径：是纯向量搜索，还是混合搜索？有没有元数据过滤？top-k 取多少？
- 有没有评估检索质量的办法（测试集、人工抽查）？

## Gotchas

- 向量数据库不是替代原始数据存储，它保存的是向量和检索所需的元数据，原文仍需另存（例如 S3）。
- 近似搜索不保证返回精确的最近邻。
- 索引参数（如 HNSW 的 `m`、`ef_construction`、`ef_search`）影响召回、延迟和内存，需要按数据量调优。

## Connections

### Concepts
- [[Embedding]]

### Implementation
- [[Amazon OpenSearch Service]]

### Used by
- [[Document Pipelines]]

## Sources

- [AWS — What is a vector database?](https://aws.amazon.com/what-is/vector-databases/)
- [OpenSearch — Approximate k-NN search](https://docs.opensearch.org/latest/vector-search/vector-search-techniques/approximate-knn/)
- [OpenSearch — Vector search](https://docs.opensearch.org/latest/vector-search/)
