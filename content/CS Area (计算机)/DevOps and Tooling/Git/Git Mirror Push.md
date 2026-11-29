---
title: Git Mirror Push
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

`git push --mirror` 把本地仓库 `refs/` 下**所有**引用镜像到远程：新增的会推送，被更新的会强制更新，被删除的会从远程删除。它是把完整仓库（所有分支、所有标签）复制到另一个 Git 主机的标准手段，也是最基础的迁移方式。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 镜像推送 | Mirror Push | 推送所有引用，并让远程与本地一致 |
| 引用 | Ref | 分支、标签等指向提交的名字 |
| 强制更新 | Force Update | 不要求快进，直接覆盖 |
| 隐藏引用 | Hidden / Read-only Ref | GitHub 上的 `refs/pull/*`，只读，不能被推送覆盖 |
| 干跑 | Dry Run | 只模拟、不真正发送 |
| 修剪 | Prune | 删除远程上本地没有对应的引用 |

## How It Works

```mermaid
sequenceDiagram
    participant S as 源仓库
    participant W as 临时本地副本
    participant T as 目标仓库（需先创建好）
    W->>S: git clone --bare（取得所有分支、标签）
    W->>T: git push --mirror（把 refs/ 下的一切镜像过去）
    Note over W,T: 若用 Git LFS，还要 git lfs fetch --all 和 git lfs push --all
    W->>W: 删除临时副本
```

## Examples

### GitHub's recommended recipe

GitHub 文档的“复制仓库”步骤（先在 GitHub 上创建空的目标仓库）：

```bash
git clone --bare https://github.com/EXAMPLE-USER/OLD-REPOSITORY.git
cd OLD-REPOSITORY
git push --mirror https://github.com/EXAMPLE-USER/NEW-REPOSITORY.git
cd ..
rm -rf OLD-REPOSITORY
```

### With Git LFS

仓库包含 Git LFS 对象时，在 `push --mirror` 前后多两步：

```bash
git clone --bare https://github.com/EXAMPLE-USER/OLD-REPOSITORY.git
cd OLD-REPOSITORY
git lfs fetch --all
git push --mirror https://github.com/EXAMPLE-USER/NEW-REPOSITORY.git
git lfs push --all https://github.com/EXAMPLE-USER/NEW-REPOSITORY.git
```

### Keeping a mirror up to date

持续镜像：克隆 mirror，设置推送地址，之后定期 fetch 再 push：

```bash
git clone --mirror https://github.com/EXAMPLE-USER/REPOSITORY-TO-MIRROR.git
cd REPOSITORY-TO-MIRROR
git remote set-url --push origin https://github.com/EXAMPLE-USER/MIRRORED
git fetch -p origin
git push --mirror
```

### The `refs/pull/*` failure

GitHub 把 `refs/pull/*` 标成只读。把一个从 GitHub 克隆来的仓库用 `--mirror` 推回 GitHub 时，这些引用会推送失败，GitHub 文档里的描述是：命令“will fail to push any refs starting with refs/pull/”。其他引用推送失败通常是因为开启了分支保护，需要暂时关闭，见 [[GitHub Branch Protection]]。

## When the Target Already Has Commits

`--mirror` 的语义是让**目标和本地完全一致**，所以目标里已有的提交会被覆盖。本地实验（目标 `main` 上已有一个 `Initial commit` 系列的历史，再从旧仓库 `--mirror` 推送）：

```bash
$ git push --mirror tgt
To ../tgt.git
 + 8c82bcb...4b620a2 main -> main (forced update)
```

目标 `main` 被强制更新成旧仓库的历史，原来的提交不再被任何分支引用。所以**目标已有内容时不要直接 `--mirror`**。可选的做法：

```mermaid
flowchart TD
    Q{"目标仓库里的提交<br/>需要保留吗?"}
    Q -->|"不需要（比如只有自动生成的 README）"| A["删除并重建空仓库，再 --mirror<br/>最简单"]
    Q -->|需要| B["把旧历史推到带前缀的引用<br/>refs/heads/legacy/*"]
    B --> C{"需要和 main 连成一条历史吗?"}
    C -->|不需要| D["两段历史并存<br/>旧的只读归档"]
    C -->|需要| E["本地 merge --allow-unrelated-histories<br/>见 Git Unrelated Histories"]
```

带前缀地推送（本地实验验证过）：

```bash
$ git push tgt 'refs/heads/*:refs/heads/legacy/*'
 * [new branch]      main -> legacy/main
$ git push tgt 'refs/tags/*:refs/tags/legacy-*'    # 标签也加前缀，避免和目标已有标签重名
```

这样旧仓库的所有分支都放进了目标的 `legacy/` 命名空间，目标原有的 `main` 不受影响。要把两段历史连起来，见 [[Git Unrelated Histories]] 和 [[Git Merge Strategies]]：GitHub 的 PR 在两条历史没有共同祖先时很可能无法创建，所以要在本地合并后再推送。

## Allowed Values

| 选项 | 含义 |
| --- | --- |
| `--all`（`--branches`） | 只推送 `refs/heads/` 下的所有分支 |
| `--tags` | 额外推送 `refs/tags/` 下的所有标签 |
| `--mirror` | `refs/` 下所有引用，包括分支、标签等；本地更新的引用被强制更新，本地已删除的引用从远程删除 |
| `--prune` | 删除远程上本地没有对应的分支 |
| `--dry-run` | 只演示，不真正发送 |
| `--force-with-lease` | 仅当远程引用仍是预期值时才覆盖 |

## Gotchas

- `--mirror` 会**删除**远程上本地没有的引用，所以目标必须是新建的空仓库，不要对一个有内容的仓库做。
- 只推送 `--all` 会漏掉标签；`--mirror` 才会带上所有引用，但也包含你不想要的引用（如远程跟踪分支）。
- 镜像只复制 **Git 数据**；Issue、Pull Request、Wiki、设置等不在其中，见 [[Git Data vs GitHub Metadata]]。
- LFS 对象不在 `push --mirror` 里，要单独推送，见 [[Git LFS]]。

## Connections

### Builds on
- [[Git Clone Types]]
- [[Git Remote and Refspec]]

### Compared with
- [[GitHub Repository Transfer]]
- [[GitHub Enterprise Importer]]

## Sources

- [Duplicating a repository — GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository)
- [git-push](https://git-scm.com/docs/git-push)
- [git-clone](https://git-scm.com/docs/git-clone)
- [Removing sensitive data from a repository — GitHub Docs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
