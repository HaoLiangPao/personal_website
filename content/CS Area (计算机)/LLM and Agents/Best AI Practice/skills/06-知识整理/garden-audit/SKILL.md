---
draft: true
name: garden-audit
version: 0.1.0
description: |
  Audit the knowledge garden as a graph: find hub notes that are thin or lack
  examples, isolated areas and orphan entry notes, missing links between related
  notes, and cross-domain "spark" links (e.g. Finance ↔ CS, Humanities ↔ Finance).
  Produces a prioritized report in Admin/知识花园审计/ and does not edit notes.
  Use when the user says "/garden-audit", "花园审计", "看看哪些笔记写得不好",
  "找找新的链接", "跨领域有什么可以连起来的", or wants a health check of an area.
allowed-tools:
  - Bash
  - Read
  - Write
  - Grep
  - Glob
---

# /garden-audit — 知识花园图谱审计

只出报告，不改笔记。改写交给 `atomic-note-review`，用户确认后在新会话里做。

省 token：先用脚本拿数字，只读脚本挑出来的少数笔记（一般 3-6 篇）。不要整目录读正文。

`G=.claude/user/skills/garden-audit/scripts/graph.py`，`S=.claude/user/skills/atomic-note-review/scripts`，都在 vault 根目录运行。

## 步骤

1. **范围**：用户指定的区域或笔记；没指定就全库结构 + 一个重点区域。
2. **结构**：
   - `python3 $G hubs --top 15`：入链最多的笔记（附字数）。
   - `python3 $G areas`：领域间链接条数。找孤岛（几乎没有跨领域链接的领域）、单向关系（A→B 很多、B→A 为 0）、缺 `index.md` 的领域、入链为 0 的入口笔记。
3. **质量**：
   - `python3 $G weak "<目录>" --top 30`：最短、缺示例、缺图、没有入链的。
   - `python3 $S/check_notes.py "<目录>" --vault .`：Key Terms、出处、示例、死链。
   - **优先级 = 入链数 × 薄弱程度**。被很多笔记引用却很薄的枢纽排最前，改它收益最大。
4. **抽读**：对排名最前的 2-3 篇和 1 篇作为对照的好笔记，读全文。看：
   - 提出了问题却没回答（如列了 Failure Questions 没有答案）；
   - 只有定义和链接列表，没有机制、没有「违反会怎样」的例子；
   - 同一话题在两个领域各写各的、互相不链接（用 `$G focus "<笔记>"` 看邻居）。
5. **跨领域 spark**：从学习者画像和各领域笔记标题里找同构的概念（同一种结构在不同领域出现）。每条要写清「为什么成立」，并指出不成立的边界（比如均值-方差优化是二次规划，不是 LP）。用 `grep` 核对目标笔记里是否已经提到，避免建议已有的链接。
6. **写报告**：`Admin/知识花园审计/<日期> <主题>.md`，`draft: true`。结构：一句话结论 → 结构 → 质量表（笔记、入链、字数、问题、建议）→ spark 表 → 执行顺序 → 复现命令。数字都来自脚本输出，不要估。
7. **更新** `Admin/Agentic Assisted Maintenance/待写清单.md`：把报告里的待办加进去，链到报告。
8. 汇报，并问用户先做哪一项。

## 已知局限

- 默认不统计 `Admin/`、`Template/`、`Clippings/`：审计报告和待写清单会给被提到的笔记制造假入链。`--all` 包含它们。
- 「示例」= 任何非 mermaid 的代码块（含没写语言的）；用表格举例的笔记会被误判为缺示例，抽读时确认。
- 「图」= mermaid 或图片嵌入；`![[另一篇笔记]]` 不算。
- 入链包括来自草稿的链接；网站上草稿不发布，所以「只有草稿链到它」的已发布笔记在网站上其实是孤立的。
- 字数 = 汉字数 + 英文词数，不含代码，只用于相对比较。
- 改脚本后跑 `python3 scripts/test_graph.py`。
