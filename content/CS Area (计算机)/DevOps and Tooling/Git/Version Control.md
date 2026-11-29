---
title: Version Control
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

Version Control（版本控制）是记录文件随时间变化的系统，让你能回到某个历史版本、比较变化、并和他人协作。版本控制系统（VCS）按“历史存在哪里”分成三代：本地、集中式、分布式。Git 属于分布式。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 版本控制系统 | VCS（Version Control System） | 记录和管理文件变化的工具 |
| 本地版本控制 | Local VCS | 历史保存在本机的数据库里，如 RCS |
| 集中式版本控制 | CVCS（Centralized VCS） | 一台中央服务器保存全部版本，客户端检出文件，如 CVS、Subversion、Perforce |
| 分布式版本控制 | DVCS（Distributed VCS） | 每个客户端都完整镜像仓库和全部历史，如 Git、Mercurial、Darcs |
| 仓库 | Repository | 保存项目全部历史的数据库 |
| 快照 | Snapshot | 某一时刻整个项目内容的记录 |

## Three Generations

```mermaid
flowchart LR
    subgraph L["Local VCS"]
        L1[开发者] --> L2[(本机版本数据库)]
    end
    subgraph C["Centralized VCS"]
        C1[开发者 A] --> C0[("中央服务器<br/>全部历史")]
        C2[开发者 B] --> C0
    end
    subgraph D["Distributed VCS（Git）"]
        D1[("开发者 A<br/>完整历史")] <--> D0[(远程仓库)]
        D2[("开发者 B<br/>完整历史")] <--> D0
    end
```

## Examples

三种类型的典型工具和做法：

```text
Local VCS        RCS            历史在本机一个数据库里
Centralized VCS  Subversion     svn checkout <中央服务器地址> → 只拿到最新文件
Distributed VCS  Git            git clone <地址> → 拿到完整历史，离线也能看日志、提交
```

在 Git 里，克隆之后不联网也能查看完整历史：

```bash
$ git clone https://github.com/EXAMPLE-USER/REPO.git
$ cd REPO
$ git log --oneline    # 本地就能看到全部历史，不需要连接服务器
```

## Why It Matters

- Local VCS 的做法（如 RCS）是把文件之间的差异（patch）按特殊格式存在磁盘上，把 patch 累加就能还原任何时刻的文件。
- Centralized VCS 让大家知道彼此在做什么，管理员也可以精细控制权限，但中央服务器是**单点故障**：服务器宕机一小时，没人能协作或保存版本；中央数据库损坏又没有备份，就会丢失整个项目历史。
- Distributed VCS 里客户端不只是检出最新快照，而是完整镜像仓库，包括全部历史。所以任何一台服务器挂了，任何一个客户端仓库都可以复制回去恢复它。这也是迁移仓库可以“把全部历史搬过去”的前提，见 [[Git Mirror Push]]。

## Gotchas

- “分布式”不等于没有中心：团队通常仍然约定一个远程仓库（如 GitHub）作为共享的“官方”副本。
- Git 的完整克隆包含全部历史，所以仓库里一旦提交过大文件或密钥，它就会随历史被所有人复制，见 [[Git History Rewriting]]。

## Connections

### Next
- [[Git Object Model]]

## Sources

- [Pro Git — About Version Control](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)
