---
draft: true
name: session-handoff
version: 0.1.0
description: |
  Decide when a long session should be compacted, cleared or moved, write a
  handoff file that lets a fresh context continue without the old conversation,
  and carry out the clear when the environment allows it. Use when context use
  passes ~40%, before starting a new module or phase, when earlier conclusions in
  the conversation have been overturned, when the user is leaving their computer,
  or when the user says "/session-handoff", "写交接", "清一下 context",
  "compact 还是 clear", "换个会话继续".
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
---

# /session-handoff — 交接文件与清空 context

目标：把"下一步要做什么、按什么规则做"全部放进文件，让新的 context 只读文件就能接着干，不依赖旧对话。

## 什么时候提醒用户

在回复末尾用一两句提醒，**不要自己突然清空**。满足任意一条就提醒：

| 信号 | 说明 |
| --- | --- |
| context ≥ 40% | 用 `get_usage` 看 `percentUsed`；之后每轮都要重新发送这些 token |
| 要开始一个新模块或新阶段 | 前一阶段的结论已经写进文件，对话本身没用了 |
| 对话里有被推翻的结论 | 摘要或旧对话可能把过时的说法带进下一步（例：先认定 A，后来被更权威的来源改成 B） |
| 用户要离开电脑 | 先交接，再决定是继续跑、清空，还是停下 |
| 一次工具输出很大（读了整页网页、整个文件） | 内容已经提炼进文件后，原文留在 context 里只是负担 |

不要提醒的情况：正在改一组相互依赖的文件、改到一半；或者当前任务五轮以内就能做完。

## `/compact`、`/clear`、新会话怎么选

| 方式 | 留下什么 | 适合 | 风险 |
| --- | --- | --- | --- |
| `/compact` | 对话的自动摘要 | 讨论还在进行，很多判断还没写进文件 | 摘要会保留过时的结论；越压越模糊 |
| `/clear` + 交接文件 | 只有系统规则和交接文件 | 状态都已经落在文件里，接下来是"按清单干活" | 交接文件漏写的东西就丢了，所以写完要自查 |
| 新会话 | 一个全新的 context，旧会话保留 | 要并行做独立的事，或者想保留旧会话随时回去看 | 有的环境不能从手机或 Remote Control 开新会话 |

默认推荐 **`/clear` + 交接文件**；只有在关键结论还没落到文件时才用 `/compact`。

## 交接文件怎么写

位置：`~/.cache/<项目或课程>/HANDOFF.md`（中间文件放 `~/.cache`，不放 `/tmp`，也不放网站的可见目录）。控制在 80 行以内。

```markdown
# <任务>：交接（YYYY-MM-DD）

<一句话目标 + 截止时间。工作目录的绝对路径。>

## 开工前先读（规则全在这些文件里，不用回看旧对话）
1. <文件路径>：<它管什么>
2. ...
（只写指针，不要把文件内容抄进来；抄进来就有两份，迟早不一致。）

## 待办（按顺序）
### A. <阶段>
1. <具体动作>：<做到什么算完成>
...

## 现状速记
- <版本号、数量、备份位置、哪些已经审过、哪些还没审>

## 已推翻的结论
- <以前认为 X，后来按 <来源> 改成 Y>（防止新 context 从旧文件或摘要里把 X 捡回来）

## 坑
- <这次踩过、下次还可能踩的>

## 需要用户决定的
- <没有就写"无">
```

写完自查三件事：
1. 交接文件里提到的每个文件都存在，路径是绝对路径或相对工作目录的路径。
2. 对话里做出的、还没写进项目文件的决定，要么补进项目文件，要么写进交接文件。
3. 运行摘要和日志（如果项目有）已经追加。

## 清空的操作

1. 写好交接文件，告诉用户清空后要发的第一句话，例如：`读 ~/.cache/<项目>/HANDOFF.md，按里面的顺序做。`
2. 能替用户清空时（有 `mcp__ccd_session_mgmt__clear_session` 之类的工具），先说完要说的话，再调用；清空发生在本轮结束后，之后不会自动继续，要等用户发第一句话。
3. 不能清空时，直接说明原因，给出替代方案（见下节）。

## 已知限制（Claude 桌面版）

- 工具说明写着"正在给 Remote Control 客户端服务的会话不能被清空"，但 2026-11-30 实测：开着 Remote Control 时，`clear_session("self")` 被接受了，在本轮结束后执行。所以先试，被拒绝再用替代方案。
- **清空的代价（2026-11-30 实测）**：清空后这个会话的 Remote Control 断开（`remoteControlState: off`），手机上的会话列表里就没有它了；电脑上会话还在、标题不变，但对话是空的。用户在外面时就断了线，交接文件写好也没法发第一句话。所以：
  - 清空前在回复里写明：「清空后手机会断开；回到电脑打开会话『<标题>』，发 <第一句话>」。会话标题要写出来，因为对话已空，用户只能靠标题找。
  - 用户只有手机时，优先用替代方案 1（继续在当前会话按交接文件做），不要替用户清空；除非用户明确接受断线。
  - 旧对话没有丢：磁盘上 `~/.claude/projects/<项目路径>/<uuid>.jsonl` 还在，按交接文件的时间找最后修改的那个；`list_events` 只能看到清空后的内容。
- 想从手机管理多个会话：一个会话的 Remote Control 只服务这一个会话。要从手机开新会话、在多个会话之间切换，用 CLI 的 server mode：`claude remote-control`（别名 `claude rc`），电脑要一直开着、进程不能退出。见 [Remote Control 文档](https://code.claude.com/docs/en/remote-control)。
- 从手机通过 Remote Control 发来的消息，不能用来开新会话。
- 能清空的，只有当前会话和它开出来的空闲会话；用户置顶的、正打开在屏幕上的、还有排队消息的会话都会被拒绝。

用户在外、只有手机时的替代方案：
1. 继续在当前会话做，但只按交接文件干活，少读大文件、网页只取需要的部分，并在 context 到 60% 左右时再提醒一次。
2. 回到电脑后再 `/clear`，或在电脑上点开新会话的卡片。
3. 让用户在手机上先断开这个会话的 Remote Control，再清空（断开后手机就看不到这个会话了，回到电脑才能继续）。

## 和其他 skill 的关系

- 课程类任务（`course-notes`）在模块之间换手时，用本 skill 写交接文件。
- 项目每轮收尾、写报告和核对台账，是另一件事；本 skill 只管 context 和交接。
