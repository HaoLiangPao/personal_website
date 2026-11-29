---
title: OAuth 2.0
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

OAuth 2.0 是授权框架，让 [[OAuth Client]] 在得到授权后使用 [[Access Token]] 访问 Resource Server。OAuth 本身主要解决 delegated API access，而不是定义用户登录身份。它的出发点是避免用户把自己的密码交给第三方应用：客户端拿到的是由授权服务器签发、范围受限的 token，而不是用户的凭据。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 资源所有者 | Resource Owner | 能够授予访问权的一方，通常是用户 |
| 客户端 | Client | 请求 access token 的应用 |
| 授权服务器 | Authorization Server | 认证相关主体并签发 token |
| 资源服务器 | Resource Server | 接收 token 并保护 API |
| 授权码 | Authorization Code | 授权后经浏览器重定向返回、用来换取 token 的一次性凭证 |
| 授权类型 | Grant Type | 获取 token 的流程，如 Authorization Code、Client Credentials |
| 重定向 URI | Redirect URI | 授权完成后服务器把用户送回的地址 |
| 授权码交换证明密钥 | PKCE（Proof Key for Code Exchange） | 防止授权码被截获后被他人兑换 |

## Examples

以下是 RFC 6749 的官方示例（Authorization Code 流程），其中的 PKCE 参数使用 RFC 7636 附录 B 的示例值。

### 1. Authorization request

Client 把用户浏览器重定向到授权端点（`state` 用来防 CSRF）：

```http
GET /authorize?response_type=code&client_id=s6BhdRkqt3&state=xyz
    &redirect_uri=https%3A%2F%2Fclient%2Eexample%2Ecom%2Fcb HTTP/1.1
Host: server.example.com
```

加上 PKCE 时，请求里多两个参数（`code_challenge` 是对 `code_verifier` 做 SHA-256 后再 Base64URL 的结果，下面的值我已计算验证）：

```text
&code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
&code_challenge_method=S256
```

对应的 `code_verifier` 是 `dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk`，只在后面的 token 请求里才发送。

### 2. Authorization response

用户同意后，授权服务器把浏览器重定向回 `redirect_uri`，带上授权码和原样返回的 `state`：

```http
HTTP/1.1 302 Found
Location: https://client.example.com/cb?code=SplxlOBeZQQYbYS6WxSbIA&state=xyz
```

用户拒绝或出错时：

```http
HTTP/1.1 302 Found
Location: https://client.example.com/cb?error=access_denied&state=xyz
```

### 3. Token request

Client 用授权码换取 token（机密客户端用 HTTP Basic 认证自己）：

```http
POST /token HTTP/1.1
Host: server.example.com
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https%3A%2F%2Fclient%2Eexample%2Ecom%2Fcb
```

使用 PKCE 时，token 请求还要带 `&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk`，授权服务器据此重新计算 challenge 并与之前记录的比对。

### 4. Token response

```http
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache

{
  "access_token": "2YotnFZFEjr1zCsicMWpAA",
  "token_type": "example",
  "expires_in": 3600,
  "refresh_token": "tGzv3JOkF0XG5Qx2TlKWIA",
  "example_parameter": "example_value"
}
```

Client 必须忽略不认识的响应参数。`token_type` 在实际系统里通常是 `Bearer`。

### Client Credentials and refresh

机器对机器没有用户参与，直接用客户端凭据换 token（官方示例）：

```http
POST /token HTTP/1.1
Host: server.example.com
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
```

用 refresh token 换新的 access token：

```http
POST /token HTTP/1.1
Host: server.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token=tGzv3JOkF0XG5Qx2TlKWIA
&client_id=s6BhdRkqt3&client_secret=7Fjfp0ZBr1KtDRbnfVdmIw
```

## Allowed Values

### Request parameters

| 参数 | 常见取值 | 含义 |
| --- | --- | --- |
| `response_type` | `code` | 授权码流程 |
| | `token` | Implicit 流程，RFC 9700 建议不要使用 |
| `grant_type`（token 请求） | `authorization_code` | 用授权码换 token |
| | `client_credentials` | 客户端凭据，机器对机器；服务器不应返回 refresh token |
| | `refresh_token` | 用 refresh token 换新 token |
| | `password` | Resource Owner Password Credentials，RFC 9700 规定不得使用 |
| `code_challenge_method` | `S256` | SHA-256 变换，RFC 9700 说明这是目前唯一不会在授权请求里暴露 verifier 的方法 |
| | `plain` | RFC 7636 定义的明文方式，能用 S256 时不应使用 |

### Authorization error codes（通过重定向返回）

| `error` | 含义 |
| --- | --- |
| `invalid_request` | 请求缺少必需参数、参数无效或格式错误 |
| `unauthorized_client` | 该客户端无权用这种方式请求授权码 |
| `access_denied` | 资源所有者或授权服务器拒绝了请求 |
| `unsupported_response_type` | 不支持这种 `response_type` |
| `invalid_scope` | 请求的 scope 无效、未知或格式错误 |
| `server_error` / `temporarily_unavailable` | 授权服务器内部错误 / 暂时过载 |

### Token endpoint error codes

`invalid_request`、`invalid_client`、`invalid_grant`、`unauthorized_client`、`unsupported_grant_type`、`invalid_scope`。

## Authorization Code with PKCE

```mermaid
sequenceDiagram
    participant U as 用户（浏览器）
    participant C as Client
    participant A as Authorization Server
    participant R as Resource Server
    C->>C: 生成 code_verifier，计算 code_challenge（S256）
    C->>U: 重定向到授权端点（带 code_challenge）
    U->>A: 登录并同意授权
    A-->>C: 重定向回 redirect URI（带 authorization code）
    C->>A: 用 code + code_verifier 换取 token
    A-->>C: access token
    C->>R: 请求 API（Bearer access token）
```

## Which Grants to Use

- **Authorization Code + PKCE**：面向用户的应用。RFC 9700 要求公共客户端必须使用 PKCE，也建议机密客户端使用；授权服务器必须支持 PKCE。
- **Client Credentials**：机器对机器，没有用户参与。
- **Implicit grant**：RFC 9700 建议客户端不要使用（直接在授权响应里返回 access token）。
- **Resource Owner Password Credentials grant**：RFC 9700 规定不得使用，因为它把用户凭据暴露给客户端，也无法配合多因素认证。

授权服务器比较 redirect URI 时，必须做精确字符串匹配（原生应用的 localhost 端口除外）。

## Browser Applications

Browser SPA 通常使用 Authorization Code + PKCE，并且不能安全保存 client secret。BFF 则可以在 server side 保存机密信息并为 browser 管理 session。

## Gotchas

- Access token 不保证一定是 [[JSON Web Token]]。
- Token 必须面向目标 API 的 audience；Microsoft Graph token 不能直接用来调用自定义 API。
- OAuth 对资源服务器自己的 API 路径结构没有要求；变化的是 token 和 redirect URI（redirect URI 反而要预先注册并严格匹配），见 [[Static and Parameterized API Paths]]。
- 登录身份语义由 [[OpenID Connect]] 补充。

## Connections

- [[OAuth Client]]
- [[Access Token]]
- [[Token Validation]]

## Sources

- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749.html)
- [RFC 7636 — Proof Key for Code Exchange (PKCE)](https://www.rfc-editor.org/rfc/rfc7636.html)
- [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700.html)
