---
title: Git Rebase
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

Git Rebase 把一条分支上的提交“重放”到另一个提交之上。合并是把两个末端合并在一起，rebase 则是按引入顺序把改动一个个重新应用。结果是线性历史，但**被重放的提交会成为新的提交**。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 变基 | Rebase | 把提交重新应用到新的基底上 |
| 基底 | Base | 提交被重放到的目标位置 |
| 线性历史 | Linear History | 没有合并提交、看起来是一条直线的历史 |
| 交互式变基 | Interactive Rebase（`-i`） | 编辑、合并、重排、删除一系列提交 |
| 压缩 | Squash | 把多个提交合并成一个 |
| 重写历史 | History Rewriting | 改变已有提交，产生新的 SHA |
| 强制推送 | Force Push | 覆盖远程分支，rebase 已推送的分支需要它 |

## Merge vs Rebase

两种方式最终得到的**快照相同**，区别只在历史的形状：

```mermaid
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch feature
    checkout feature
    commit id: "C3"
    commit id: "C4"
    checkout main
    commit id: "C5"
    merge feature id: "merge"
```

用 merge：历史保留分叉和一个合并提交。

```mermaid
gitGraph
    commit id: "C1"
    commit id: "C2"
    commit id: "C5"
    branch feature
    checkout feature
    commit id: "C3'"
    commit id: "C4'"
```

用 rebase：`C3`、`C4` 被重放到 `C5` 之后，成为 `C3'`、`C4'`（新的提交），历史是一条直线。

## Examples

### Basic rebase

```bash
$ git checkout feature
$ git rebase main
```

### Replay onto a different base

`--onto` 取出 `client` 里有、`server` 里没有的提交，重放到 `master` 上（Pro Git 示例）：

```bash
$ git rebase --onto master server client
```

不想先检出主题分支时，用 `git rebase <基底分支> <主题分支>`：

```bash
$ git rebase master server
```

### Rewriting recent commits

交互式变基：修改最近三个提交（只用于还没推送的提交）：

```bash
$ git rebase -i HEAD~3
```

会打开一个列表，每行一个提交，前面的命令可以是 `pick`（保留）、`squash`（合并进前一个）等。

## Allowed Values

| 选项 | 作用 |
| --- | --- |
| `git rebase <base>` | 把当前分支的提交重放到 `<base>` 之上 |
| `--onto <newbase> <upstream> <branch>` | 把 `<branch>` 里不在 `<upstream>` 的提交重放到 `<newbase>` |
| `-i` | 交互式，可 `pick`、`squash`、重排或删除提交 |

## The Golden Rule

**不要 rebase 已经推送出去、别人可能基于它工作的提交。** 如果你 rebase 后强推，协作者要重新合并他们的工作，历史会变得一团糟。Git 还会基于每个提交引入的 patch 计算一个校验和，所以在一些情况下能识别出“是同一个补丁的重写版”，但不要依赖它。

## Gotchas

- Rebase 会改变提交的 SHA，所以会让 [[Git Mirror Push]] 之类依赖历史一致的验证失效，也是 [[Git History Rewriting]] 的一种。
- 在 GitHub 上 “Rebase and merge” 与本地 `git rebase` 有差别，见 [[Pull Request Merge Methods]]。
- 强推用 `--force-with-lease` 比 `--force` 安全，它要求远程分支仍是你上次见到的值。

## Connections

### Builds on
- [[Git Branch and HEAD]]

### Compared with
- [[Git Merge]]

### Related
- [[Git History Rewriting]]
- [[Pull Request Merge Methods]]

## Sources

- [Pro Git — Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
- [git-rebase](https://git-scm.com/docs/git-rebase)
- [Pro Git — Rewriting History](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)
- [git-push — --force-with-lease](https://git-scm.com/docs/git-push)
