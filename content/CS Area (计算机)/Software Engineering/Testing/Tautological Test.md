---
title: Tautological Test
tags:
  - CS
  - Testing
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Tautological Test（同义反复测试）是**期望值不独立于实现**的测试：它的“正确答案”来自被测代码本身，或者和被测代码用同样的方式算出来。这样的测试抓不住它本该抓住的错误；最纯粹的形式**永远不会失败**，就像断言 `True == True`。

测试异味目录（test smell catalog）把它叫作 **The Ugly Mirror**：测试看起来和被测代码一模一样，测试只是代码的镜子。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 同义反复测试 | Tautological Test | 期望值来自实现本身的测试 |
| 丑陋的镜子 | The Ugly Mirror | 测试异味目录里的别名 |
| 泄露领域知识 | Leaking Domain Knowledge | 测试里重新实现了被测算法 |
| 同义反复断言 | Tautological Assertion | 永远不会失败的断言 |
| 别名 | Aliasing | 两个名字指向同一个可变对象 |
| 独立的期望值 | Independent Expected Value | 从规则或领域专家那里得到，而不是从代码里得到的答案 |

## Circular vs Independent

```mermaid
flowchart LR
    subgraph Taut["同义反复：一个圆圈"]
        I1[实现] --> E1["期望值<br/>调用实现 / 复制实现的公式 / 粘贴输出"]
        I1 --> A1[实际值]
        E1 --> C1{相等？}
        A1 --> C1
        C1 -->|"实现错了也相等"| P1[永远通过]
    end
    subgraph Ind["独立：两条路"]
        R["规则 / 领域专家 / 手算"] --> E2[期望值]
        I2[实现] --> A2[实际值]
        E2 --> C2{相等？}
        A2 --> C2
        C2 -->|实现错了就不等| F2[失败，发现 bug]
    end
```

## Variants

| 形式 | 样子 | 来源 |
| --- | --- | --- |
| 自我引用 | `expected = f(x)`，再断言 `f(x) == expected` | 最纯粹的同义反复 |
| 镜子 / 泄露领域知识 | 测试里用和实现一样的公式算期望值 | Vladimir Khorikov |
| 粘贴实际输出 | 运行一次代码，把输出复制成期望值 | Kent Beck 在 Canon TDD 里列为错误 |
| 别名 | “期望”和“实际”其实是同一个可变对象 | Mark Seemann |

Khorikov 的分析：镜子式的测试会在逻辑**被改动**时变红，但它没有任何权威性，只是把当前算法复制了一份，所以它分不清真正的回归和合理的修复；改了算法后，人们通常只是把新算法再复制进测试。Beck 的说法：把实际值复制到期望值，破坏了“双重检查”，而这正是 TDD 验证价值的主要来源。

## Examples

### Buggy code

```python
def price_with_tax(cents: int, rate: float) -> int:
    """Rule: total = cents * (1 + rate), rounded half up to the nearest cent."""
    # BUG: int() truncates instead of rounding
    return int(cents * (1 + rate))


def add_subscriber(subscribers: list, new: str) -> list:
    """Rule: keep existing subscribers and add the new one."""
    # BUG: drops existing subscribers
    subscribers.clear()
    subscribers.append(new)
    return subscribers
```

### Four tautological tests: all pass

```python
from pricing import price_with_tax, add_subscriber

# 1. Self-referential: the expected value comes from the code under test
def test_self_referential():
    expected = price_with_tax(1999, 0.13)
    assert price_with_tax(1999, 0.13) == expected

# 2. Mirror / leaking domain knowledge: the test re-implements the same formula
def test_mirror():
    expected = int(1999 * (1 + 0.13))
    assert price_with_tax(1999, 0.13) == expected

# 3. Copy-paste actual: someone ran the code once and pasted its output
def test_pasted_actual_value():
    assert price_with_tax(1999, 0.13) == 2258

# 4. Aliasing: "expected" and "actual" are the same list object
def test_aliasing():
    existing = ["alice"]
    result = add_subscriber(existing, "bob")
    assert set(existing) <= set(result)
```

```text
4 passed
```

### Two independent tests: both find the bugs

```python
def test_tax_is_rounded_half_up_to_the_cent():
    # worked out by hand from the rule: 1999 * 1.13 = 2258.87 -> 2259
    assert price_with_tax(1999, 0.13) == 2259

def test_existing_subscribers_are_kept():
    result = add_subscriber(["alice"], "bob")
    assert result == ["alice", "bob"]
```

```text
E       assert 2258 == 2259
E       AssertionError: assert ['bob'] == ['alice', 'bob']
2 failed
```

### What mutation testing says about them

只保留“自我引用”和“别名”两个测试，用 mutmut 3.8 运行：

```text
src/pricing.py   100% line coverage
+    return int(None)                    -> killed   （程序崩溃，不是断言发现的）
+    return int(cents / (1 + rate))      -> survived
+    return int(cents * (1 - rate))      -> survived
+    return int(cents * (2 + rate))      -> survived
+    subscribers.append(None)            -> survived
```

**行覆盖率 100%，5 个变异体只杀死 1 个，而且那一个是因为程序崩溃。** 同义反复的测试会显示很高的覆盖率和很低的变异分数，见 [[Mutation Testing]]。

## How to Detect and Avoid

- **问期望值从哪里来**：来自规则、规格、手算或领域专家，而不是来自代码或它的输出。Khorikov 的建议是把计算结果**硬编码**进测试，最好请懂业务的人手算。
- **反向检查**：把实现改坏（或撤掉），这个测试会失败吗？不会，它就是同义反复。[[Mutation Testing]] 把这个检查自动化了。
- **用不依赖具体答案的 oracle**：性质（排序后元素不变且有序）、变形关系、不变量，见 [[Test Oracle]]。
- **测试数据不可变**：Seemann 的例子里，用不可变的集合作为期望值，别名问题就消失了。
- **看到 TDD 的红**：先看测试因为正确的原因失败，见 [[Test-Driven Development]]。

## Gotchas

- **快照测试和 golden file 本质上是“接受当前输出”**，只有在记录时有人认真审查过输出，它才是可信的期望值；否则就是批量的“粘贴实际输出”。[[Test Oracle]] 里也提醒：baseline 是旧版本的实际表现，不一定是理想答案。
- **AI 同时写代码和测试时尤其容易出现。** Böckeler 在实验里看到，即使按 TDD 先写测试，agent 仍写出过“用实现本身重新计算期望值”的测试。
- 只断言“没有抛异常”或“返回不为空”的测试不是同义反复，但同样很弱，变异测试也能发现它们。

## Connections

### Related
- [[Test Oracle]]
- [[Mutation Testing]]
- [[Unit Test]]
- [[Test-Driven Development]]
- [[Agent Verification Loop]]

## Sources

- [Mark Seemann — Tautological assertion](https://blog.ploeh.dk/2019/10/14/tautological-assertion/)
- [Vladimir Khorikov — Leaking domain knowledge to tests](https://enterprisecraftsmanship.com/posts/leaking-domain-knowledge-tests/)
- [Test Smell Catalog — The Ugly Mirror](https://test-smell-catalog.readthedocs.io/en/latest/Code%20related/In%20association%20with%20production%20code/The%20Ugly%20Mirror.html)
- [Kent Beck — Canon TDD](https://tidyfirst.substack.com/p/canon-tdd)
- [Birgitta Böckeler — TDD inside the agent loop: theater or actual value?](https://martinfowler.com/articles/exploring-gen-ai/tdd-in-the-agent-loop.html)
