---
title: Behavior-Driven Development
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

Behavior-Driven Development（BDD，行为驱动开发）是一种让业务人员和技术人员**围绕具体例子协作**的开发方式。Cucumber 的定义：BDD 通过三件事缩小业务和技术之间的鸿沟——跨角色协作建立对问题的共同理解；小步快速迭代；产出能**自动对照系统行为检查**的文档。

Agile Alliance 把它描述为 TDD 和 ATDD 的综合与改进。BDD 由 Dan North 提出，他在 2006 年的 *Introducing BDD* 里说，起因是教 TDD 时反复遇到同样的困惑：从哪里开始、测什么不测什么、一次测多少、测试叫什么、怎么理解测试为什么失败。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 行为驱动开发 | BDD（Behavior-Driven Development） | 用具体例子描述行为，并把例子自动化 |
| 场景 | Scenario / Example | 一个具体例子：前提、事件、结果 |
| 前提-事件-结果 | Given-When-Then | 场景的三段式写法 |
| 可执行规格 | Executable Specification | 人能读、机器能运行的需求描述 |
| 步骤定义 | Step Definition | 把一行 Gherkin 步骤连到代码的函数 |
| 通用语言 | Ubiquitous Language | 业务和代码共用的领域词汇（来自 DDD） |
| 发现 / 表述 / 自动化 | Discovery / Formulation / Automation | BDD 的三个日常实践 |

## Where It Came From

Dan North 的几个“Aha”时刻（*Introducing BDD*）：

1. **测试方法名应该是句子。** 同事写的 agiledox 工具把 JUnit 测试类的方法名转成句子，像 `testFindsCustomerById` 变成 “finds customer by id”，生成的文档业务人员也能读懂。
2. **用 “should” 开头。** “这个类应该做某事”让一个测试只描述当前类的行为；名字写不进这个模板，说明行为可能属于别的类。“should” 还隐含可以质疑：“真的应该吗？”测试失败时更容易判断是引入了 bug，还是假设已经变了。
3. **“行为”比“测试”更有用。** 把 “test” 换成 “behaviour” 后，“测试叫什么”“测多少”这些问题都有了答案：一句话能描述多少行为，就测多少。
4. **需求也是行为。** 和业务分析师 Chris Matts 讨论后，他们发现一个故事的行为就是它的验收标准，于是设计了场景模板：*Given* some initial context, *When* an event occurs, *Then* ensure some outcomes。

| 年份 | 事件（Agile Alliance） |
| --- | --- |
| 2003 | agiledox：从 JUnit 测试生成文档，BDD 的前身 |
| 2004 | Chris Matts 和 Dan North 提出 Given-When-Then；Dan North 发布 JBehave |
| 2006 | Dan North 发表 *Introducing BDD* |
| 2006–2009 | RSpec、Cucumber 等工具出现 |

## Three Practices

```mermaid
flowchart LR
    D["Discovery<br/>它可以做什么<br/>围绕例子的结构化对话"] --> F["Formulation<br/>它应该做什么<br/>把例子写成人和机器都能读的格式"]
    F --> A["Automation<br/>它实际做了什么<br/>一次自动化一个例子，先失败再实现"]
    A -->|需要更多信息时回到上一层| D
```

- **Discovery**：Cucumber 引用 Fred Brooks 的话，构建软件最难的部分是精确决定要构建什么。发现会议围绕用户视角的真实例子，常常还能发现可以推迟的低优先级功能，让故事更小。Cucumber 建议新手**从发现开始**。
- **Formulation**：至少有一个有价值的例子后，就把它写成结构化文档，确认大家理解一致，同时建立共享语言。
- **Automation**：一次取一个例子，连到系统上当测试。它先失败，因为行为还没实现；开发时再用更低层的例子（单元测试）引导内部组件的实现。这就是 [[Acceptance Test-Driven Development]] 里的双循环。

## Gherkin

Gherkin 是 Cucumber 系列工具使用的格式。要点（Cucumber 官方参考）：

- 一个 `.feature` 文件只有一个 `Feature`。
- `Rule`（Gherkin 6 起）表示一条业务规则，下面放说明这条规则的例子。
- `Example`（同义词 `Scenario`）是一个具体例子，**建议 3 到 5 个步骤**，太多会失去表达力。
- `Given` 描述初始状态（通常是过去发生的事）；`When` 描述事件或动作；`Then` 描述期望结果，其步骤定义里要用断言比较实际与期望。
- “**想象现在是 1922 年**”：尽量不要假设技术或界面，实现细节藏在步骤定义里。
- 匹配步骤定义时**不看关键字**，所以 `Given there is money in my account` 和 `Then there is money in my account` 算重复；这会逼你写出更明确的语言。

## Examples

### Feature file

改编自 Dan North 文中的取款例子：

```gherkin
Feature: Customer withdraws cash
  As a customer,
  I want to withdraw cash from an ATM,
  so that I don't have to wait in line at the bank.

  Rule: The account must stay within its overdraft limit

    Scenario: Account is in credit
      Given the account balance is 100
      And the card is valid
      And the machine contains 500
      When the customer requests 20
      Then the account balance should be 80
      And 20 should be dispensed

    Scenario: Account is overdrawn past the overdraft limit
      Given the account balance is -50 with an overdraft limit of 50
      And the card is valid
      And the machine contains 500
      When the customer requests 20
      Then the message should be "insufficient funds"
      And 0 should be dispensed

    Scenario Outline: Withdrawals near the overdraft limit
      Given the account balance is <balance> with an overdraft limit of <limit>
      And the card is valid
      And the machine contains 500
      When the customer requests <amount>
      Then <dispensed> should be dispensed

      Examples:
        | balance | limit | amount | dispensed |
        | 10      | 0     | 10     | 10        |
        | 10      | 0     | 11     | 0         |
        | 0       | 30    | 30     | 30        |
        | 0       | 30    | 31     | 0         |
```

### Red: steps not implemented yet

只有 feature 文件、还没有步骤定义时，用 Python 的 behave 1.3 运行，它会报告未定义的步骤，并给出步骤定义的骨架：

```text
@given(u'the machine contains 500')
def step_impl(context):
    raise StepNotImplementedError(u'Given the machine contains 500')
...
0 scenarios passed, 0 failed, 1 error, 0 skipped
0 steps passed, 0 failed, 0 skipped, 6 undefined
```

### Step definitions

```python
from behave import given, when, then
from atm import Account, ATM

@given("the account balance is {balance:d} with an overdraft limit of {limit:d}")
def step_account_with_limit(context, balance, limit):
    context.account = Account(balance, overdraft_limit=limit)

@given("the account balance is {balance:d}")
def step_account(context, balance):
    context.account = Account(balance)

@given("the card is valid")
def step_valid_card(context):
    context.card_valid = True

@given("the machine contains {cash:d}")
def step_machine(context, cash):
    context.atm = ATM(cash)

@when("the customer requests {amount:d}")
def step_request(context, amount):
    context.dispensed, context.message = context.atm.withdraw(
        context.account, context.card_valid, amount)

@then("the account balance should be {balance:d}")
def step_balance(context, balance):
    assert context.account.balance == balance, context.account.balance

@then("{amount:d} should be dispensed")
def step_dispensed(context, amount):
    assert context.dispensed == amount, context.dispensed

@then('the message should be "{message}"')
def step_message(context, message):
    assert context.message == message, context.message
```

### Green

被测的实现：

```python
class Account:
    def __init__(self, balance, overdraft_limit=0):
        self.balance = balance
        self.overdraft_limit = overdraft_limit


class ATM:
    def __init__(self, cash):
        self.cash = cash

    def withdraw(self, account, card_valid, amount):
        """Returns (dispensed, message). The card is always returned."""
        if not card_valid:
            return 0, "card rejected"
        if account.balance - amount < -account.overdraft_limit:
            return 0, "insufficient funds"
        if amount > self.cash:
            return 0, "machine out of cash"
        account.balance -= amount
        self.cash -= amount
        return amount, "please take your cash"
```

实现 `Account` 和 `ATM` 之后运行 behave 的结果：

```text
1 feature passed, 0 failed, 0 skipped
1 rule passed, 0 failed, 0 skipped
6 scenarios passed, 0 failed, 0 skipped
32 steps passed, 0 failed, 0 skipped
```

`Scenario Outline` 的四行例子展开成四个场景，正好落在透支额度的边界两侧。

## Allowed Values

| Gherkin 关键字 | 作用 |
| --- | --- |
| `Feature` | 一个功能，文件里第一个主关键字，后面可以写自由描述 |
| `Rule` | 一条业务规则（Gherkin 6 起） |
| `Example` / `Scenario` | 一个具体例子 |
| `Given` / `When` / `Then` / `And` / `But` / `*` | 步骤 |
| `Background` | 每个场景之前都要执行的 `Given` 步骤；一个 Feature 或 Rule 只能有一组 |
| `Scenario Outline` / `Scenario Template` + `Examples` / `Scenarios` | 用表格驱动的场景模板 |
| `"""`、`\|`、`@`、`#` | 文档字符串、数据表、标签、注释 |

## Gotchas

- **BDD 不等于用 Cucumber。** Agile Alliance 指出 BDD 不需要特定工具或语言，把它变成纯技术实践就偏离了重点。
- Agile Alliance 也指出 BDD 需要掌握的概念比 TDD 多，不建议新手跳过 TDD 直接学 BDD。
- 场景写成界面操作（“点击按钮”“输入框填写”）会把测试和界面绑死，界面一改就全红。
- Cucumber 的 Example Mapping 文章认为，在讨论会上当场写正式的 Gherkin 通常是个坏主意，会分散对话的真正目的，见 [[Example Mapping]]。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Builds on
- [[Test-Driven Development]]

### Related
- [[Acceptance Test-Driven Development]]
- [[Example Mapping]]
- [[EARS]]
- [[Spec-Driven Development]]
- [[Test Oracle]]

## Sources

- [Dan North — Introducing BDD](https://dannorth.net/blog/introducing-bdd/)
- [Cucumber — Behaviour-Driven Development](https://cucumber.io/docs/bdd/)
- [Cucumber — Gherkin Reference](https://cucumber.io/docs/gherkin/reference/)
- [Agile Alliance — BDD](https://agilealliance.org/glossary/bdd/)
- [behave documentation](https://behave.readthedocs.io/en/latest/)
