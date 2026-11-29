---
title: GitHub Forks
tags:
  - CS
  - GitHub
type: concept
source: reading
Status: seed
draft: false
---

## Definition

Fork 是从另一个仓库（upstream）开始的一份复制，但它是一个**独立的仓库**，有自己的设置和权限，同时保持与 upstream 的关联。Fork 和分支不同：分支是一个仓库的一部分，fork 是另一个仓库，有自己的分支、成员、Issue、Pull Request、Actions、标签和 Wiki。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 复刻 | Fork | 与上游关联的独立仓库副本 |
| 上游仓库 | Upstream Repository | 被 fork 的原仓库 |
| 复刻网络 | Fork Network | 上游与所有 fork 组成的集合 |
| 分支 | Branch | 单个仓库内的指针，不是独立仓库 |

## Fork vs Branch

```mermaid
flowchart LR
    U[("upstream 仓库")] -->|fork| F[("你的 fork<br/>独立的设置、Issue、PR、Actions")]
    F -->|"Pull Request"| U
    U --- B["upstream 内部的分支<br/>不是独立仓库"]
```

## Details

- 任何公共仓库都可以被 fork（到个人账号或组织）。
- 迁移时 fork 关系通常会丢：GitHub Enterprise Importer **不迁移 fork 关系**；而 [[GitHub Repository Transfer]] 会让转移的 fork 保持与 upstream 的关联，已有的 fork 也仍然关联。
- 转移时，目标账号不能有同名仓库，**也不能有同一 fork 网络里的仓库**。

## Examples

查看一个克隆的上游关系，通常通过 remote 体现（地址是占位符）：

```bash
$ git remote -v
origin    https://github.com/your-name/project.git (fetch)
upstream  https://github.com/original-owner/project.git (fetch)
```

## Allowed Values

| 迁移方式 | fork 关系 |
| --- | --- |
| Repository Transfer | 保留：fork 仍关联 upstream，upstream 的 fork 也仍关联 |
| GitHub Enterprise Importer | 不迁移 |
| `git push --mirror` 到新仓库 | 新仓库是普通仓库，不是 fork |

## Gotchas

- 不要把 fork 当成备份：fork 和 upstream 是不同仓库，权限和内容各自独立。
- 敏感数据如果存在于某个 fork 里，它在那里仍然可以访问，需要与 fork 的所有者协调，见 [[Git History Rewriting]]。

## Connections

### Related
- [[GitHub Repository Transfer]]
- [[GitHub Enterprise Importer]]
- [[Git Data vs GitHub Metadata]]

## Sources

- [About forks — GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-forks)
- [Transferring a repository — GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository)
- [About migrations between GitHub products — GitHub Docs](https://docs.github.com/en/migrations/using-github-enterprise-importer/migrating-between-github-products/about-migrations-between-github-products)
