---
title: Group Claims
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

Group claims 是 token 中表达 subject 目录组成员关系的 claims。在 Microsoft Entra token 中，`groups` 通常包含 [[Microsoft Entra Group]] 的 object IDs，而不是稳定的业务权限名称。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 组声明 | Group Claims | token 里表达用户所属组的 claims |
| 组溢出 | Group Overage | 组太多，token 不再直接携带组列表 |
| 声明来源 | `_claim_names` / `groups:src1` | 溢出时指向完整列表来源的占位 claim |
| `hasgroups` | `hasgroups` | 为 true 表示用户至少属于一个组，应改用 Microsoft Graph 查询 |
| 对象 ID | Object ID | 组的不可变标识 |
| 传递成员 | Transitive Membership | 包含嵌套组的成员关系 |

## Examples

### Normal form: `groups` is present

用户所属的组不多时，token 里直接有 `groups`，值是组的 object ID（GUID 是占位符）：

```json
{
  "groups": [
    "11111111-2222-3333-4444-555555555555",
    "66666666-7777-8888-9999-000000000000"
  ]
}
```

### Overage form: `groups` is replaced by pointers

超过上限后，token 里**没有** `groups`，换成 `_claim_names` 和 `_claim_sources`（官方示例）：

```json
{
    "_claim_names": {
        "groups": "src1"
    },
    "_claim_sources": {
        "src1": {
            "endpoint": "[Url to get this user's group membership from]"
        }
    }
}
```

官方提醒：`endpoint` 里给的 URL 可能是 Azure AD Graph（`graph.windows.net`）的地址，不要依赖它，应该用 `idtyp` optional claim 判断 token 是 app 还是 app+user，再自己构造 Microsoft Graph 的 URL。

### Resolving the membership with Microsoft Graph

列出用户所属的全部组（包括传递关系），并只取组、按名字过滤（官方示例）：

```http
GET https://graph.microsoft.com/v1.0/users/{id}/transitiveMemberOf/microsoft.graph.group?$count=true&$orderby=displayName&$filter=startswith(displayName, 'a')
ConsistencyLevel: eventual
```

响应（节选，官方说明已为易读而缩短）：

```json
{
  "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#groups",
  "@odata.count": 76,
  "value": [
    {
      "displayName": "AAD Contoso Users",
      "mail": "AADContoso_Users@contoso.com",
      "mailEnabled": true,
      "mailNickname": "AADContoso_Users",
      "securityEnabled": true
    }
  ]
}
```

只想知道数量时，加上 `/microsoft.graph.group/$count`，响应是纯文本数字（`Content-type: text/plain`，如 `588`）。官方示例里，带 `$count`、`$search`、`$filter` 的查询都加了请求头 `ConsistencyLevel: eventual`。

## Allowed Values

### How to read what you got

| token 里看到的 | 含义 | 怎么做 |
| --- | --- | --- |
| `groups`：GUID 数组 | 组的 object ID 列表 | 直接比较 object ID |
| `hasgroups: true` | 用户至少属于一个组，要用 Graph 查询 | 用受信 backend 查 Microsoft Graph |
| `_claim_names.groups = "src1"` 加 `_claim_sources` | overage：完整的组没放进 token | 同上，不要依赖 `endpoint` 里的旧 URL |
| 都没有 | 可能没配置、可能没有组，不能断定用户没有组 | 先检查 `groupMembershipClaims` |

### Limits

| 场景 | 数量上限 | 超过后 |
| --- | --- | --- |
| JWT | 200 个组（含嵌套组） | 不发出 `groups`，发 overage 标记 |
| SAML | 150 个组（含嵌套组） | 同上 |

## Authorization Flow

```mermaid
flowchart LR
    A["groups: [group-object-id]"] --> B[validate token] --> C[map group ID to application permission] --> D[authorize endpoint/resource]
```

## Group Overage

Microsoft Entra 为了不让 HTTP header 过大，限制 token 里能包含的 group object ID 数量：JWT 最多 200 个，SAML 最多 150 个，这个数量包括嵌套组。超过限制时，Entra **不会发出 `groups` claim**，而是在 token 里加入 overage 标记，要求应用自己去 [[Microsoft Graph]] 查询完整的组。

```mermaid
flowchart TD
    T[收到并验证 access token] --> Q{"有 groups claim?"}
    Q -->|有| U[直接比较 group object ID]
    Q -->|"没有，但有 _claim_names 或 hasgroups"| O[Overage: 用受信 backend 查询 Microsoft Graph]
    Q -->|都没有| N["不能断定用户没有组<br/>先检查应用的 groupMembershipClaims 配置"]
    O --> U
```

溢出时 token 里的具体形式见上面的 Examples。

官方提醒：token 里给出的 URL 可能是 Azure AD Graph（`graph.windows.net`）的地址，服务不要依赖它，应使用 `idtyp` optional claim 判断 token 是 app 还是 app+user，再自行构造 Microsoft Graph 的查询 URL。

## Gotchas

- 不能把 `groups` claim 缺失直接解释为“用户没有 group”。
- API 应比较 immutable object ID，而不是可重命名的 display name。
- Token 只反映签发时 membership；高风险操作可能需要更实时的检查。
- 若应用权限语义稳定，优先考虑把 groups 映射到 [[App Roles]]。

## Sources

- [Microsoft access-token claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference)
- [Microsoft Entra optional claims](https://learn.microsoft.com/en-us/entra/identity-platform/optional-claims)
- [Configure group claims and app roles](https://learn.microsoft.com/security/zero-trust/develop/configure-tokens-group-claims-app-roles)
