---
title: Identity Provider
aliases:
  - IdP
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

Identity Provider（IdP）验证用户身份，并向依赖方提供可信 identity assertion。OIDC 中称为 OpenID Provider；SAML 中通常称 IdP。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 身份提供方 | Identity Provider（IdP） | 验证用户并签发身份 assertion 的系统 |
| 授权服务器 | Authorization Server | 向 client 签发 access token 的服务 |
| 依赖方 | Relying Party（RP） | 依赖 IdP 完成认证的应用 |
| 联合 | Federation | 一个 IdP 信任另一个 IdP 的认证结果 |
| 上游 / 下游 IdP | Upstream / Downstream IdP | 被信任的一方 / 信任它的一方 |
| 属性映射 | Attribute Mapping | 把上游的用户属性转换成下游需要的 claims |
| 代理 / 中介 | Broker | 夹在应用和上游 IdP 之间做 federation 的服务 |

## Examples

### Federation visible in a token: `iss` vs `idp`

Microsoft Entra 的 `idp` claim 记录实际完成认证的身份提供方，通常和签发者 `iss` 相同；用户账号不在签发租户时（例如来宾用户）才会不同。官方 v1.0 示例 token 里：

```json
{
  "iss": "https://sts.windows.net/fa15d692-e9c7-4460-a743-29f29522229/",
  "idp": "https://sts.windows.net/72f988bf-86f1-41af-91ab-2d7cd0122247/",
  "tid": "fa15d692-e9c7-4460-a743-29f2956fd429"
}
```

这里 token 由租户 `fa15d692-…` 签发，但用户是由另一个租户 `72f988bf-…` 认证的。排查“token 到底是谁认证的”时，同时看 `iss`、`idp` 和 `tid`。

### The metadata that identifies a provider

OIDC 的 OP 通过 discovery 文档公布自己的身份和端点；你的应用信任的是 `issuer` 加 `jwks_uri` 里的密钥（Microsoft Entra 实际输出，节选）：

```json
{
  "issuer": "https://login.microsoftonline.com/{tenantid}/v2.0",
  "authorization_endpoint": "https://login.microsoftonline.com/common/oauth2/v2.0/authorize",
  "token_endpoint": "https://login.microsoftonline.com/common/oauth2/v2.0/token",
  "jwks_uri": "https://login.microsoftonline.com/common/discovery/v2.0/keys"
}
```

## Allowed Values

### Roles a product can play

| 角色 | 提供什么 | 协议 |
| --- | --- | --- |
| Identity Provider / OpenID Provider | 认证用户，签发 ID token | OIDC（或 SAML） |
| Authorization Server | 向 client 签发 access token | OAuth 2.0 |
| Relying Party | 依赖上面的认证结果 | OIDC |

### Claims that reveal federation

| Claim | 含义 |
| --- | --- |
| `iss` | 签发 token 的 STS 和租户 |
| `idp` | 认证主体的身份提供方；与 `iss` 相同表示没有跨租户 |
| `tid` | token 所在的租户 ID |

## Related but Different Role

OAuth Authorization Server 向 client 签发 access token。一个产品可以同时充当 IdP 和 Authorization Server，但两个角色概念上不同：前者服务登录身份，后者服务 API delegated access。

## Federation

一个 IdP 可以信任另一个 upstream IdP：上游完成员工登录，下游 broker 做 attribute mapping、session 或重新签发 token。此时必须用 token 的 `iss` 和 trust configuration 判断 app 最终信任谁。

```mermaid
flowchart LR
    U[用户] --> App[应用 RP]
    App -->|"信任 iss = 下游"| D["下游 IdP / Broker<br/>属性映射、重新签发 token"]
    D -->|federation| Up["上游 IdP<br/>完成员工登录"]
```

## Implementations

- [[Microsoft Entra ID]]
- [[IBM Security Verify Access]]
- [[Amazon Cognito]] User Pool

## Sources

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [IBM Verify Identity Access — OIDC provider and token validation](https://docs.verify.ibm.com/gateway/docs/verify-access)
- [Amazon Cognito — What is Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)
- [Microsoft Entra access token claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference)
- [Microsoft identity platform access tokens](https://learn.microsoft.com/en-us/entra/identity-platform/access-tokens)
