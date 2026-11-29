---
title: Git Merge
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

Git Merge 把两条分支的工作合并到一起。根据两个分支的关系，合并有两种结果：**快进（fast-forward）**，只移动指针；**三方合并（three-way merge）**，创建一个有多个父提交的**合并提交（merge commit）**。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 合并 | Merge | 把另一条分支的更改合并进当前分支 |
| 快进 | Fast-forward | 当前分支是被合并分支的祖先，只把指针前移，没有新提交 |
| 三方合并 | Three-way Merge | 用两个分支的末端和它们的共同祖先三个快照做合并 |
| 合并提交 | Merge Commit | 有两个或多个父提交的提交 |
| 共同祖先 | Common Ancestor | 两条分支分叉的那个提交 |
| 冲突 | Conflict | 两边修改了同一处，Git 无法自动决定 |
| 冲突标记 | Conflict Markers | Git 写进文件里的 `<<<<<<<`、`=======`、`>>>>>>>` |

## Two Kinds of Merge

### Fast-forward

`hotfix` 是 `main` 的直接后代，没有分叉的工作，合并只是把 `main` 指针前移：

```mermaid
flowchart LR
    C1((C1)) --> C2((C2)) --> H((C3))
    M["main（合并前）"] -.-> C2
    H2["main（合并后）<br/>hotfix"] -.-> H
```

### Three-way merge

两条分支从某个共同祖先分叉后各自有新提交，Git 创建一个新快照和一个合并提交：

```mermaid
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch iss53
    checkout iss53
    commit id: "C3"
    checkout main
    commit id: "C4"
    merge iss53 id: "C5 (merge commit)"
```

## Examples

### Fast-forward output

```bash
$ git merge hotfix
Updating f42c576..3a0874c
Fast-forward
 index.html | 2 ++
 1 file changed, 2 insertions(+)
```

### Three-way merge output

```bash
$ git merge iss53
Merge made by the 'ort' strategy.
 index.html |    1 +
 1 file changed, 1 insertion(+)
```

Pro Git 书里写的是 `'recursive' strategy`；`ort` 从 Git 2.33.0 起是默认策略，`recursive` 现在是它的同义词，所以较新的 Git 输出 `'ort'`，见 [[Git Merge Strategies]]。

### A conflict

两边改了同一处时，Git 暂停合并并报告：

```bash
$ git merge iss53
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

冲突文件里会有标记，`=======` 上方是当前分支（`HEAD`）的内容，下方是被合并分支的内容：

```html
<<<<<<< HEAD:index.html
<div id="footer">contact : email.support@github.com</div>
=======
<div id="footer">
 please contact us at support@github.com
</div>
>>>>>>> iss53:index.html
```

解决办法是选择一边，或手工合并内容，删掉标记，`git add` 后提交。

## Allowed Values

| 情况 | 结果 |
| --- | --- |
| 当前分支是对方的祖先 | Fast-forward，不产生新提交 |
| 两边有分叉 | 三方合并，生成合并提交（多个 parent） |
| 同一处被两边修改 | 冲突，需要人工解决 |
| `--no-ff` | 即使能快进，也强制产生合并提交（GitHub 的 “Merge pull request” 用它） |

## Gotchas

- 合并提交保留了完整的分叉历史，历史是非线性的；想要线性历史见 [[Git Rebase]]。
- 在 GitHub 上，合并 Pull Request 有三种方式，见 [[Pull Request Merge Methods]]。

## Connections

### Builds on
- [[Git Branch and HEAD]]

### Compared with
- [[Git Rebase]]

### Next
- [[Git Merge Strategies]]
- [[Git Unrelated Histories]]

### Used in
- [[Pull Request Merge Methods]]

## Sources

- [Pro Git — Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [git-merge](https://git-scm.com/docs/git-merge)
