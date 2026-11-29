---
title: Amazon OpenSearch Service
tags:
  - CS
  - AWS
  - Search
type: concept
source: work
Status: seed
draft: true
---

## Definition

Amazon OpenSearch Service 是托管的 OpenSearch 服务，让你在 AWS 上部署、运行和扩展 OpenSearch 集群。OpenSearch 是开源的搜索和分析引擎，也可以作为**向量数据库**使用：在同一个索引里同时存储向量（embedding）和普通数据，用于语义搜索、RAG、推荐等。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 域 | Domain | OpenSearch Service 里的一个集群，含节点类型、数量和存储配置 |
| 无服务器集合 | OpenSearch Serverless Collection | 无需管理集群的部署方式，有向量搜索集合类型 |
| 索引 | Index | 存放文档的逻辑集合 |
| 文档 | Document | 索引里的一条记录 |
| k 近邻 | k-NN（k-Nearest Neighbor） | 找出与查询向量最近的 k 个向量 |
| 近似最近邻 | ANN（Approximate Nearest Neighbor） | 牺牲少量精度换取更快的搜索 |
| 向量字段 | `knn_vector` | 存放向量的字段类型，必须声明 `dimension` |
| 空间类型 | Space Type | 计算向量距离的方式，如 `l2`、`cosinesimil`、`innerproduct` |
| 方法 / 引擎 | Method / Engine | ANN 算法（如 `hnsw`）及其实现库（如 `faiss`、`lucene`） |
| 批量写入 | Bulk API（`_bulk`） | 一次请求写入多条文档 |

## Vector Search in OpenSearch

```mermaid
flowchart LR
    D[文档文本] --> M1[Embedding 模型] --> V1[文档向量]
    V1 --> I[("OpenSearch index<br/>knn_vector 字段")]
    Q[用户查询] --> M2[同一个 Embedding 模型] --> V2[查询向量]
    V2 -->|"knn query, k=…"| I
    I --> R["最相近的 k 个文档<br/>+ 其他字段（元数据、文本）"]
```

创建索引时把 `index.knn` 设为 `true`，再为向量字段使用 `knn_vector` 类型：

```json
PUT my-index
{
  "settings": { "index.knn": true },
  "mappings": {
    "properties": {
      "my_vector": { "type": "knn_vector", "dimension": 4, "space_type": "l2" }
    }
  }
}
```

然后用 `_bulk` 写入文档，用 `knn` 查询（指定向量和 `k`）搜索。

### Exact vs Approximate

标准 k-NN 用暴力计算，精确但数据量大、维度高时扩展性差。近似 k-NN 用 ANN 算法（NMSLIB、Faiss、Lucene 库提供）降低延迟，是向量数据量达到数十万及以上时的首选。OpenSearch 在写入时，为每个 `knn_vector` 字段和每个 Lucene segment 构建原生库索引，搜索时加载到原生内存并由缓存管理。

示例映射里，`method` 指定算法和引擎，常见写法是 `hnsw` + `faiss`，参数包括 `ef_construction`、`m`，索引设置里有 `knn.algo_param.ef_search`；这些参数在**召回率、延迟和内存**之间取舍。

### Dimension and Distance

- `dimension` 是必填项，必须与 Embedding 模型输出的向量长度一致，否则写入或查询会失败。
- 可选的空间类型有 `l1`、`l2`、`linf`、`cosinesimil`、`innerproduct`、`hamming` 和 `hammingbit`；并非每个方法和引擎的组合都支持全部类型。
- 维度上限随版本和部署方式而不同：OpenSearch 开源文档写的是 NMSLIB、Faiss、Lucene 引擎最高 16,000；OpenSearch Serverless 向量引擎支持 16,000 维；而 OpenSearch Service 的 k-NN 页面写的是单个向量最多 10,000 个浮点数。以你们实际使用的版本文档为准。
- 向量存储可以选 `in_memory`（延迟最低）或 `on_disk`（成本最低），并可用 `compression_level` 调整内存占用。

### Generating Embeddings

向量可以在 OpenSearch **外部**生成后写入（写入时就带着向量），也可以让 OpenSearch 通过 ML 插件注册和部署模型（官方演示里用 `_plugins/_ml/models/_register` 注册模型）。使用哪种，决定了 embedding 在流水线中的位置，见 [[Embedding]]。

## Managed Domain vs Serverless

- **Domain（托管集群）**：你选择实例类型、节点数量、存储；每个 EC2 实例是一个节点。AWS 自动检测并替换失败的节点，可以用一次 API 调用扩缩容。
- **Serverless 向量搜索集合**：不用管理底层向量数据库基础设施，支持 k-NN 插件 API、全文搜索、过滤、聚合等，支持欧氏距离、余弦相似度和点积，最高 16,000 维，元数据字段可存数字、布尔、日期、关键字等。

## What to Look for in the Code

- 用的是 Domain 还是 Serverless collection？端点（endpoint）是什么，怎么鉴权（SigV4 / IAM、用户名密码）？
- 索引映射里 `knn_vector` 的 `dimension`、`space_type`、`method`、`engine` 分别是什么？这个维度对应哪个 Embedding 模型？
- 一个文档在索引里存哪些字段：向量、原文片段、来源文档 ID、S3 键、SharePoint 的 ID、修改时间、权限信息？
- 怎样写入：`_bulk` 还是单条？文档 `_id` 怎么生成？文件更新或删除时怎样删除或覆盖旧的向量？
- 查询时有没有过滤（按来源、权限）？是否做了混合搜索（关键词 + 向量）？
- 索引是否用别名（alias）？重建索引（换模型、换维度）怎么做？

## Gotchas

- 换 Embedding 模型通常意味着重建索引，因为维度和向量空间都变了。
- 向量会占用大量内存，数据量增长后要关注节点内存和 `in_memory` / `on_disk` 选择。
- ANN 的结果是近似的，调高召回率会增加延迟和内存。

## Connections

### Concepts
- [[Vector Database]]
- [[Embedding]]

### Data source
- [[Amazon S3]]

### Security
- [[AWS IAM]]

### Part of
- [[Document Pipelines]]

## Sources

- [What is Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html)
- [k-NN search in Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html)
- [Working with vector search collections (OpenSearch Serverless)](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html)
- [OpenSearch — Approximate k-NN search](https://docs.opensearch.org/latest/vector-search/vector-search-techniques/approximate-knn/)
- [OpenSearch — k-NN vector field type](https://docs.opensearch.org/latest/mappings/supported-field-types/knn-vector/)
- [OpenSearch — Vector search](https://docs.opensearch.org/latest/vector-search/)
