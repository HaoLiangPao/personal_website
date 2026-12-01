---
draft: true
name: course-notes
version: 0.1.0
description: |
  Turn one module of a course (lectures, slides, embedded quizzes) into atomic
  notes in the vault, aligned with the course's own version of each construction,
  plus an exam prep path and a depth backlog. Course-specific facts (where the
  lectures live, exam rules, confidentiality) are in courses/<course>.md.
  Use when the user says "/course-notes", "把 <模块> 的知识库补全", "按考试要求检查笔记",
  "像 RSA 那样做 Graph / DC / DP", or wants a course module's notes audited against
  the lectures.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Grep
  - Glob
---

# /course-notes — 课程模块 → 原子笔记

这个 skill 管**课程层**：讲课覆盖了什么、笔记和课程讲法是否一致、考前怎么复习。**单篇笔记**的写法和审核（Key Terms、配图、出处、示例、校验脚本）一律按 `atomic-note-review`，这里不重复。

开始前先读 `courses/<course>.md`（例如 `courses/cs6515.md`）：讲课在哪里、怎么读、考试规则、保密要求、笔记目录和题库位置都在那里。没有对应文件就先和用户一起建一个，格式照 `cs6515.md`。

## 验收标准

1. **考试覆盖**：模块里每一讲的每个 slide 主题，都能对应到一篇笔记。
2. **正确性优先**：构造、常数、目标值、例子用脚本跑过；和课程讲法不同时，**以课程为准**（教学团队的更正优先于讲课，见下节），另一种写法注明「等价写法」。
3. **深度**：考试范围之外，补到研究生水平的理解。拿不准的内容只写出处（论文、教材章节），标「未深入」，不硬写。

## 信息来源的优先级

**课程平台上教学团队的更正（公告、staff 回复）> 讲课 slide > 指定课本 > 其他资料。**
- 冲突时用优先级最高的那个，笔记里写明"讲课写 X，staff 在 <帖子> 更正为 Y"。
- 题库、互动页、旧笔记这类 AI 生成或来历不明的材料**不能当依据**：只用来对照，和课程不一致就改它们，不要反过来。
- 考试范围 = 讲课 + 教学团队帖子（含练习题清单）。其余算 extra：题库里打标签、不进测试、也不为它们新出题。

## 步骤

1. **讲课清单**：按课程文件里的方法，拿到模块每一讲的 slide 标题，包括内嵌 quiz。只记标题和 quiz 名，不抄课程内容。
2. **教学团队帖子**：在课程论坛搜这个模块的关键词（算法名、可用算法清单、练习题帖、补充材料、考试说明），读 staff 回复，记下更正和范围说明。这一步在写笔记**之前**做。
3. **对照表**：逐个 slide 主题对到现有笔记（`grep` 关键词，不整目录读正文）。产出三类：已覆盖、缺笔记、笔记里没提到。
4. **核对课程版本**：对每一条课程特有的构造或公式（归约的 gadget、目标值、填充数、标准形、近似比……），在笔记里找到对应的写法，和讲课 slide、staff 帖子对一遍。slide 是手写视频时，截图核对（方法在课程文件里）。**只核对教材或 Wikipedia 不够**，课程常常用自己的版本。
5. **补写和修正**：缺的笔记按 `atomic-note-review` 写，默认 `draft: true`；不一致的改成课程版本。已有笔记里没有出处的复制内容（尤其是已发布的）要重写。数值例子、构造的正确性用 `~/.cache` 或 scratchpad 里的脚本验证，在笔记里写一句「用脚本核对过」。
6. **校验**：`check_notes.py`、`check_mermaid.mjs`（见 vault 的 `CLAUDE.md`）。
7. **备战路径**：在课程文件指定的路径页里加这个模块的一节：
   - 「讲课 → 笔记」对照表，标出本次新增和修正。
   - 阶段表：先读哪些笔记 → 读完要能做到什么 → 对应题库 subtopic（题数）→ 时间。
   - 讲课内嵌 quiz 清单（官方样题）。
   - 考场清单：本模块最容易错的 4–6 条。
8. **题库**：逐题对照讲课和 staff 帖子，改错的答案和解释；超出考试范围的题标 extra 并写明理由，让它们不进测试。
9. **待写清单**：在 `Admin/Agentic Assisted Maintenance/待写清单.md` 的课程一节里更新这个模块的状态，列出考后深化项（只写出处，标「未深入」）。

## 注意

- 课程材料可能保密：课程文件写明哪些内容不能进已发布的笔记。引用课程平台的页面保持 `draft: true`。
- 一个会话只做一个模块。context 超过约 40% 或换模块时，按 `session-handoff` 写交接文件并提醒用户。
- 不要自动 commit。
