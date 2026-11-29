---
title: Mutation Testing
tags:
  - CS
  - Testing
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Mutation Testing（变异测试）用来**测试测试本身**：工具自动往被测代码里植入一个个小错误，每个改动后的版本叫一个**变异体（mutant）**，然后对每个变异体运行测试套件。测试失败，说明测试发现了这个错误，变异体被**杀死（killed）**；测试仍然通过，变异体就**存活（survived）**，说明测试漏掉了这类错误。

**变异分数（mutation score）= 被杀死的变异体数 / 变异体总数**，用来衡量测试套件发现错误的能力。

这个想法由 Richard Lipton 在 1971 年读书时提出，DeMillo、Lipton 和 Sayward 最早发表；第一个变异测试工具是 Timothy Budd 1980 年在耶鲁大学的博士工作。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 变异测试 | Mutation Testing | 植入小错误来评估或改进测试 |
| 变异体 | Mutant | 被改动过一处的程序版本 |
| 变异算子 | Mutation Operator | 产生变异体的规则，如把 `>=` 换成 `>` |
| 杀死 / 存活 | Killed / Survived | 测试失败 / 测试仍然通过 |
| 变异分数 | Mutation Score | 被杀死的比例 |
| 等价变异体 | Equivalent Mutant | 行为和原程序完全相同、任何测试都杀不死的变异体 |
| 能干程序员假设 | Competent Programmer Hypothesis | 程序员写的程序接近正确 |
| 耦合效应 | Coupling Effect | 简单错误会耦合成更复杂的错误 |

## How It Works

```mermaid
flowchart LR
    S[被测代码] --> O["变异算子<br/>改运算符、删语句、换常量……"]
    O --> M1[变异体 1]
    O --> M2[变异体 2]
    O --> M3[变异体 N]
    M1 & M2 & M3 --> T[对每个变异体运行测试]
    T --> K["测试失败：杀死 ✔"]
    T --> V["测试通过：存活 ✘<br/>测试缺了什么？"]
    K & V --> SC["变异分数 = 杀死 / 总数"]
    V --> FIX[补测试或改断言]
```

要杀死一个变异体，需要满足三个条件，合称 **RIP 模型**：

1. **Reach**：测试必须执行到被改动的语句；
2. **Infect**：测试输入要让变异体和原程序的状态不同；
3. **Propagate**：这个错误状态要传到输出，并被测试检查到。

只要求前两条叫弱变异（weak mutation），和代码覆盖率很接近；三条都要求叫强变异（strong mutation），更能说明测试真的能抓住问题。

## Why Coverage Is Not Enough

PIT（Java 的变异测试工具）的解释：行覆盖、语句覆盖、分支覆盖只衡量**哪些代码被测试执行过**，不检查测试**能不能发现**被执行代码里的错误，所以它只能找出“肯定没被测”的代码。Stryker 的比喻：覆盖率告诉你面包有 80% 涂了酱，变异测试告诉你那其实是巧克力酱，不是别的东西。

## Examples

下面用 mutmut 3.8 对 [[Test-Driven Development]] 笔记里的 `chunk_text` 实际运行。

### Configuration

```toml
[tool.mutmut]
source_paths = ["src/"]
pytest_add_cli_args_test_selection = ["tests/"]

[tool.pytest.ini_options]
pythonpath = ["src"]
```

```bash
mutmut run                 # generate mutants and run the tests against each one
mutmut results             # list mutants and their status
mutmut show <mutant-name>  # show the diff of one mutant
```

### Some mutants it generated

```diff
-    if overlap >= size:
+    if overlap > size:
-    for start in range(0, len(text), step):
+    for start in range(0, step):
-        chunks.append(text[start:start + size])
+        chunks.append(text[start:start - size])
-        raise ValueError("overlap must be smaller than size")
+        raise ValueError("XXoverlap must be smaller than sizeXX")
```

### Same code, three test suites

| 测试套件 | 行覆盖率 | 变异体 | 杀死 | 存活 | 变异分数 |
| --- | --- | --- | --- | --- | --- |
| 只有前 3 个“正常路径”测试 | 未测 | 20 | 16 | 4 | 80% |
| 5 个测试，但 overlap 测试只写 `pytest.raises(ValueError)` | **100%** | 20 | 16 | 4 | 80% |
| 5 个测试，overlap 测试检查错误信息 | 100% | 20 | 19 | 1 | 95% |

第二行最能说明问题：**行覆盖率是 100%，但边界变异体 `overlap >= size` → `overlap > size` 存活了**。原因和 TDD 笔记里那个“一写就通过”的测试一样：size 和 overlap 都是 3 时，变异体不再主动抛错，但 `range()` 因为步长为 0 抛出了另一个 ValueError，弱断言照样满足。把断言收紧到错误信息后，这个变异体就被杀死了。

第三行唯一存活的变异体是把错误信息改成 `"XXoverlap must be smaller than sizeXX"`。它存活是因为 `pytest.raises(match=...)` 用的是正则**搜索**，原来的句子仍然包含在里面。这种改动对用户几乎没有影响，属于可以接受、不必追杀的存活者。

### What a survivor tells you

```text
survived:  if overlap >= size:  →  if overlap > size:
question:  有没有一个测试，在 overlap 恰好等于 size 时，检查的是“我们的”错误？
action:    把 pytest.raises(ValueError) 改成 pytest.raises(ValueError, match="overlap must be smaller than size")
```

## Allowed Values

### Common mutation operators

| 类别 | 例子 |
| --- | --- |
| 关系运算符 | `>` ↔ `>=`、`==` ↔ `!=`、`<` ↔ `<=` |
| 算术运算符 | `+` ↔ `-`、`*` ↔ `/` |
| 布尔子表达式 | 替换成 `true` 或 `false`；`&&` ↔ `\|\|` |
| 语句 | 删除语句、复制语句、删除整个方法体 |
| 常量和字符串 | 整数加 1、改动字符串、替换成 `None` |
| 变量 | 换成同一作用域里类型兼容的另一个变量 |

Stryker 的例子：`return user.age >= 18;` 会被改成 `> 18`、`< 18`、`return false`、`return true` 四个变异体。

### Tools

| 工具 | 语言 |
| --- | --- |
| PIT | Java 和 JVM |
| mutmut | Python |
| Stryker | JavaScript / TypeScript、C#、Scala |

## At Scale

传统的变异测试很难在大公司推行：变异体数量太多，计算量和人工成本都太大。Google 的 Petrović 等人描述的做法是：

1. **增量**：只在代码评审时对**改动的代码**做变异，而不是整个代码库；
2. **过滤**：去掉开发者大概率不关心的变异体，并限制每行和每次代码评审的变异体数量；
3. **选择**：根据各个变异算子的历史表现挑选变异体。

论文报告这套方法在超过 24,000 名开发者、1,000 多个项目的代码评审中评估，产生的变异体少了几个数量级，而且过滤和选择提高了变异体的质量和可操作性。

## Mutation Testing and AI-Written Tests

Böckeler 在评估 agent 里的 TDD 时，用变异分数比较不同方式写出的测试，并在结论里说她用变异测试来监控和改进回归测试的质量，而不是给 agent 写复杂的 TDD 指令。AI 写的测试常见的问题是**覆盖率高但检查弱**，变异测试正好能发现这一点，见 [[Tautological Test]] 和 [[Agent Verification Loop]]。

## Gotchas

- **成本高**：每个变异体都要跑一遍相关测试；先用在关键模块或改动的代码上。
- **等价变异体**无法被任何测试杀死，判断一个变异体是否等价可能很费力，所以不要追求 100% 变异分数。
- 存活的变异体是**提问**，不是命令：先判断这个改动对用户是否重要。
- 变异体只在当前测试套件上评估；测试本身依赖外部环境、不稳定时，结果也不可信。

## Connections

### Evaluates
- [[Unit Test]]
- [[Test Oracle]]

### Related
- [[Tautological Test]]
- [[Test-Driven Development]]
- [[Agent Verification Loop]]

## Sources

- [Wikipedia — Mutation testing](https://en.wikipedia.org/wiki/Mutation_testing)
- [PIT — Mutation testing for Java](https://pitest.org/)
- [mutmut documentation](https://mutmut.readthedocs.io/en/latest/)
- [Stryker — What is mutation testing?](https://stryker-mutator.io/docs/)
- [Petrović, Ivanković, Fraser, Just — Practical Mutation Testing at Scale](https://arxiv.org/abs/2102.11378)
- [Birgitta Böckeler — TDD inside the agent loop: theater or actual value?](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html)
