---
title: Git Tag
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

Git Tag 给某个提交起一个固定的名字，通常用来标记发布版本（如 `v1.4`）。标签有两种：**轻量标签**只是指向某个提交的指针，像一个不会移动的分支；**附注标签**是完整的对象，带标注人、日期和消息，还能签名。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 轻量标签 | Lightweight Tag | 指向提交的固定指针，没有额外信息 |
| 附注标签 | Annotated Tag | 作为完整对象存储，含 tagger、日期、消息，可用 GPG 签名 |
| 发布 | Release | GitHub 上基于标签的发布页面（属于 GitHub 元数据） |
| 标注人 | Tagger | 创建附注标签的人 |

## Compared

```mermaid
flowchart LR
    subgraph L["Lightweight"]
        LT["refs/tags/v1.0"] --> LC((commit))
    end
    subgraph A["Annotated"]
        AT["refs/tags/v1.4"] --> TO["tag 对象<br/>tagger、日期、消息"] --> AC((commit))
    end
```

## Examples

```bash
$ git tag -a v1.4 -m "my version 1.4"    # 附注标签
$ git tag v1.4-lw                        # 轻量标签
$ git push origin v1.4                   # 推送单个标签
$ git push origin --tags                 # 推送所有标签
```

`git show v1.4` 会先显示标注人、日期和标注消息，再显示提交信息。

## Allowed Values

| 类型 | 命令 | 存储 |
| --- | --- | --- |
| 附注标签 | `git tag -a <name> -m "<msg>"` | 完整的 tag 对象；官方推荐大多数情况使用 |
| 轻量标签 | `git tag <name>` | 只是 `refs/tags/<name>` 里的一个指针 |

## Gotchas

- **标签不会随普通 `git push` 推送**，必须显式推送：`git push origin <tagname>` 或 `--tags`。`git push <remote> --tags` 会推送轻量和附注两种标签。
- 迁移时漏掉标签，发布版本的定位就丢了；`git push --mirror` 会带上标签，见 [[Git Mirror Push]]。
- GitHub 的 Release 页面依附于标签，但 Release 本身是 GitHub 元数据，需要用 [[GitHub Enterprise Importer]] 等方式迁移，见 [[Git Data vs GitHub Metadata]]。

## Connections

### Builds on
- [[Git Object Model]]
- [[Git Branch and HEAD]]

## Sources

- [Pro Git — Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
- [git-push](https://git-scm.com/docs/git-push)
