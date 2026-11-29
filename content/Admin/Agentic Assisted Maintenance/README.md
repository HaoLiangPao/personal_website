---
title: Agentic Assisted Maintenance
tags:
  - Admin
  - Agent
draft: true
---

# Agentic Assisted Maintenance（AAM）

> 2026-11-28 建立。目标：让 Claude（Claude Code / Claudian）在帮我维护知识花园的同时，逐渐了解我：哪里薄弱、哪些该写清楚、什么学习方法对我有效。

## 1. Claudian 是怎么运行的，token 花在哪

Claudian 是 Obsidian 插件，本质是在 vault 根目录（`content/`）启动一个 Claude Code（或 Codex）进程。每发一条消息，模型会进入一个循环：读上下文 → 调工具（Bash、Read、Write…）→ 把工具结果追加到上下文 → 再调一次模型，直到这一轮做完。

关键在于：**每调一次模型，都要把整段对话从头再读一遍**。有缓存（cache read）会便宜很多，但量还是按上下文长度 × 调用次数累积。

实际数据（`~/.claude/projects/...content/` 下的会话记录）：

| 会话 | 用户消息 | 模型调用 | 最大上下文 | 累计读入 |
| --- | --- | --- | --- | --- |
| CS 区域笔记审核（Opus，11-16 到 11-29） | 24 | 1034 | 93 万 | 4.7 亿 token |
| OMSCS 资料整理（Sonnet） | 5 | 204 | 30 万 | 3200 万 |
| 金融知识图谱（Sonnet） | 2 | 157 | 21 万 | 2000 万 |
| 其他 6 个会话合计 | — | ~300 | — | ~2500 万 |

结论：

- `CLAUDE.md` 本身只有 2KB，不是问题。问题是**一个会话跑了 12 天、6 个区域、Git 迁移、测试、agent 文件迁移全部在里面**，上下文涨到 93 万，后面每一次 Bash 调用都要背着这 93 万。最后「把 skill/memory 放进 .claude」这件小事，就是在这个巨大上下文里做的，所以看起来特别贵。
- 这就是 [[Context Rot]] 讲的现象：上下文越长，越贵，也越容易忘前面的约定。

### 省 token 的做法（按效果排序）

1. **一个话题一个会话**。一个区域审核完就开新会话；需要延续的东西写进笔记、`待写清单` 或 memory，而不是靠聊天记录。
2. 会话超过 ~20 万上下文（Claudian 会显示百分比）就收尾：让它把结论写进文件，然后开新会话。
3. 批量机械工作（几十篇笔记查断链、补 frontmatter）用 Sonnet，Opus 留给需要判断的改写。
4. 大批量审核让它派 subagent 一篇篇做，主会话只收结论，主上下文不会膨胀。
5. 常驻的东西（`CLAUDE.md`、`MEMORY.md`）保持短；长的流程放 skill，只有用到时才加载。

## 2. 记忆机制设计

参考 [[Agent Memory Types]]：分成「agent 怎么跟我合作」和「我是怎样的学习者」两层，放在不同地方。

```mermaid
flowchart LR
    Chat["Claudian / Claude Code 对话"] -->|"自动：我的偏好、纠正"| Mem[".claude/memory/<br/>Claude Code 原生 auto memory"]
    Chat -->|"/garden-harvest：确认后写入"| AAM["Admin/Agentic Assisted Maintenance/"]
    Paste["粘贴的 ChatGPT / claude.ai 对话"] -->|"/garden-harvest"| AAM
    AAM --> Profile["学习者画像.md"]
    AAM --> Backlog["待写清单.md"]
    AAM --> Notes["新原子笔记（draft: true）"]
    Mem -->|"每次会话开头自动加载 MEMORY.md"| Chat
    Profile -->|"harvest 时读取"| Chat
```

| 层 | 放哪里 | 谁写 | 每次会话的成本 |
| --- | --- | --- | --- |
| 合作偏好（「关键名词要中英对照」「不要主动 commit」这类纠正） | `.claude/memory/`（隐藏、git 跟踪、不发布） | Claude Code 自动 | 只加载 `MEMORY.md` 索引，几百 token |
| 学习者画像：强项、薄弱点、有效的学习方法 | [[学习者画像]] | `/garden-harvest`，我确认后写 | 0（只有 harvest 时读） |
| 待写 / 待补的知识点 | 本文件夹 `待写清单.md` | 同上（[[待写清单]]） | 0 |
| 流程本身 | `.claude/user/skills/garden-harvest/SKILL.md` | 一次性 | 只有 skill 描述常驻，约 50 token |

为什么 auto memory 不放在 Admin：可见目录里的每个 `.md` 都要有 `draft` 字段，而 Claude Code 自动写的 memory 文件不会带这个字段，会让中午的自动发布检查失败。所以它放在隐藏的 `.claude/memory/`，用 `autoMemoryDirectory` 设置指过去（这个设置只能写在 `settings.local.json` 或用户级设置里）。Obsidian 里看不到它也没关系，那一层是给 agent 用的；给我读的是本文件夹。

## 3. 日常怎么用

- **随时聊**：在 Claudian 里讨论任何话题。`CLAUDE.md` 里有一条短规则：讨论出有价值的知识点时，在回答末尾用一两行提示「这几个可以写成原子笔记」，**只提示，不自动写**。
- **收割**：觉得值得记下来时，输入 `/garden-harvest`（也可以先粘贴一段 ChatGPT / claude.ai 的对话再输入）。它会：
  1. 列出候选原子笔记，标出已有笔记里能补充的位置；
  2. 提出对 `学习者画像` 和 `待写清单` 的更新（比如「这次连续三次追问 Git 对象模型 → 薄弱点」）；
  3. 我选哪些要做，它再写。
- **定期复盘**（每两周一次，开新会话）：`/garden-harvest review`，根据最近修改的笔记和画像，提醒我该补哪些、哪些草稿可以发布。

其他 Claude 对话（claude.ai 网页、手机）没法自动读取，最省事的办法就是复制粘贴进来再 harvest，和现在处理 ChatGPT 记录的方式一样。

## 4. 安装步骤（一次性）

这个设计在 worktree 分支里写好，以下几步需要在真正的 vault 里做：

1. 把本文件夹和 `.claude/user/skills/garden-harvest/` 合并到 vault。
2. 建 skill 链接：`ln -s "$PWD/.claude/user/skills/garden-harvest" ~/.claude/skills/garden-harvest`
3. 在 `content/.claude/settings.local.json` 加 `"autoMemoryDirectory": "<content 的绝对路径>/.claude/memory"`。
4. 在 `.claude/CLAUDE.md` 加下面这段：

```markdown
## 知识花园助理

- 讨论中出现值得记下来的知识点、或暴露出我理解不清的地方时，在回答末尾用一两行提示，例如「可以记成原子笔记：X、Y；可以补进 [[Z]]」。只提示，不要自动写，等我用 `/garden-harvest`。
- 学习者画像和待写清单在 `Admin/Agentic Assisted Maintenance/`，只在 harvest 时读写。
- 一个会话只做一个话题；上下文很长时提醒我收尾并开新会话。
```

5. Codex：Claudian 当前默认用 Codex，而 Codex 读 `AGENTS.md`，不读 `CLAUDE.md`、也没有 Claude 的 auto memory。上面的机制只在选 Claude 模型时生效。要在 Codex 里也用，需要另放一份 `AGENTS.md`（注意可见目录的发布规则）。

## 5. 隐私

本文件夹是 `draft: true`，不会出现在网站上。但按网站规则草稿源码可能公开；如果网站源码仓库是公开的，`学习者画像.md` 里不要写不想公开的内容，或把画像移到 `.claude/` 下。
