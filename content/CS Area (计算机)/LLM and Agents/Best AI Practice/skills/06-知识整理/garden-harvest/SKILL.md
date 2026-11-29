---
draft: true
name: garden-harvest
version: 0.1.0
description: |
  Harvest the current conversation (or a pasted ChatGPT / claude.ai transcript) into
  the knowledge garden: propose atomic-note candidates, additions to existing notes,
  and updates to the learner profile and writing backlog in
  Admin/Agentic Assisted Maintenance/. Use when the user says "/garden-harvest",
  "收割一下", "把这些记下来", "总结成笔记/经验", or "/garden-harvest review" for a
  periodic review of gaps and drafts.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - AskUserQuestion
---

# /garden-harvest — 把对话收割进知识花园

文件都在 `Admin/Agentic Assisted Maintenance/`（下称 AAM）：`学习者画像.md`、`待写清单.md`。设计说明见同目录 `README.md`。

省 token：只读需要的文件。查已有笔记用 `grep -rl` / 文件名搜索，不要整目录读正文。

## 模式一：收割（默认）

1. **来源**：当前对话；如果用户粘贴了外部对话，只处理粘贴的部分。
2. **读** `学习者画像.md` 和 `待写清单.md`。
3. **查重**：对每个候选知识点，用文件名和 `grep` 找已有笔记。已有就改成「补充到某篇已有笔记」。
4. **一次性给出提案**，不要先写：
   - 新原子笔记：标题、一句话要点、放在哪个目录、和哪些已有笔记互链。
   - 补充已有笔记：哪篇、补什么（例子、图、对照表）。
   - 画像更新：每条带依据。只在有证据时写「薄弱点」，标准是同一概念被追问两次以上，或解释后仍有误解；不要凭一次提问下结论。
   - 待写清单：这次不做、但值得以后写的。
5. **等用户选择**，再执行：
   - 写笔记按 `atomic-note-review` skill 的规范（新笔记 `draft: true`、中英对照、配图、例子、出处）。
   - 更新画像和清单。改画像时可以合并或删掉已过时的条目，保持一页以内。
6. 汇报写了哪些文件。

## 模式二：复盘（`/garden-harvest review`）

建议在新会话里做。

1. 读画像和清单。
2. `git log --since="2 weeks ago" --name-only` 看最近改了哪些笔记。
3. 统计草稿：`grep -rl '^draft: true' "CS Area (计算机)"`，挑出最近改过、看起来已完成的。
4. 输出一页以内：
   - 可以发布的草稿；
   - 待写清单里最该先做的 3 条，以及原因（和最近学的东西有关、或被反复问到）；
   - 画像里需要验证或删掉的条目。
5. 用户确认后再改文件。
