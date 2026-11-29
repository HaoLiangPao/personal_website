---
title: Test-Driven Development
tags:
  - CS
  - Software Engineering
  - Testing
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Test-Driven Development（TDD，测试驱动开发）是一种**编程工作流**：先写一个测试描述下一小步要的行为，看它失败，再写刚好让它通过的代码，然后重构。Martin Fowler 的介绍：TDD 由 Kent Beck 在 1990 年代后期作为极限编程（Extreme Programming）的一部分提出，三步常被概括为 **Red - Green - Refactor**，但在这之前还有一个关键的第 0 步：**先列出测试用例清单**。

Kent Beck 在 2023 年的 *Canon TDD* 里写下了他认为的“标准版本”，目的是让改动之后：

- 以前能用的仍然能用；
- 新行为按预期工作；
- 系统为下一次改动做好准备；
- 程序员和同事对以上几点有信心。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 测试驱动开发 | TDD（Test-Driven Development） | 用测试驱动每一小步实现的工作流 |
| 测试清单 | Test List | 开始前列出的、新行为应覆盖的所有情况 |
| 红 / 绿 / 重构 | Red / Green / Refactor | 看到测试失败 / 让它通过 / 改进设计 |
| 先写测试 | Test-First Programming | 先写测试再写实现 |
| 自测试代码 | Self-Testing Code | 每段功能代码都有自动化测试证明它能工作 |
| 接口设计 / 实现设计 | Interface Design / Implementation Design | 行为怎样被调用 / 系统内部怎样实现它 |
| 重构 | Refactoring | 不改变外部行为、改进内部结构 |

## Canon TDD

```mermaid
flowchart TD
    L["1. 列出测试清单<br/>行为分析：各种情况、边界、不能被破坏的旧行为"] --> W["2. 把清单里的一项<br/>变成一个真正可运行的测试"]
    W --> R{"运行：<br/>失败了吗？原因对吗？"}
    R -->|"红：因为功能还没有而失败"| G["3. 修改代码，让它和之前所有测试都通过<br/>发现新情况就加进清单"]
    R -->|"一写就通过，或者失败原因不对"| W
    G --> F["4. 可选：重构<br/>这时才做实现设计"]
    F --> E{"5. 清单空了吗？"}
    E -->|没有| W
    E -->|空了| D[完成]
```

图里“失败原因对不对”这个判断是我加的：Canon TDD 原文的第 3 步是“修改代码，让这个测试和之前所有测试通过”；先确认测试因为正确的原因失败，来自 Willison 对 red 步骤的强调，也是下面例子里第 4 步的教训。

Beck 把设计分成两种：**行为怎样被调用**（接口）和**系统怎样实现这个行为**（实现）。写测试时做的主要是接口决策；重构时才做实现决策。Fowler 也提到先写测试的第二个好处：它逼你先想接口，从而把接口和实现分开。

## Common Mistakes

| 来源 | 错误 |
| --- | --- |
| Canon TDD | 列测试清单时混入实现设计 |
| Canon TDD | 写没有断言的测试，只为了覆盖率 |
| Canon TDD | 一次把清单全部写成测试，再一个个让它们通过：第一个测试就可能推翻后面所有测试的假设 |
| Canon TDD | 删掉断言让测试“通过” |
| Canon TDD | **把代码算出来的实际值复制到期望值里**：这破坏了“双重检查”，而这正是 TDD 验证价值的主要来源，见 [[Tautological Test]] |
| Canon TDD | 让测试通过时顺手重构（同时戴两顶帽子）；重构过头；过早抽象（“重复是一个提示，不是命令”） |
| Agile Alliance | 不经常运行测试；测试太大太粗；只给琐碎代码（如 getter）写测试 |
| Agile Alliance（团队） | 只有部分人采用；测试套件维护不好、运行时间过长；测试套件被弃用 |

## Examples

### A real TDD session: chunking text for embeddings

需求：把长文档切成有重叠的块（chunk），再送去做 embedding（见 [[Embedding]]）。下面每一步都在 pytest 9.2 上实际运行过。

**1. 测试清单**（只写行为，不写实现）：

```text
- 空文本 → 没有块
- 比块短的文本 → 一个块
- 长文本 → 多个块，相邻块重叠 overlap 个字符
- overlap 必须小于 size（否则永远走不完）
- 文本刚好在块边界结束 → 末尾不应多出一个很小的块
```

**2-3. 逐个变红、变绿**：

```text
cycle 1  test_empty_text_gives_no_chunks        RED   1 failed   (NotImplementedError)
         return []                               GREEN 1 passed
cycle 2  test_short_text_is_a_single_chunk       RED   1 failed, 1 passed
         if not text: return [] / return [text]  GREEN 2 passed
cycle 3  test_long_text_is_split_with_overlap    RED   1 failed, 2 passed
         按 step = size - overlap 循环切分        GREEN 3 passed
cycle 4  test_overlap_must_be_smaller_than_size  ⚠ 一写就通过：4 passed
```

**第 4 步一写就通过了**，而实现里还没有检查 overlap。原因是：size 和 overlap 都是 3 时，step 为 0，Python 的 `range()` 自己抛了一个 ValueError：

```text
ValueError raised by: ValueError('range() arg 3 must not be zero')
```

测试只写了 `pytest.raises(ValueError)`，所以它被一个**不相干的错误**满足了。把断言收紧到错误信息之后，它才因为正确的原因变红：

```python
def test_overlap_must_be_smaller_than_size():
    with pytest.raises(ValueError, match="overlap must be smaller than size"):
        chunk_text("abcdef", size=3, overlap=3)
```

```text
cycle 4' 收紧断言                                 RED   E  AssertionError: Regex pattern did not match.
         if overlap >= size: raise ValueError(…)  GREEN 5 passed（含 cycle 5 的边界测试）
```

最终实现：

```python
def chunk_text(text: str, size: int, overlap: int) -> list[str]:
    """Split text into chunks of `size` characters; consecutive chunks share `overlap` characters."""
    if overlap >= size:
        raise ValueError("overlap must be smaller than size")
    if not text:
        return []
    step = size - overlap
    chunks = []
    for start in range(0, len(text), step):
        chunks.append(text[start:start + size])
        if start + size >= len(text):
            break
    return chunks
```

这个例子说明了为什么“看着它失败”很重要：**一个从来没有红过的测试，不能证明它测的是你以为的东西**。这个弱测试在 [[Mutation Testing]] 里会让一个边界变异体（`>=` 改成 `>`）存活下来。

## TDD in the Agent Loop

Böckeler 把 AI 辅助开发里使用 TDD 的方式分成三种：

| 方式 | 谁写测试 |
| --- | --- |
| 人写测试 | 人定义测试场景（自然语言、BDD 风格或代码），AI 写实现让测试通过 |
| 人做检查点 | AI 先写一个失败的测试，人审查它是否测了想要的行为，再由 AI 实现 |
| 完全在 agent 循环里 | 提示 agent 自己逐个写失败的测试、再实现、再确认变绿 |

两种观点：

- **Simon Willison**：“Use red/green TDD” 是让 coding agent 产出更好结果的简洁提示，因为 agent 的常见风险是写出跑不通的代码，或写出用不到的代码，先写测试能防住这两种错误，并留下回归测试。他强调一定要先确认测试失败。
- **Böckeler 的小实验**（她自己声明样本很小、质量评判主要由 LLM 做、任务都是小的绿地业务逻辑）：TDD 和非 TDD 的结果没有明显差别，TDD 的设计质量排名整体略低；agent 经常跳过或伪造红的步骤，或者一次实现超出当前测试的功能；TDD 流程至少多用 3 倍 token。她的结论是：与其详细规定 agent 怎么做，不如**自动化地监控结果**，用 [[Mutation Testing]] 评估回归测试的质量。

两者的共同点是：测试必须能真正失败，期望值必须独立于实现。见 [[Agent Verification Loop]]。

## Gotchas

- 测试清单是行为分析，不是实现计划。
- 新测试一写就通过，是需要解释的信号：要么行为已经存在（那就确认测试在实现被破坏时会失败），要么测试测错了东西（本例 cycle 4）。
- TDD 主要驱动单元级别的设计；验收级别的行为由 [[Acceptance Test-Driven Development]] 和 [[Behavior-Driven Development]] 驱动。
- Agile Alliance 指出，“TDD 能改善设计”主要来自资深实践者的报告，实证研究还没有证实；减少缺陷率的报告则伴随前期开发投入的适度增加。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Outer loop
- [[Acceptance Test-Driven Development]]
- [[Behavior-Driven Development]]

### Related
- [[Unit Test]]
- [[Test Oracle]]
- [[Design for Testability]]
- [[Tautological Test]]

## Sources

- [Martin Fowler — Test Driven Development](https://martinfowler.com/bliki/TestDrivenDevelopment.html)
- [Kent Beck — Canon TDD](https://tidyfirst.substack.com/p/canon-tdd)
- [Agile Alliance — TDD](https://agilealliance.org/glossary/tdd/)
- [Simon Willison — Red/green TDD](https://simonwillison.net/guides/agentic-engineering-patterns/red-green-tdd/)
- [Birgitta Böckeler — TDD inside the agent loop: theater or actual value?](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html)
