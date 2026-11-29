---
title: Git Branch and HEAD
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

Git 里的**分支（branch）只是指向某个提交的轻量、可移动的指针**；**HEAD** 通常是一个符号引用，指向你当前所在的分支。创建分支几乎不花成本，因为它只是新建一个指针，而不是复制文件。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 分支 | Branch | 指向某个提交的可移动指针，存在 `.git/refs/heads/` |
| 引用 | Reference（ref） | 指向对象的名字，如分支、标签、远程跟踪分支 |
| HEAD | HEAD | 当前位置；通常是指向当前分支的符号引用 |
| 符号引用 | Symbolic Reference | 不直接存哈希，而是指向另一个引用 |
| 游离 HEAD | Detached HEAD | HEAD 直接指向某个提交而不是分支 |
| 默认分支 | Default Branch | 仓库的主分支，如 `main` 或 `master` |

## How It Looks

```mermaid
flowchart LR
    C1((C1)) --> C2((C2)) --> C3((C3))
    M["main"] -.-> C3
    T["testing"] -.-> C3
    H["HEAD"] -.-> M
```

`git branch testing` 只是在当前提交上新建了一个叫 `testing` 的指针；`HEAD` 仍然指向 `main`，所以接下来的提交依然前进 `main`。每次提交，当前分支的指针自动前移。

## Examples

### Creating a branch

```bash
$ git branch testing
```

这会在你当前所在的提交上创建一个新指针，不会切换过去。

### Where the pointers live

分支就是 `.git/refs/heads/` 下的一个文件，内容是一个提交的哈希。Pro Git 里手动创建分支的例子：

```bash
$ echo 1a410efbd13591db07496601ebc7a059dd55cfe9 > .git/refs/heads/master
$ git update-ref refs/heads/test cac0ca
```

`HEAD` 是 `.git/HEAD` 文件，内容是一个符号引用：

```text
ref: refs/heads/master
```

切换到另一个分支后变成 `ref: refs/heads/test`。

### Detached HEAD

检出一个标签、一个提交或一个远程分支时，HEAD 里直接放的是提交的 SHA-1，这就是 detached HEAD 状态：此时再提交，新提交不属于任何分支。

## Allowed Values

| 引用位置 | 含义 |
| --- | --- |
| `refs/heads/<name>` | 本地分支 |
| `refs/tags/<name>` | 标签，见 [[Git Tag]] |
| `refs/remotes/<remote>/<name>` | 远程跟踪分支，见 [[Git Remote and Refspec]] |
| `HEAD` | `ref: refs/heads/<name>`（正常）或一个 SHA-1（detached） |

## Gotchas

- 有未提交的修改与要检出的分支冲突时，Git 不允许切换分支。
- 分支名不是历史的一部分，只是指针；删除分支不会删除提交（提交没有任何引用指向时才会被回收）。
- 在 GitHub 上还有 `refs/pull/*` 这样的只读引用，见 [[Git Mirror Push]]。

## Connections

### Builds on
- [[Git Object Model]]

### Next
- [[Git Merge]]
- [[Git Rebase]]
- [[Git Remote and Refspec]]

## Sources

- [Pro Git — Branches in a Nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
- [Pro Git — Git References](https://git-scm.com/book/en/v2/Git-Internals-Git-References)
