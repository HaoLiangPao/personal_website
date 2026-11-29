---
title: Amazon S3
tags:
  - CS
  - AWS
  - Storage
type: concept
source: work
Status: seed
draft: true
---

## Definition

Amazon Simple Storage Service（S3）是 AWS 的对象存储服务。数据以对象（object）的形式存放在桶（bucket）里，每个对象由唯一的键（key）标识。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 桶 | Bucket | 存放对象的容器 |
| 对象 | Object | 存储的数据及其元数据 |
| 键 | Object Key | 对象在桶里的唯一名称，含前缀，最长 1,024 字节 UTF-8 |
| 前缀 | Prefix | 键的开头部分，控制台里显示成“文件夹” |
| 版本控制 | Versioning | 保留对象的多个版本 |
| 删除标记 | Delete Marker | 版本控制开启时，删除对象会插入删除标记而不是真的删除 |
| 存储类别 | Storage Class | 按访问模式和成本划分的存储方式 |
| 事件通知 | Event Notification | 桶里发生事件时向目标发送通知 |
| 块公共访问 | Block Public Access | 防止桶和对象被公开的设置，默认开启 |

## Examples

### Event notification message

对象通过 PUT 创建时，S3 发送的事件消息（官方示例，`eventVersion` 2.6）：

```json
{
  "Records": [
    {
      "eventVersion": "2.6",
      "eventSource": "aws:s3",
      "awsRegion": "us-west-2",
      "eventTime": "1970-01-01T00:00:00.000Z",
      "eventName": "ObjectCreated:Put",
      "userIdentity": { "principalId": "AIDAJDPLRKLG7UEXAMPLE" },
      "requestParameters": { "sourceIPAddress": "172.16.0.1" },
      "responseElements": {
        "x-amz-request-id": "C3D13FE58DE4C810",
        "x-amz-id-2": "FMyUVURIY8/IgAtTv8xRjskZQpcIZ9KG4V5Wp6S7S/JRWeUWerMUE5JgHvANOjpD"
      },
      "s3": {
        "s3SchemaVersion": "1.0",
        "configurationId": "testConfigRule",
        "bucket": {
          "name": "amzn-s3-demo-bucket",
          "ownerIdentity": { "principalId": "A3NL1KOZZKExample" },
          "arn": "arn:aws:s3:::amzn-s3-demo-bucket"
        },
        "object": {
          "key": "HappyFace.jpg",
          "size": 1024,
          "eTag": "d41d8cd98f00b204e9800998ecf8427e",
          "versionId": "096fKKXTRTtl3on89fVO.nfljtsv6qko",
          "sequencer": "0055AED6DCD90281E5"
        }
      }
    }
  ]
}
```

| 字段 | 用途 |
| --- | --- |
| `eventName` | 事件类型（不带 `s3:` 前缀） |
| `s3.bucket.name` / `s3.object.key` | 哪个桶、哪个对象；**key 是 URL 编码的**，`red flower.jpg` 会写成 `red+flower.jpg` |
| `s3.object.size` / `eTag` | 对象大小（字节）和 ETag |
| `s3.object.versionId` | 开启版本控制时才有 |
| `s3.object.sequencer` | 十六进制字符串，越大事件越晚，用来给同一对象的事件排序 |
| `eventVersion` | `major.minor`，主版本变了说明结构不向后兼容，解析时要检查 |

另外，配置通知时 S3 会发一条 `s3:TestEvent`，它没有 `Records` 数组，用的是更简单的格式，处理代码要能区分这两种消息。通知消息最大 64 KB，目标是 SQS 时队列的 `MaximumMessageSize` 建议至少设为 64 KB。

### Object key and prefix

键 `Development/Projects.xls` 整体是对象名，其中 `Development` 是前缀，`/` 是分隔符，`Projects.xls` 是文件名。1,024 字节的 key 长度限制包括前缀和分隔符。

## Allowed Values

### Event types (selected, from the supported-events list)

| 类别 | 事件类型 |
| --- | --- |
| 创建 | `s3:ObjectCreated:*`、`:Put`、`:Post`、`:Copy`、`:CompleteMultipartUpload` |
| 删除 | `s3:ObjectRemoved:*`、`:Delete`、`:DeleteMarkerCreated` |
| 恢复 | `s3:ObjectRestore:*`、`:Post`、`:Completed`、`:Delete` |
| 复制 | `s3:Replication:*`、`:OperationFailedReplication`、`:OperationMissedThreshold` 等 |
| 生命周期 | `s3:LifecycleExpiration:*`、`:Delete`、`:DeleteMarkerCreated` |
| 标签 / ACL / 保留 | `s3:ObjectTagging:*`、`s3:ObjectAcl:Put`、`s3:ObjectRetention:Put` |

`*` 表示该类的全部子事件。完整列表以官方 “Supported event types” 为准，新版本会增加事件类型。

### Destinations

| 目标 | 支持情况 |
| --- | --- |
| Lambda 函数 | 支持 |
| SQS 标准队列 | 支持 |
| SQS FIFO 队列 | **不支持直接发送**，需要经过 EventBridge |
| SNS 标准主题 | 支持 |
| SNS FIFO 主题 | 不支持 |
| EventBridge | 支持 |

## Object Keys

- 键由 UTF-8 字符组成，最长 1,024 字节，区分大小写。
- 键包含前缀和分隔符，例如 `Development/Projects.xls` 整个就是键，`Development` 是前缀；控制台把前缀显示为文件夹，但桶里存的是以完整键标识的对象。
- 用前缀组织数据（例如 `source/<系统>/<日期>/`）是常见做法，也是下游按前缀列举或触发事件的依据。

## Consistency

S3 对对象的 PUT 和 DELETE 请求提供**强读写一致性（strong read-after-write consistency）**，在所有 Region 都适用，包括新对象写入、覆盖已有对象和删除；列举（list）和对象元数据的读取也是强一致的。写入成功后马上读，读到的就是最新结果。

## Event Notifications

在桶上配置 notification 后，S3 在对象创建、删除、恢复、复制、生命周期过期或转换等事件发生时，向目标发送通知。

```mermaid
flowchart LR
    S3[(S3 bucket)] -->|事件通知| L[AWS Lambda]
    S3 --> Q[Amazon SQS 标准队列]
    S3 --> N[Amazon SNS 标准主题]
    S3 --> E[Amazon EventBridge]
    E -.->|"EventBridge 规则"| F["SQS FIFO 队列"]
```

- 通知**至少投递一次**（at-least-once），通常几秒内到达，有时要一分钟或更久，所以消费者必须幂等，见 [[Idempotency]]。
- 通知**不保证按事件发生的顺序到达**。每条 PUT 和 DELETE 事件带一个 `sequencer`，十六进制字符串越大，事件越晚，可以用它判断同一对象事件的先后。
- 事件消息里的对象键是 **URL 编码**的，例如 `red flower.jpg` 会变成 `red+flower.jpg`，处理前要先解码。
- 目标可以是 SNS 标准主题（**不支持 SNS FIFO**）、SQS 队列、Lambda 函数和 EventBridge。**SQS FIFO 队列不能直接作为目标**；要把 S3 事件送到 FIFO 队列，要通过 EventBridge，见 [[SQS FIFO Queue]]。
- 需要授予 S3 向 SNS、SQS 发消息和调用 Lambda 的权限；SNS 主题必须与桶在同一 Region。

## Versioning

开启版本控制后，S3 在同一桶里保留对象的所有版本；同一对象被同时写入多次时，全部都会保存。删除对象会插入 delete marker，旧版本仍可恢复。版本控制可以帮助从误删、误覆盖和应用故障中恢复。

## Access Control

桶和对象默认私有，Block Public Access 默认开启。AWS 建议主要使用基于资源的策略（bucket policy 和 access point policy）。服务写入桶时（例如 AppFlow、Lambda）需要相应的 [[AWS IAM]] 权限或桶策略。

## What to Look for in the Code

- 桶名、前缀的约定是什么？不同来源（同步产出的原始文件、处理后的文件）是否用不同前缀或不同桶？
- 谁往桶里写（AppFlow、Lambda），谁读（做 embedding 的服务）？
- 有没有配置 S3 事件通知或 EventBridge 规则？过滤条件（前缀、后缀、事件类型）是什么？
- 消费事件的代码有没有 URL 解码对象键、有没有处理重复事件、有没有用 `sequencer` 或版本 ID 处理乱序？
- 是否开启了版本控制？覆盖或删除一个文档时，下游怎样得知？

## Gotchas

- “文件夹”只是前缀，重命名文件夹等于复制并删除每一个对象。
- 事件重复和乱序是常态，不能假设一个对象只触发一次通知。
- 对象键里有空格或特殊字符时，事件里的键和实际键不一样。

## Connections

### Written by
- [[Amazon AppFlow]]

### Triggers
- [[AWS Lambda]]
- [[Amazon SQS]]
- [[SQS FIFO Queue]]

### Part of
- [[Document Pipelines]]

## Sources

- [What is Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Naming Amazon S3 objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html)
- [Amazon S3 Event Notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html)
- [Event notification message structure](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-content-structure.html)
- [Supported event destinations and event ordering](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html)
- [Retaining multiple versions of objects with S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
