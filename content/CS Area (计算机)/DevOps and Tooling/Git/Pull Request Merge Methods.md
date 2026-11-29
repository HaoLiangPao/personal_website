---
title: Pull Request Merge Methods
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

在 GitHub 上合并 Pull Request 有三种方式：**Merge commit**、**Squash and merge**、**Rebase and merge**。它们决定合并后基础分支的历史长什么样，所以也决定了迁移后你的历史里有没有合并提交、能不能追溯到每个小提交。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 拉取请求 | Pull Request（PR） | 请求把一个分支的更改合并进另一个分支 |
| 合并提交 | Merge commit | 保留分支所有提交，加一个明确的合并点 |
| 压缩合并 | Squash and merge | 把 PR 里所有提交压成一个提交 |
| 变基合并 | Rebase and merge | 把每个提交逐个加到基础分支上，没有合并提交 |
| 基础分支 | Base Branch | PR 要合并进的分支 |

## Comparison

| 策略 | 结果 | 适合 |
| --- | --- | --- |
| Merge commit | 保留 PR 分支的每个提交，并加一个明确的合并点 | 重视完整历史，或每个提交本身有意义 |
| Squash and merge | 把 PR 里所有提交合成一个提交放到基础分支 | PR 代表一个逻辑改动，尤其是有很多零碎的 fixup 提交 |
| Rebase and merge | 把每个提交加到基础分支上，没有合并提交，历史线性 | 团队想要线性历史，且提交已整理清楚 |

```mermaid
gitGraph
    commit id: "base"
    branch pr
    checkout pr
    commit id: "p1"
    commit id: "p2"
    checkout main
    commit id: "main-1"
    merge pr id: "Merge commit"
```

## Examples

同一个 PR 有两个提交 `p1`、`p2`，基础分支上有 `main-1`。三种方式合并后基础分支的历史（示意）：

```text
Merge commit      main-1 ── p1 ── p2 ── M        (M 是合并提交，有两个 parent)
Squash and merge  main-1 ── S                    (S = p1 + p2 压成一个新提交)
Rebase and merge  main-1 ── p1' ── p2'           (p1'、p2' 是新 SHA 的提交，没有合并提交)
```

本地想要得到和 GitHub 上相同形状的结果时：

```bash
git merge --no-ff pr-branch     # merge commit
git merge --squash pr-branch    # squash（之后要自己 git commit）
git rebase main pr-branch       # rebase（之后快进合并）
```

本地命令只是形状相同；GitHub 的 Rebase and merge 会更新 committer、丢弃空提交，细节见下。

## Details

- **Merge commit**：默认的 “Merge pull request” 选项使用 `--no-ff`，即使可以快进也会创建合并提交。
- **Squash and merge**：中间提交不再作为独立提交保留在基础分支上。如果在 squash 之后继续在同一个 head 分支上工作，后续 PR 可能再次包含已被 squash 的提交，更容易反复冲突；长期分支更适合用 merge commit 或先 rebase。
- **Rebase and merge**：和本地 `git rebase` 有两点不同：始终更新 committer 信息并创建新的 commit SHA；会丢弃本来就是空的提交（`git rebase` 默认保留）。

## Allowed Values

| 仓库设置 | 含义 |
| --- | --- |
| 允许 merge commit / squash / rebase 合并 | 仓库可以分别启用或禁用这三种方式；使用某种方式的前提是仓库允许它 |
| 分支保护里的 “Require linear history” | 要求线性历史，实际上只允许 squash 或 rebase 合并，见 [[GitHub Branch Protection]] |

## Gotchas

- 迁移后如果历史是 squash 过的，GitHub Enterprise Importer 不会迁移“从提交到被 rebase 合并的 PR 的链接”，见 [[GitHub Enterprise Importer]]。
- 迁移时用的是 `git push --mirror`，历史的形状（合并提交、squash 结果）原样保留，它不会替你改变合并策略，见 [[Git Mirror Push]]。

## Connections

### Builds on
- [[Git Merge]]
- [[Git Rebase]]

### Related
- [[GitHub Branch Protection]]

## Sources

- [About pull request merges — GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges)
