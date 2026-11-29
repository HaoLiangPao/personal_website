---
title: Agent Instruction Files
tags:
  - LLM
  - Agent
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Agent Instruction Files（agent 说明文件）是放在仓库里（或用户、组织级位置）的、**由人编写的持久说明**，agent 在开始工作时读取它们，了解这个项目怎么构建、怎么测试、有哪些约定。它解决的问题是：每个会话都从空白开始，没写下来的东西，下一个会话就不知道。

最通用的形式是开放格式 **AGENTS.md**：官网称它是“给 agent 的 README”，与写给人看的 README 互补，放的是 agent 需要、但会让 README 变得杂乱的细节，如构建步骤、测试、约定。AGENTS.md 现在由 Linux 基金会下的 Agentic AI Foundation 管理，官网列出的支持者包括 OpenAI Codex、Google Jules、Cursor、Aider、VS Code、GitHub Copilot 的 coding agent 等。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 说明文件 | Instruction File / Rules File | 给 agent 的持久项目说明 |
| 记忆库 | Memory Bank | 跨所有会话适用的上下文文档的统称（Böckeler 的用法） |
| 作用域 | Scope | 说明适用的范围：组织、用户、项目、子目录 |
| 最近优先 | Nearest Wins | 目录树里离当前文件最近的说明优先 |
| 加载方式 | Inclusion Mode | 始终加载、按文件匹配加载、手动加载 |
| 强制机制 | Enforcement | 不依赖模型自觉的约束，如钩子、CI 检查、分支保护 |

## Scopes

```mermaid
flowchart TD
    ORG["组织级<br/>公司统一的规范和合规要求"] --> USER["用户级<br/>个人偏好，适用于所有项目"]
    USER --> PROJ["项目级<br/>仓库根目录：构建、测试、约定"]
    PROJ --> SUB["子目录级<br/>services/api/、packages/ui/ 各自的说明"]
    SUB -.->|"冲突时：更具体的优先"| PROJ
```

几个工具的共同做法：

- **AGENTS.md**：大型 monorepo 可以在每个子项目里放一个 AGENTS.md，agent 自动读取目录树里**最近的**那个，所以最近的优先。官网举例说，当时 OpenAI 的主仓库里有 88 个 AGENTS.md。
- **Kiro**：steering 文件分**工作区**（项目里的 `.kiro/steering/`）和**全局**（主目录下的 `~/.kiro/steering/`）；冲突时工作区优先。全局 steering 也可以作为团队统一下发的规范。
- **Claude Code**：说明文件分组织级（托管策略）、用户级、项目级，按从宽到窄的顺序加载。

## What to Put In

AGENTS.md 官网列出的常见内容：项目概览、构建和测试命令、代码风格、测试说明、安全注意事项；以及提交信息和 PR 规范、安全陷阱、大数据集、部署步骤，**任何你会告诉新同事的事**。

几个工具不约而同地把项目知识分成类似的几份：

| 工具 | 文件 | 内容 |
| --- | --- | --- |
| Kiro steering | `product.md`、`tech.md`、`structure.md` | 产品目的和用户；技术栈和约束；目录结构、命名和架构决定 |
| Cline Memory Bank | `projectbrief.md`、`productContext.md`、`activeContext.md`、`systemPatterns.md`、`techContext.md`、`progress.md` | 核心需求；为什么做；当前焦点（更新最频繁）；架构和模式；技术栈；进度和已知问题 |
| Spec Kit | `constitution` | 每次改动都要遵守的高层原则 |

## Loading Modes

始终加载的说明，每个会话都要占上下文，所以要短；只和部分代码相关的说明，可以按条件加载。Kiro 的 steering 支持四种方式：

| 方式 | 含义 |
| --- | --- |
| `inclusion: always` | 默认，每次交互都加载 |
| `inclusion: fileMatch` | 处理匹配某个文件模式的文件时才加载 |
| `inclusion: manual` | 需要时手动引用 |
| `inclusion: auto` | 由 agent 根据描述判断是否加载 |

## Context Is Not Enforcement

说明文件是**上下文**，不是强制配置。模型通常会遵守，但不能保证。Claude Code 的文档明确说：说明文件和自动记忆被当作上下文，要无论如何都阻止某个动作，应该用钩子；Böckeler 在试用 SDD 工具时也看到 agent 有时不遵守、有时又过度执行宪章里的规则。

```mermaid
flowchart LR
    I["说明文件：应该怎么做<br/>模型大概率遵守"] --> A[agent 的行为]
    E["强制机制：必须怎么做<br/>钩子、CI 必需检查、分支保护"] --> A
```

一条规则如果**不能有例外**（不能推送到 main、不能提交密钥、测试必须通过），就放到强制机制里；说明文件负责解释“为什么”和“怎么做”。

## Examples

### The sample from agents.md

```markdown
# Sample AGENTS.md file

## Dev environment tips
- Use `pnpm dlx turbo run where <project_name>` to jump to a package instead of scanning with `ls`.
- Run `pnpm install --filter <project_name>` to add the package to your workspace so Vite, ESLint, and TypeScript can see it.
- Use `pnpm create vite@latest <project_name> -- --template react-ts` to spin up a new React + Vite package with TypeScript checks ready.
- Check the name field inside each package's package.json to confirm the right name—skip the top-level one.

## Testing instructions
- Find the CI plan in the .github/workflows folder.
- Run `pnpm turbo run test --filter <project_name>` to run every check defined for that package.
- From the package root you can just call `pnpm test`. The commit should pass all tests before you merge.
- To focus on one step, add the Vitest pattern: `pnpm vitest run -t "<test name>"`.
- Fix any test or type errors until the whole suite is green.
- After moving files or changing imports, run `pnpm lint --filter <project_name>` to be sure ESLint and TypeScript rules still pass.
- Add or update tests for the code you change, even if nobody asked.

## PR instructions
- Title format: [<project_name>] <Title>
- Always run `pnpm lint` and `pnpm test` before committing.
```

### A small Python service（示意）

```markdown
# AGENTS.md

## Commands
- Install: `uv sync`
- Test: `make test`   (must pass before you propose a commit)
- Lint: `make lint`

## Layout
- `src/ingest/` chunking and embedding; `src/search/` query API
- Architecture decisions: `docs/decisions/` (read the ADR before changing a listed area)

## Conventions
- Pure functions for business rules; I/O only in `src/*/adapters.py`
- New behaviour needs a test that fails without the change

## Do not
- Do not edit `infra/` — infrastructure is owned by the platform team
```

## Gotchas

- **越长越难被遵守。** 始终加载的说明占用每个会话的上下文；只和局部代码相关的内容，放到子目录或按条件加载，见 [[Context Rot]]。
- **矛盾的说明会让模型随意选一条。** 要定期清理，见 [[Memory Freshness]]。
- 不要在说明文件里放密钥或凭据。
- 说明文件和规格不同：说明文件对所有会话都适用；规格只和修改某个功能的任务有关，见 [[Spec-Driven Development]]。
- 让 agent 自己改说明文件，相当于改自己的程序记忆，最好经过人审查，见 [[Agent Memory Types]]。

## Connections

### Part of
- [[Memory and Context/index|Memory and Context]]

### Related
- [[Organizational Knowledge for Agents]]
- [[Spec-Driven Development]]
- [[Agent Verification Loop]]

## Sources

- [AGENTS.md](https://agents.md/)
- [Kiro — Steering](https://kiro.dev/docs/steering/)
- [Cline — Memory Bank](https://docs.cline.bot/prompting/cline-memory-bank)
- [Claude Code — Memory](https://docs.claude.com/en/docs/claude-code/memory)
- [Birgitta Böckeler — Understanding Spec-Driven-Development](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
