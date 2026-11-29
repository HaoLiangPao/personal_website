---
title: Agent Harness
tags:
  - LLM
  - Agent
type: concept
source: experience
Status: seed
draft: true
---

Agent Harness（智能体外壳）指模型以外的那一层：它给模型提供工具，管理模型能看到的上下文，替模型执行循环，并决定哪些操作需要人确认。Claude Code、Codex、Agent SDK 都是 harness。

这组笔记来自我使用 Claude Code 过程中反复追问的问题，按通用概念来写，Claude Code 只作为例子出现。[[Memory and Context/index|Memory and Context]] 讲「模型能看到和记住什么」，这组讲「harness 怎样运行」。

```mermaid
flowchart TB
    U[用户] --> L[Agent Loop]
    L --> M[模型]
    L --> T[工具]
    C[Prompt Caching] -.->|决定成本| L
    S[Skill 按需加载] -.->|决定加载什么| L
    P[Hooks 与权限] -.->|决定能做什么| T
    A[Subagent] -.->|独立上下文| L
```

## Notes

| 笔记 | 回答的问题 |
| --- | --- |
| [[Agent Loop]] | 一条消息背后发生了什么？为什么会调用几十次模型？ |
| [[Prompt Caching]] | token 花在哪里？为什么长会话这么贵？ |

## 计划中

Skill 按需加载、Subagent 与独立审核、Hooks 与权限模式、Auto Memory，以及放在 Git 目录下的 Git Worktree。
