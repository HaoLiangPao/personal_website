---
title: App Roles
aliases:
  - Application Roles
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

App Roles 是在 Microsoft Entra application registration 中定义的应用专属角色。被分配角色的 user、group 或 application 可以在 token 的 `roles` claim 中获得相应值。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 应用角色 | App Role | 在应用注册里定义的角色 |
| `roles` 声明 | `roles` Claim | token 里给用户或应用的角色值 |
| 角色分配 | App Role Assignment | 把角色分配给用户、组或应用 |
| 应用权限 | Application Permission | 分配给应用的 app role，用于无用户的调用 |
| 委托权限 | Delegated Permission / `scp` | 代表用户调用时授予的 scope |
| 允许的成员类型 | `allowedMemberTypes` | 角色能分配给用户、应用还是两者 |

## Examples

### Defining a role in the Entra admin center

官方文档的示例值：

| 字段 | 示例 |
| --- | --- |
| Display name | `Survey Writer` |
| Allowed member types | `Users/Groups` |
| Value | `Survey.Create` |
| Description | `Writers can create surveys.` |
| Enabled | 勾选 |

### The same role as a Graph `appRole`

在 Graph / 应用清单里它是这个 JSON（`id` 要自己生成一个新的 GUID，这里是占位符）：

```json
{
  "allowedMemberTypes": ["User"],
  "description": "Writers can create surveys.",
  "displayName": "Survey Writer",
  "id": "<new-guid>",
  "isEnabled": true,
  "value": "Survey.Create"
}
```

### What the token looks like

用户被分配了这个角色后，签发给你的 API 的 token 里会有 `roles` claim，类型是字符串数组：

```json
{
  "roles": ["Survey.Create"]
}
```

API 里检查的是这个字符串，必须和上面的 `value` 完全一致。

### Assigning the role to a group

用 Graph 把角色分配给一个组（官方示例；URL 里的组 ID 与 `principalId` 都是被分配的组的 ID，其余 GUID 是示例值）：

```http
POST https://graph.microsoft.com/v1.0/groups/7679d9a4-2323-44cd-b5c2-673ec88d8b12/appRoleAssignments
Content-Type: application/json

{
  "principalId": "7679d9a4-2323-44cd-b5c2-673ec88d8b12",
  "resourceId": "076e8b57-bac8-49d7-9396-e3449b685055",
  "appRoleId": "00000000-0000-0000-0000-000000000000"
}
```

| 字段 | 含义 |
| --- | --- |
| `principalId` | 被授予角色的用户、安全组或服务主体的 ID（动态成员的安全组也支持） |
| `resourceId` | 角色所属的资源应用（API）的服务主体 ID |
| `appRoleId` | 要分配的角色的 `id`，该角色必须已在资源应用的服务主体的 `appRoles` 里声明；资源应用没有声明任何角色时，可以填 `00000000-0000-0000-0000-000000000000`，表示只是把主体分配给该应用、不带具体角色 |

## Allowed Values

### `appRole` fields

| 字段 | 取值和限制 |
| --- | --- |
| `allowedMemberTypes` | `["User"]`：可分配给用户和组；`["Application"]`：可分配给其他应用（即 application permission）；`["User", "Application"]`：两者都可以 |
| `value` | 出现在 `roles` claim 里的字符串；最长 120 个字符；Entra 管理中心里说明不能包含空格；Graph 文档限定了允许的字符（见下） |
| `isEnabled` | 创建或更新时必须是 `true`（默认值）；要删除角色，先设为 `false`，在之后的请求里才能移除 |
| `origin` | 角色是定义在 application 对象还是 servicePrincipal 上；只读，不能放进 POST 或 PATCH |
| `id` | 创建新角色时必须提供一个新的 GUID |

Graph 文档列出的 `value` 允许字符：数字 0-9、字母 A-Z 和 a-z，以及下面这些符号（文档原文列表，该列表含 `|`，所以没有放进表格）：

```text
: ! # $ % & ' ( ) * + , - . / : ; < = > ? @ [ ] ^ + _ ` { | } ~
```

### UI vs API

| 想让角色能分配给 | Graph 的 `allowedMemberTypes` |
| --- | --- |
| 用户和组（管理中心示例里显示为 `Users/Groups`） | `["User"]` |
| 其他应用（即 application permission） | `["Application"]` |
| 两者 | `["User", "Application"]` |

### Limits

| 限制 | 数值 |
| --- | --- |
| 每个应用或服务主体的权限定义数 | 默认 700（与对外暴露的 delegated scope 共用） |
| 应用清单条目总数 | 1,200 |

## Why Use Them

| Raw directory groups | App roles |
| --- | --- |
| 属于 tenant 目录结构 | 属于 application contract |
| Token 常携带 group object ID | Token 携带业务角色值 |
| 组 object ID 只在其 tenant 内有意义 | Role definition 随 app registration |
| 容易暴露过多组织结构 | 只暴露应用需要的权限语义 |

常见模式是把 [[Microsoft Entra Group]] 分配给 App Role，然后 API 检查 `roles` claim。Microsoft 说明 groups 与 app roles 并不互斥，可以一起使用。

```mermaid
flowchart LR
    G[Entra Group] -->|"分配"| R["App Role<br/>如 Prompt.Reader"]
    U[User] -->|"直接分配"| R
    R --> T["token 的 roles claim"]
    T --> API["API 检查 roles"] --> P[映射到具体 action/resource]
```

## Details

- 可以分配给 user、group、其他应用的 service principal，或 managed identity 的 service principal；`roles` claim 的值不能包含空格。
- 角色定义数量有上限：每个应用或服务主体默认 700 个权限定义，与对外暴露的 delegated scope 共用额度。
- Microsoft 建议用 app role 表达稳定的授权类别（如 Reader、Writer、Administrator），不要为每个资源、客户或操作单独定义角色；更细的资源级权限放在应用自己的授权数据里。
- 角色被禁用后，已有的分配仍会继续出现在 token 里，要从用户、组或应用上移除分配才会从 token 中消失。

## Gotchas

- Role 仍需在 backend 映射到具体 action/resource。
- Delegated `scp` 与 application/user `roles` 的语义不同。
- Group-to-role assignment 是否包含 nested membership，应按 tenant 配置和产品行为确认。
- 目前把 service principal 加入某个 group，再把 app role 分配给这个 group，Entra 不会在 token 里加入 `roles` claim。

## Connections

- [[Role-Based Access Control]]
- [[Authorization]]
- [[Group Claims]]

## Sources

- [Microsoft Entra app roles](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
- [Microsoft Entra access token claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference)
