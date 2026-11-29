---
title: CODEOWNERS
tags:
  - CS
  - GitHub
type: concept
source: reading
Status: seed
draft: false
---

## Definition

`CODEOWNERS` 是放在仓库里的一个文件，用来声明哪些人或团队负责哪些路径的代码。有写权限的人可以创建或编辑它；管理员可以要求 PR 必须经代码所有者批准才能合并。**文件本身是 Git 数据，会随仓库迁移**，但其中引用的用户和团队在新环境里必须存在。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 代码所有者 | Code Owner | 对某些路径负责的用户或团队 |
| 模式 | Pattern | 与 `.gitignore` 规则基本相同的路径匹配规则 |
| 团队引用 | `@org/team-name` | 引用一个组织里的团队 |
| 必需的所有者评审 | Require Review from Code Owners | 分支保护里的设置，见 [[GitHub Branch Protection]] |

## How It Triggers Review

```mermaid
flowchart LR
    PR[PR 修改了 /docs/guide.md] --> M{匹配 CODEOWNERS 的模式}
    M -->|"/docs/  @octo-org/docs-team"| RR[自动请求 docs-team 评审]
    RR --> BP{"分支保护要求<br/>代码所有者批准?"}
    BP -->|是| G[没有批准则不能合并]
```

## Examples

### A CODEOWNERS file

下面是按官方规则写的示例（路径和团队名是占位符）：

```text
# 所有 JavaScript 文件
*.js    @octocat

# docs 目录归文档团队
/docs/  @octo-org/docs-team

# 同一个模式的多个所有者必须写在同一行
/apps/  @octocat @octo-org/apps-team
```

### Where the file can live

在要生效的分支里，放在以下三个位置之一：仓库根目录、`docs/` 或 `.github/`。多个位置都有时，GitHub 按固定顺序只用找到的第一个。

## Allowed Values

| 项目 | 规则 |
| --- | --- |
| 文件位置 | `.github/`、仓库根目录或 `docs/` |
| 大小上限 | 3 MB；超过则不会被加载 |
| 引用格式 | `@username` 或 `@org/team-name`；用户和团队必须对仓库有明确的写权限 |
| 多个所有者 | 必须在同一行；不在同一行时模式只匹配最后一个 |
| 不支持的 gitignore 语法 | 用 `\` 转义以 `#` 开头的模式、用 `!` 取反 |

## Gotchas

- 每个分支各有一份 CODEOWNERS，只对该文件所在的**基础分支**的 PR 生效。
- 迁移到另一个组织或另一个 GitHub 产品后，文件还在，但 `@org/team` 可能不存在或没有权限，评审请求就不会发出：迁移后要核对团队和人员是否已建好。
- 大型文件要用通配符合并条目来控制体积。

## Connections

### Related
- [[GitHub Teams]]
- [[GitHub Branch Protection]]
- [[Git Data vs GitHub Metadata]]

## Sources

- [About code owners — GitHub Docs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
