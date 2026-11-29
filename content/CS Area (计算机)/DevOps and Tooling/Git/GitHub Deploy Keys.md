---
title: GitHub Deploy Keys
tags:
  - CS
  - GitHub
type: concept
source: reading
Status: seed
draft: false
---

## Definition

自动化部署脚本需要访问仓库时，GitHub 文档列出了四种管理 SSH 密钥和凭据的方式：SSH agent forwarding、HTTPS 加 OAuth 令牌、**deploy key**、machine user。迁移仓库后，所有依赖旧仓库地址和旧凭据的服务器、CI 都要重新核对。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 部署密钥 | Deploy Key | 授予单个仓库访问权的 SSH 密钥，常用于服务器 |
| SSH 代理转发 | SSH Agent Forwarding | 用本机开发者的 SSH 密钥登录服务器后访问仓库 |
| 机器用户 | Machine User | 专门为自动化创建的 GitHub 账号 |
| 个人访问令牌 | PAT（Personal Access Token） | 以账号身份访问 GitHub API/HTTPS 的令牌 |

## Four Ways to Authenticate Automation

```mermaid
flowchart TD
    A[自动化需要访问仓库] --> B["SSH agent forwarding<br/>用开发者本机的密钥；不能无人值守"]
    A --> C["HTTPS + OAuth token<br/>令牌代表一个账号"]
    A --> D["Deploy key<br/>绑定单个仓库的 SSH 密钥"]
    A --> E["Machine user<br/>独立账号，可访问多个仓库"]
```

## Details

SSH agent forwarding 的优点是不用生成或保管新密钥、服务器上不存密钥；缺点是需要人 SSH 登录，**自动化的部署流程不能用它**。Deploy key 绑定到单个仓库，适合服务器拉代码。

## Examples

### Checking which URL an automation uses

迁移后要检查每个服务器和 CI 配置里的仓库地址：

```bash
$ git remote -v
origin	git@github.com:old-owner/repo.git (fetch)
origin	git@github.com:old-owner/repo.git (push)
$ git remote set-url origin git@github.com:new-owner/repo.git
```

（地址是说明用途的占位符。）

## Allowed Values

| 方式 | 凭据 | 适用 |
| --- | --- | --- |
| SSH agent forwarding | 开发者本机的 SSH 密钥 | 手动部署、项目早期 |
| HTTPS + OAuth token | 令牌 | 不方便用 SSH 时 |
| Deploy key | 绑定单个仓库的 SSH 密钥 | 服务器自动拉取单个仓库 |
| Machine user | 独立账号的 SSH 密钥或令牌 | 一个服务器要访问多个仓库 |

## Gotchas

- [[GitHub Repository Transfer]] 会保留 deploy key；通过 [[Git Mirror Push]] 或 [[GitHub Enterprise Importer]] 迁移则不会带走（GEI 不迁移用户的 SSH key、签名 key 和令牌），要在新仓库重新添加。
- 部署密钥一旦泄露，只影响它所在的仓库；个人令牌泄露影响整个账号，所以要最小权限。
- 迁移后记得撤销旧仓库上不再使用的 deploy key，避免旧仓库仍可被拉取。

## Connections

### Related
- [[Git Remote and Refspec]]
- [[Git Data vs GitHub Metadata]]

## Sources

- [Managing deploy keys — GitHub Docs](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys)
- [About migrations between GitHub products — GitHub Docs](https://docs.github.com/en/migrations/using-github-enterprise-importer/migrating-between-github-products/about-migrations-between-github-products)
- [Transferring a repository — GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository)
