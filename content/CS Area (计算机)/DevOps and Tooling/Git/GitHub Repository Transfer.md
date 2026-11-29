---
title: GitHub Repository Transfer
tags:
  - CS
  - GitHub
type: concept
source: reading
Status: seed
draft: false
---

## Definition

GitHub Repository Transfer 把一个仓库转移给另一个用户或组织账号。它保留的东西最多：Issue、Pull Request、Wiki、Star、Watcher、Webhook、Secret、Deploy Key 都会随仓库一起过去，旧地址自动重定向。限制是**只能在同一个 GitHub 实例内转移**：GitHub.com 上的仓库只能转给 GitHub.com 上的其他所有者；GitHub Enterprise Server 上的仓库只能转给**同一个 GHES 实例**内的所有者。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 仓库转移 | Repository Transfer | 把仓库所有权转给另一个账号 |
| 新所有者 | New Owner | 接收仓库的用户或组织 |
| 重定向 | Redirect | 旧的网页和 Git 地址自动指向新位置 |
| 退役名称 | Retired Name | GitHub 永久保留、不能再被使用的 `owner/repo` 组合 |
| 复刻网络 | Fork Network | 仓库及其 fork 构成的关联网络 |

## What Moves and What Does Not

```mermaid
flowchart LR
    R["源仓库<br/>old-owner/repo"] -->|Transfer| T["新仓库<br/>new-owner/repo"]
    R -.->|"旧地址自动重定向"| T
    subgraph K["随仓库转移"]
        K1[Issue / PR / Wiki]
        K2[Star / Watcher]
        K3[Webhook / Secret / Deploy Key]
        K4[Git LFS 对象（后台移动）]
        K5[Fork 关系]
    end
    subgraph X["可能受影响"]
        X1[GitHub Pages 站点不重定向]
        X2[Packages 可能转移或断开]
        X3[Issue 受理人在跨账号时可能被清除]
    end
```

## Details

- 要转移，必须是仓库管理员；目标账号不能有同名仓库或同一 fork 网络中的仓库；转到组织需要有创建仓库的权限。
- 原所有者会被加为新仓库的 collaborator。
- 访问旧地址（网页、`git clone`、`git fetch`、`git push`）会重定向到新位置。**如果之后在旧位置新建了同名仓库或 fork，重定向会被永久删除。**
- 个人账号转给个人账号时，issue 受理人保持不变；个人转组织时，不属于该组织成员的受理人会被清除。
- 如果仓库在转移前一周有超过 100 次克隆或 100 次 Actions 使用，或包含 GitHub Marketplace 的 Action，GitHub 会永久退役这个 `owner/repo` 组合。
- 私有仓库转给 GitHub Free 的个人或组织账号，会失去分支保护和 GitHub Pages 等功能。
- GitHub.com 上的仓库只能转移给 GitHub.com 上的其他所有者；GHES 上的仓库只能转移给**同一个 GHES 实例**内的所有者（官方文档指向从 GHES 迁到 GHEC 的迁移文档）。**不能用转移的方式把仓库搬到别的实例或别的 GitHub 产品**，那种情况用 [[GitHub Enterprise Importer]] 或 [[Git Mirror Push]]。
- 转给组织后，该组织的默认仓库权限和默认成员权限会适用于这个仓库；团队需要在目标组织里重新授权，见 [[GitHub Teams]]。

## Examples

### Updating a local clone

重定向可以用，但官方强烈建议把本地克隆指向新地址：

```bash
git remote set-url origin NEW_URL
```

## Allowed Values

| 转移场景 | issue 受理人 | 其他 |
| --- | --- | --- |
| 个人 → 个人 | 保持不变 | 原所有者和协作者自动成为新仓库的协作者 |
| 个人 → 组织 | 组织成员的受理人保留，其余清除 | 只有组织所有者能创建新的受理人 |
| 组织 → 个人 | 受影响 | 只读协作者不会被转移；issue types 全部移除 |
| 组织 → 组织 | — | 目标组织有匹配的 issue type 才保留，否则移除 |

## Gotchas

- 转移之后原来的 URL 靠重定向工作，但这是一种便利而不是契约，应更新所有引用（CI、文档、Submodule 的 URL），见 [[Git Submodule]]。
- 转移不改变 Git 数据，所有 SHA 保持不变。
- 组织内的默认权限和成员权限会在转移后适用于该仓库。

## Connections

### Compared with
- [[GitHub Enterprise Importer]]
- [[Git Mirror Push]]

### Related
- [[Git Data vs GitHub Metadata]]
- [[GitHub Forks]]

## Sources

- [Transferring a repository — GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository)
