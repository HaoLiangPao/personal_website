---
title: Git Data vs GitHub Metadata
tags:
  - CS
  - Git
  - GitHub
type: concept
source: reading
Status: seed
draft: false
---

## Definition

迁移一个 GitHub 仓库时，最重要的区分是：哪些东西**是 Git 的数据**（存在 Git 对象库和引用里，复制仓库就能带走），哪些是 **GitHub 在 Git 之上的元数据和设置**（Issue、Pull Request、Wiki、分支保护、Secrets……不在 Git 里，复制 Git 仓库带不走）。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| Git 数据 | Git Data | 提交、树、blob、分支、标签，随 `git clone`/`push --mirror` 复制 |
| GitHub 元数据 | GitHub Metadata | Issue、PR、评论、Wiki、Release 页面、Star 等 |
| 仓库设置 | Repository Settings | 分支保护、Webhook、Secrets、Deploy Key、Actions 配置等 |
| 迁移保真度 | Migration Fidelity | 目标里保留了多少源的数据和设置 |

## Where Things Live

```mermaid
flowchart TD
    subgraph G["Git 数据: git clone / push --mirror 能带走"]
        G1[commit / tree / blob]
        G2[分支 refs/heads]
        G3[标签 refs/tags]
    end
    subgraph L["需要单独处理"]
        L1["Git LFS 对象"]
        L2["子模块指向的仓库"]
    end
    subgraph M["GitHub 元数据: 需要 Transfer 或 GEI"]
        M1[Issue / Pull Request / 评论]
        M2[Wiki / Release 页面]
        M3[Star / Watcher / Fork 关系]
    end
    subgraph S["仓库设置和凭据: 通常要重新配置"]
        S1[分支保护 / Rulesets]
        S2[Webhook / Deploy Key]
        S3[Actions secrets / variables / environments]
        S4[CODEOWNERS 文件在仓库里，属于 Git 数据]
    end
```

## Comparison by Method

| 内容 | `git push --mirror` | GitHub Enterprise Importer | Repository Transfer |
| --- | --- | --- | --- |
| 提交、分支、标签 | 是 | 是 | 是（本来就不动） |
| Git LFS 对象 | 需 `git lfs` 单独处理 | 不迁移 | 自动在后台移动 |
| Issue / PR / Wiki | 否 | 是 | 是 |
| Star / Watcher | 否 | 否 | 是 |
| 分支保护 | 否 | 是（GHES 来源） | 保留 |
| Rulesets | 否 | 否 | 保留 |
| Actions secrets / variables / environments | 否 | 否 | Secrets 保留 |
| Webhook | 否 | 迁移后需重新启用 | 保留 |
| Deploy Key | 否 | 不迁移用户的 SSH key | 保留 |
| Fork 关系 | 否 | 否 | 保留 |

表中 “保留” 和 “是/否” 来自 GitHub 官方文档对各方式的描述，细节以官方页面为准。

## Examples

`CODEOWNERS`、`.github/workflows/*.yml` 这类文件**在仓库里**，随 Git 数据一起走；而 Actions 要用的 secrets 不在仓库里。判断一个东西是哪一类，可以问：它出现在 `git clone` 出来的目录里吗？

```text
my-repo/
├── .github/
│   ├── CODEOWNERS          ← Git 数据：会被带走
│   └── workflows/ci.yml    ← Git 数据：会被带走
└── src/
```

而下面这些在 GitHub 网站的 Settings 里配置，不在目录里：分支保护规则、Secrets and variables、Webhooks、Deploy keys、Pages 设置。

## Gotchas

- 迁移后“代码都在”不等于“服务能工作”：CI 缺 secrets、Webhook 没启用、分支保护缺失，都会让流程悄悄失效。
- 最容易被遗漏的是 Actions secrets 和 environments，它们在 [[GitHub Enterprise Importer]] 的“不迁移”列表里，要重新创建。
- 把需要手工重建的设置先做成清单，在迁移计划里逐项验证。

## Connections

### Methods
- [[Git Mirror Push]]
- [[GitHub Enterprise Importer]]
- [[GitHub Repository Transfer]]

### Settings
- [[GitHub Branch Protection]]
- [[CODEOWNERS]]
- [[GitHub Deploy Keys]]
- [[Git LFS]]

## Sources

- [About migrations between GitHub products — GitHub Docs](https://docs.github.com/en/migrations/using-github-enterprise-importer/migrating-between-github-products/about-migrations-between-github-products)
- [Transferring a repository — GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository)
- [Duplicating a repository — GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository)
