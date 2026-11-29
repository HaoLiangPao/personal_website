---
title: Risk-Based Test Design
tags:
  - CS
  - Testing
type: concept
source: work
Status: growing
draft: false
---

## Definition

Risk-Based Test Design 根据失败的 likelihood、impact 和 detectability 分配测试投入。目标不是穷尽所有测试名称，而是优先为最重要、最容易发生且最难被其他机制发现的风险建立证据。

ISTQB 术语表对 risk-based testing 的定义：一种降低产品风险水平并向干系人通报其状态的测试方法，从项目早期开始，识别产品风险，并用风险等级来指导测试过程。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 基于风险的测试 | Risk-Based Testing | 按失败风险分配测试投入 |
| 失效模式 | Failure Mode | 系统可能怎样出错 |
| 可能性 | Likelihood | 风险发生的概率 |
| 影响 | Impact | 风险发生后后果的严重程度 |
| 可发现性 | Detectability | 风险能否被其他机制及早发现 |
| 测试预言 | Test Oracle | 判断结果是否正确的依据 |
| 发布门槛 | Release Gate | 满足条件才允许发布的检查点 |

## Workflow

```mermaid
flowchart LR
    A[Critical outcome] --> B[Failure modes]
    B --> C[Risk priority]
    C --> D[Cheapest effective test boundary]
    D --> E[Test oracle]
    E --> F[Automation and release gate]
    F --> G[Production feedback]
    G --> B
```

1. 列出关键业务结果与不可接受的损失。
2. 对每个结果分析 failure mode，而不是只列代码模块。
3. 评估影响、发生概率、可发现性和恢复成本。
4. 选择能捕获风险的最低成本边界。
5. 定义明确的 [[Test Oracle]] 和失败诊断信息。
6. 决定运行频率：每次 commit、PR、nightly、pre-release 或 production sampling。

轻量的风险评估只关注两个因素：likelihood 和 impact，用简单的高/中/低判断而不是复杂计算；更重的方法会进一步量化。可发现性是常见的第三个维度（例如 FMEA 类方法会用到），这里作为扩展保留。

## Risk Matrix

| Risk | 典型主测试层 | 原因 |
| --- | --- | --- |
| 纯函数计算错误 | [[Unit Test]] | 快速、确定、定位直接 |
| Database mapping 或 transaction 错误 | [[Integration Test]] | 需要真实 driver、schema 和 transaction behavior |
| Producer 与 consumer 字段理解不一致 | [[Contract Test]] | 风险位于边界协议 |
| 完整异步任务不能交付结果 | [[End-to-End Test]] | 风险来自跨组件真实协作 |
| 高并发下超时或资源耗尽 | Load/performance test | 功能样例无法代表容量风险 |
| 新版本部署后指标恶化 | [[Canary Deployment]] + [[Observability]] | 需要受控真实流量和回滚门槛 |

## Examples

### A worked risk register

场景（示意）：一个“上传文档，后台异步处理，前端轮询结果”的功能。按 Workflow 的步骤列出 failure mode、风险等级，并选择最低成本的测试边界。表里的等级是示意用的 H / M / L 判断，不是计算结果：

| # | Failure mode | Likelihood | Impact | Detectability | 主测试层 | Oracle（怎么判断对错） |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 文件类型/大小校验写错，放进了不该放的文件 | M | H（安全） | L（上线后才看到） | [[Unit Test]]，参数化覆盖边界值 | 精确期望值 |
| 2 | 同一个文件被重复投递，结果被处理两次 | H（队列至少一次投递） | H（重复数据） | L | [[Integration Test]]，真实队列和数据库 | 不变量：同一 document_id 只产生一条结果 |
| 3 | 状态只能向前，不能从 `completed` 回到 `processing` | M | M | M | [[Unit Test]] | 不变量：状态机的合法转移 |
| 4 | 用户 A 轮询到用户 B 的结果 | L | H（越权） | L | [[Integration Test]] 加授权用例 | 不变量：结果只属于提交者 |
| 5 | 后台 worker 的输出字段名与前端期望不一致 | M | H | H（联调时才发现） | [[Contract Test]] | 契约文件 |
| 6 | 整条链路因配置错误跑不通 | L | H | H | 1 条 [[End-to-End Test]]，关键路径 | `completed` 状态 + 结果可读取 |
| 7 | 部署新版本后延迟恶化 | M | M | L | [[Canary Deployment]] + [[Observability]] | 指标阈值和回滚门槛 |

读法：
- **Impact 高且 Detectability 低**的风险（#1、#2、#4）最先投入，而且要选能稳定重现的层级。
- **Detectability 高**的风险（#5、#6）可以只留少量测试，因为联调或部署时本来就很容易暴露。
- #2 和 #6 都涉及“链路”，但保护的风险不同：前者用真实队列验证“重复投递的幂等性”，后者只证明“整条路径通”；E2E 不需要把 #1 到 #4 再跑一遍。

### Deciding the run frequency

```text
每次 commit :  #1 #3  （unit，毫秒级）
每个 PR     :  #2 #4 #5  （integration + contract）
合并前/夜间 :  #6  （一条 E2E 关键路径）
上线后      :  #7  （canary + 指标）
```

## Primary Ownership by Layer

一条业务规则应有一个主要测试层，其他层只验证它们新增的风险。

例如，某个分类规则的语义正确性主要由 unit/component tests 覆盖；API E2E 不需要重复所有分类样例，而是验证正确结果能够经过 serialization、storage 和 delivery 到达客户端。

判断某一层是否值得新增测试时，问：

> 如果上游结果已经确定正确，这一层还能出什么错？

能明确回答的错误，就是该层应该保护的风险。

## Senior Engineering Heuristics

- **Optimize for confidence per maintenance cost**，不是测试数量。
- 高风险边界应有多个互补证据，但不要复制同一个 assertion。
- Code coverage 只说明代码被执行，不说明重要行为被正确验证。
- Flaky test 会消耗团队对整套 suite 的信任，应被当作产品级缺陷治理。
- 测试无法穷尽未知风险；需要结合 [[Observability]]、渐进式发布和 incident learning。
- 测试组合应随着架构、流量、依赖和故障历史变化，而不是一次设计后永久固定。

## Gotchas

- 机械追求 100% coverage，可能让低价值断言挤占高风险场景。
- 只测试 happy path 会遗漏 timeout、retry、duplicate、partial failure 和权限隔离。
- 只按组织边界分配测试，容易让跨团队 contract 成为无人负责的空白区。
- 将所有真实依赖都替换为 mock，会让 suite 对部署和配置错误失明。

## Connections

### Structured by
- [[Test Classification Dimensions]]
- [[Test Pyramid]]

### Depends on
- [[Test Oracle]]
- [[Data Invariant]]

### Complements
- [[Observability]]
- [[Canary Deployment]]

## Sources

- [ISTQB Glossary — Risk-Based Testing](https://istqb-glossary.page/risk-based-testing/)
- [Wikipedia — Risk-based testing](https://en.wikipedia.org/wiki/Risk-based_testing)
