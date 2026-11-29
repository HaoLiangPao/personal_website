---
title: IBM Security Verify Access
aliases:
  - iSAM
  - ISAM
  - IBM Security Access Manager
  - IBM Verify Identity Access
tags:
  - CS
  - Security
  - IBM
type: concept
source: work
Status: growing
draft: false
---

## Definition

IBM Security Access Manager（iSAM/ISAM）是旧称；官方文档现在把相关产品称为 IBM Verify Identity Access（曾用名 IBM Security Verify Access）。它提供 web access management、SSO、MFA、reverse proxy、federation，并可作为 OpenID Connect Provider 或验证 OAuth bearer token。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| IBM 应用网关 | IBM Application Gateway（IAG） | 保护 Web 应用或 API 的网关，可作为 OIDC RP |
| OpenID 提供方 | OpenID Connect Provider（OP） | 认证用户并签发 ID token |
| 依赖方 | Relying Party（RP） | 依赖 OP 的应用或网关 |
| 令牌内省 | OAuth Introspection | 向授权服务器查询 bearer token 是否有效 |
| 持有者令牌 | Bearer Token | 谁持有就能用的 token |
| 联合 | Federation | 信任上游 IdP 的认证结果 |

## Examples

IBM 文档说明 IBM Application Gateway（IAG）可以接收请求头里的 OAuth Bearer token，并调用 OAuth introspection 端点验证它。introspection 的协议是 RFC 7662，下面的示例来自该 RFC。

### Introspection request

资源服务器（这里是网关）自己带着凭据，把 token 交给授权服务器询问：

```http
POST /introspect HTTP/1.1
Host: server.example.com
Accept: application/json
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer 23410913-abewfq.123483

token=2YotnFZFEjr1zCsicMWpAA
```

### Introspection response: active token

```json
{
  "active": true,
  "client_id": "l238j323ds-23ij4",
  "username": "jdoe",
  "scope": "read write dolphin",
  "sub": "Z5O3upPC88QrAjx00dis",
  "aud": "https://protected.example.net/resource",
  "iss": "https://server.example.com/",
  "exp": 1419356238,
  "iat": 1419350238,
  "extension_field": "twenty-seven"
}
```

### Introspection response: inactive token

token 已过期、被撤销、不存在，或资源服务器无权查询它时，授权服务器返回：

```json
{
  "active": false
}
```

按规范，不活动的 token 不应附带其他信息（包括失效原因）。

### What IAG needs to act as an OIDC relying party

IBM 文档列出把 IAG 配置为 Verify Identity Access 的 OIDC RP 时需要的信息：

| 项目 | 说明 |
| --- | --- |
| Discovery Endpoint | OP 的发现文档地址 |
| Client ID | 在 OP 注册时分配 |
| Client Secret | 与 Client ID 配套 |
| CA certificate | OP 的 CA 证书，用于信任它 |

## Allowed Values

### Introspection response fields (RFC 7662)

| 字段 | 含义 |
| --- | --- |
| `active` | 必需。token 当前是否有效 |
| `scope` | 空格分隔的 scope |
| `client_id` | 请求该 token 的客户端 |
| `username` | 资源所有者的可读标识 |
| `token_type` | token 类型，如 `Bearer` |
| `exp` / `iat` / `nbf` | 过期、签发、生效时间（Unix 秒） |
| `sub` / `aud` / `iss` / `jti` | 主体、受众、签发者、token ID |

响应可以被资源服务器缓存以降低延迟，代价是授权判断所依据的信息不再实时。

### Flows IBM describes for OIDC

| 流程 | IBM 文档的说明 |
| --- | --- |
| Authorization Code | IAG 的默认和推荐流程，要求 IAG 容器能直连 OP |
| Implicit | 无法直连时可用，但不推荐，被视为安全最佳实践里的反模式 |
| Hybrid | IAG 不支持 |

## Possible Roles

- 作为 [[Identity Provider]] / OIDC Provider。
- 作为 OAuth Authorization Server 签发 [[Access Token]]。
- 作为 relying party，信任 upstream IdP，例如 [[Microsoft Entra ID]]。
- 验证 bearer token、建立 session 或把 identity attributes 传给 downstream。

这些角色可以组合，但必须从实际 configuration 判断。

IBM 文档中的典型分工：OIDC 用来保护 Web 应用，OAuth token 用来保护 Web API。IBM Application Gateway 可以作为 OIDC relying party，消费 Verify Identity Access OP 提供的 identity token 建立会话；也可以接收请求头里的 OAuth bearer token，调用 introspection endpoint 验证 token，再用返回信息建立认证会话。

```mermaid
flowchart LR
    subgraph W["保护 Web 应用: OIDC"]
        W1[用户浏览器] --> W2["IAG（OIDC RP）"] -->|"消费 ID token"| W3["Verify Identity Access（OP）"]
    end
    subgraph A["保护 API: OAuth bearer token"]
        A1[Client + Bearer token] --> A2[IAG] -->|"introspection endpoint"| A3["Verify Identity Access（授权服务器）"]
    end
```

IBM 文档提醒，OIDC 的 Implicit flow 现在被视为安全最佳实践里的反模式，默认和推荐使用 Authorization Code flow。

## Relationship with Microsoft Entra ID

两者在 IdP、federation 和 token service 上有功能重叠，因此可能是替代方案；也可以通过 OIDC/SAML federation 形成 upstream/downstream。[[Microsoft Entra Group]] 只是目录授权数据，不会与 iSAM 产品本身“冲突”。

## How to Verify the Actual Role

- Client 的 authority/issuer URL 指向谁？
- Token `iss` 是 Entra 还是 iSAM？
- iSAM 是否重新签发 token 或只验证 upstream token？
- Groups/roles 是否由 iSAM 做 attribute mapping？

## Sources

- [IBM Verify Identity Access — Application Gateway: OIDC and OAuth introspection](https://docs.verify.ibm.com/gateway/docs/verify-access)
- [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662.html)
