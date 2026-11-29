---
title: Agent Verification Loop
tags:
  - LLM
  - Agent
  - Testing
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Agent Verification Loop（agent 验证闭环）是让 agent 和人都能拿到**客观证据**、证明改动正确的机制：给 agent 一个**它能运行、能读到结果**的检查，让它反复修改直到检查通过，再由独立的检查把关。

Claude Code 的最佳实践文档把这一点放在首位：检查几乎可以是任何东西，只要 agent 能读到结果，比如一个测试文件、构建的退出码、linter、一个把输出和样例文件做 diff 的脚本、一张和设计稿对比的截图。如果仓库里已经有这样的检查，说明文件里最有用的一行就是运行它的命令。这条原则不限于某个工具。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 验证闭环 | Verification Loop | 修改 → 检查 → 读结果 → 再修改 |
| 检查 | Check | agent 能运行并读到结果的验证，如测试、构建、lint |
| 证据 | Evidence | 运行的命令和它的输出，而不是“测试都通过了”这句话 |
| 强制 | Enforcement | 不依赖 agent 自觉、由系统保证的检查 |
| 独立评审 | Independent Review | 由没看过写代码过程的另一方审查 |
| 控制系统 | Control Systems | DORA 对自动化测试、版本控制、快速反馈的统称 |

## The Loop

```mermaid
flowchart LR
    T[任务 + 验收标准] --> C[agent 修改代码]
    C --> R["运行检查<br/>测试、类型、lint"]
    R --> O{"结果"}
    O -->|失败：读输出| C
    O -->|通过| IR["独立评审<br/>干净的上下文"]
    IR -->|有问题| C
    IR -->|通过| CI["CI 必需检查<br/>分支保护"]
    CI --> M[合并]
```

## Levels of Enforcement

检查可以从“agent 自己决定”一直到“系统强制”。Claude Code 文档按严格程度列出了几种（这里按通用含义描述）：

| 层级 | 做法 | 谁保证 |
| --- | --- | --- |
| 写在提示里 | “改完运行这些测试，直到通过为止” | agent 自己判断 |
| 目标条件 | 设定一个完成条件，由另一个模型在每轮之后检查是否满足 | 另一个模型 |
| 钩子 | agent 想结束时运行脚本，脚本失败就让它继续工作 | 运行 agent 的程序（harness） |
| 独立评审 | 在一个没看过对话的新上下文里审查 diff，不受写代码时推理的影响 | 另一个审查者 |
| CI 和分支保护 | 必需的状态检查不通过就不能合并 | 代码托管平台，见 [[GitHub Branch Protection]] |

无论用哪一层，都要**要证据**：运行的命令和输出，或截图。文档的说法是，“所有测试都通过了”这句话本身说明不了什么，读输出比自己重跑一遍还快；对于你没有看着的会话，这是你唯一的证据。

## Tests Can Be Wrong Too

验证闭环的质量取决于检查的质量：

- **测试必须能真正失败。** Willison 强调先确认测试失败（red），否则可能写出一个本来就会通过、根本没测到新代码的测试，见 [[Test-Driven Development]]。
- **期望值必须独立。** agent 同时写代码和测试时，容易写出用实现本身计算期望值的测试，见 [[Tautological Test]]。
- **用变异测试检查测试。** Böckeler 的做法是用变异测试监控回归测试的质量，而不是给 agent 写复杂的流程指令，见 [[Mutation Testing]]。
- **agent 可能“修”错方向。** Böckeler 提醒，agent 可能把红的测试改绿，而不是修代码；但红的测试至少给了它一个回头检查已有需求的信号。
- **测试全绿不等于功能可用。** 文档建议在 agent 说完成之后，再让它构建并运行应用、看实际结果，这能发现测试和类型检查漏掉的问题。

## Why Testability Matters More with AI

DORA 2025 报告的核心结论是 AI 会放大已有的东西。AI 让变更量增加；**没有强的控制系统，比如强的自动化测试、成熟的版本控制和快速的反馈循环，变更量的增加会导致不稳定**。松耦合、反馈快的团队有收益，紧耦合、流程慢的团队几乎没有收益，见 [[DORA Capabilities]]。

换句话说，代码越容易被快速、确定地测试（[[Design for Testability]]），agent 的行为就越容易被检查，AI 写的代码就越可控。

## Examples

### One command the agent can read

```bash
#!/usr/bin/env bash
# One command an agent (or a person, or CI) can run and read.
set -u
echo "== tests"
python -m pytest -q 2>&1 | tail -3
status=${PIPESTATUS[0]}
if [ "$status" -eq 0 ]; then echo "CHECK PASSED"; else echo "CHECK FAILED (exit $status)"; fi
exit "$status"
```

在 [[Test-Driven Development]] 的例子目录里运行：

```text
== tests
.....                                                                    [100%]
5 passed in 0.05s
CHECK PASSED
exit code: 0
```

在 [[Tautological Test]] 的例子目录里运行（4 个同义反复测试通过，2 个独立测试发现了 bug）：

```text
== tests
FAILED test_independent.py::test_tax_is_rounded_half_up_to_the_cent - assert ...
FAILED test_independent.py::test_existing_subscribers_are_kept - AssertionErr...
2 failed, 4 passed in 0.06s
CHECK FAILED (exit 1)
exit code: 1
```

退出码让程序（钩子、CI）能判断结果；最后几行输出让 agent 知道哪里失败、为什么。

### Evidence in a hand-off（示意）

```text
Done: added department filter to search API.
Evidence:
  $ make test        → 142 passed in 8.3s
  $ make lint        → no issues
  $ curl -s 'localhost:8080/search?q=plan&department=finance' | jq '.results | length'  → 3
Not verified: behaviour with more than 10,000 results (no test data).
```

## Gotchas

- 检查要快：检查越慢，agent 越倾向于少跑，反馈越晚。
- 不稳定的测试会让 agent 学会“重跑直到通过”，侵蚀所有人对测试的信任，见 [[Risk-Based Test Design]]。
- 写在说明文件里的“必须跑测试”不是强制；不能有例外的规则要放到钩子或 CI 里，见 [[Agent Instruction Files]]。
- 交接时写明**没有验证的部分**，比只写“完成了”更有用。

## Connections

### Part of
- [[Memory and Context/index|Memory and Context]]

### Related
- [[Test-Driven Development]]
- [[Mutation Testing]]
- [[Tautological Test]]
- [[Design for Testability]]
- [[Test Oracle]]
- [[DORA Capabilities]]

## Sources

- [Claude Code — Best practices](https://www.anthropic.com/engineering/claude-code-best-practices)
- [Simon Willison — Red/green TDD](https://simonwillison.net/guides/agentic-engineering-patterns/red-green-tdd/)
- [Birgitta Böckeler — TDD inside the agent loop: theater or actual value?](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html)
- [Google Cloud — Announcing the 2025 DORA Report](https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report)
