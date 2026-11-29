---
title: Git Unrelated Histories
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

两条提交历史**没有共同祖先（common ancestor / merge base）**，就叫 Unrelated Histories（无关历史）。典型场景：在 GitHub 上新建仓库时勾选了 “Add a README”，生成了一个根提交，再把另一个仓库的历史推进来。Git 默认拒绝合并这种历史，要显式加 `--allow-unrelated-histories`。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 无关历史 | Unrelated Histories | 两条历史没有共同祖先 |
| 合并基点 | Merge Base | 两个提交最近的共同祖先，三方合并的参照点 |
| 根提交 | Root Commit | 没有 parent 的提交；一个仓库可以有多个 |
| 允许无关历史 | `--allow-unrelated-histories` | 覆盖 Git 的安全检查，允许合并无共同祖先的历史 |
| 双方新增冲突 | add/add Conflict | 两边各自新增了同一路径、内容不同的文件 |
| 遗留分支 | Legacy Branch | 把旧历史保存下来的分支，如 `legacy/main` |

## Why Git Refuses

```mermaid
flowchart LR
    subgraph NEW["新仓库 main"]
        N1((Initial commit<br/>根提交 A))
    end
    subgraph OLD["旧仓库 main"]
        O1((old 1<br/>根提交 B)) --> O2((old 2))
    end
    N1 -. "merge-base: 不存在" .- O2
```

三方合并需要一个共同祖先作为对照；没有它，Git 无法判断“哪一边改了什么”，所以默认拒绝。官方说明：这个选项用于合并**两个各自独立诞生的项目**的历史，属于很少见的情况，因此没有任何配置项可以默认开启它。

## Examples

在 Git 2.53.0 上的本地实验：

```bash
$ git merge legacy/main
fatal: refusing to merge unrelated histories

$ git merge-base main legacy/main      # 没有输出，退出码 1
$ git merge --allow-unrelated-histories legacy/main
Auto-merging README.md
CONFLICT (add/add): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

冲突文件里 `HEAD`（当前分支）与对方各占一半：

```text
<<<<<<< HEAD
new readme
=======
old readme
>>>>>>> legacy/main
```

合并后，仓库里就有两个根提交：

```bash
$ git rev-list --max-parents=0 HEAD
360cfc9034f3d1512b7bf93a9606a344e9214772
968fa2b52efda14ea18bf418fa8faff91a1f6474
```

## After the Merge: What Changes for the Future

合并无关历史之后，**两段历史在合并提交处连成了一张图**。这之后的 commit、pull、merge 都按普通的方式工作。本地实验的结果（Git 2.53.0）：

```mermaid
gitGraph
    commit id: "new-1"
    branch legacy
    checkout legacy
    commit id: "old-1"
    commit id: "old-2"
    checkout main
    merge legacy id: "M (merge + 冲突解决)"
    commit id: "后续新提交"
```

| 问题 | 结果 |
| --- | --- |
| 合并前就已经克隆了新仓库的同事，之后 `git pull` | 正常快进：`Fast-forward`，因为 M 的第一个 parent 就是他们的 HEAD |
| 手里有旧仓库克隆的人，把 remote 改成新地址后 `git pull` | 如果他们本地的分支末端（如 `old-2`）已经是 M 的祖先，则也是 `Fast-forward`，不会报 `unrelated histories` |
| 旧仓库里还没合并的进行中分支（从 `old-1` 分出的 `feature`） | `git merge-base` 能找到 `old-1`，合并按普通三方合并进行；是否有冲突取决于改动本身，和历史是否曾经无关没有关系 |
| 旧仓库之后又有新提交 `old-3`，再合并一次 | `merge-base` 是上次合并的末端 `old-2`，只合并新增的 `old-3`，你之前解决冲突的结果**不会被重新冲突** |
| 用 `-s ours` 合并后，再合并旧仓库的 `feature` 分支 | 旧文件不在树里，所以改了旧文件的分支会出现 `CONFLICT (modify/delete)`；这是 `-s ours` 的代价 |

### Does the conflict resolution become shared history?

对，但要精确地说：

- 你解决冲突后提交的合并提交 **M** 是一个**新的提交**，有两个 parent（新仓库的 HEAD 和旧仓库的末端）。M 之后所有人基于它做的提交，都把 M 以及它的全部祖先（新历史加旧历史）当作共同历史。
- **旧提交本身不会被改写**，它们的 SHA 不变。你解决冲突的修改只存在于 M 里。
- 本地实验里 `git blame` 的结果：手工合并后 `README.md` 里新写的一行归属于 M，来自新仓库的行仍归属于 `new-1`，来自旧仓库的行仍归属于旧提交 `old-1`。也就是说，**blame 会把“你在冲突里自己写的那一行”归给合并提交 M**，其余行保持原来的归属。
- “共享”只对已经拿到 M 的人成立：在合并之前创建、没有包含 M 的本地分支，在 merge 或 rebase 目标分支之前，历史里还没有 M。

## Allowed Values

| 做法 | 结果 | 详见 |
| --- | --- | --- |
| 不合并，只把旧历史推到 `legacy/*` 分支 | 两段历史各自独立存在，互不影响 | [[Git Mirror Push]] |
| `--allow-unrelated-histories`，手工解决冲突 | 一个合并提交，两个 parent，同路径文件需人工选择 | [[Git Merge]] |
| `--allow-unrelated-histories -X theirs`（或 `-X ours`） | 内容冲突的块自动偏向一边，其余非冲突改动保留双方 | [[Git Merge Strategies]] |
| `-s ours --allow-unrelated-histories` | 只“登记”旧历史，文件内容完全不变 | [[Git Merge Strategies]] |

## Consequences of Merging Unrelated Histories

在本地实验里观察到的结果：

- **文件名相同就会冲突**：两边都有 `README.md`、`.gitignore`、`LICENSE` 时是 add/add 冲突，需要人工决定。
- **`-X theirs` 后**：新仓库的 `README.md` 内容被旧的替换，但 `app.py` 带着完整历史进来，`git log -- app.py` 和 `git blame` 能追溯到旧提交。
- **`-s ours` 后**：`git log --graph` 能看到两段历史，但**文件树完全是新仓库的**，旧文件（如 `app.py`）不在树里；按路径的 `git log -- app.py` 默认沿第一个 parent 做历史简化，所以什么也看不到，要看旧文件只能切到旧提交或 `legacy/*` 分支。
- 历史里有两个根提交；`git bisect` 之类遍历历史的工具会穿过合并点，结果可能混杂。
- 合并提交本身是新的提交（新 SHA）；旧提交的 SHA 保持不变。

## Gotchas

- **GitHub 的 Pull Request 不能直接用在无关历史上**：GitHub 社区的讨论里说明，主分支和新分支没有共同历史时，GitHub 不提供创建 PR 的选项（官方文档只说明 PR 必须在两个不同的分支之间，没有写这一点，这一条来自社区讨论，建议在你们的实例上试一下）。所以“推到带前缀的分支，再开 PR 合并”的做法很可能走不通，要在**本地**用 `--allow-unrelated-histories` 合并后再推送。
- 受保护的分支不允许直接推送合并结果，要么临时放开，要么推到一个新分支再用 PR 合并（此时新分支和 main 有共同祖先，PR 可以正常开），见 [[GitHub Branch Protection]]。
- 先判断是否真的需要合并：如果新仓库只有自动生成的初始提交，直接删掉重建一个空仓库，比合并无关历史简单得多。

## Connections

### Builds on
- [[Git Merge]]
- [[Git Object Model]]

### Next
- [[Git Merge Strategies]]

## Sources

- [git-merge — `--allow-unrelated-histories`](https://git-scm.com/docs/git-merge)
- [Creating a pull request — GitHub Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)
- [GitHub Community discussion #121983 — main and branch have entirely different commit histories](https://github.com/orgs/community/discussions/121983)
