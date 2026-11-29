---
title: SQS FIFO Queue
tags:
  - CS
  - AWS
  - Messaging
type: concept
source: work
Status: seed
draft: true
---

## Definition

SQS FIFO（First-In-First-Out）队列是 [[Amazon SQS]] 的一种队列类型：在同一个 message group 内严格保序，并在 5 分钟内去除重复发送。它适合“同一对象的操作必须按顺序处理”的场景。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 先进先出队列 | FIFO Queue | 在消息组内保序、支持发送端去重的队列，名称必须以 `.fifo` 结尾 |
| 消息组 ID | `MessageGroupId` | 把消息分组的标识，同一组内严格有序；FIFO 队列里每条消息必须带 |
| 去重 ID | `MessageDeduplicationId` | 5 分钟窗口内用来识别重复发送的标识 |
| 基于内容的去重 | Content-Based Deduplication | 用消息体的 SHA-256 作为去重 ID |
| 可见性超时 | Visibility Timeout | 消息被接收后对其他消费者不可见的时间 |
| 在途消息 | In-flight Message | 已被接收但尚未删除的消息，FIFO 队列上限为 120,000 |
| 高吞吐模式 | High Throughput Mode | 提高 FIFO 队列吞吐的模式，靠更多消息组扩展 |
| 队头阻塞 | Head-of-line Blocking | 一条消息卡住，同组后面的消息都得等 |

## Examples

### Sending to a FIFO queue

FIFO 队列的 `send-message` 必须带 `--message-group-id`；没有开启基于内容的去重时，还必须带 `--message-deduplication-id`，否则调用失败。下面是按官方参数拼出的命令（URL、消息体和 ID 都是说明用途的占位符，队列名以 `.fifo` 结尾）：

```bash
aws sqs send-message \
    --queue-url https://sqs.us-west-2.amazonaws.com/123456789012/MyQueue.fifo \
    --message-body '{"documentId": "doc-001", "action": "created"}' \
    --message-group-id doc-001 \
    --message-deduplication-id doc-001-created-v1
```

这里用文档 ID 作为 `MessageGroupId`：同一份文档的消息严格有序，不同文档可以并行。

### What the consumer sees

Lambda 事件源映射收到的 FIFO 记录（官方示例，节选）：

```json
"attributes": {
  "ApproximateReceiveCount": "1",
  "SentTimestamp": "1573251510774",
  "SequenceNumber": "18849496460467696128",
  "MessageGroupId": "1",
  "SenderId": "AIDAIO23YVJENQZJOL4VO",
  "MessageDeduplicationId": "1",
  "ApproximateFirstReceiveTimestamp": "1573251510774"
}
```

`SequenceNumber` 是 SQS 分配的排序号。

### Queue attributes for a FIFO queue

创建 FIFO 队列时可以设置的属性（字段名和取值来自 CreateQueue 文档）：

```json
{
  "FifoQueue": "true",
  "ContentBasedDeduplication": "true",
  "DeduplicationScope": "messageGroup",
  "FifoThroughputLimit": "perMessageGroupId"
}
```

## Allowed Values

| 属性 | 取值 | 含义 |
| --- | --- | --- |
| `FifoQueue` | `true` / `false` | 只能创建时设置，之后不能改 |
| `ContentBasedDeduplication` | `true` / `false` | 为 `true` 时，没有提供去重 ID 就用消息体的 SHA-256；消息属性不参与；提供了 `MessageDeduplicationId` 会覆盖生成值 |
| `DeduplicationScope` | `messageGroup` / `queue` | 去重在消息组级别还是队列级别发生 |
| `FifoThroughputLimit` | `perQueue` / `perMessageGroupId` | 吞吐配额作用于整个队列还是每个消息组；`perMessageGroupId` 只在 `DeduplicationScope` 为 `messageGroup` 时允许 |

高吞吐 FIFO 的推荐配置是 `DeduplicationScope=messageGroup` 加 `FifoThroughputLimit=perMessageGroupId`。

### Send-time rules

| 情况 | 结果 |
| --- | --- |
| 没有 `MessageGroupId` | 调用失败 |
| 没有 `MessageDeduplicationId`，且队列没开 `ContentBasedDeduplication` | 调用失败 |
| 5 分钟内相同 `MessageDeduplicationId` | 被确认但不再投递 |

## How Ordering Works

```mermaid
flowchart LR
    P[Producer] -->|"GroupId=A: A1, A2, A3"| Q[(FIFO queue)]
    P -->|"GroupId=B: B1, B2"| Q
    Q -->|"A 组一次只处理一条<br/>严格按 A1, A2, A3"| C1[Consumer 1]
    Q -->|"B 组与 A 组可并行"| C2[Consumer 2]
```

- **组内严格有序**：同一 message group 的消息，按发送顺序存储、接收和处理；不同组之间不保证相对顺序，可以并行。
- 同一组的消息一次只会被处理一条：消息被接收后，在它被删除或重新可见之前，不会再返回该组的其他消息。
- 一次 `ReceiveMessage` 最多取 10 条；可能包含同一组的多条消息（保持顺序），不足 10 条时也可能混入其他组的消息。你**不能指定只接收某个 message group**。
- **想要并行就要有多个 message group**；如果所有消息用同一个 group ID，就变成整个队列严格串行。多个生产者要保证彼此之间严格有序时，应给每个生产者使用唯一的 group ID。
- 发送时必须带 `MessageGroupId`，否则失败。

## Head-of-Line Blocking

因为“同组的下一条要等当前这条被删除或重新可见”，一条处理失败的消息会让同组后面的消息一起等待：消息要等 visibility timeout 到期后重新可见并被再次处理，期间同组其他消息不会被送出。设计 group ID 时要权衡：粒度太粗（如一个 group）会限制并行，粒度太细则不保证跨对象的顺序。

## Deduplication

- 5 分钟内，若 SQS 已接受过相同去重 ID 的消息，后续消息会被确认，但不会再投递给消费者。即使原消息已被接收并删除，SQS 仍会继续追踪该去重 ID。
- 生产者可以用同一个去重 ID 安全重试发送，只要在去重窗口内收到过一次确认，就不会产生重复，也不会打乱顺序。
- 去重只解决**发送端**的重复。消费者因 visibility timeout 到期重新收到消息、或消费者处理到一半崩溃，仍是至少一次处理，业务上依然需要 [[Idempotency|幂等]]。

## Throughput

- 不开启高吞吐模式：每个分区每秒 300 次 API 操作；使用批量发送时，每个 API 动作（`SendMessage`、`ReceiveMessage`、`DeleteMessage`）最高 3,000 条消息/秒（300 次调用，每次 10 条）。
- 高吞吐模式能突破这个上限；要提高容量，应增加 message group 的数量。
- 队列中的消息数没有上限；message group 的数量也没有上限；在途消息上限为 120,000，达到上限不会报错，但处理可能受影响。

## With Lambda

[[AWS Lambda]] 的事件源映射支持 FIFO 队列：同一个 message group 的消息按序交给函数；一个批次可能包含多个 message group 的消息，但顺序保持。函数返回错误时，Lambda 会对受影响的消息先重试完，才会再取该组后面的消息。细节见 [[Amazon SQS]]。

## Feeding a FIFO Queue from S3

S3 事件通知不能直接发给 SQS FIFO 队列（也不能发给 SNS FIFO 主题）。要把 S3 事件送进 FIFO 队列，可以通过 Amazon EventBridge，见 [[Amazon S3]]。如果是 Lambda 或其他服务往 FIFO 队列发消息，要自己决定 `MessageGroupId` 和去重 ID。

## What to Look for in the Code

- 谁发消息、谁收消息？`MessageGroupId` 取的是什么（文档 ID？站点？租户？）这直接决定顺序保证的范围和并行度。
- `MessageDeduplicationId` 怎么取：显式提供，还是开启了基于内容的去重？
- 消息体里放的是什么：文档元数据、S3 对象键，还是完整内容？
- Lambda 消费者怎样处理失败：抛异常（整个批次重试）还是返回部分批次失败？有没有死信队列（FIFO 队列配 DLQ 可能打破顺序，见 [[Dead Letter Queue]]）？
- visibility timeout 与 Lambda 超时的关系是否合理？
- 为什么需要 FIFO：具体是哪种顺序不能乱（同一文档的创建、更新、删除？）？

## Gotchas

- FIFO 不等于“全局有序”，只有同组有序。
- 全部消息用同一个 group ID 会让消费速度降为串行。
- 队列名必须以 `.fifo` 结尾；不能把已有的标准队列转换成 FIFO，只能新建。
- FIFO 队列不支持逐条消息的延迟（`DelaySeconds`），只能在队列级别设置。
- 官方建议用“颗粒度细的业务维度”作为 message group ID，分得越细，可供消费的消息越多，扩展性越好。
- 去重窗口只有 5 分钟，超过后相同 ID 的消息会被当作新消息。

## Connections

### Broader concept
- [[Amazon SQS]]
- [[Message Queue]]

### Related
- [[Delivery Semantics]]
- [[Idempotency]]
- [[Dead Letter Queue]]

### Feeds
- [[AWS Lambda]]

### Part of
- [[Document Pipelines]]

## Sources

- [FIFO queue delivery logic in Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html)
- [Using the message group ID](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/using-messagegroupid-property.html)
- [Using the message deduplication ID](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/using-messagededuplicationid-property.html)
- [High throughput for FIFO queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/high-throughput-fifo.html)
- [Amazon SQS FIFO queue quotas](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-fifo.html)
- [Amazon SQS message quotas](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html)
- [Amazon S3 supported event destinations](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html)
- [Handling errors for an SQS event source in Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html)
- [AWS CLI — sqs send-message](https://docs.aws.amazon.com/cli/latest/reference/sqs/send-message.html)
- [AWS CLI — sqs create-queue (FIFO attributes)](https://docs.aws.amazon.com/cli/latest/reference/sqs/create-queue.html)
- [Using Lambda with Amazon SQS (FIFO event example)](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
