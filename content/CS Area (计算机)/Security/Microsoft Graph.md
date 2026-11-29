---
title: Microsoft Graph
tags:
  - CS
  - Security
  - Microsoft
type: concept
source: reading
Status: growing
draft: false
---

## Definition

Microsoft Graph 是访问 Microsoft 365 和 Microsoft Entra directory 数据的统一 API，入口是 `https://graph.microsoft.com`。它覆盖的数据包括用户、组及成员关系（目录），也包括 SharePoint 站点、列表和 OneDrive/SharePoint 里的文件。本知识图谱里最常用的两个场景：查询 user、group 和 direct/transitive membership；读取 SharePoint 文档库里的文件和元数据。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 微软图 API | Microsoft Graph | 访问 Microsoft 365 和 Entra 目录数据的统一 API |
| 直接 / 传递成员 | Direct / Transitive Membership | 直接所属的组 / 包含嵌套组的所属关系 |
| 站点 / 驱动器 / 驱动器项 | Site / Drive / driveItem | SharePoint 站点 / 文件存储（文档库）/ 其中的文件或文件夹 |
| 增量查询 | Delta Query | 只返回自上次查询以来的变化 |
| 增量令牌 | `@odata.deltaLink` / delta token | 下次增量查询的起点 |
| 分页 | Paging（`@odata.nextLink`） | 大结果集分批返回，用 nextLink 取下一页 |
| 变更通知 | Change Notification | 资源变化时 Graph 主动通知应用 |
| 节流 | Throttling | 请求过多时返回 429，并带建议等待时间 |
| Graph 权限 | Graph Permission | 调用 Graph 所需的权限，应遵循最小权限 |
| 组溢出 | Group Overage | 见 [[Group Claims]] |
| 受众 | Audience（`aud`） | Graph token 的 `aud` 是 Graph，不是你的 API |

## Examples

### Group membership

列出用户所属的全部组、目录角色和管理单元（官方示例）：

```http
GET https://graph.microsoft.com/v1.0/users/6e7b768e-07e2-4810-8459-485f84f8f204/transitiveMemberOf
```

响应（节选）：

```json
{
  "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#directoryObjects",
  "value": [
    {
      "@odata.type": "#microsoft.graph.group",
      "displayName": "All_Contoso_Licensing",
      "mailEnabled": true,
      "mailNickname": "ContosoMailNickName",
      "securityEnabled": true
    }
  ]
}
```

`value` 里每项的 `@odata.type` 区分对象种类（组、目录角色、管理单元）。只要数量时请求 `.../transitiveMemberOf/$count`，响应是 `text/plain` 的数字（官方示例是 `893`）。更多查询（只取组、按名字过滤）见 [[Group Claims]]。

### Delta query: first page

首次对 drive 调用 `delta`，返回第一页变化和 `@odata.nextLink`（官方示例）：

```http
GET https://graph.microsoft.com/v1.0/me/drive/root/delta
```

```json
{
    "value": [
        { "id": "0123456789abc", "name": "folder2", "folder": { } },
        { "id": "123010204abac", "name": "file.txt", "file": { } },
        { "id": "2353010204ddgg", "name": "file5.txt", "deleted": { } }
    ],
    "@odata.nextLink": "https://graph.microsoft.com/v1.0/me/drive/delta(token=1230919asd190410jlka)"
}
```

三个条目分别是：带 `folder` facet 的文件夹、带 `file` facet 的文件、带 `deleted` facet 的已删除条目（调用方要把它从本地状态里删除）。继续请求 `@odata.nextLink`，直到不再返回 `nextLink` 而是 `@odata.deltaLink`；以后用保存的 `deltaLink` 取新的变化。

### Throttling response

超过限流阈值时（官方示例）：

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 10

{
  "error": {
    "code": "TooManyRequests",
    "innerError": {
      "code": "429",
      "date": "2020-08-18T12:51:51",
      "message": "Please retry after",
      "request-id": "94fb3b52-452a-4535-a601-69e0a90e3aa2",
      "status": "429"
    },
    "message": "Please retry again later."
  }
}
```

`Retry-After: 10` 的意思是建议等待 10 秒后重试。

## Allowed Values

### Delta query `token` parameter

| 取值 | 效果 |
| --- | --- |
| 不指定 | 枚举当前整个层级的状态 |
| `latest` | 返回空结果和最新的 delta token，只关心“从现在开始”的变化 |
| 之前返回的 delta token | 返回自该 token 以来的新变化 |

### Delta response links

| 属性 | 含义 |
| --- | --- |
| `@odata.nextLink` | 当前这一批变化还有下一页，继续请求它 |
| `@odata.deltaLink` | 当前所有变化都已返回；保存它，下次用它获取之后的变化 |

### driveItem facets in the examples

| facet | 含义 |
| --- | --- |
| `folder` | 条目是文件夹，是容器 |
| `file` | 条目是文件，才能被下载 |
| `deleted` | 条目已被删除 |

## Role in Group Authorization

API 通常先验证面向自身的 [[Access Token]]。当 [[Group Claims]] 出现 overage，或业务需要更实时/完整的 membership 时，受信 backend 可以用单独、具有相应 Graph permission 的 token 查询 Microsoft Graph。例如“列出用户的直接和传递成员关系”接口可以返回用户所属的组、目录角色和管理单元。

```mermaid
sequenceDiagram
    participant C as Client
    participant A as 你的 API（backend）
    participant G as Microsoft Graph
    C->>A: 请求（access token，aud = 你的 API）
    A->>A: Token Validation，发现 groups overage
    A->>G: 用 Graph token 查询用户的 group membership
    G-->>A: 组列表
    A->>A: 应用 policy 做授权判断
    A-->>C: 响应
```

## Reading Files from SharePoint

SharePoint API 的核心资源是 Site、List、ListItem；文档库对应 drive，里面的文件和文件夹是 driveItem。常用路径（相对于 `https://graph.microsoft.com/v1.0`）：

| 路径 | 含义 |
| --- | --- |
| `/sites/{site-id}` | 指定站点 |
| `/sites/{site-id}/drives` | 该站点下所有文档库（drive） |
| `/sites/{site-id}/drive/root/delta` | 默认文档库的增量变化 |
| `/drives/{drive-id}/items/{item-id}` | 按 ID 取 driveItem 元数据 |
| `/drives/{drive-id}/items/{item-id}/content` | 下载文件内容（只有带 `file` 属性的 driveItem 才能下载） |

- 响应里对象有三种形式：Properties（简单值）、Facets（复杂值，如 `file`、`folder`、`createdBy`）、References（指向其他资源的集合）。用 `select` 只取需要的属性，用 `expand` 展开引用。
- 所有文件系统对象都以 driveItem 返回；有 `folder` facet 的是文件夹，有 `file` facet 的是文件。

### Delta Query

增量查询用来跟踪一个 drive 里的变化，而不必每次全量列举：

```mermaid
sequenceDiagram
    participant App as 同步程序
    participant G as Microsoft Graph
    App->>G: GET .../drive/root/delta（首次，无参数）
    G-->>App: 一页条目 + @odata.nextLink
    App->>G: 沿着 nextLink 继续取
    G-->>App: 最后一页 + @odata.deltaLink
    Note over App: 保存 deltaLink，应用全部变化
    App->>G: 之后用保存的 deltaLink 再调用
    G-->>App: 只返回自上次以来的变化
```

- 首次不带参数调用，服务枚举整个层级，返回多页，直到不再有 `@odata.nextLink`，最后给出 `@odata.deltaLink`；下次用它取新的变化。
- 被删除的条目带 `deleted` facet，调用方应当把它们从本地状态里删除；只有同步完所有变化后文件夹为空时，才应删除本地文件夹。
- 参数 `token=latest` 返回空结果和最新的 delta token，用于“只关心从现在开始的变化”。
- 路径有 `/drives/{drive-id}/root/delta`、`/sites/{siteId}/drive/root/delta` 等。最低权限：委托权限 `Files.Read`，应用权限 `Files.Read.All`（更高权限包括 `Sites.Read.All`）。

### Delta vs Change Notifications

- **Delta query** 是调用方**主动拉取**变化，适合定期同步。
- **Change notifications** 是资源创建、更新、删除时 Graph **主动通知**应用，适合需要近实时响应、又想避免频繁轮询触发节流的场景。通知类型有 basic（只含资源 ID）、rich（含资源数据）和 lifecycle（提醒订阅即将失效）；可通过 webhook、Azure Event Hubs 或 Azure Event Grid 接收。

### Throttling

超过限流阈值时，Graph 在一段时间内限制该应用的后续请求，返回 `429 Too Many Requests`，并在响应头 `Retry-After` 里给出建议等待时间。写入量大时更容易被限流；限流可能针对某种请求类型而不影响其他类型。官方建议：需要批量抽取大量数据时，应使用 Microsoft Graph Data Connect，而不是 Graph REST API。客户端应遵守 `Retry-After`，见 [[Retry]] 和 [[Exponential Backoff and Jitter]]。

### Permissions for SharePoint

除了 `Sites.Read.All`、`Files.Read.All` 这类范围很广的权限，还有 `Sites.Selected`（只访问被明确授权的站点集合）以及 `Lists.SelectedOperations.Selected`、`ListItems.SelectedOperations.Selected`，适合遵循最小权限。

## What It Is Not

- 它不是 [[Microsoft Entra ID]] 的 token issuer。
- 它不是通用 JWT validation service。
- 面向 Microsoft Graph 的 token 不能当成自定义 API 的 token，因为 `aud` 不同；反过来，你的 API 也不能按自己的规则验证 Graph token。

## What to Look for in the Code

- 代码里有没有 `graph.microsoft.com`、`/sites/`、`/drives/`、`/delta`、`@odata.deltaLink`、`@odata.nextLink` 的调用？
- 用的是 Delegated 还是 Application 权限？token 怎样获取和缓存？
- 增量同步的 deltaLink 保存在哪里？丢失或失效后怎么办？
- 遇到 429 怎样处理，有没有遵守 `Retry-After`？
- 下载文件时怎样处理大文件和失败重试？

## Gotchas

- Graph permissions 可能非常敏感，应遵循 least privilege。
- 不应由不受信 frontend 直接决定要查询哪个用户的 membership。
- Directory read 与 API authorization 是两步；查询到 membership 后仍需应用 policy。
- Delta 返回的是变化，不是当前全量状态：丢失 deltaLink 就只能重新全量枚举。

## Connections

- [[Microsoft Entra Group]]
- [[Group Claims]]
- [[Token Validation]]

## Sources

- [Microsoft Graph overview](https://learn.microsoft.com/en-us/graph/overview)
- [Microsoft Graph — List a user's memberships (direct and transitive)](https://learn.microsoft.com/en-us/graph/api/user-list-transitivememberof)
- [Microsoft Entra access token claims reference: groups overage](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference)
- [Working with SharePoint sites in Microsoft Graph](https://learn.microsoft.com/en-us/graph/api/resources/sharepoint)
- [driveItem resource type](https://learn.microsoft.com/en-us/graph/api/resources/driveitem)
- [driveItem: delta](https://learn.microsoft.com/en-us/graph/api/driveitem-delta)
- [Download driveItem content](https://learn.microsoft.com/en-us/graph/api/driveitem-get-content)
- [Set up notifications for changes in resource data](https://learn.microsoft.com/en-us/graph/change-notifications-overview)
- [Microsoft Graph throttling guidance](https://learn.microsoft.com/en-us/graph/throttling)
- [Overview of Selected permissions in OneDrive and SharePoint](https://learn.microsoft.com/en-us/graph/permissions-selected-overview)
