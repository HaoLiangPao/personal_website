---
title: Design for Testability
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

Design for Testability（可测试性设计）是让代码的行为**容易被控制、容易被观察**的设计方式：测试能控制输入（包括时间、随机数、网络响应），能观察输出（返回值，而不是藏起来的副作用），能单独运行一小部分而不需要启动整个系统。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 可测试性 | Testability | 代码的行为能否被测试控制和观察 |
| 接缝 | Seam | 不在原处修改代码、就能改变程序行为的地方 |
| 启用点 | Enabling Point | 决定使用哪种行为的地方 |
| 依赖注入 | Dependency Injection | 协作者由外部传入，而不是在内部创建 |
| 函数式核心，命令式外壳 | Functional Core, Imperative Shell | 纯逻辑放在核心，I/O 放在很薄的外壳 |
| 谦卑对象 | Humble Object | 把逻辑从难测的元素里移出去，让它只剩最少的行为 |
| 测试替身 | Test Double | 测试里替代真实协作者的对象，见 [[Unit Test]] |

## Core Ideas

- **Seam（接缝）**：Michael Feathers 在 *Working Effectively with Legacy Code* 里的定义：“a place where you can alter behavior in your program without editing in that place”。每个接缝有一个**启用点**，在那里决定用哪种行为。Fowler 的例子：把计算运费的函数作为参数传进计算价格的函数，参数就是启用点，测试可以传入固定运费。
- **Dependency injection（依赖注入）**：协作者通过构造函数或参数传入。Dan North 在介绍 BDD 时也用过这个例子：校验器需要年龄计算器，就把计算器通过构造函数传进去。
- **Functional core, imperative shell**：Gary Bernhardt 2012 年的讲解。函数式的核心只依赖传入的值，测试它很容易，**通常不需要任何测试替身**；外面是一层命令式代码，负责读写数据库、网络、标准输入输出，而且这层外壳的条件分支很少。
- **Humble Object（谦卑对象）**：Fowler 的说法，有些元素天生难测或无法测试（例如没有测试钩子的界面控件），就把尽量多的逻辑移出去，让这些元素只剩最少的行为。“humble” 这个词来自 Feathers 的一篇文章。

## Before and After

```mermaid
flowchart LR
    subgraph Before["改造前：一个函数做所有事"]
        B1["send_overdue_reminders()"] --> T1["读系统时钟"]
        B1 --> N1["调用账单 API"]
        B1 --> R1["判断哪些发票逾期"]
        B1 --> M1["调用邮件 API"]
    end
    subgraph After["改造后：核心 + 外壳"]
        C["overdue_reminders(invoices, today)<br/>纯函数：只做判断"]
        S["send_overdue_reminders(billing, mailer, clock)<br/>外壳：取数据、调核心、发邮件"] --> C
        Clock["clock"] -. 注入 .-> S
        Billing["billing"] -. 注入 .-> S
        Mailer["mailer"] -. 注入 .-> S
    end
```

## Examples

### Before: hard to test

```python
import datetime, json, urllib.request

def send_overdue_reminders():
    today = datetime.date.today()                                    # hidden dependency: the clock
    with urllib.request.urlopen("https://billing.example.com/invoices") as r:
        invoices = json.load(r)                                      # hidden dependency: the network
    for inv in invoices:
        if not inv["paid"] and datetime.date.fromisoformat(inv["due"]) < today:
            body = json.dumps({"to": inv["customer"],
                               "subject": f"Invoice {inv['id']} is overdue"}).encode()
            urllib.request.urlopen(urllib.request.Request(           # side effect inside the loop
                "https://mail.example.com/send", data=body, method="POST"))
```

要测“哪些发票会收到提醒”，必须让时钟停在某一天、伪造两个 HTTP 服务，而且函数没有返回值，只能去检查发出了哪些请求。

### After: functional core, imperative shell

```python
import datetime

def overdue_reminders(invoices, today):
    """Functional core: pure, no I/O. Decides WHICH reminders to send."""
    return [
        {"to": inv["customer"], "subject": f"Invoice {inv['id']} is overdue"}
        for inv in invoices
        if not inv["paid"] and datetime.date.fromisoformat(inv["due"]) < today
    ]

def send_overdue_reminders(billing, mailer, clock):
    """Imperative shell: thin, no business rules. Does the I/O."""
    reminders = overdue_reminders(billing.list_invoices(), clock.today())
    for message in reminders:
        mailer.send(**message)
    return len(reminders)
```

```python
import datetime
from reminders import overdue_reminders, send_overdue_reminders

TODAY = datetime.date(2025, 3, 10)
INVOICES = [
    {"id": 1, "customer": "a@x", "due": "2025-03-01", "paid": False},   # overdue
    {"id": 2, "customer": "b@x", "due": "2025-03-01", "paid": True},    # paid
    {"id": 3, "customer": "c@x", "due": "2025-03-10", "paid": False},   # due today, not overdue
]

# Core: plain data in, plain data out. No mocks needed.
def test_only_unpaid_invoices_past_their_due_date_get_a_reminder():
    assert overdue_reminders(INVOICES, TODAY) == [
        {"to": "a@x", "subject": "Invoice 1 is overdue"}]

def test_no_invoices_means_no_reminders():
    assert overdue_reminders([], TODAY) == []

# Shell: one test with simple fakes to check the wiring.
class FakeBilling:
    def list_invoices(self): return INVOICES

class FakeClock:
    def today(self): return TODAY

class RecordingMailer:
    def __init__(self): self.sent = []
    def send(self, **message): self.sent.append(message)

def test_shell_sends_what_the_core_decided():
    mailer = RecordingMailer()
    assert send_overdue_reminders(FakeBilling(), mailer, FakeClock()) == 1
    assert mailer.sent == [{"to": "a@x", "subject": "Invoice 1 is overdue"}]
```

在 pytest 9.2 上运行：`3 passed`。业务规则（逾期、已付、当天到期）全部在纯函数上测，不需要 mock；外壳只用一个测试确认连线正确。真实的账单 API 和邮件服务另用少量 [[Integration Test]] 或 [[Contract Test]] 覆盖。

## Allowed Values

| 难测的依赖 | 常见的接缝 |
| --- | --- |
| 当前时间 | 注入 clock，或把 `today` 作为参数 |
| 随机数 | 注入随机源，见 [[Unit Test]] 里的 retry delay 例子 |
| 网络 / 第三方 API | 注入客户端或适配器；真实调用留给集成或契约测试 |
| 数据库 | 仓储（repository）接口 + 真实数据库的集成测试 |
| 全局状态、单例 | 显式传参 |
| 界面 | Humble Object：界面只剩最少行为，逻辑移到可测的对象里 |

Google 2008 年开源的 *Guide to Writing Testable Code*（Miško Hevery 等）列出四类缺陷及其警示信号：

| 缺陷 | 警示信号（摘要） |
| --- | --- |
| 构造函数做了真正的工作 | 构造函数里 `new`、调用静态方法、有条件或循环逻辑；对象构造完还需要 `initialize` |
| 深挖协作者 | 传进来的对象只用来取别的对象；一串多个点的调用（违反迪米特法则）；名字像 context、environment、manager |
| 脆弱的全局状态和单例 | 使用单例、静态字段或方法、注册表、服务定位器 |
| 类做得太多 | 总结类的职责时要用“和”；新人很难快速看懂；有些字段只被部分方法使用 |

## Why It Matters More with AI

AI agent 依靠能读到结果的检查来判断自己做对了没有，见 [[Agent Verification Loop]]。代码越容易被快速、确定地测试，agent 得到的反馈就越快、越可靠。DORA 2025 报告也观察到：架构松耦合、反馈循环快的团队从 AI 中获益，紧耦合、流程慢的团队几乎没有收益，见 [[DORA Capabilities]]。

## Gotchas

- 可测试性不等于“到处 mock”。只把**不可控的边界**（时间、网络、外部服务）做成接缝；协作者全是 mock 的测试，可能只证明 mock 按脚本配合，见 [[Unit Test]]。
- 依赖注入不需要框架：传参数就是最简单的依赖注入。
- 纯函数的核心测起来便宜，但核心和外壳之间的连线仍然要有少量测试，否则会出现“逻辑全对、功能没接上”。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Enables
- [[Unit Test]]
- [[Test-Driven Development]]

### Related
- [[Integration Test]]
- [[Agent Verification Loop]]

## Sources

- [Michael Feathers — The Seam Model (InformIT excerpt)](https://www.informit.com/articles/article.aspx?p=359417&seqNum=2)
- [Martin Fowler — Legacy Seam](https://martinfowler.com/bliki/LegacySeam.html)
- [Martin Fowler — Humble Object](https://martinfowler.com/bliki/HumbleObject.html)
- [Martin Fowler — Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html)
- [Gary Bernhardt — Functional Core, Imperative Shell](https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell)
- [Google Testing Blog — Guide to Writing Testable Code](https://testing.googleblog.com/2008/11/guide-to-writing-testable-code.html)
- [Dan North — Introducing BDD](https://dannorth.net/blog/introducing-bdd/)
