---
title: SharePoint
tags:
  - CS
  - Microsoft365
type: concept
source: work
Status: seed
draft: true
---

## Definition

SharePoint（Microsoft 365 里的 SharePoint Online）是基于云的协作和内容管理服务，团队用它共享和管理文件、数据和应用。对数据集成最重要的概念是：**站点（site）里有文档库（document library），文档库里是文件和文件夹**。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 站点 | Site | SharePoint 的顶层组织单位，含列表、文档库等 |
| 站点集合 | Site Collection | 一组站点；`Sites.Selected` 权限可限制应用只访问某个站点集合 |
| 文档库 | Document Library | 存放文档的库，在 Graph 里对应一个 drive |
| 列表 | List | 以行和列组织数据的结构，每行是一个 list item |
| 驱动器 | Drive | Graph 对文件存储的抽象；文档库就是一个 drive |
| 驱动器项 | driveItem | drive 里的文件或文件夹 |
| 租户 | Tenant | 一个组织的 Microsoft 365 / Entra 目录，用租户 ID 标识 |
| SharePoint Online / Server | SharePoint Online / Server | 云服务 / 本地部署产品，AppFlow 只支持前者 |

## Structure

```mermaid
flowchart TD
    T[Tenant] --> S1[Site A]
    T --> S2[Site B]
    S1 --> DL1["Document library<br/>（= drive）"]
    S1 --> LS["List"]
    DL1 --> F[Folder]
    F --> FI[File = driveItem]
    DL1 --> FI2[File = driveItem]
```

Microsoft Graph 的 SharePoint API 暴露三类核心资源：Site、List、ListItem；文档库通过 drive 和 driveItem 访问。Graph 对 site 是只读（不能创建新站点），对 list、listItem 和 driveItem 可读写。

在 Graph 里常用的根路径：

| 路径 | 含义 |
| --- | --- |
| `/sites/root` | 组织的默认站点 |
| `/sites/{site-id}` | 指定站点 |
| `/sites/{site-id}/drive` | 该站点的默认 drive（文档库） |
| `/sites/{site-id}/drives` | 该站点下的所有 drive（文档库） |

文档库里的条目既可以用 listItem 也可以用 driveItem 表示；所有文件系统对象都以 driveItem 返回。可以用 drive item 的 ID 或文件系统路径来寻址。

## Access and Permissions

- 应用访问 SharePoint 数据需要 [[Microsoft Graph]] 权限，如 `Files.Read.All`、`Sites.Read.All`。
- 最小权限做法：`Sites.Selected` 让应用只能访问被明确授权的某个站点集合；还有 `Lists.SelectedOperations.Selected` 和 `ListItems.SelectedOperations.Selected` 限制到列表或具体条目。
- Delegated（代表登录用户）与 Application（应用自身）两种权限类型的区别，见 [[Microsoft Entra ID]] 和 [[Access Token]]。

## How Other Systems Read It

- [[Amazon AppFlow]] 的 SharePoint Online 连接器：选站点和文档库，把文档和元数据传到 S3。
- 自写代码：通过 [[Microsoft Graph]] 的 `driveItem` 接口列举、下载文档，用 delta 查询跟踪变化。

## What to Look for in the Code

- 要同步的是哪些站点、哪些文档库？站点怎么标识（site ID、URL）？
- 用的是 Delegated 还是 Application 权限？申请了 `Sites.Read.All`、`Files.Read.All`，还是 `Sites.Selected`？
- 文档的权限信息（谁能看这份文档）有没有同步？向量搜索的结果会不会让用户看到无权访问的内容？
- 文件类型和大小有没有过滤？

## Gotchas

- 文档库的“文件夹”最多选择有限制（AppFlow 一个 flow 最多 17 个）。
- SharePoint 的权限模型与 OAuth scope 模型不完全对应，所以才有 `Selected` 这一族权限。
- AppFlow 不支持本地部署的 SharePoint Server。

## Connections

### Accessed through
- [[Microsoft Graph]]
- [[Amazon AppFlow]]

### Identity
- [[Microsoft Entra ID]]

### Part of
- [[Document Pipelines]]

## Sources

- [Introduction to SharePoint and OneDrive in Microsoft 365](https://learn.microsoft.com/en-us/sharepoint/introduction)
- [Working with SharePoint sites in Microsoft Graph](https://learn.microsoft.com/en-us/graph/api/resources/sharepoint)
- [driveItem resource type](https://learn.microsoft.com/en-us/graph/api/resources/driveitem)
- [Overview of Selected permissions in OneDrive and SharePoint](https://learn.microsoft.com/en-us/graph/permissions-selected-overview)
- [Microsoft SharePoint Online connector for Amazon AppFlow](https://docs.aws.amazon.com/appflow/latest/userguide/connectors-microsoft-sharepoint-online.html)
