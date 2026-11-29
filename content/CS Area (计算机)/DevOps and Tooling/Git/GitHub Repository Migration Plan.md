---
title: GitHub Repository Migration Plan
tags:
  - CS
  - Git
  - GitHub
type: concept
source: work
Status: seed
draft: true
---

> [!warning] 通用计划 + 已知的项目条件
> 阶段部分是根据 GitHub 和 Git 官方文档整理的**通用模板**，不是你们实际计划的转录。已经知道的项目条件写在下面的 “This Migration” 里，其余没有确认的信息在文末 “To Fill In” 里。

## Purpose

迁移 GitHub 仓库时会涉及很多 Git 和 GitHub 概念。这篇笔记把迁移的各阶段和每个阶段用到的概念串起来，当作其他笔记的**入口和索引**：阶段里每遇到一个概念，就链接到它的原子笔记。

## This Migration

已知条件（来自你的描述）：

| 项目 | 情况 | 对计划的影响 |
| --- | --- | --- |
| 源和目标 | GitHub Enterprise → GitHub Enterprise；具体是 GHEC 还是 GHES 未确认，见 [[GitHub Enterprise Cloud vs Server]] | 是不是**同一个实例**决定能否用 Transfer，见下方决策 |
| 仓库数 | 1 个 | 不需要批量脚本，可以逐步手工验证 |
| 原因 | 合规，更换所有权（ownership） | 目标的访问控制、审计比数据本身更重要 |
| Actions secrets 等 | 由公司的 CDK 管理；迁移后 CDK 的使用方式和版本可能不同，由新的 DevOps 团队告知 | 不需要从源仓库迁移 secrets；目标侧怎么配置等新 DevOps 团队的指引 |
| Issue / PR | 不保留，新的在目标重新产生；Issue 本来在 Jira 里维护 | 不需要迁移元数据，Transfer / GEI 的主要优势（保留 Issue、PR）用不上，只需要迁移 Git 数据，可以考虑 [[Git Mirror Push]] |
| LFS、子模块 | 没有 | 可以略过 [[Git LFS]]、[[Git Submodule]] 的步骤 |
| 用户组 | 新的 GitHub 团队，现有开发者被加入 | 要在目标建团队并授权，见 [[GitHub Teams]]、[[CODEOWNERS]]、[[GitHub Branch Protection]] |

### Which method?

```mermaid
flowchart TD
    Q1{"源和目标是同一个<br/>GitHub 实例 / 同一个企业?"}
    Q1 -->|是| TR["GitHub Repository Transfer<br/>Issue / PR / Wiki 都跟着走，旧地址重定向"]
    Q1 -->|否: 两个实例| Q2{"目标是 GitHub Enterprise Cloud?"}
    Q2 -->|是| GEI["GitHub Enterprise Importer<br/>GHES 3.4.1+ 或 GitHub.com 作为来源"]
    Q2 -->|否, 目标是 GHES| MR["git clone --bare + push --mirror<br/>只迁移 Git 数据，Issue / PR 要另想办法"]
    TR --> T2["之后重新配置团队、分支保护"]
    GEI --> T2
    MR --> T2
```

Transfer 的限制：GitHub.com 的仓库只能转给 GitHub.com 上的其他所有者；GHES 的仓库只能转给**同一个 GHES 实例**内的所有者，见 [[GitHub Repository Transfer]]。如果只是在同一个实例里把仓库从一个组织换到另一个组织，Transfer 是保真度最高、操作最少的方式；跨实例才需要 GEI 或 mirror。

### If the target repo already has commits

目标仓库里已经有提交（比如创建时勾选了 README、LICENSE）会让 `--mirror` 变危险，见 [[Git Mirror Push]]。按顺序判断：

1. 目标里的提交是不是只有自动生成的初始提交？**是 → 删掉重建空仓库**，不要合并无关历史。
2. 目标里有需要保留的真实提交？先把旧历史推到 `legacy/*` 前缀的分支，目标原有 `main` 不动。
3. 需要把两段历史连成一条？在**本地**合并（GitHub 的 PR 在两条历史没有共同祖先时很可能无法创建），见 [[Git Unrelated Histories]]，选择合并方式见 [[Git Merge Strategies]]：

| 想要的结果 | 做法 | 代价 |
| --- | --- | --- |
| 保留双方文件，同名文件人工决定 | `git merge --allow-unrelated-histories` 并解决冲突 | 需要人工，容易出错 |
| 冲突自动偏向旧仓库 | 加 `-X theirs` | 冲突块被悄悄替换，要检查 diff |
| 只让旧历史“可追溯”，文件保持目标的 | `-s ours --allow-unrelated-histories` | 旧文件不在工作树，只能在旧提交里看 |

### What has to be rebuilt

按你的条件，迁移后需要手工核对的集中在访问控制，而不是 secrets：

- 目标组织的团队已创建，成员已加入，对仓库有 write 权限。
- `CODEOWNERS` 里的 `@old-org/team` 改成 `@new-org/team`。
- 分支保护里的评审要求、bypass 名单、“Restrict who can push” 指向新团队。
- 开发者的签名公钥是否要在新实例重新登记，见 [[Git Commit Hash and Signing]]。
- 新的 CDK 配置（仓库全名、OIDC 的 `sub` 条件、webhook、部署连接）等新 DevOps 团队告知后再对接；旧 CDK 里引用旧仓库路径的地方不再沿用。
- 本地克隆和 CI：`git remote set-url origin NEW_URL`。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 仓库迁移 | Repository Migration | 把仓库及其历史、元数据和设置搬到新位置 |
| 源 / 目标 | Source / Destination | 迁出的位置 / 迁入的位置 |
| 保真度 | Fidelity | 迁移后保留了多少源的内容和设置 |
| 冻结 | Freeze | 迁移期间暂停对源仓库的写入 |
| 切换 | Cutover | 团队正式开始使用新仓库的时间点 |
| 回滚 | Rollback | 迁移出问题时恢复到使用源仓库 |
| 试运行 | Trial Run | 正式迁移前的演练 |

## Phases

```mermaid
flowchart LR
    P0["0. 盘点<br/>Inventory"] --> P1["1. 选方案<br/>Strategy"]
    P1 --> P2["2. 迁移前准备<br/>Prepare"]
    P2 --> P3["3. 试运行<br/>Trial run"]
    P3 --> P4["4. 冻结并正式迁移<br/>Freeze + Migrate"]
    P4 --> P5["5. 验证<br/>Verify"]
    P5 --> P6["6. 切换<br/>Cutover"]
    P6 --> P7["7. 收尾<br/>Decommission"]
    P6 -.->|"出问题"| RB["回滚<br/>Rollback"]
```

## Phase 0: Inventory

先弄清楚要迁移什么：

| 要盘点的 | 要回答的问题 | 相关概念 |
| --- | --- | --- |
| 仓库清单 | 有多少个？大小？是否有 fork？ | [[GitHub Forks]] |
| 大文件 | 是否使用 Git LFS？有无超过限制的文件？ | [[Git LFS]] |
| 历史 | 有无需要清理的密钥或大文件？ | [[Git History Rewriting]] |
| 子模块 | 是否依赖其他仓库？ | [[Git Submodule]] |
| 元数据 | Issue、PR、Wiki、Release 要不要迁移？ | [[Git Data vs GitHub Metadata]] |
| 设置 | 分支保护、Webhook、Secrets、Deploy key、CODEOWNERS | [[GitHub Branch Protection]]、[[CODEOWNERS]]、[[GitHub Deploy Keys]] |
| 使用方 | 哪些 CI、服务器、脚本、文档引用了旧地址？ | [[Git Remote and Refspec]] |
| 标签与发布 | 发布版本靠哪些标签？ | [[Git Tag]] |

## Phase 1: Choose the Strategy

```mermaid
flowchart TD
    Q1{"源和目标都在 GitHub.com,<br/>只是换所有者?"}
    Q1 -->|是| TR["GitHub Repository Transfer<br/>保留元数据最多"]
    Q1 -->|否| Q2{"目标是 GitHub Enterprise Cloud,<br/>并且需要 Issue / PR 等元数据?"}
    Q2 -->|是| GEI["GitHub Enterprise Importer<br/>先试运行"]
    Q2 -->|否| MR["git clone --bare + git push --mirror<br/>只迁移 Git 数据"]
    GEI --> X["再手工重建<br/>GEI 不迁移的设置"]
    MR --> X
```

| 方案 | 带走什么 | 限制 |
| --- | --- | --- |
| [[GitHub Repository Transfer]] | Git 数据、Issue、PR、Wiki、Star、Watcher、Webhook、Secret、Deploy Key；旧地址重定向 | 只能在 GitHub.com 内部 |
| [[GitHub Enterprise Importer]] | Git 历史、PR、Issue、Wiki 等，目标是 GitHub Enterprise Cloud | 不迁移 Actions secrets、LFS 对象、stars、Rulesets 等 |
| [[Git Mirror Push]] | 全部 Git 数据（所有分支和标签） | 不含任何 GitHub 元数据；`refs/pull/*` 推送会失败 |

## Phase 2: Prepare

- 如果要清理历史，先**轮换**要清除的密钥，再用 [[Git History Rewriting]] 清理，然后强推（会改变所有 SHA）。
- 在目标创建**空的**仓库（`push --mirror` 的前提）。
- 准备凭据：GEI 需要源和目标各一个 PAT；mirror 需要能推送到目标的凭据。见 [[GitHub Enterprise Importer]]、[[GitHub Deploy Keys]]。
- 列出需要手工重建的设置清单（来自 Phase 0）。
- 通知所有使用者迁移计划和冻结时间。
- 准备回滚方案（保留源仓库）。

## Phase 3: Trial Run

- GEI 支持**可重复的试运行**，官方强烈建议先试运行，并尽快在试运行之后做正式迁移。
- 对 mirror 方案，也可以先推送到一个临时目标仓库。
- 检查迁移日志，确认缺了什么（详见 [[Git Data vs GitHub Metadata]]）。

## Phase 4: Freeze and Migrate

1. 冻结源仓库：暂停合并 PR、关闭自动化推送。
2. 用选定的方案做正式迁移。
3. 如果有受保护分支阻止强制更新，**暂时关闭保护**，迁移后恢复。见 [[GitHub Branch Protection]]。

### Mirror example

```bash
git clone --bare https://github.com/OLD-OWNER/REPO.git
cd REPO.git
git lfs fetch --all                                         # 仅当使用 Git LFS
git push --mirror https://github.com/NEW-OWNER/REPO.git
git lfs push --all https://github.com/NEW-OWNER/REPO.git   # 仅当使用 Git LFS
```

### GEI example

```bash
gh extension install github/gh-gei
export GH_SOURCE_PAT="SOURCE-TOKEN"
export GH_PAT="TARGET-TOKEN"
gh gei migrate-repo --github-source-org OLD-ORG --source-repo REPO --github-target-org NEW-ORG --target-repo REPO
```

## Phase 5: Verify

分三层检查：Git 数据、元数据、设置。

### Git data

引用和提交数应当一致（没有重写历史时，SHA 也应一致；重写过历史则 SHA 不同，要用内容比较）：

```bash
git ls-remote --heads --tags OLD_URL | sort > old.txt
git ls-remote --heads --tags NEW_URL | sort > new.txt
diff old.txt new.txt               # 没有输出，说明分支和标签的哈希完全一致
git rev-list --count --all         # 在两个克隆里分别运行，比较提交总数
```

`git ls-remote` 列出远程仓库的引用，`--heads` 和 `--tags` 限制只看分支和标签；`git rev-list --count --all` 输出可达提交的数量。

### Metadata and settings checklist

| 检查项 | 怎么验证 |
| --- | --- |
| 默认分支 | 目标仓库的默认分支是否正确 |
| 标签 / Release | 重要版本的标签是否都在 |
| LFS 对象 | 克隆后 `git lfs` 能取到文件，不只是指针 |
| Issue / PR 数量 | 与源的数量对比（GEI 或 Transfer） |
| 分支保护 / Rulesets | 目标上已重新配置 |
| Webhook | 已启用并指向正确服务 |
| Secrets / variables / environments | 已重新创建，CI 能跑通 |
| Deploy key / 令牌 | 已在新仓库添加，旧的已撤销 |
| CODEOWNERS 引用的团队 | 在新组织中存在且有权限 |
| 子模块 URL | `.gitmodules` 指向新地址 |

## Phase 6: Cutover

- 通知团队新地址；所有人更新本地克隆：

```bash
git remote set-url origin NEW_URL
git remote -v
```

- 更新 CI、部署脚本、文档、`.gitmodules` 里的地址。
- 在 [[GitHub Repository Transfer]] 的情况下旧地址有重定向，但仍应更新。
- 把源仓库设为只读或归档，避免有人继续往旧地方推送。

## Phase 7: Decommission

- 观察一段时间，没有问题后再删除源仓库。
- 撤销不再需要的凭据和 Webhook。
- 记录迁移结果和遗留问题。

## Rollback

- 在切换之前，源仓库一直保持完整、可用，回滚就是继续使用它。
- 切换之后，如果新仓库有了新提交，要先把新提交同步回源，再恢复使用，所以越早发现问题越好。
- 保留迁移日志和验证清单，便于定位问题。

## Concept Map

```mermaid
flowchart TD
    VC[Version Control] --> OM[Git Object Model]
    OM --> BR[Git Branch and HEAD]
    OM --> TG[Git Tag]
    BR --> MG[Git Merge]
    BR --> RB[Git Rebase]
    BR --> RM[Git Remote and Refspec]
    RM --> CL[Git Clone Types]
    CL --> MP[Git Mirror Push]
    RB --> HR[Git History Rewriting]
    MG --> PRM[Pull Request Merge Methods]
    MG --> UH[Unrelated Histories]
    UH --> MS[Merge Strategies]
    MS --> PLAN
    OM --> CH[Commit Hash and Signing]
    TM[GitHub Teams] --> PLAN
    MP --> PLAN[Migration Plan]
    HR --> PLAN
    LFS[Git LFS] --> PLAN
    SM[Git Submodule] --> PLAN
    TR[Repository Transfer] --> PLAN
    GEI[Enterprise Importer] --> PLAN
    MD[Git Data vs GitHub Metadata] --> PLAN
    BP[Branch Protection] --> PLAN
    CO[CODEOWNERS] --> PLAN
    DK[Deploy Keys] --> PLAN
    FK[Forks] --> PLAN
```

## To Fill In

请补充这几项，我会把它们写进这份计划：

1. 源和目标是**同一个实例**吗？是 GHEC 还是 GHES？（被告知“不能使用”的是哪一种？）
2. 目标仓库是**新建的空仓库**，还是已经有提交？有的话是什么提交？
3. 允许的冻结时间窗口？
4. 是否要先清理历史（密钥、大文件）？
5. 新团队的名字、权限，哪些团队是代码所有者，分支保护现在的规则是什么？
6. 新的 CDK 配置方式（等新 DevOps 团队告知）。
7. 签名提交是否强制（Require signed commits）？

已确认：Issue 和 PR 不保留（Issue 在 Jira 里）；没有 LFS 和子模块；只有 1 个仓库；原因是合规加更换 ownership。

## Connections

### Concepts
- [[Version Control]]
- [[Git Object Model]]
- [[Git Branch and HEAD]]
- [[Git Merge]]
- [[Git Rebase]]
- [[Git Remote and Refspec]]
- [[Git Clone Types]]
- [[Git Mirror Push]]
- [[Git Tag]]
- [[Git LFS]]
- [[Git History Rewriting]]
- [[Git Merge Strategies]]
- [[Git Unrelated Histories]]
- [[Git Commit Hash and Signing]]
- [[Git Submodule]]
- [[Pull Request Merge Methods]]

### GitHub
- [[GitHub Repository Transfer]]
- [[GitHub Enterprise Importer]]
- [[Git Data vs GitHub Metadata]]
- [[GitHub Branch Protection]]
- [[CODEOWNERS]]
- [[GitHub Deploy Keys]]
- [[GitHub Forks]]
- [[GitHub Teams]]
- [[GitHub Enterprise Cloud vs Server]]

## Sources

- [Duplicating a repository — GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository)
- [Transferring a repository — GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository)
- [About GitHub Enterprise Importer — GitHub Docs](https://docs.github.com/en/migrations/using-github-enterprise-importer/understanding-github-enterprise-importer/about-github-enterprise-importer)
- [About migrations between GitHub products — GitHub Docs](https://docs.github.com/en/migrations/using-github-enterprise-importer/migrating-between-github-products/about-migrations-between-github-products)
- [Migrating repositories from GitHub.com to GitHub Enterprise Cloud — GitHub Docs](https://docs.github.com/en/migrations/using-github-enterprise-importer/migrating-between-github-products/migrating-repositories-from-githubcom-to-github-enterprise-cloud)
- [git-ls-remote](https://git-scm.com/docs/git-ls-remote)
- [git-rev-list](https://git-scm.com/docs/git-rev-list)
- [git-remote](https://git-scm.com/docs/git-remote)
- [git-merge](https://git-scm.com/docs/git-merge)
- [About organization teams — GitHub Docs](https://docs.github.com/en/organizations/organizing-members-into-teams/about-teams)
