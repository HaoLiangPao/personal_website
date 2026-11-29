---
title: OAuth Client
aliases:
  - OAuth 2.0 Client
tags:
  - CS
  - Security
  - OAuth
type: concept
source: work
Status: growing
draft: false
---

## Definition

OAuth Client 是代表用户或自身向 Authorization Server 请求 token、再访问 Resource Server 的应用。它可以是 frontend SPA、mobile app、server-side web app、BFF 或 machine-to-machine service。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 公共客户端 | Public Client | 无法可靠保管凭据的客户端（SPA、移动 App） |
| 机密客户端 | Confidential Client | 能保管凭据或能用其他方式安全认证的客户端（受控服务器） |
| 客户端标识 | `client_id` | 注册时分配的客户端标识 |
| 客户端密钥 | Client Secret | 机密客户端用来向授权服务器证明身份的凭据 |
| 重定向 URI | Redirect URI | 授权完成后回调的地址，需预先注册 |
| 后端代理前端 | BFF（Backend for Frontend） | 在服务端保存机密并为浏览器管理 session 的后端 |

## Examples

### Confidential client: HTTP Basic authentication

机密客户端向 token 端点证明身份时，可以用 HTTP Basic：`Authorization: Basic ` 加上 `client_id:client_secret` 的 Base64。RFC 6749 示例里的值解码后就是 `s6BhdRkqt3:gX1fBat3bV`：

```http
POST /token HTTP/1.1
Host: server.example.com
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https%3A%2F%2Fclient%2Eexample%2Ecom%2Fcb
```

也可以把凭据放进请求体（RFC 6749 示例，这里是 refresh token 请求）：

```text
grant_type=refresh_token&refresh_token=tGzv3JOkF0XG5Qx2TlKWIA&client_id=s6BhdRkqt3&client_secret=7Fjfp0ZBr1KtDRbnfVdmIw
```

### Public client: no secret, PKCE instead

SPA 和移动 App 无法保管 secret，token 请求里不带 `client_secret`，而是带 PKCE 的 `code_verifier`（值取自 RFC 7636 附录 B，其余按 RFC 6749 的授权码请求参数拼出）：

```text
grant_type=authorization_code&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https%3A%2F%2Fclient%2Eexample%2Ecom%2Fcb
&client_id=s6BhdRkqt3
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

### Redirect URI must match exactly

RFC 9700 要求授权服务器对重定向 URI 做**精确字符串匹配**（原生应用的 localhost 端口除外）。例如注册的是 `https://client.example.com/cb`，下面是按这条规则推出的结果（说明用途的例子）：

| 请求里的 `redirect_uri` | 结果 |
| --- | --- |
| `https://client.example.com/cb` | 匹配 |
| `https://client.example.com/cb/` | 不匹配（多了结尾的 `/`） |
| `https://client.example.com/cb?x=1` | 不匹配（多了查询参数） |
| `https://evil.example.com/cb` | 不匹配 |

## Allowed Values

### Client types（RFC 6749）

| 类型 | 定义 |
| --- | --- |
| `confidential` | 能保持凭据机密性，或能用其他方式安全地认证自己 |
| `public` | 无法保持凭据的机密性 |

### Client authentication to the token endpoint

| 方式 | 写法 | 适用 |
| --- | --- | --- |
| HTTP Basic | `Authorization: Basic base64(client_id:client_secret)` | 机密客户端 |
| 请求体参数 | `client_id=...&client_secret=...` | 机密客户端 |
| 不认证 | 只带 `client_id`（加 PKCE） | 公共客户端 |

## Client Types

| Type | Secret handling | Typical flow |
| --- | --- | --- |
| Public client | 无法可靠保管 secret | Authorization Code + PKCE |
| Confidential client | 可在受控 server 保管 secret/key | Authorization Code、Client Credentials |

RFC 6749 的定义：机密客户端能够保持其凭据的机密性，或能用其他方式安全地认证自己；公共客户端则做不到这一点。

```mermaid
flowchart TD
    Q{"客户端能可靠保管 secret 吗?"}
    Q -->|否: SPA / 移动 App| P["Public client<br/>Authorization Code + PKCE"]
    Q -->|是: 受控服务器| C["Confidential client<br/>Authorization Code 或 Client Credentials"]
```

## Registration Inputs

- `client_id`
- redirect URI（授权服务器应做精确匹配）
- allowed grant/response types
- allowed scopes and target audience
- logout/callback settings
- confidential client 才可能使用 secret 或 certificate

## Gotchas

- Client 不应自己伪造 JWT。
- Frontend 不应内置 client secret。
- Client 应把 access token 视为不透明字符串，不要自己解析或验证；验证是目标 API 的职责。
- “OAuth CLI”如果不是 command-line tool，通常实际指 OAuth Client。

## Connections

- Protocol: [[OAuth 2.0]]
- Receives: [[Access Token]]
- Registered with: [[Microsoft Entra ID]], [[IBM Security Verify Access]], or [[Amazon Cognito]]

## Sources

- [RFC 6749 — Client Types](https://www.rfc-editor.org/rfc/rfc6749.html)
- [RFC 9700 — OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700.html)
- [Microsoft identity platform access tokens](https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens)
