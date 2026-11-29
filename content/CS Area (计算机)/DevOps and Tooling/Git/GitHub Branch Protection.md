---
title: GitHub Branch Protection
tags:
  - CS
  - GitHub
type: concept
source: reading
Status: seed
draft: false
---

## Definition

Branch Protection（分支保护）是 GitHub 上对重要分支设置的规则：规定谁可以强推、删除，以及推送前必须满足的条件（评审、状态检查、线性历史等）。它是 **GitHub 的设置，不在 Git 仓库里**，所以迁移后常常需要重新配置。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 分支保护规则 | Branch Protection Rule | 针对分支（或名称模式）的限制和要求 |
| 状态检查 | Status Check | CI 等外部检查的结果 |
| 规则集 | Ruleset | 比分支保护更灵活的规则机制，可多条同时作用 |
| 绕过列表 | Bypass List | 可以绕过规则的角色或人 |
| 线性历史 | Linear History | 要求分支上没有合并提交 |
| 合并队列 | Merge Queue | 排队依次验证和合并 PR |

## How It Gates a Push

```mermaid
flowchart LR
    P[向受保护分支推送或合并] --> R{满足规则?}
    R -->|"评审通过、状态检查通过、线性历史..."| OK[允许]
    R -->|否| X[拒绝]
    F[force push / 删除分支] -->|"默认被禁止"| X
```

## Examples

### Matching branches with a pattern

规则可以用 `fnmatch` 模式匹配多个分支，例如保护所有名称里含 `release` 的分支：

```text
*release*
```

## Allowed Values

### Settings you can enable for a rule

| 设置 |
| --- |
| Require pull request reviews before merging |
| Require status checks before merging |
| Require conversation resolution before merging |
| Require signed commits |
| Require linear history |
| Require merge queue |
| Require deployments to succeed before merging |

默认情况下，每条规则禁止对匹配的分支强推和删除；这些限制默认不适用于管理员和拥有 “bypass branch protections” 权限的角色，可以选择让它们也受约束。同一时间对同一个分支只会有一条分支保护规则生效（Rulesets 没有这个限制）。

## Gotchas

- **迁移时会妨碍操作**：`git push --mirror` 需要强制更新引用，受保护分支会拒绝，要暂时关闭保护，迁移完成后再恢复，见 [[Git Mirror Push]]。清理历史后强推同理，见 [[Git History Rewriting]]。
- 用状态检查做必需条件时，各 workflow 里的 job 名称要唯一，否则会出现含糊的结果、卡住 PR。
- [[GitHub Enterprise Importer]] 可以迁移分支保护（来源是 GitHub Enterprise Server 时），但 Rulesets 不会迁移；[[GitHub Repository Transfer]] 会保留，但私有仓库转到 Free 账号会失去分支保护。

## Connections

### Related
- [[GitHub Teams]]
- [[Git Commit Hash and Signing]]
- [[CODEOWNERS]]
- [[Pull Request Merge Methods]]
- [[Git Data vs GitHub Metadata]]

## Sources

- [About protected branches — GitHub Docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Removing sensitive data from a repository — GitHub Docs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- [About migrations between GitHub products — GitHub Docs](https://docs.github.com/en/migrations/using-github-enterprise-importer/migrating-between-github-products/about-migrations-between-github-products)
