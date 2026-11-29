---
title: Git Remote and Refspec
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

Remote（远程）是指向另一个仓库的命名 URL，如 `origin`。**Refspec** 描述“远程的哪些引用对应本地的哪些引用”，决定了 fetch 和 push 会搬运什么。迁移仓库时，改的就是 remote 的 URL，复制的就是引用。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 远程仓库 | Remote | 指向另一个仓库的命名 URL |
| 远程跟踪分支 | Remote-tracking Branch | 本地保存的远程分支快照，如 `origin/main` |
| 抓取 | Fetch | 下载远程的新数据，但不合并 |
| 拉取 | Pull | fetch 之后自动合并（或 rebase） |
| 推送 | Push | 把本地提交上传到远程 |
| 引用规格 | Refspec | `+<src>:<dst>` 形式的映射规则 |
| 来源 / 目标 | `<src>` / `<dst>` | 远程一侧的引用模式 / 本地跟踪的位置 |

## How Refspec Maps Refs

```mermaid
flowchart LR
    R1["远程 refs/heads/main"] -->|"+refs/heads/*:refs/remotes/origin/*"| L1["本地 refs/remotes/origin/main"]
    R2["远程 refs/heads/dev"] --> L2["本地 refs/remotes/origin/dev"]
```

默认写入配置的 fetch refspec：把远程 `refs/heads/` 下的所有引用，抓取到本地 `refs/remotes/origin/` 下。开头的 `+` 表示即使不是快进也更新。

## Examples

### Listing remotes

```bash
$ git remote -v
origin	https://github.com/schacon/ticgit (fetch)
origin	https://github.com/schacon/ticgit (push)
```

### The config behind it

`git remote add origin …` 在 `.git/config` 里写入：

```ini
[remote "origin"]
	url = https://github.com/schacon/simplegit-progit
	fetch = +refs/heads/*:refs/remotes/origin/*
```

### Common commands

```bash
$ git remote add pb https://github.com/paulboone/ticgit
$ git fetch pb
$ git remote set-url origin NEW_URL
```

`git fetch` 只下载数据，不合并也不修改你当前的工作；`git pull` 才会自动合并。`git remote set-url` 改变已有 remote 的 URL，仓库搬家后用它让本地克隆指向新地址。

### One-off refspec

```bash
$ git fetch origin master:refs/remotes/origin/mymaster
```

## Allowed Values

| 写法 | 含义 |
| --- | --- |
| `+refs/heads/*:refs/remotes/origin/*` | 默认的 fetch refspec |
| `+refs/heads/master:refs/remotes/origin/master` | 只抓取 master |
| `git push --mirror` | 把 `refs/` 下所有引用镜像过去，见 [[Git Mirror Push]] |
| `git remote set-url --push` | 单独设置推送地址 |

## Gotchas

- `git pull` 在 Git 2.27 之后，如果没设置 `pull.rebase`，会给出警告：你需要决定 pull 的行为是 merge 还是 rebase。
- 本地的 `origin/main` 是远程的快照，不是实时的，需要 fetch 才会更新。
- 仓库搬家后，旧 URL 在 GitHub 上会重定向，但仍建议改成新 URL，见 [[GitHub Repository Transfer]]。

## Connections

### Builds on
- [[Git Branch and HEAD]]

### Next
- [[Git Clone Types]]
- [[Git Mirror Push]]

## Sources

- [Pro Git — Working with Remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)
- [Pro Git — The Refspec](https://git-scm.com/book/en/v2/Git-Internals-The-Refspec)
- [git-remote](https://git-scm.com/docs/git-remote)
