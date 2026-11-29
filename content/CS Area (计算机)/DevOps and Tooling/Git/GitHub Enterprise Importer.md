---
title: GitHub Enterprise Importer
tags:
  - CS
  - GitHub
type: concept
source: reading
Status: seed
draft: false
---

## Definition

GitHub Enterprise Importer（GEI）是 GitHub 提供的迁移工具，把仓库连同 Git 历史和大部分 GitHub 元数据（Pull Request、Issue 等）迁移到 GitHub Enterprise Cloud。可以逐个仓库迁移，或者在来源是 GitHub.com 时按组织迁移。推荐用 GitHub CLI 的 `gh gei` 扩展，高级用户也可以用 API。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 企业导入器 | GitHub Enterprise Importer（GEI） | 迁移到 GitHub Enterprise Cloud 的工具 |
| 迁移来源 | Migration Source | 数据从哪里来 |
| 迁移目标 | Migration Destination | GitHub Enterprise Cloud（GitHub.com 或 GHE.com） |
| 试运行 | Trial Run | 正式迁移前，可多次执行的演练 |
| 迁移日志 | Migration Log | 迁移完成后在目标仓库里创建的 Issue，记录非致命错误 |
| 个人访问令牌 | PAT（Personal Access Token） | 迁移时分别用于源和目标的认证凭据 |

## Supported Sources

GEI 支持迁移到 GitHub Enterprise Cloud（GitHub.com 或 GHE.com），来源包括：Azure DevOps Cloud、Bitbucket Server 和 Data Center 5.14+、GitHub.com、GitHub Enterprise Server 3.4.1+、GHE.com（仅当目标是 GHE.com 上另一个 enterprise）、GitLab。

## Flow

```mermaid
flowchart LR
    S["源: GitHub.com / GHES / ..."] -->|"GH_SOURCE_PAT"| G["GEI<br/>gh gei migrate-repo"]
    G -->|"GH_PAT"| D["目标: GitHub Enterprise Cloud"]
    G --> L["目标仓库里的 Migration Log Issue"]
```

## Examples

### Install and authenticate

```bash
gh extension install github/gh-gei
export GH_PAT="TOKEN"          # 目标组织的个人访问令牌
export GH_SOURCE_PAT="TOKEN"   # 源组织的个人访问令牌
```

### Migrating one repository

```bash
gh gei migrate-repo \
  --github-source-org SOURCE \
  --source-repo CURRENT-NAME \
  --github-target-org DESTINATION \
  --target-repo NEW-NAME
```

### Migrating many repositories

```bash
gh gei generate-script --github-source-org SOURCE --github-target-org DESTINATION --output FILENAME
```

生成的是一个迁移脚本；可以排队多个迁移，同时最多运行 5 个仓库迁移。取消迁移用 `gh gei abort-migration --migration-id MIGRATION-ID`。

## Allowed Values

### Selected `migrate-repo` options

| 选项 | 含义 |
| --- | --- |
| `--github-source-org` | 源组织 |
| `--source-repo` | 源仓库名 |
| `--github-target-org` | 目标组织 |
| `--target-repo` | 目标仓库名；省略时沿用源仓库名 |
| `--target-repo-visibility` | `private`（默认）、`public` 或 `internal` |
| `--skip-releases` | 仓库的 releases 数据超过 10 GB 时用来跳过 releases |
| `--target-api-url` | 迁移到 GHE.com 时需要，如 `https://api.octocorp.ghe.com` |

### What is migrated (from GitHub Enterprise Server 3.5.0+)

Git 源码（含提交历史）、Pull Request、Issue、里程碑、Wiki、GitHub Actions 工作流、提交评论、Webhook（迁移后需要重新启用）、分支保护、GitHub Pages 设置、Releases、附件，以及相关的用户历史。

### What is **not** migrated

审计日志、Code scanning 结果、Codespaces 和 Dependabot 的 secrets 与告警、提交状态检查、仓库级 Discussions、评论的编辑历史、fork 关系、**GitHub Actions 的 secrets、variables、environments、runners、artifacts 和运行历史**、GitHub Apps 及其安装、**Git LFS 对象和大二进制文件**、Packages、新版 Projects、仓库的 stars 和 watchers、Rulesets、Tag protection、用户对仓库的访问权限、用户的资料和 SSH key 及令牌、Webhook 的 secret、仓库的自定义属性等。完整、最新的列表以官方页面为准。

## Gotchas

- **强烈建议先做试运行**，可以重复演练，再尽快做正式迁移。
- 迁移完成后检查目标仓库里的 “Migration Log” Issue；非致命错误（比如一条 PR 评论没能迁移）不会让整个迁移失败。
- 如果源仓库有 Rulesets 并且阻止了迁移，需要设置 ruleset bypass。
- 提交者和评论者的身份归属要处理（用户映射），否则历史里的作者是占位身份。
- 与 [[GitHub Repository Transfer]] 的区别：Transfer 只能在 GitHub.com 内部进行、保留的元数据更多；GEI 用来跨产品迁移，但上面这些数据需要手工重建，见 [[Git Data vs GitHub Metadata]]。

## Connections

### Compared with
- [[GitHub Repository Transfer]]
- [[Git Mirror Push]]

### Related
- [[Git Data vs GitHub Metadata]]
- [[Git LFS]]
- [[GitHub Branch Protection]]

## Sources

- [About GitHub Enterprise Importer — GitHub Docs](https://docs.github.com/en/migrations/using-github-enterprise-importer/understanding-github-enterprise-importer/about-github-enterprise-importer)
- [About migrations between GitHub products — GitHub Docs](https://docs.github.com/en/migrations/using-github-enterprise-importer/migrating-between-github-products/about-migrations-between-github-products)
- [Migrating repositories from GitHub.com to GitHub Enterprise Cloud — GitHub Docs](https://docs.github.com/en/migrations/using-github-enterprise-importer/migrating-between-github-products/migrating-repositories-from-githubcom-to-github-enterprise-cloud)
