---
title: Git Object Model
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

Git 本质上是一个**内容寻址文件系统（content-addressable filesystem）**：往里放入内容，得到一个唯一的键（哈希），之后可以用这个键取回内容。仓库里的所有东西都存成四种对象：blob、tree、commit、tag，对象存放在 `.git/objects` 里。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 对象数据库 | Object Database（`.git/objects`） | 保存所有对象的目录 |
| 数据对象 | blob | 文件内容，不含文件名 |
| 树对象 | tree | 一个目录：列出条目的权限、类型、哈希和名字 |
| 提交对象 | commit | 一次快照：指向顶层 tree，加父提交、作者、提交者和消息 |
| 标签对象 | tag（annotated） | 带标注信息的标签对象，见 [[Git Tag]] |
| 校验和 | SHA-1 | 对内容加头部计算出的 40 字符哈希，对象的唯一标识 |
| 底层命令 | Plumbing | `hash-object`、`cat-file` 这类直接操作对象的命令 |

## How Objects Link Together

```mermaid
flowchart TD
    C3["commit 3<br/>parent = commit 2"] --> T3[tree: 根目录]
    C2["commit 2<br/>parent = commit 1"] --> T2[tree: 根目录]
    C3 --> C2
    C2 --> C1["commit 1<br/>无 parent"]
    C1 --> T1[tree: 根目录]
    T3 --> B1[blob: README]
    T3 --> SUB["tree: lib/"]
    SUB --> B2[blob: simplegit.rb]
    T2 --> B1
```

每次提交都存一份**完整快照**的 tree，没变化的文件继续指向同一个 blob，所以不会重复存储。commit 之间用 parent 指针连成链：第一个提交没有 parent，普通提交有一个，合并提交有多个。

## Examples

### Writing and reading an object

`git hash-object -w` 把内容存进对象数据库并返回 40 字符的 SHA-1：

```bash
$ echo 'test content' | git hash-object -w --stdin
d670460b4b4aece5915caf5c68d12f560a9fe3e4
$ find .git/objects -type f
.git/objects/d6/70460b4b4aece5915caf5c68d12f560a9fe3e4
```

对象以文件形式保存：目录名是哈希的前 2 个字符，文件名是剩下 38 个字符。

### A tree

`git cat-file -p` 读取对象内容。这是 Pro Git 里一个 tree 的内容：

```bash
$ git cat-file -p master^{tree}
100644 blob a906cb2a4a904a152e80877d4088654daad0c859      README
100644 blob 8f94139338f9404f26296befa88755fc2598c289      Rakefile
040000 tree 99f1a6d12cb4b6f19c8655fca46c3ecf317074e0      lib
```

`lib` 是 tree，也就是子目录；`README`、`Rakefile` 是 blob，也就是文件内容。

### A commit

```bash
$ git cat-file -p fdf4fc3
tree d8329fc1cc938780ffdd9f94e0d364e0ea74f579
author Scott Chacon <schacon@gmail.com> 1243040974 -0700
committer Scott Chacon <schacon@gmail.com> 1243040974 -0700

First commit
```

## Allowed Values

| 对象类型 | 内容 |
| --- | --- |
| blob | 文件的内容 |
| tree | 条目列表：模式（如 `100644` 普通文件、`040000` 目录）、类型（`blob` / `tree`）、哈希、名字 |
| commit | `tree`、`parent`（0 个、1 个或多个）、`author`、`committer`、空行、提交消息 |
| tag | 指向另一个对象，带 tagger、日期、消息 |

## Gotchas

- 对象由内容决定，**改历史（rebase、amend、filter-repo）会产生新的 SHA**，旧对象不会被改动，见 [[Git History Rewriting]]。
- 哈希相同当且仅当内容（加头部）相同，所以相同文件在同一仓库只存一份。
- 迁移仓库时，只要完整复制了所有对象和引用，目标仓库里的 SHA 与源仓库就完全一致，可以用这一点验证迁移。

## Connections

### Builds on
- [[Version Control]]

### Next
- [[Git Commit Hash and Signing]]
- [[Git Branch and HEAD]]
- [[Git Tag]]

## Sources

- [Pro Git — Git Objects](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects)
- [Pro Git — Branches in a Nutshell](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)
