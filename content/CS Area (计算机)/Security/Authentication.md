---
title: Authentication
tags:
  - CS
  - Security
  - IAM
type: concept
source: reading
Status: growing
draft: false
---

## Definition

Authentication（身份认证）回答：**当前 principal 是谁，以及系统为什么信任这个身份？** Principal 可以是 user、service、device 或 workload。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 身份认证 | Authentication | 确认 principal 是谁，以及为什么可信 |
| 主体 | Principal | 发出请求的实体：用户、服务、设备或工作负载 |
| 凭据 | Credential | 用来证明身份的东西：密码、证书、令牌等 |
| 单点登录 | SSO（Single Sign-On） | 一次登录后访问多个应用 |
| 多因素认证 | MFA（Multi-Factor Authentication） | 同时使用多种凭据证明身份 |
| 依赖方 | Relying Party（RP） | 依赖 IdP 完成认证的应用 |

## Examples

- 员工通过 SSO + MFA 登录。
- Service 使用 certificate、client credential 或 signed request 表明身份。
- API 验证 access token 的 signature、issuer、audience 和 expiry。

### Concrete examples

### What an unauthenticated request looks like

请求里没有认证信息时，Resource Server 返回 401，并用 `WWW-Authenticate` 告诉客户端要用哪种方式（RFC 6750 的 Bearer 方案）：

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="example"
```

带了凭据但已经过期时，会多一个 `error`（官方示例）：

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="example",
                  error="invalid_token",
                  error_description="The access token expired"
```

### How a token records how the user authenticated

token 里的 `amr`（Authentication Methods References）记录了认证用了哪些方法。Microsoft 官方 v1.0 示例 token 里：

```json
{
  "amr": ["wia"]
}
```

`wia` 表示 Windows 集成认证。OIDC 官方示例 ID token 里的 `acr`（认证上下文类别）是 `"urn:mace:incommon:iap:silver"`，表示认证强度级别。

## Allowed Values

### `amr` values (RFC 8176, selected)

| 值 | 含义 |
| --- | --- |
| `pwd` | 密码认证 |
| `mfa` | 多因素认证；出现时也可能同时列出具体的方法 |
| `otp` | 一次性密码 |
| `sms` | 向已注册号码发短信确认 |
| `hwk` | 持有硬件保护密钥的证明 |
| `swk` | 持有软件保护密钥的证明 |
| `fpt` / `face` | 指纹 / 面部识别 |
| `pin` | 用户输入的 PIN 或图案 |
| `sc` | 智能卡 |
| `wia` | Windows 集成认证 |

RFC 8176 还定义了 `geo`、`kba`、`mca`、`rba`、`tel`、`user`、`iris`、`retina`、`vbm` 等。

### 401 vs 403

| 状态码 | 含义 |
| --- | --- |
| 401 | 缺少有效的认证凭据（身份没有被证明） |
| 403 | 身份已知，但没有权限（见 [[Authorization]]） |

## Authentication vs Authorization

通过 authentication 只说明身份可信，不说明该身份能够调用所有 API。之后仍需 [[Authorization]] 判断 action、resource 和 context。

```mermaid
flowchart LR
    R[请求] --> A{"Authentication<br/>凭据有效吗? 这是谁?"}
    A -->|否| X1["401 Unauthorized"]
    A -->|是| Z{"Authorization<br/>能对该资源做该操作吗?"}
    Z -->|否| X2["403 Forbidden"]
    Z -->|是| OK[执行操作]
```

在 HTTP 里，401 表示请求缺少有效的认证凭据，403 表示服务器理解请求但拒绝执行（RFC 9110）。

## Connections

- Login protocol: [[OpenID Connect]]
- Identity source: [[Identity Provider]]
- API evidence: [[Access Token]] and [[Token Validation]]

## Sources

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [RFC 9110 — HTTP Semantics: 401 and 403](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 6750 — Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750.html)
- [RFC 8176 — Authentication Method Reference Values](https://www.rfc-editor.org/rfc/rfc8176.html)
