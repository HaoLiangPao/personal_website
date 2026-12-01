---
title: Best AI Practice
tags:
  - LLM
  - Agent
draft: true
---

和 AI 团队一起做产品的方法，从实际项目中总结。先读 [[合作方式经验]]。

## Agents

放进 `.claude/agents/`（全局或项目级）即可使用。`title` 和 `draft` 是网站字段，可以删掉。

| 角色 | 文件 | 模型 | 什么时候用 | 实战情况 |
| ---- | ---- | ---- | ---------- | -------- |
| 主驾驶 / 创始人 | [[founder\|founder]] | 最强可用 | 放进 CLAUDE.md，不作为子代理 | 规则来自实战，本文件是提炼版 |
| CTO | [[cto\|cto]] | Opus | 架构、选型、数据模型 | 角色用过，本文件是提炼版 |
| 工程师 | [[engineer\|engineer]] | Sonnet | 按 spec 实现 | 角色用过，本文件是提炼版 |
| QA | [[qa\|qa]] | Sonnet | 独立验证，Go/No-Go | 角色用过，本文件是提炼版 |
| 实习生 | [[intern\|intern]] | Haiku | 机械转换 | 角色用过，本文件是提炼版 |
| 代码审核 | [[code-guardian\|code-guardian]] | 继承 | 提交前审核 | 现有文件原样复制，实测一次 |

## Skills

放进 `.claude/skills/<name>/SKILL.md`。

| 类别 | Skill | 用途 | 来源 |
| ---- | ----- | ---- | ---- |
| 规划与决策 | `design-doc` | 写设计文档、ADR、报告 | 现有 skill 去项目化 |
| 规划与决策 | `decision-ledger` | 唯一台账、批量裁决 | 从做法新提炼 |
| 派活与验收 | `subagent-spec` | 写任务书 | 从做法新提炼 |
| 派活与验收 | `ship-check` | 验收和上线关卡 | 现有 skill 去项目化 |
| 测试与观测 | `synthetic-pilot` | persona 代理试用 | 从做法新提炼 |
| 交接与收尾 | `round-closeout` | 收尾、交接、汇报 | 从做法新提炼 |
| 交接与收尾 | `session-handoff` | 判断何时 compact / clear / 换会话，写交接文件，执行清空 | 从 2026-11-30 CS6515 长会话提炼 |
| 理解代码 | `understand` | 为陌生代码库生成文档 | 现有 skill 原样复制 |
| 知识整理 | `atomic-note-review` | 审核并改写原子笔记：核对事实、中英文术语表、配图、出处 | 从 CS Area 改写实战提炼 |
| 知识整理 | `garden-harvest` | 把对话收割成原子笔记，维护学习者画像和待写清单 | 从 Claudian 协作复盘提炼 |
| 知识整理 | `garden-audit` | 图谱审计：薄弱枢纽、孤岛、缺失链接、跨领域 spark | 从 2026-11-28 图谱审计提炼 |
| 知识整理 | `course-notes` | 课程模块 → 原子笔记：对照讲课补缺、以课程版本为准、写备战路径 | 从 2026-11-29 CS6515 NP/LP 补全提炼 |

「新提炼」的 skill 和所有角色文件还没有以这种形式实际运行过，第一次用时要留意。实际在用的全局规则、agent 和 skill 放在 vault 的隐藏目录 `.claude/user/`（git 跟踪，`~/.claude` 里是指向它们的链接，说明见 `.claude/README.md`）。本目录是给网站用的文档副本。
