---
title: Git LFS
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

Git LFS（Large File Storage）用来管理大文件：仓库里只保存一个**指针文件（pointer file）**，真正的文件内容存放在别处。它绕开了 Git 对大文件不友好的架构，也绕开 GitHub 对单个文件大小的限制。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 大文件存储 | Git LFS | 把大文件放在仓库之外、仓库里只留引用的扩展 |
| 指针文件 | Pointer File | 记录 LFS 版本、对象 ID 和大小的小文本文件 |
| LFS 对象 | LFS Object | 真正的大文件内容 |
| 对象 ID | `oid` | 文件内容的 SHA-256 哈希 |

## How It Works

```mermaid
flowchart LR
    G[("Git 仓库<br/>commit / tree")] --> P["指针文件<br/>version / oid / size"]
    P -.->|"按 oid 取"| L[("LFS 存储<br/>真正的大文件")]
```

## Examples

### A pointer file

Git 仓库里实际保存的内容（官方示例）：

```text
version https://git-lfs.github.com/spec/v1
oid sha256:4cac19622fc3ada9c0fdeadb33f88f367b541f38b89102a3f1261ac81fd5bcb5
size 84977953
```

三行分别是 LFS 的版本、文件的唯一标识和最终文件的大小（字节）。

### Moving a repository that uses LFS

只做 `git push --mirror` 不会带走 LFS 对象，要额外抓取并推送（GitHub 文档步骤）：

```bash
git lfs fetch --all
git push --mirror https://github.com/EXAMPLE-USER/NEW-REPOSITORY.git
git lfs push --all https://github.com/EXAMPLE-USER/NEW-REPOSITORY.git
```

## Allowed Values

### GitHub's per-file LFS limits

| GitHub 计划 | 单个文件最大 |
| --- | --- |
| GitHub Free | 2 GB |
| GitHub Pro | 2 GB |
| GitHub Team | 4 GB |
| GitHub Enterprise Cloud | 5 GB |

超过 5 GB 的文件会被 Git LFS 拒绝。官方给的限制随计划而变，以官方页面为准。

## Gotchas

- 仓库的 Git 历史里只有指针；**LFS 对象不在 Git 对象库里**，所以普通的克隆和 `--mirror` 推送不会带上它们。
- [[GitHub Repository Transfer]] 会自动在后台移动 LFS 对象，但 [[GitHub Enterprise Importer]] **不迁移** Git LFS 对象和大二进制文件（使用 LFS 的仓库仍受支持，需要另外处理）。
- Git LFS 不能用于 GitHub Pages 站点，也不能用于模板仓库。

## Connections

### Related
- [[Git Mirror Push]]
- [[Git Object Model]]

## Sources

- [About Git Large File Storage — GitHub Docs](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage)
- [Duplicating a repository — GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository)
- [About migrations between GitHub products — GitHub Docs](https://docs.github.com/en/migrations/using-github-enterprise-importer/migrating-between-github-products/about-migrations-between-github-products)
- [Transferring a repository — GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository)
