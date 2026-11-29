---
title: Git Clone Types
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

`git clone` 有几种形态：普通克隆、**bare** 克隆（没有工作区）、**mirror** 克隆（bare 加上所有引用）、**shallow** 克隆（截断历史）和 **partial** 克隆（按需下载对象）。迁移仓库要用能带走完整历史和所有引用的那种。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 裸仓库 | Bare Repository | 没有工作区，只有 `.git` 里的内容，通常作为服务器上的共享仓库 |
| 镜像克隆 | Mirror Clone | 在 bare 基础上映射所有引用 |
| 浅克隆 | Shallow Clone | 历史被截断到指定提交数 |
| 部分克隆 | Partial Clone | 服务器只发送对象的子集，其余按需下载 |
| 工作区 | Working Tree | 检出后可编辑的文件 |

## Compared

```mermaid
flowchart TD
    N["普通 clone<br/>工作区 + .git，远程分支成为 origin/*"]
    B["--bare<br/>没有工作区，分支映射到本地分支"]
    M["--mirror（隐含 --bare）<br/>映射所有引用，fetch 时覆盖本地"]
    S["--depth=N<br/>只含最近 N 个提交，隐含 --single-branch"]
    P["--filter=blob:none<br/>先不下载文件内容，用到时再取"]
```

## Examples

```bash
git clone https://github.com/EXAMPLE-USER/OLD-REPOSITORY.git                 # 普通
git clone --bare https://github.com/EXAMPLE-USER/OLD-REPOSITORY.git          # bare
git clone --mirror https://github.com/EXAMPLE-USER/REPOSITORY-TO-MIRROR.git   # mirror
git clone --depth=1 https://github.com/EXAMPLE-USER/OLD-REPOSITORY.git        # shallow
git clone --filter=blob:none https://github.com/EXAMPLE-USER/OLD-REPOSITORY.git  # partial
```

## Allowed Values

| 选项 | 作用 |
| --- | --- |
| `--bare` | 没有工作区；本地分支和源仓库的分支一一对应 |
| `--mirror` | 隐含 `--bare`；除了分支还映射**所有引用**（包括远程跟踪分支、notes 等），并配置 refspec，使这些引用在目标仓库里被 `git remote update` 覆盖 |
| `--depth=<depth>` | 浅克隆，历史截断到指定提交数，隐含 `--single-branch` |
| `--single-branch` | 只克隆一条分支的历史 |
| `--filter=<filter-spec>` | 部分克隆；`blob:none` 过滤掉所有 blob，`blob:limit=<size>` 过滤掉不小于指定大小的 blob |
| `--no-tags` | 不克隆标签 |

## Gotchas

- 做迁移时用 shallow 或 `--no-tags` 的克隆会**丢历史或标签**，不能当迁移源。
- GitHub 文档的“复制仓库”用 `git clone --bare` 加 `git push --mirror`；`--mirror` 克隆更适合持续镜像，因为它让 fetch 覆盖本地所有引用，见 [[Git Mirror Push]]。
- 使用 Git LFS 的仓库，仅克隆还不够，LFS 对象要另外抓取，见 [[Git LFS]]。

## Connections

### Builds on
- [[Git Remote and Refspec]]

### Next
- [[Git Mirror Push]]

## Sources

- [git-clone](https://git-scm.com/docs/git-clone)
- [Duplicating a repository — GitHub Docs](https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository)
