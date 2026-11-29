---
title: Access Token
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

Access token 是 [[OAuth Client]] 提交给 Resource Server 的访问凭据。它表示某个 issuer 对特定 audience、scope 和有效期授予的访问权。OAuth 2.0 本身没有规定 token 的格式；[[JSON Web Token]] 是常见格式，RFC 9068 定义了 JWT access token 的标准 profile。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 访问令牌 | Access Token | 客户端用来访问受保护 API 的凭据 |
| 不透明令牌 | Opaque Token | 内容对客户端没有意义的字符串，需要向签发方查询 |
| 签发者 | Issuer（`iss`） | 签发 token 的一方 |
| 受众 | Audience（`aud`） | token 面向哪个 API |
| 范围 | Scope | 授予的访问范围 |
| 令牌内省 | Token Introspection | Resource Server 向授权服务器询问 token 当前是否有效及其元数据（RFC 7662） |
| 持有者令牌 | Bearer Token | 谁持有就能使用的 token |

## Examples

### A decoded v2.0 access token (Microsoft Entra)

Microsoft 官方文档里的 v2.0 示例 token，解码 payload 后如下（官方示例，已去掉 `aio`、`uti`、`rh` 这几个不透明字段）：

```json
{
  "aud": "6e74172b-be56-4843-9ff4-e66a39bb12e3",
  "iss": "https://login.microsoftonline.com/72f988bf-86f1-41af-91ab-2d7cd011db47/v2.0",
  "iat": 1537231048,
  "nbf": 1537231048,
  "exp": 1537234948,
  "azp": "6e74172b-be56-4843-9ff4-e66a39bb12e3",
  "azpacr": "0",
  "name": "Abe Lincoln",
  "oid": "690222be-ff1a-4d56-abd1-7e4f7d38e474",
  "preferred_username": "abeli@microsoft.com",
  "scp": "access_as_user",
  "sub": "HKZpfaHyWadeOouYlitjrI-KffTm222X5rrV3xDqfKQ",
  "tid": "72f988bf-86f1-41af-91ab-2d7cd011db47",
  "ver": "2.0"
}
```

| Claim | 这个例子里的值 | 含义 |
| --- | --- | --- |
| `aud` | `6e74172b-…` | 这个 token 面向的 API；v2.0 token 里总是该 API 的 client ID |
| `iss` | `https://login.microsoftonline.com/<tid>/v2.0` | 签发者，以 `/v2.0` 结尾说明是 v2.0 token |
| `iat` / `nbf` / `exp` | `1537231048` / `1537231048` / `1537234948` | 签发时间、生效时间、过期时间（Unix 秒）；这个例子有效期 3,900 秒 |
| `azp` | `6e74172b-…` | 持有 token 的客户端应用 ID |
| `azpacr` | `"0"` | 客户端认证方式：0 公共客户端、1 client secret、2 证书 |
| `oid` | `690222be-…` | 用户在该租户里的不可变对象 ID |
| `scp` | `access_as_user` | 委托权限（delegated scope），多个时用空格分隔 |
| `sub` | `HKZpfa…` | 对于特定应用唯一的用户标识 |
| `tid` | `72f988bf-…` | 租户 ID |
| `ver` | `"2.0"` | token 版本 |

这个例子里没有 `roles` 和 `groups`：只有当用户被分配了 app role、或应用配置了 `groupMembershipClaims` 时才会出现，见 [[App Roles]] 和 [[Group Claims]]。

### The same kind of token in v1.0

官方的 v1.0 示例里，`iss` 是 `https://sts.windows.net/<tid>/`，没有 `azp` 而是 `appid`（值为调用方应用 ID）和 `appidacr`，`ver` 是 `"1.0"`，`aud` 可以是 client ID 或资源 URI。

### A standard JWT access token (RFC 9068)

RFC 9068 给出的标准形式，header 和 claims（官方示例）：

```json
{"typ": "at+JWT", "alg": "RS256", "kid": "RjEwOwOA"}
```

```json
{
  "iss": "https://authorization-server.example.com/",
  "sub": "5ba552d67",
  "aud": "https://rs.example.com/",
  "exp": 1639528912,
  "iat": 1618354090,
  "jti": "dbe39bf3a3ba4238a513f51d6e1691c4",
  "client_id": "s6BhdRkqt3",
  "scope": "openid profile reademail"
}
```

和 Entra 的区别：授权范围的 claim 叫 `scope`（标准）而不是 `scp`；调用方应用叫 `client_id` 而不是 `azp`；header 的 `typ` 是 `at+JWT`。

### Sending it to the API

Client 把 token 放在 `Authorization` 头里，类型是 `Bearer`（RFC 6750）：

```http
GET /api/surveys HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIs...
```

token 过期时，Resource Server 的典型响应（RFC 6750 示例）：

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="example",
                  error="invalid_token",
                  error_description="The access token expired"
```

## Allowed Values

### Bearer error codes (RFC 6750)

| `error` | 含义 | 建议的 HTTP 状态码 |
| --- | --- | --- |
| `invalid_request` | 请求缺参数、参数重复、格式错误等 | 400 |
| `invalid_token` | token 已过期、被撤销、格式错误或其他原因无效 | 401 |
| `insufficient_scope` | 请求需要比 token 更高的权限 | 403，可带 `scope` 属性 |

如果请求根本没带认证信息，Resource Server 不应返回错误码或错误信息。

### Entra claim value formats

| Claim | 格式 | 例子 |
| --- | --- | --- |
| `scp` | 字符串，委托权限用空格分隔 | `"access_as_user"` |
| `roles` | 字符串数组 | `["Survey.Create"]` |
| `groups` | GUID 数组 | `["11111111-2222-3333-4444-555555555555"]` |
| `ver` | 字符串 | `"1.0"` 或 `"2.0"` |
| `exp` / `nbf` / `iat` | 数字（Unix 秒） | `1537234948` |

## Typical Claims for a JWT Access Token

| Claim | Meaning |
| --- | --- |
| `iss` | 谁签发 token |
| `aud` | token 给哪个 API 使用 |
| `exp` / `nbf` | 有效时间范围 |
| `sub` / `oid` | subject identity |
| `scp` | delegated scopes（Microsoft Entra 的写法） |
| `roles` | application permissions/roles |
| `groups` | directory group object IDs |

### Standard vs Microsoft Entra

RFC 9068 的标准 JWT access token 要求包含 `iss`、`exp`、`aud`、`sub`、`iat`、`jti` 和 `client_id`，授权范围放在 `scope` claim 里。Microsoft Entra 的 access token 则用 `scp`（delegated 权限，空格分隔）、`roles`（应用权限，或用户被分配的 app role）、`azp`/`appid`（调用方应用）。不同 issuer 的 claim 名称不完全一致，写校验逻辑时应按实际 issuer 的文档为准。

## Where the Token Goes

```mermaid
sequenceDiagram
    participant C as OAuth Client
    participant A as Authorization Server
    participant R as Resource Server (API)
    C->>A: 请求 token（指定目标 audience / scope）
    A-->>C: access token（对 Client 是不透明字符串）
    C->>R: Authorization: Bearer access token
    R->>R: Token Validation（签名、iss、aud、exp、scope）
    R-->>C: 响应
```

## Lifetime

Microsoft identity platform 签发 access token 时，默认有效期是 60 到 90 分钟之间的随机值（平均 75 分钟），目的是把对 Entra 的请求分散开。有效期以 `exp` 为准，具体值取决于 issuer 的配置。

## Gotchas

- Access token 可能是 opaque token，不一定是 [[JSON Web Token]]；这时 Resource Server 需要用 introspection 等方式验证。
- Client 只应把 token 发给其 audience 对应的 API，并把它当作不透明字符串，不要自己解析。
- API 必须执行 [[Token Validation]]，不能只 base64 decode payload。
- Token 的 group/role 信息仍需映射成 [[Authorization]] policy。

## Connections

- Issued through [[OAuth 2.0]]
- Used by [[API Gateway]] and backend APIs

## Sources

- [RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068.html)
- [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662.html)
- [Microsoft identity platform access tokens](https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens)
- [Microsoft Entra access token claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference)
