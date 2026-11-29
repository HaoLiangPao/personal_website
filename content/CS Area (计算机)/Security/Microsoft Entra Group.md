---
title: Microsoft Entra Group
aliases:
  - Azure AD Group
  - AD Group
  - Entra Group
tags:
  - CS
  - Security
  - Microsoft
type: concept
source: work
Status: growing
draft: false
---

## Definition

Microsoft Entra Group 是 Entra directory 中的 group object，用于组织 users、devices 或 service principals，并可参与 application assignment 与授权。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 安全组 | Security Group | 用于授权的组 |
| Microsoft 365 组 / 通讯组 | Microsoft 365 Group / Distribution List | 另一类组；`All` 选项会同时包含安全组和通讯组 |
| 对象 ID | Object ID | 组的不可变标识，API 应比较它而不是名称 |
| 嵌套成员 | Nested Membership | 组里包含其他组 |
| 组成员关系声明配置 | `groupMembershipClaims` | 应用清单里决定 token 携带哪类组的设置 |
| 分配给应用的组 | Groups Assigned to the Application（`ApplicationGroup`） | 只发出被分配给该应用的组 |
| 目录同步 | Directory Sync | 把本地 AD 对象同步到 Entra |

## Examples

### A group object in Microsoft Graph

Microsoft Graph 官方示例（`GET /users/{id}/transitiveMemberOf`）里返回的一个组，节选如下：

```json
{
  "@odata.type": "#microsoft.graph.group",
  "displayName": "All_Contoso_Licensing",
  "mailEnabled": true,
  "mailNickname": "ContosoMailNickName",
  "securityEnabled": true
}
```

| 字段 | 含义 |
| --- | --- |
| `@odata.type` | 目录对象的类型，`#microsoft.graph.group` 表示组 |
| `displayName` | 显示名；可以被改名，不应作为授权依据 |
| `mailEnabled` | 是否启用邮件 |
| `mailNickname` | 邮件别名 |
| `securityEnabled` | 是否是安全组 |
| `id` | 对象 ID（GUID），这个节选里省略了；token 的 `groups` claim 里放的就是它 |

### Telling the group kinds apart

Graph 的 `groupTypes` 是字符串集合：包含 `Unified` 的是 Microsoft 365 组，否则是安全组或通讯组；包含 `DynamicMembership` 的是动态成员组，否则成员是静态指定的。

### Configuring what the token carries

在应用清单（manifest）里用 `groupMembershipClaims` 选择 token 携带哪类组：

```json
"groupMembershipClaims": "SecurityGroup"
```

此时用户的 token 里会有（GUID 是说明用途的占位符）：

```json
{
  "groups": [
    "11111111-2222-3333-4444-555555555555",
    "66666666-7777-8888-9999-000000000000"
  ]
}
```

### Emitting group names instead of object IDs

对从本地 AD 同步来的组，可以用 `optionalClaims` 让 access token 里的 `groups` 改成 `域名\sAMAccountName` 的形式（官方示例）：

```json
"optionalClaims": {
    "accessToken": [
        {
            "name": "groups",
            "additionalProperties": [
                "dns_domain_and_sam_account_name"
            ]
        }
    ]
}
```

### Emitting groups as roles

让组以 `roles` claim 的形式出现在 SAML 和 OIDC ID token 里（官方示例）：

```json
"optionalClaims": {
    "saml2Token": [
        {
            "name": "groups",
            "additionalProperties": [
                "netbios_domain_and_sam_account_name",
                "emit_as_roles"
            ]
        }
    ],
    "idToken": [
        {
            "name": "groups",
            "additionalProperties": [
                "netbios_domain_and_sam_account_name",
                "emit_as_roles"
            ]
        }
    ]
}
```

## Allowed Values

### `groupMembershipClaims`（应用清单）

| 取值 | token 里包含哪些组 |
| --- | --- |
| `null` | 不包含任何组（`groups` claim 被排除） |
| `"SecurityGroup"` | 安全组（含 AD 安全组成员关系和目录角色，见 claims 参考） |
| `"DirectoryRole"` | 目录角色 |
| `"All"` | `SecurityGroup`、`DirectoryRole` 和 `DistributionList`（通讯组） |
| `"ApplicationGroup"` | 只包含分配给该应用的组 |

### `optionalClaims.<tokenType>[].name = "groups"` 的字段

| 字段 | 取值 |
| --- | --- |
| token 类型的键 | `idToken`（OIDC ID token）、`accessToken`（OAuth access token）、`saml2Token`（SAML 1.1 和 2.0 token） |
| `name` | 必须是 `groups` |
| `source` | 不使用，省略或 `null` |
| `essential` | 不使用，省略或 `false` |
| `additionalProperties` | `sam_account_name`、`dns_domain_and_sam_account_name`、`netbios_domain_and_sam_account_name`、`emit_as_roles`、`cloud_displayname` |

`additionalProperties` 的规则：前三个（`sam_account_name` 等）只需要选一个，写了多个时只用第一个；`cloud_displayname` 用来输出云端组的显示名，只在 `groupMembershipClaims` 为 `ApplicationGroup` 时有效；用了 `emit_as_roles` 后，组的值放进 `roles` claim，并且已配置的应用角色分配不会再出现在 `roles` 里。

### Graph `groupTypes`

| 取值 | 含义 |
| --- | --- |
| 包含 `Unified` | Microsoft 365 组 |
| 不含 `Unified` | 安全组或通讯组 |
| 包含 `DynamicMembership` | 动态成员组 |
| 不含 `DynamicMembership` | 静态成员组 |

## Not a Validation Service

Group 本身不会签发或验证 token。典型链路是：

```mermaid
flowchart LR
    A[Entra directory membership] --> B["groups claim 或 app-role assignment"] --> C[access token] --> D[API Token Validation] --> E[authorization decision]
```

## Choosing What the Token Carries

应用清单里的 `groupMembershipClaims` 决定 token 里放哪类组，各取值的含义见上面的 [[#Allowed Values]] 一节。

Microsoft 建议大型组织使用“分配给应用的组”，因为 token 里的组数量有上限（见 [[Group Claims]]）。Group optional claim 只会出现在用户主体的 JWT 里，不会出现在服务主体的 token 里。

## On-Prem AD vs Entra Group

On-premises Active Directory Security Group 与 Entra Group 是不同目录中的对象。它们可能通过同步或 hybrid identity 相关联，但不能默认 object ID、nested membership 和更新时效完全相同。通过 optional claims 可以让 token 携带本地 AD 的属性（例如 `sam_account_name`），但这要求组是从本地同步来的。

## Authorization Options

- API 直接检查 [[Group Claims]] 中的 group object ID。
- 把 group 分配给 [[App Roles]]，API 检查 `roles` claim。
- 需要完整或实时 membership 时查询 [[Microsoft Graph]]。

## Gotchas

- Group membership 不等于任意 endpoint permission，仍需明确 mapping。
- 大量 group membership 会产生 group overage。
- Token 中的 membership 是签发时快照，不是实时目录查询。

## Sources

- [Microsoft Entra optional claims: configure groups optional claims](https://learn.microsoft.com/en-us/entra/identity-platform/optional-claims)
- [Microsoft Entra access token claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference)
