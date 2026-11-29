---
title: Service Tiers and Engineering Practices
tags:
  - CS
  - Software Engineering
type: concept
source: reading
Status: seed
draft: true
---

> [!note] 这是综合稿
> 这里的四档划分和对照表**不是某个行业标准**，而是根据 Google SRE 的上线清单和 PRR、C4 的建议、测试金字塔、风险驱动的测试设计和 DORA 的指标指南整理出来的，用来回答“多大的系统需要做哪些事”。每个团队应该按自己的情况调整；公司如果已有分级标准，以公司的为准。

## Definition

Service Tiers and Engineering Practices（服务分级与工程实践）指：**按一个系统出问题时的影响和可逆性分档，每档采用相应强度的工程实践**。目的是避免两种浪费：给一次性脚本做全套评审，或者给关键平台只写几个单元测试。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 服务分级 | Service Tier | 按重要程度给系统分档 |
| 影响范围 | Blast Radius | 出问题时受影响的人和系统 |
| 可逆性 | Reversibility | 出错后能否重跑、回滚或撤销 |
| 服务等级目标 | SLO（Service Level Objective） | 可靠性的目标值，如每月 99.9% 的请求成功 |
| 上线清单 | Launch Checklist | 上线前要回答的问题，见 [[Production Readiness Review]] |

## Four Tiers with Examples

| 档 | 例子 | 典型技术栈 | 用户 / 出问题的代价 |
| --- | --- | --- | --- |
| **T0 脚本 / 原型** | 一次性的 Python 脚本：清洗 Jira 导出的 CSV，画出每周的 bug 数；或一个 notebook，试几种搜索查询看召回效果 | Python 3 + pandas / matplotlib 或 Jupyter；本地运行；结果是一个文件或一张图 | 只有自己；重跑即可；寿命几天 |
| **T1 内部工具** | 每天早上把值班表发到团队频道的机器人；或一个让团队手动重跑失败的文档导入任务的内部页面 | 一个 AWS Lambda + EventBridge 定时规则 + 一张 DynamoDB 表；或 FastAPI + SQLite 跑在一台小机器上；CI 自动部署到一个环境 | 一个团队；停几个小时可以接受，能手工绕过 |
| **T2 有 SLO 的生产服务** | 公司内部文档搜索：导入管道（S3 → SQS → Lambda → embedding 模型 → 搜索索引）和查询 API；或一个电商订单 API | AWS Lambda 或 ECS、SQS（带死信队列）、DynamoDB 或 RDS PostgreSQL、API Gateway、基础设施即代码（CDK / Terraform）、CloudWatch 指标和告警；staging + production；canary 发布 | 全公司或外部客户；有 SLO（例如 99.9%，示意）；告警要有人响应 |
| **T3 关键平台 / 多服务链路** | 结账和支付链路：一次下单经过购物车、库存、定价、支付、订单、通知多个服务；或全公司都依赖的统一登录（SSO）服务 | Kubernetes（EKS）上的多个服务；Kafka 或 SNS/SQS；多可用区 PostgreSQL 和只读副本；API 网关；OpenTelemetry 分布式追踪；多区域容灾；7×24 值班和变更评审 | 收入、安全或所有内部系统依赖它；SLO 例如 99.95%–99.99%（示意） |

## Practices by Tier

| 实践 | T0 | T1 | T2 | T3 |
| --- | --- | --- | --- | --- |
| 需求 / 验收标准 | 一句话目标 | 几条验收标准 | [[Example Mapping]] + 验收测试 | 同 T2，并写明非功能需求（延迟、容量、合规） |
| 架构图（[[C4 Model]]） | 不需要 | 一张草图 | 上下文图 + 容器图 | 再加部署图；关键容器画组件图 |
| [[Architecture Decision Record]] | 不需要 | 重要选型写一两条 | 所有架构上重要的决定 | 同 T2，加评审流程 |
| [[Unit Test]] | 核心逻辑几条，或手工检查输出 | 要 | 要（推荐 [[Test-Driven Development]]） | 要 |
| [[Integration Test]] | 不需要 | 有持久化就要 | 要，用真实依赖 | 要 |
| [[Contract Test]] | 不需要 | 有其他团队调用时要 | 有外部消费者时要 | 要（服务之间） |
| [[End-to-End Test]] | 手工跑一遍 | 一条冒烟测试 | 关键路径几条 | 关键链路，含跨服务 |
| [[Mutation Testing]] | 不需要 | 不需要 | 关键模块（计费、权限）可选 | 关键模块定期做，只针对改动的代码 |
| 负载 / 容量测试 | 不需要 | 不需要 | 上线前按预估峰值做一次 | 定期做，按 10 倍增长规划 |
| 安全 | 不提交密钥 | 最小权限 | 安全评审、依赖扫描 | 威胁建模、渗透测试、合规审计 |
| 可观测性（[[Observability]]） | 打印和日志 | 日志 + 错误告警 | 指标、告警、SLO 仪表盘 | 再加分布式追踪和业务指标 |
| 发布方式 | 手工运行 | CI 自动部署 | CI/CD + [[Canary Deployment]] 或 [[Blue-Green Deployment]] | 分阶段发布 + 功能开关 + 自动回滚 |
| 回滚 / 容灾 | 重跑 | 重新部署上一版 | 演练过的回滚；备份、[[Recovery Time Objective]] 和 [[Recovery Point Objective]] | 多区域容灾演练 |
| 上线评审 | 不需要 | 不需要 | 轻量上线清单 | 完整的 [[Production Readiness Review]] |
| 值班 | 无 | 工作时间 | 有人响应告警 | 7×24 值班 |
| [[DORA Metrics]] | 不需要 | 不需要 | 跟踪 | 跟踪并用于改进 |

依据：C4 官网认为系统上下文图和容器图对大多数团队就够了、组件图只在有价值时画；SRE 上线清单覆盖架构、容量、故障切换、监控、安全、发布等类别；测试金字塔和风险驱动的测试设计决定各层测试的投入；DORA 建议按单个应用或服务衡量交付表现。

## Deciding the Tier

```mermaid
flowchart TD
    Q1{"坏了谁受影响？"} -->|只有自己| T0[T0]
    Q1 -->|一个团队| T1[T1]
    Q1 -->|全公司或客户| T2[T2]
    Q1 -->|收入、安全或所有系统| T3[T3]
    T0 & T1 & T2 --> Q2{"出错能重跑或回滚吗？"}
    Q2 -->|"不能：已发出的邮件、扣款、删除的数据"| UP["这部分提高一档：<br/>更多测试和评审"]
    Q2 -->|能| Q3{"有别的团队或系统调用你吗？"}
    Q3 -->|有| CT["加契约测试和版本管理，<br/>即使是 T1"]
    Q3 -->|没有| Q4{"处理个人信息、凭据、财务数据？"}
    Q4 -->|是| SEC["安全评审按 T2 以上做，<br/>与规模无关"]
    Q4 -->|否| KEEP[保持当前档]
```

另外两个会改变答案的问题：

- **流量和增长**：要承受多大的负载？决定是否需要容量测试。
- **寿命**：用一次还是长期维护？长期维护的系统，文档、ADR 和测试的回报更高。

## Examples

### What can be skipped, and why

```text
T0  可以跳过：CI、架构图、ADR、测试框架。
    不能跳过：不把密钥写进脚本；结果要人看一眼再用。
T1  可以跳过：契约测试（除非有其他团队调用）、负载测试、上线评审。
    不能跳过：持久化部分的集成测试、CI 自动部署、错误告警。
T2  可以跳过：组件图和代码图、完整 PRR（用轻量清单代替）、多区域容灾（如果 RTO 允许）。
    不能跳过：验收测试、真实依赖的集成测试、canary、演练过的回滚。
T3  很难跳过任何一项；降低成本的办法是自动化：
    例如只对改动的代码做变异测试、自动的 canary 分析。
```

### When a tool changes tier

一个 T0 脚本被同事放进了每周的报表流程，它就变成了 T1：这时要补上 CI、几个测试，以及“坏了找谁”。**档位升级是补齐实践的触发点**，而不是等出了事故才补。

## AI-Written Code by Tier

AI 写的代码，验证强度也应该随档位提高（综合建议）：

| 档 | 验证方式 |
| --- | --- |
| T0 | 运行一次，人看输出 |
| T1 | 测试 + CI 必须通过 |
| T2 | 再加独立上下文的代码审查、canary 发布 |
| T3 | 再加关键模块的变异测试、人审设计和 ADR、分阶段发布 |

见 [[Agent Verification Loop]]。

## Gotchas

- 档位是按“出问题的后果”定的，不是按代码量。一个 50 行的计费脚本可能是 T3。
- 同一个系统的不同部分可以不同档：搜索的“导入管道”可能是 T2，而“管理页面”是 T1。
- 档位定了也要复查：用户和依赖方会变。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Built from
- [[Production Readiness Review]]
- [[Risk-Based Test Design]]
- [[Test Pyramid]]
- [[C4 Model]]

## Sources

- [Google SRE Book — Appendix E: Launch Coordination Checklist](https://sre.google/sre-book/launch-checklist/)
- [Google SRE Book — Chapter 32: The Evolving SRE Engagement Model](https://sre.google/sre-book/evolving-sre-engagement-model/)
- [C4 model — Diagrams](https://c4model.com/diagrams)
- [DORA — Software delivery performance metrics](https://dora.dev/guides/dora-metrics/)
- [Petrović et al. — Practical Mutation Testing at Scale](https://arxiv.org/abs/2102.11378)
