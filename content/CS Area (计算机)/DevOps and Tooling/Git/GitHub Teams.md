---
title: GitHub Teams
tags:
  - CS
  - GitHub
type: concept
source: reading
Status: seed
draft: false
---

## Definition

GitHub Team（团队）是组织里的一组成员，用来集中管理仓库访问权限和通知。给团队授予 admin、read 或 write 权限，团队成员就继承这些权限。迁移到新组织后，“旧的人和旧的组”不会自动对应到新组织的团队，必须在目标里建好团队并授予权限。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 团队 | Team | 组织内的一组成员，可嵌套 |
| 子团队 | Child Team | 嵌套在父团队下的团队，继承父团队的访问权限 |
| 可见 / 秘密团队 | Visible / Secret Team | 秘密团队只有成员和组织所有者能看见，且不能嵌套 |
| 团队同步 | Team Synchronization | GitHub Enterprise Cloud 通过身份提供商组自动增减成员 |
| 团队维护者 | Team Maintainer | 能管理团队设置和成员的人 |
| 代码所有者 | Code Owner | 在 [[CODEOWNERS]] 里被指定的人或团队 |

## How Teams Connect

```mermaid
flowchart TD
    ORG[组织] --> T["Team: @org/new-team"]
    U[开发者] -->|成员| T
    T -->|"write 权限"| R[仓库]
    T -->|"写在 CODEOWNERS 里"| CO["@org/new-team<br/>自动被请求评审"]
    BP["分支保护<br/>Require review from code owners"] --> CO
    IDP["身份提供商组<br/>（Enterprise Cloud）"] -.->|"团队同步"| T
```

## Examples

CODEOWNERS 里引用团队的写法（团队名是占位符）：

```text
*       @new-org/platform-team
/docs/  @new-org/docs-team
```

要让上面的引用生效，团队必须：存在、对该仓库有**明确的 write 权限**（即使成员们已经通过别的途径有权限），并且是可见团队。

## Allowed Values

| 团队对仓库的权限 | 说明 |
| --- | --- |
| read | 只读 |
| write | 可推送；作为代码所有者的前提 |
| admin | 可管理仓库设置 |

文档里提到的团队级别访问是 admin、read、write；组织还可以使用自定义仓库角色，细节见官方文档。

## Gotchas

- 团队只能由组织成员构成，外部协作者不能加入团队。
- 迁移完成后，目标仓库适用目标组织的默认仓库权限设置和默认成员权限。
- **验证清单**：团队已建；成员已加入；团队对仓库有 write 权限；CODEOWNERS 里的 `@org/team` 与新组织名一致（组织换了，名字就要改）；分支保护里的 bypass 名单和 “Restrict who can push” 名单指向新团队。
- 如果用身份提供商（IdP）管理组，要先配置团队同步，否则成员会在下一次同步时被覆盖。

## Connections

### Related
- [[CODEOWNERS]]
- [[GitHub Branch Protection]]
- [[GitHub Repository Transfer]]

## Sources

- [About organization teams — GitHub Docs](https://docs.github.com/en/organizations/organizing-members-into-teams/about-teams)
- [About code owners — GitHub Docs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [About protected branches — GitHub Docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
