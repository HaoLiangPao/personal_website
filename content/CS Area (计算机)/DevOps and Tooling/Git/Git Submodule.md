---
title: Git Submodule
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

Git Submodule 让一个 Git 仓库（superproject）把另一个 Git 仓库作为子目录引入，并**固定在子仓库的某个具体提交上**。适合在一个项目里依赖另一个独立维护的仓库。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 子模块 | Submodule | 被引入的独立仓库 |
| 超级项目 | Superproject | 包含子模块的父仓库 |
| `.gitmodules` | `.gitmodules` | 记录子模块路径和 URL 的文件，被版本控制 |
| 初始化 / 更新 | `init` / `update` | 把子模块 URL 写入配置 / 检出对应的提交 |

## How It Works

```mermaid
flowchart TD
    S["Superproject<br/>MainProject"] --> G[".gitmodules<br/>path + url"]
    S --> P["DbConnector 目录<br/>记录一个具体 commit"]
    P -.->|"指向"| R[("DbConnector 仓库")]
```

## Examples

### Adding a submodule

```bash
$ git submodule add https://github.com/chaconinc/DbConnector
```

### `.gitmodules`

```ini
[submodule "DbConnector"]
	path = DbConnector
	url = https://github.com/chaconinc/DbConnector
```

这个文件跟其他文件一起被版本控制，所以克隆项目的人知道子模块从哪里取。

### Cloning with submodules

```bash
$ git clone --recurse-submodules https://github.com/chaconinc/MainProject
$ git submodule update --init --recursive   # 已经克隆过但忘了加 --recurse-submodules
```

## Allowed Values

| 命令 | 作用 |
| --- | --- |
| `git submodule add <url>` | 添加子模块 |
| `git clone --recurse-submodules` | 克隆时一并初始化所有子模块 |
| `git submodule update --init` | 初始化并检出子模块 |
| `git submodule update --init --recursive` | 同时处理嵌套的子模块 |

## Gotchas

- `.gitmodules` 里的 `url` 写的是绝对地址：**仓库迁移后，指向旧位置的 URL 要改成新地址**，否则克隆会去旧仓库取子模块。
- 子模块是独立的仓库，迁移时要把子模块仓库也迁移（或确认它保持可访问）；`git push --mirror` 只复制当前仓库本身，见 [[Git Mirror Push]]。
- 子模块固定在某个提交，不会自动跟随子仓库的最新提交。

## Connections

### Related
- [[Git Object Model]]
- [[Git Remote and Refspec]]

## Sources

- [Pro Git — Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
