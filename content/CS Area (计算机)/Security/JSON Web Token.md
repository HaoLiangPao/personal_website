---
title: JSON Web Token
aliases:
  - JWT
tags:
  - CS
  - Security
type: concept
source: reading
Status: growing
draft: false
---

## Definition

JSON Web Token（JWT）是一种紧凑、URL 安全的 claims 表达格式，常见结构是 `header.payload.signature`。JWT 的 claims 可以作为 JWS（签名）结构的 payload，或者作为 JWE（加密）结构的明文。JWT 可以承载 access token、ID token 或其他 assertion，但 **JWT 不等于 OAuth**。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 声明 | Claim | token 中关于主体或 token 本身的一条信息 |
| JSON 网络签名 | JWS（JSON Web Signature） | 带签名的结构，让接收方验证内容未被篡改 |
| JSON 网络加密 | JWE（JSON Web Encryption） | 加密的结构，内容对其他方不可见 |
| 密钥标识 | `kid`（Key ID） | 指明用哪把密钥签名 |
| 签名算法 | `alg` | 声明使用的签名算法 |
| 公钥集合 | JWKS（JSON Web Key Set） | issuer 发布的公钥集合，用来验证签名 |
| Base64URL | Base64URL | 编码方式，只是编码，不是加密或验证 |

## Examples

### Compact serialization

JWT 是三段 Base64URL 文本，用 `.` 连接（下面是官方示例 token 的开头，已截断）：

```text
eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImtpZCI6Imk2bEdrM0ZaenhSY1ViMkMzbkVRN3N5SEpsWSJ9.eyJhdWQiOiI2ZTc0MTcy...(payload).pj4N-w_3Us9DrBLfpCt...(signature)
```

### Header

第一段解码后（Microsoft Entra 官方示例）：

```json
{
  "typ": "JWT",
  "alg": "RS256",
  "kid": "i6lGk3FZzxRcUb2C3nEQ7syHJlY"
}
```

### Payload

第二段解码后是 claims，字段含义见 [[Access Token]] 里的完整示例；这里是节选：

```json
{
  "iss": "https://login.microsoftonline.com/72f988bf-86f1-41af-91ab-2d7cd011db47/v2.0",
  "aud": "6e74172b-be56-4843-9ff4-e66a39bb12e3",
  "exp": 1537234948,
  "scp": "access_as_user",
  "ver": "2.0"
}
```

### The public key that verifies the signature

接收方用 header 里的 `kid` 在 issuer 发布的 JWKS 里找到公钥。Microsoft Entra 租户无关的密钥端点（`https://login.microsoftonline.com/common/discovery/v2.0/keys`）的实际输出里，一个 key 的形状如下（`n` 和 `x5c` 已截断；输出里共有多个 key）：

```json
{
  "kty": "RSA",
  "use": "sig",
  "kid": "ryBx-65jNoxH4FQH_6zarNjaNf4",
  "x5t": "ryBx-65jNoxH4FQH_6zarNjaNf4",
  "n": "iqM4Bfaajyycy3k6Mry1...",
  "e": "AQAB",
  "x5c": ["MIIC/jCCAeagAwIBAgIJ..."],
  "cloud_instance_name": "microsoftonline.com",
  "issuer": "https://login.microsoftonline.com/{tenantid}/v2.0"
}
```

## Allowed Values

### Registered claims (RFC 7519)

| Claim | 全称 | 类型 | 含义 |
| --- | --- | --- | --- |
| `iss` | Issuer | 字符串 | 签发者 |
| `sub` | Subject | 字符串 | 主体 |
| `aud` | Audience | 字符串或字符串数组 | 受众 |
| `exp` | Expiration Time | NumericDate | 过期时间，必须晚于当前时间 |
| `nbf` | Not Before | NumericDate | 在此时间之前不得接受 |
| `iat` | Issued At | NumericDate | 签发时间 |
| `jti` | JWT ID | 字符串 | token 的唯一标识 |

NumericDate 是自 1970-01-01T00:00:00Z UTC 起的秒数。

### Header fields seen in the samples

| 字段 | 含义 | 例子 |
| --- | --- | --- |
| `typ` | token 类型；RFC 9068 的 access token 用 `at+JWT` | `JWT` |
| `alg` | 签名算法；必须在允许列表内，必须拒绝 `none` | `RS256` |
| `kid` | 用哪把密钥签名，在 JWKS 里按它查找 | `i6lGk3FZ…` |
| `x5t` | 证书指纹（Entra v1.0 示例里有） | 同 `kid` |

### JWKS key fields

| 字段 | 含义 |
| --- | --- |
| `kty` | 密钥类型，如 `RSA` |
| `use` | 用途，`sig` 表示签名 |
| `kid` | 密钥 ID，与 JWT header 的 `kid` 对应 |
| `n` / `e` | RSA 公钥的模数和指数 |
| `x5c` | X.509 证书链 |
| `issuer` | Entra 扩展字段：该密钥对应的 issuer 模板 |

## Structure

```mermaid
flowchart LR
    T["eyJ...(header).eyJ...(payload).SflKx...(signature)"] --> H["Header<br/>alg, kid, typ"]
    T --> P["Payload<br/>iss, aud, exp, sub, scope / roles / groups"]
    T --> S["Signature<br/>用 issuer 的私钥签名<br/>接收方用公钥(JWKS)验证"]
```

- Header：algorithm、key ID (`kid`) 等。
- Payload：`iss`、`aud`、`exp`、`sub`、scope、role、group 等 claims。
- Signature：让接收方验证内容由可信 issuer 签名且未被篡改。

## Gotchas

- Base64URL decode 不是验证。
- 必须限制允许的 algorithm，并从可信 metadata/JWKS 获取 key。RFC 8725 要求库使用明确的算法允许列表，并确保 header 里的 `alg` 与密钥匹配；攻击者可能把 `alg` 改成 `none`，一些库会信任它。RFC 9068 明确要求 Resource Server 必须拒绝 `alg` 为 `none` 的 JWT access token。
- Signature valid 仍不代表 audience、expiry 或权限正确。
- 不应把 secret、敏感个人信息或完整目录信息随意塞入 token；JWS 只保证不被篡改，不保证内容保密。

## Connections

- [[Access Token]]
- [[Token Validation]]
- [[Group Claims]]

## Sources

- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519.html)
- [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725.html)
- [RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068.html)
