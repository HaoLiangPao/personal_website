---
title: Git Merge Strategies
tags:
  - CS
  - Git
type: concept
source: reading
Status: seed
draft: false
---

## Definition

合并策略（merge strategy）决定 Git 怎样把两条历史合成一个结果，用 `-s <strategy>` 选择；策略选项（strategy option）用 `-X<option>` 微调某个策略。常说的“合并时忽略冲突的一方”其实对应**两个不同的东西**：策略 `-s ours`（忽略对方的全部内容）和选项 `-X ours` / `-X theirs`（只在冲突块上偏向一方），这两个名字很像，行为完全不同。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 合并策略 | Merge Strategy（`-s`） | 合并算法，如 `ort`、`ours`、`octopus` |
| 策略选项 | Strategy Option（`-X`） | 给策略的参数，如 `ours`、`theirs` |
| 默认策略 | `ort` | 两个分支合并时的默认策略；`recursive` 现在是它的同义词 |
| 八爪鱼合并 | Octopus Merge | 两个以上分支合并，遇到需要人工的冲突就拒绝 |
| 子树合并 | Subtree | 把一个项目作为子目录合并进另一个项目 |
| 我方 / 对方 | ours / theirs | 当前分支（HEAD）/ 被合并的分支 |

## How They Differ

```mermaid
flowchart TD
    M[git merge other] --> S{选项}
    S -->|默认 ort| A["三方合并<br/>非冲突改动双方都保留；冲突块要人工解决"]
    S -->|"-X ours"| B["仍是三方合并<br/>冲突块自动取我方，其余改动照常合入"]
    S -->|"-X theirs"| C["仍是三方合并<br/>冲突块自动取对方"]
    S -->|"-s ours"| D["不看对方内容<br/>结果的文件树 = 我方的树，只记录合并关系"]
```

## Examples

### `-s ours`: record the history, keep our files

官方示例用它来“让当前历史取代一条旧历史”：

```bash
$ git merge -s ours obsolete
```

对无关历史需要加 `--allow-unrelated-histories`（本地实验，Git 2.53.0）：

```bash
$ git merge -s ours --allow-unrelated-histories legacy/main -m "Link legacy history"
Merge made by the 'ours' strategy.
$ git log --oneline --graph --all
*   a9ea02e Link legacy history
|\
| * 4b620a2 old 2
| * 968fa2b old 1
* 360cfc9 Initial commit
$ ls
README.md
```

旧历史的提交现在“可达”了，但文件树里没有 `app.py`。

### `-X theirs`: take the other side on conflicts

```bash
$ git merge -X theirs --allow-unrelated-histories legacy/main -m "Merge legacy"
Auto-merging README.md
Merge made by the 'ort' strategy.
 README.md | 2 +-
 app.py    | 2 ++
$ cat README.md
old readme
```

冲突的 `README.md` 取了对方（旧仓库）的内容，不冲突的 `app.py` 被带进来，并保留了旧提交的作者信息，`git blame` 能追到旧提交。

## Worked Comparison: Four Ways to Merge the Same Two Repos

场景（本地实验，Git 2.53.0）：新仓库和旧仓库**没有共同祖先**。两边都有 `README.md` 和 `shared.txt`（内容不同，但有两行相同），旧仓库另有 `app.py`，新仓库另有 `LICENSE`。

```text
新仓库 (ours)                       旧仓库 (theirs, legacy/main)
README.md   "new readme"            README.md   "old readme"
shared.txt  title: new              shared.txt  title: old
            shared line 1                       shared line 1
            shared line 2                       shared line 2
            new only line                       old only line
LICENSE     "MIT"                   app.py      "old code v1 / v2"
```

四种合并的结果：

| 命令 | `README.md` | `shared.txt` | `app.py`（只在旧仓库） | `LICENSE`（只在新仓库） | 是否停下来等人工 |
| --- | --- | --- | --- | --- | --- |
| `merge --allow-unrelated-histories` | 冲突标记，`AA` | 冲突标记，`AA` | 带进来 | 保留 | **是**，需要解决后再提交 |
| `... -X ours` | `new readme` | 全是新仓库的内容 | 带进来 | 保留 | 否 |
| `... -X theirs` | `old readme` | 全是旧仓库的内容 | 带进来 | 保留 | 否 |
| `-s ours --allow-unrelated-histories` | `new readme` | 新仓库的 | **没有** | 保留 | 否 |

`-X ours` 和 `-X theirs` 的输出里，`Merge made by the 'ort' strategy.`，结果提交有两个 parent，旧历史的提交全部可达，`git blame app.py` 能追到旧作者。而 `-s ours` 输出 `Merge made by the 'ours' strategy.`，没有任何文件变化。

### What each one actually does

```mermaid
flowchart TD
    Start["两边都新增了同一路径<br/>（add/add，没有共同祖先）"] --> M1["默认 ort<br/>当作两边都从“空文件”开始改<br/>冲突就停下来"]
    M1 -->|"-X ours"| O["冲突块 → 取我方<br/>只在我方出现的内容保留"]
    M1 -->|"-X theirs"| T["冲突块 → 取对方<br/>只在对方出现的内容保留"]
    Start --> SO["-s ours<br/>根本不看对方的内容<br/>树 = 我方的树"]
```

要点：

- **`-X ours` / `-X theirs` 仍然是完整的三方合并**：只在冲突的块上偏向一边。**只存在于对方的文件（`app.py`）照样会被带进来**。这里 `shared.txt` 里两行相同的内容（`shared line 1/2`）两边一致，所以不算冲突，保持不变；`title` 行和最后一行是冲突块，所以被偏向的一边整块取走。
- **`-s ours` 不看对方的树**：旧历史的提交可以被 `git log` 看到，但文件一个也不进来，**只在提交图上建立了联系**。
- 因为没有共同祖先，Git 把两边当成从空文件开始各自新增内容，所以几乎所有同名文件都会冲突，`-X` 就是用来批量处理这些冲突的。这是一种粗粒度的选择：**整个冲突块只能取一边**，不能按行混合，需要混合时要手工解决。

### Which one for what

| 目标 | 选择 | 为什么 |
| --- | --- | --- |
| 新仓库是主，旧文件要进来，同名文件以新的为准 | `-X ours` | 旧仓库独有的文件和历史都保留；同名文件取新仓库 |
| 旧仓库是主，同名文件以旧的为准 | `-X theirs` | 反过来，如 `README.md` 以旧仓库为准 |
| 同名文件每个都要认真看 | 默认合并，手工解决冲突 | 最安全，也最费人力 |
| 只要旧历史可追溯，不要旧文件 | `-s ours` | 工作树不变，旧提交可达 |

选择之后，**一定要检查结果**：`git diff HEAD^1 HEAD` 看相对新仓库改了什么，`git diff HEAD^2 HEAD` 看相对旧仓库改了什么，`git status`、`git ls-files` 看有没有文件被悄悄丢掉。

## Allowed Values

| 写法 | 作用 |
| --- | --- |
| `-s ort` | 默认。三方合并，能处理重命名；有多个共同祖先时先合并祖先作为参照 |
| `-s recursive` | 现在是 `ort` 的同义词（`ort` 在 Git 2.33.0 起成为默认） |
| `-s resolve` | 只能合并两个分支，不处理重命名 |
| `-s octopus` | 多个分支一起合并；需要人工解决时拒绝；多分支合并时的默认 |
| `-s ours` | 任意多个分支，结果的树总是当前分支的树，完全忽略其他分支的改动 |
| `-s subtree` | `ort` 的变体，对方是子树时先调整目录结构 |
| `-X ours` | 冲突块自动取我方；对二进制文件，整个文件取我方 |
| `-X theirs` | 与 `-X ours` 相反 |
| `-X ignore-space-change` / `-X ignore-all-space` | 忽略空白差异引起的冲突 |
| `-X subtree[=<path>]` | 指定把对方树放在哪个路径前缀下合并 |

## Gotchas

- **两个 “ours” 的含义不同**：`-s ours` 丢弃对方的全部内容；`-X ours` 只在冲突块上偏向我方，非冲突改动仍会合入。
- `-X theirs` / `-X ours` 在冲突块上“悄悄”选边，没有任何提示，容易丢掉你想保留的改动；合并后要检查 diff。
- Git 的 `theirs` 只是策略**选项**，没有名为 `theirs` 的策略。
- 想把旧项目放进一个子目录而不是和新项目的根目录混在一起，用 `-X subtree=<path>`，或者在合并前先重写旧历史、加上路径前缀，见 [[Git History Rewriting]]。

## Connections

### Builds on
- [[Git Merge]]
- [[Git Unrelated Histories]]

## Sources

- [git-merge — Merge Strategies](https://git-scm.com/docs/git-merge)
