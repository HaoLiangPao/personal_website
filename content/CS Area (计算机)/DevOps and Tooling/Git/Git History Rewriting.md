---
title: Git History Rewriting
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

Git History Rewriting 指修改已有的提交历史：改提交消息、合并或拆分提交、从所有历史里删除某个文件或某段文本。因为提交的哈希由内容决定，**改历史就会产生一批新的提交（新的 SHA）**，所以改完要强制推送，并且所有协作者的克隆都要重新处理。迁移前常用它清理大文件和泄露的密钥。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 重写历史 | History Rewriting | 改变已有提交，产生新的 SHA |
| 修改最近提交 | `git commit --amend` | 替换最近一次提交 |
| 交互式变基 | `git rebase -i` | 编辑一段提交，见 [[Git Rebase]] |
| 历史过滤工具 | `git filter-repo` | 重写整个历史的工具，Git 项目推荐它替代 `filter-branch` |
| 敏感数据 | Sensitive Data | 密码、令牌等不应进入历史的内容 |
| 轮换 | Rotate | 作废旧密钥、换新密钥 |

## How It Works

```mermaid
flowchart LR
    subgraph Before["重写前"]
        A1((A)) --> B1((B: 含密钥)) --> C1((C))
    end
    subgraph After["重写后（filter-repo）"]
        A2((A')) --> B2((B': 已去除)) --> C2((C'))
    end
    Before -->|"所有后代提交都得到新的 SHA"| After
```

## Examples

### Small rewrites (local, not pushed yet)

```bash
$ git commit --amend            # 改最近一次提交
$ git commit --amend --no-edit  # 不改消息，只把新暂存的内容并入最近提交
$ git rebase -i HEAD~3          # 编辑最近三个提交
```

Pro Git 的提醒：不要 amend 或交互式 rebase 已经推送出去的提交，否则会给其他开发者提供同一个修改的另一个版本，让人困惑。

### Removing a file from all history

GitHub 文档推荐的做法（先轮换密钥）：

```bash
git-filter-repo --sensitive-data-removal --invert-paths --path PATH-TO-YOUR-FILE-WITH-SENSITIVE-DATA
```

如果文件曾经在别的路径出现过，要为每个路径各加一个 `--path`。要替换文本中的敏感内容：

```bash
git-filter-repo --sensitive-data-removal --replace-text ../passwords.txt
```

最后强制镜像推送（`--force` 已隐含于 `--mirror`，写出来只是提醒你在覆盖所有分支、标签和引用）：

```bash
git push --force --mirror origin
```

这条命令会因为 `refs/pull/` 开头的引用被 GitHub 标成只读而推送失败，那部分需要联系 GitHub Support 处理。

## Allowed Values

| 工具 | 适用 |
| --- | --- |
| `git commit --amend` | 只改最近一次提交，且未推送 |
| `git rebase -i` | 改一段连续的提交，且未推送 |
| `git filter-repo` | 对整个历史做删除路径、替换文本、改目录结构等 |
| `git filter-branch` | 已不推荐，Git 项目推荐 `filter-repo` 取代它 |

## Gotchas

- **先轮换密钥**。重写历史不能保证密钥没被拿走：提交仍可能留在别人的克隆和 fork、GitHub 上按 SHA-1 访问的缓存视图里。你不能清理别人的克隆，要把操作说明发给他们自己处理。
- 保护分支会阻止强推，要暂时关闭，见 [[GitHub Branch Protection]]。
- 提交消息里引用的旧提交 ID，在重写后会指向不存在的提交。
- 因为所有 SHA 都变了，源和目标的哈希**不再相同**，迁移验证要改用内容比较。

## Connections

### Builds on
- [[Git Object Model]]
- [[Git Rebase]]

## Sources

- [Removing sensitive data from a repository — GitHub Docs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- [git-filter-repo README](https://github.com/newren/git-filter-repo)
- [Pro Git — Rewriting History](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)
