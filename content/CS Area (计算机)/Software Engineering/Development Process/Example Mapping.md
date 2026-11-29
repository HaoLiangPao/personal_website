---
title: Example Mapping
tags:
  - CS
  - Software Engineering
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Example Mapping 是 Cucumber 的 Matt Wynne 在 2015 年提出的一种**低技术含量的讨论方法**：在把用户故事拉进开发之前，用四种颜色的卡片，在大约 25 分钟内把故事的规则、例子和未解决的问题摆在桌面上，判断这个故事是否已经清楚到可以开工。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 实例映射 | Example Mapping | 用彩色卡片梳理故事的规则、例子和问题 |
| 故事卡 | Story Card（黄色） | 正在讨论的用户故事 |
| 规则卡 | Rule Card（蓝色） | 一条验收标准或业务规则 |
| 例子卡 | Example Card（绿色） | 说明某条规则的具体例子 |
| 问题卡 | Question Card（红色） | 在场的人都回答不了的问题，或暂时的假设 |
| 已知的未知 | Known Unknown | 被记录下来、明确待解决的问题 |
| 时间盒 | Time-box | 限定讨论时长，本方法建议约 25 分钟 |

## The Map

```mermaid
flowchart TD
    Y["黄色：故事"] --> B1["蓝色：规则 1"]
    Y --> B2["蓝色：规则 2"]
    Y --> B3["蓝色：规则 3"]
    B1 --> G1["绿色：例子"]
    B1 --> G2["绿色：例子"]
    B2 --> G3["绿色：例子"]
    B3 --> R1["红色：问题"]
    Y -.-> N["新的故事<br/>被切出去、推迟处理"]
```

做法（Cucumber 文章）：

1. 把故事写在黄卡上，放在桌子最上方。
2. 已知的每条验收标准或规则写在蓝卡上，横排在故事下面。
3. 每条规则下面放一张或几张绿卡，写说明它的例子。
4. 讨论中出现没人能回答的问题，写在红卡上，然后**继续讨论**。
5. 直到大家觉得故事范围清楚了，或者时间到了。

## Reading the Table

| 桌面上的样子 | 说明 |
| --- | --- |
| 很多红卡 | 对这个故事还有很多要了解的 |
| 很多蓝卡 | 故事又大又复杂，考虑切分：再拿一张黄卡，把切出来的故事放回待办 |
| 一条规则下有很多例子 | 规则可能过于复杂，里面也许有几条规则需要拆开 |
| 规则没有例子 | 如果大家都明白，完全可以不举例 |

## Examples

### A filled map（示意）

故事：把 SharePoint 上的文档同步到搜索里。以下内容是用来说明格式的例子，不是某个真实系统的规则。

```text
[黄] 作为员工，我希望在内部搜索里找到 SharePoint 上的文档

  [蓝] 只同步支持的文件类型
      [绿] 上传 report.pdf 的那次 → 能搜到
      [绿] 上传 movie.mp4 的那次 → 搜不到，也不报错
  [蓝] 删除的文件要从搜索里消失
      [绿] 周一删除 plan.docx 的那次 → 下一次同步后搜不到
  [蓝] 只能搜到自己有权限看的文档
      [绿] 实习生搜 “薪资” 的那次 → 看不到 HR 文件夹里的文档
  [红] 带密码的 PDF 怎么处理？
  [红] 删除后多久之内必须消失？（需要产品确认）
```

例子用了文章推荐的 **“老友记剧集命名法”**（“The one where …”，“……的那次”），先不用写成严格的 Given-When-Then。文章的一个重要提醒：**如果结果（Then）不清楚，那你手里的不是一个例子，而是一个问题**，应该写在红卡上。

### Turning a green card into a scenario later

讨论结束后，由开发和测试把绿卡写成 Gherkin，再请产品负责人看“这是不是你会写的样子”，用来检验知识是否传递成功：

```gherkin
Rule: Deleted files disappear from search

  Example: A deleted plan is no longer found
    Given "plan.docx" was synced to search
    When "plan.docx" is deleted in SharePoint
    And the next sync runs
    Then searching for "plan" does not return "plan.docx"
```

## Allowed Values

| 卡片颜色 | 内容 |
| --- | --- |
| 黄 | 故事 |
| 蓝 | 规则 / 验收标准 |
| 绿 | 例子 |
| 红 | 问题 / 假设 |

## Gotchas

- **不要在会上当场写正式的 Gherkin。** 文章认为这通常会分散对话的真正目的：达成“怎样才算做完”的共同理解。
- 规则和例子要分清：规则是概括，例子是具体情境。
- 至少需要 Three Amigos：开发、测试、产品；其他能帮忙提问或拍板的人也可以参加。
- 25 分钟做不完，要么还不熟练，要么故事太大，要么不确定性太高：切分，或让产品先去做功课。文章建议用快速的拇指投票决定是否可以开工。
- 远程团队可以用共享文档的列表、彩色单元格的表格或思维导图代替卡片。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Feeds
- [[Behavior-Driven Development]]
- [[Acceptance Test-Driven Development]]
- [[Spec-Driven Development]]

## Sources

- [Matt Wynne — Introducing Example Mapping (Cucumber)](https://cucumber.io/blog/bdd/example-mapping-introduction/)
- [Agile Alliance — Three Amigos](https://agilealliance.org/glossary/three-amigos/)
