---
title: Document Pipelines
tags:
  - CS
  - AWS
  - RAG
type: concept
source: work
Status: seed
draft: true
---

这是接手两个服务的学习地图：**Document Sync**（SharePoint → S3）和 **Document Ingestion**（S3 → embedding → 向量数据库 → OpenSearch）。先把每个技术拆成原子笔记，再根据实际的代码和流程补细节。下面的流程是根据口头描述画的初步理解，**还没有对照代码确认**。

## Initial Picture

```mermaid
flowchart LR
    SP[SharePoint] -->|"Document Sync<br/>(AppFlow / Microsoft Graph / Lambda / FIFO SQS 的组合方式待确认)"| S3[("Amazon S3")]
    S3 -->|"Document Ingestion"| EM["Embedding"]
    EM --> VD[("向量数据库")]
    VD --> OS["Amazon OpenSearch index<br/>供检索使用"]
```

## Technology Notes

| 技术 | 笔记 | 初步理解的角色（待用代码确认） |
| --- | --- | --- |
| SharePoint | [[SharePoint]] | 文档的来源 |
| Microsoft Graph | [[Microsoft Graph]] | 访问 SharePoint 文档和元数据的 API |
| Amazon AppFlow | [[Amazon AppFlow]] | 把 SharePoint 文档传到 S3 的托管流 |
| AWS Lambda | [[AWS Lambda]] | 同步或处理逻辑的执行单元 |
| SQS FIFO | [[SQS FIFO Queue]] | 保序地传递同步或处理任务 |
| Amazon S3 | [[Amazon S3]] | 文档的落地和中转存储 |
| Embedding | [[Embedding]] | 把文档文本转换成向量 |
| 向量数据库 | [[Vector Database]] | 存储向量并支持相似度搜索 |
| Amazon OpenSearch Service | [[Amazon OpenSearch Service]] | 向量索引和检索服务 |

相关的通用概念：[[Reliable Asynchronous Processing]]、[[Idempotency]]、[[Delivery Semantics]]、[[Retry]]、[[Dead Letter Queue]]、[[Observability]]。

## Questions to Answer from the Code

读代码时，可以按下面的问题逐项记录，答案再回填到对应技术的笔记里。

### Document Sync

1. 触发方式：定时、按需，还是由 SharePoint 变更触发？
2. 到底用 AppFlow 还是直接调用 Microsoft Graph，还是两者各管一部分？
3. Lambda 在这条链路里做什么（启动 flow、响应 EventBridge 事件、解析元数据、投递消息）？
4. FIFO SQS 里装的是什么消息，`MessageGroupId` 是什么，为什么需要保序？
5. 增量怎么做（AppFlow 增量、Graph delta、自己存状态）？删除和移动怎么处理？
6. 文档权限信息有没有同步？
7. 失败怎么办：重试、死信队列、告警？

### Document Ingestion

1. 什么触发 ingestion：S3 事件、队列消息、定时扫描？
2. 怎么解析各种文档（PDF、Word、Excel），怎么切分？
3. 调用哪个 embedding 模型，维度多少？
4. 向量写入哪里，OpenSearch 的索引映射是什么？
5. 更新和删除文档时，旧向量怎么清理？
6. 怎样保证幂等和可重放？怎样监控进度和失败？
7. 怎样判断检索质量？

## Next Steps

- 你把每条流水线的细节讲一遍，我据此回填各技术笔记里的 “What to Look for in the Code”，并画出实际的流程图。
- 根据实际情况决定是否新增笔记，例如 chunking、Microsoft Graph delta 查询、S3 事件到 FIFO 队列、增量同步、文档解析。
- 补完并审阅后，再把这些笔记从 `draft: true` 改成 `false` 发布。
