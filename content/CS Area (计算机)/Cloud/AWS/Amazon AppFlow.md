---
title: Amazon AppFlow
tags:
  - CS
  - AWS
  - Integration
type: concept
source: work
Status: seed
draft: true
---

## Definition

Amazon AppFlow 是全托管的集成服务，用来在 SaaS 应用（例如 Salesforce、Microsoft SharePoint Online）与 AWS 服务（例如 Amazon S3、Amazon Redshift）之间安全地传输数据。它让你不写代码就能建立数据流，并支持按需或定时运行，以保持数据同步。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 流 | Flow | 一条从源到目标的传输配置，包含连接、触发方式、过滤和映射 |
| 流运行 | Flow Run / Execution | 一个 flow 的一次执行，有唯一的 execution ID |
| 连接器 | Connector | 对某个应用（如 SharePoint Online、S3）的接入能力 |
| 连接 | Connection（API 中叫 Connector Profile） | 保存凭据和授权信息，供 flow 使用 |
| 触发方式 | Trigger | 决定 flow 怎样运行：按需、事件、定时 |
| 全量 / 增量传输 | Full / Incremental Transfer | 每次传全部记录 / 只传上次成功运行后新增或变化的 |
| 执行 ID | Execution ID | 一次 flow 运行的标识，SharePoint 输出的文件和文件夹都以它命名 |
| AWS 托管客户端应用 | AWS Managed Client App | AWS 提供的 OAuth 应用，省去自己在 Azure 注册应用 |
| 流事件 | Flow Event | AppFlow 发布到 EventBridge 的运行状态事件 |

## How It Works

```mermaid
flowchart LR
    A["Source<br/>如 SharePoint Online"] --> C["Connection<br/>凭据、授权"]
    C --> F["Flow<br/>触发方式、过滤、映射"]
    F --> D["Destination<br/>如 Amazon S3"]
    F -.->|"运行状态事件"| E[Amazon EventBridge]
```

## Triggers

- **On demand**：用户手动运行，每次都要手动触发才会传输。
- **Event-triggered**：源应用发生指定变更事件时运行，只适用于提供变更事件的 SaaS 应用。
- **Schedule-triggered**：按设定的时间表运行，调度频率取决于源应用支持的频率。可以选全量或增量传输。

增量传输只传自上次成功运行以来新增或变化的记录，可以指定时间戳字段来识别。AppFlow 通用文档说明：第一次计划运行默认拉取过去 30 天的记录；而 SharePoint 连接器页面写的是首次运行传输所选文档库里的全部文档，之后只传新建或修改的文件。文档类数据以 SharePoint 连接器页面为准，仍建议在你们自己的 flow 上实测。

## Microsoft SharePoint Online Connector

- 只支持 SharePoint Online 作为**数据源**，不能写入 SharePoint；目标只能是 Amazon S3；不支持本地部署的 SharePoint Server。
- 前提：有至少一个带文档库的站点，并提供 Azure AD（Entra）租户 ID。
- **授权方式**：默认使用 AWS 托管客户端应用，只需租户 ID 并登录授权；也可以用自己在 Azure 注册的应用（OAuth 2.0 客户端 ID 和密钥），这样可以自己管理、更换和撤销凭据。自己的应用要把 `https://<region>.console.aws.amazon.com/appflow/oauth` 加入重定向 URL，并给 Microsoft Graph 的 **delegated** 权限：`offline_access`、`Sites.Read.All`、`User.Read`。Delegated 权限意味着以授权它的那个用户的身份访问数据，见 [[Microsoft Graph]]。
- 配置 flow 时：选择 API 版本 v1.0、选一个 SharePoint 站点，再勾选其中的文档库或文件夹；选中文件夹后，里面所有子文件夹的文档也会被传输。目标选 S3 桶，可以加一个前缀（成为桶里的文件夹）。
- **输出**：每次运行在目标桶里生成两样东西：一个 JSON 文件，包含本次传输的每个文档的元数据，文件名是该次运行的 execution ID；一个以 execution ID 命名的文件夹，里面是传输过来的文件夹和文档。
- **运行方式**：计划运行是增量传输；按需运行是全量传输（每次传全部文档）。
- **限额**：一个 flow 最多传输 17 个文档库文件夹；单个文件最大 250 GB；一次运行最多 10,000 个文件、总计最多 250 GB。
- 计划 flow 如果上一次运行还没结束，下一次计划运行会被跳过。
- 不提供 AWS Glue Data Catalog 编目和数据分区选项；输出只按 execution ID 分文件夹。
- 元数据字段很多（如 Id、Name、Size、Web Url、Last Modified DateTime、Parent Reference、SharePoint Ids 等），其中 Last Modified DateTime 可按 GREATER_THAN 过滤，File Type 可按 EQUAL_TO 过滤。

```mermaid
flowchart LR
    S["SharePoint 站点"] --> L["文档库 / 文件夹<br/>最多 17 个"]
    L --> F["AppFlow flow<br/>计划=增量, 按需=全量"]
    F --> B[("S3 bucket / 前缀")]
    B --> M["{executionId}.json<br/>每个文档的元数据"]
    B --> D["{executionId}/<br/>文档和文件夹"]
```

## Flow Events

AppFlow 与 Amazon EventBridge 集成，向默认事件总线发布与 flow 状态相关的事件，来源（`source`）是 `aws.appflow`：

- `AppFlow Start Flow Run Report`：一次运行开始时。
- `AppFlow End Flow Run Report`：一次运行结束时。
- `AppFlow Event Flow Report`：事件触发型 flow 每五分钟一次，给出触发次数。
- `AppFlow Event Flow Deactivated` / `AppFlow Scheduled Flow Deactivated`：flow 因失败被停用时。

事件详情包含 flow 名、flow ARN、源和目标、触发类型等；可以在 EventBridge 里建规则对这些事件做出反应（例如触发 Lambda）。

## API

控制面 API 包括 `CreateFlow`、`UpdateFlow`、`DeleteFlow`、`StartFlow`、`StopFlow`、`DescribeFlow`、`DescribeFlowExecutionRecords`、`ListFlows`、`CancelFlowExecutions`，以及管理连接的 `CreateConnectorProfile` 等。`StartFlow` 对按需 flow 是立即运行，对计划或事件型 flow 是激活它。

## What to Look for in the Code

- 有没有直接调用 AppFlow API（`StartFlow`、`DescribeFlowExecutionRecords` 等），还是 flow 完全由基础设施代码（IaC）创建、由定时触发？
- 谁监听 `aws.appflow` 的 EventBridge 事件，监听哪个 detail-type，收到后做什么？
- 代码怎样解析输出：按 execution ID 找元数据 JSON 和文件夹，怎样把元数据里的 Id、Name、Last Modified 等字段和 S3 对象对应起来？
- flow 是计划（增量）还是按需（全量）？前缀（prefix）是什么？
- SharePoint 里删除或移动的文件，目标桶里怎样处理？文档没有说明，需要看代码或实测。
- 连接用的是 AWS 托管客户端应用，还是自己注册的应用？授权它的是哪个用户或服务账号？

## Gotchas

- 一次运行最多 10,000 个文件、17 个文件夹，大型文档库需要拆分成多个 flow。
- 计划运行被跳过时不会补跑。
- Delegated 授权依赖授权它的用户账号，该账号权限变化或离职可能让 flow 失败。
- 输出是不可分区的原始文件，下游需要自己根据 execution ID 找到本次新增的内容。

## Connections

### Reads from
- [[SharePoint]]
- [[Microsoft Graph]]

### Writes to
- [[Amazon S3]]

### Permissions
- [[AWS IAM]]

### Part of
- [[Document Pipelines]]

## Sources

- [What is Amazon AppFlow](https://docs.aws.amazon.com/appflow/latest/userguide/what-is-appflow.html)
- [Amazon AppFlow flow triggers](https://docs.aws.amazon.com/appflow/latest/userguide/flow-triggers.html)
- [Microsoft SharePoint Online connector for Amazon AppFlow](https://docs.aws.amazon.com/appflow/latest/userguide/connectors-microsoft-sharepoint-online.html)
- [Amazon AppFlow notifications (EventBridge events)](https://docs.aws.amazon.com/appflow/latest/userguide/flow-notifications.html)
- [Amazon AppFlow API Reference — Actions](https://docs.aws.amazon.com/appflow/1.0/APIReference/API_Operations.html)
