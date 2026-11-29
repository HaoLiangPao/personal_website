---
title: OpenID Connect
aliases:
  - OIDC
tags:
  - CS
  - Security
  - OAuth
type: concept
source: reading
Status: growing
draft: false
---

## Definition

OpenID Connect（OIDC）是在 [[OAuth 2.0]] 之上增加身份认证语义的协议。它让 client 通过 OpenID Provider 返回的 ID token 确认登录用户身份。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| OpenID 提供方 | OpenID Provider（OP） | 认证用户并签发 ID token 的服务 |
| 依赖方 | Relying Party（RP） | 依赖 OP 完成认证的 client |
| ID 令牌 | ID Token | 给 client 的登录身份 assertion |
| 发现文档 | Discovery Document | OP 发布的 metadata，位于 `/.well-known/openid-configuration` |
| 用户信息端点 | UserInfo Endpoint | 在授权条件满足时返回用户 claims |
| 随机数 | `nonce` | 绑定请求与 ID token，防止重放 |
| `openid` 范围 | `openid` scope | 请求 OIDC 认证所必须的 scope |

## Examples

以下是 OpenID Connect Core 的官方示例。

### Authentication request

和 OAuth 的授权请求相比，关键区别是 `scope` 里必须有 `openid`：

```http
GET /authorize?
    response_type=code
    &scope=openid%20profile%20email
    &client_id=s6BhdRkqt3
    &state=af0ifjsldkj
    &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb HTTP/1.1
Host: server.example.com
```

### Token response with an ID token

用授权码换 token 后，响应里除了 access token，还有 `id_token`（一个 JWT，下面截断）：

```json
{
  "access_token": "SlAV32hkKG",
  "token_type": "Bearer",
  "refresh_token": "8xLOxBtZp8",
  "expires_in": 3600,
  "id_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjFlOWdkazcifQ.ewogImlzc..."
}
```

### Claims inside an ID token

解码后的 ID token claims（官方示例）：

```json
{
  "iss": "https://server.example.com",
  "sub": "24400320",
  "aud": "s6BhdRkqt3",
  "nonce": "n-0S6_WzA2Mj",
  "exp": 1311281970,
  "iat": 1311280970,
  "auth_time": 1311280969,
  "acr": "urn:mace:incommon:iap:silver"
}
```

| Claim | 含义 |
| --- | --- |
| `iss` | OP 的 issuer 标识 |
| `sub` | 用户在该 issuer 下的唯一标识 |
| `aud` | 必须包含 Client 的 `client_id` |
| `nonce` | 授权请求里发送的 nonce，必须原样出现并核对 |
| `exp` / `iat` | 过期时间 / 签发时间（Unix 秒） |
| `auth_time` | 用户完成认证的时间 |
| `acr` | 认证上下文类别，表示认证强度 |

### Discovery document

OP 在 `/.well-known/openid-configuration` 发布 metadata，Microsoft Entra 的实际输出（节选）：

```json
{
  "issuer": "https://login.microsoftonline.com/{tenantid}/v2.0",
  "authorization_endpoint": "https://login.microsoftonline.com/common/oauth2/v2.0/authorize",
  "token_endpoint": "https://login.microsoftonline.com/common/oauth2/v2.0/token",
  "jwks_uri": "https://login.microsoftonline.com/common/discovery/v2.0/keys",
  "userinfo_endpoint": "https://graph.microsoft.com/oidc/userinfo",
  "response_types_supported": ["code", "id_token", "code id_token", "id_token token"],
  "scopes_supported": ["openid", "profile", "email", "offline_access"]
}
```

## Allowed Values

### Scopes

| `scope` | 作用 |
| --- | --- |
| `openid` | 必须有，表示这是 OIDC 认证请求 |
| `profile` | 请求姓名等基本资料 claims |
| `email` | 请求邮箱相关 claims |
| `offline_access` | 请求能在用户离线时刷新的 refresh token（Entra 的 `scopes_supported` 里也列出了它） |

OIDC 还定义了 `address`、`phone` 等标准 scope。

### Response types seen above

| `response_type` | 说明 |
| --- | --- |
| `code` | Authorization Code 流程，推荐 |
| `id_token` | 直接在重定向里返回 ID token |
| `id_token token` | 返回 ID token 和 access token |
| `code id_token` | Hybrid 流程 |

### Required claims in an ID token

`iss`、`sub`、`aud`、`exp`、`iat` 是必需的；请求里带了 `nonce` 时，ID token 里也必须有 `nonce`。

## Authorization Code Flow with ID Token

```mermaid
sequenceDiagram
    participant U as 用户
    participant RP as Client（RP）
    participant OP as OpenID Provider
    participant API as API（Resource Server）
    RP->>OP: 授权请求（scope=openid ...，nonce）
    OP->>U: 登录
    OP-->>RP: authorization code
    RP->>OP: 用 code 换 token
    OP-->>RP: ID token + access token
    RP->>RP: 验证 ID token（包括 nonce）
    RP->>API: access token 调用 API
```

## Important Artifacts

- ID token：给 client 的登录身份 assertion。
- Access token：给 API/Resource Server 的调用凭据。
- Discovery document：发布 issuer、authorization endpoint、token endpoint、JWKS URI 等 metadata。
- UserInfo endpoint：在授权条件满足时返回用户 claims。

## Gotchas

- ID token 的 audience 是 client；不要把它当成任意 API 的通用 access token。
- 请求里有 `nonce` 时，ID token 必须包含 `nonce` claim，并且值与请求中的一致；RFC 9700 还要求 PKCE challenge 或 nonce 不能使用固定值。
- OIDC federation 可以让一个身份平台成为另一个平台的 upstream IdP。
- 实际信任边界由 issuer 和签名验证确定，而不是由登录页面 logo 确定。

## Connections

- [[Identity Provider]]
- [[Access Token]]
- [[Token Validation]]
- [[OAuth 2.0]]

## Sources

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)
- [RFC 9700 — OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700.html)
