---
title: Production Readiness Review
tags:
  - CS
  - Software Engineering
  - SRE
type: concept
source: reading
Status: seed
draft: true
---

## Definition

Production Readiness Review（PRR，生产就绪评审）是 Google SRE 描述的一个流程：根据一个服务的具体情况，找出它在生产环境中的可靠性需求，并推动改进。在 Google，PRR 是 SRE 团队**接手**一个服务的生产运维之前的前提条件。

与之相关的是 Google 早期的 **Launch Coordination Checklist（上线协调清单）**：一份关于上线时常见问题和解决办法的清单，由专门的上线协调工程师（Launch Coordination Engineer, LCE）团队维护。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 生产就绪评审 | PRR（Production Readiness Review） | 评估服务是否满足生产运行标准的流程 |
| 上线协调清单 | Launch Coordination Checklist | 上线前要回答的问题清单 |
| 上线协调工程师 | LCE（Launch Coordination Engineer） | 帮助团队可靠上线的 SRE 角色 |
| 服务等级目标 | SLO（Service Level Objective） | 服务可靠性的目标值 |
| 分阶段发布 | Staged Rollout | 逐步扩大新版本的流量范围 |
| 功能开关 | Feature Flag | 不重新部署就能开关某个功能 |

## PRR Phases

```mermaid
flowchart LR
    E["Engagement<br/>确定 SRE 团队；商定 SLO/SLA、<br/>可能的设计改动、培训计划"] --> A["Analysis<br/>按清单找生产上的缺陷"]
    A --> I["Improvements and Refactoring<br/>按对可靠性的重要性排优先级"]
    I --> T["Training<br/>设计概览、文档、演练"]
    T --> O["Onboarding<br/>逐步移交运维责任"]
    O --> C["Continuous Improvement<br/>随变更、事故、复盘持续改进"]
```

SRE 书里描述了三种参与模型：针对已上线服务的 **Simple PRR Model**、更早介入设计的 **Early Engagement Model**，以及用通用框架和平台规模化推广的 **Frameworks and SRE Platform**。

Analysis 阶段的清单示例（SRE 书原文）：

- 服务的更新会不会一次影响过大比例的系统？
- 服务是否连接到依赖的正确实例？例如面向用户的请求不应依赖为批处理设计的系统。
- 和关键远程服务通信时，是否请求了足够高的网络服务质量？
- 是否把错误报告到集中日志系统？是否报告了所有导致降级响应或失败的异常情况？
- 所有用户可见的请求失败是否都有监控和合适的告警？

## Launch Coordination Checklist

SRE 书附录 E 收录了大约 2005 年的原版清单（略有删节），分为以下几类：

```mermaid
flowchart TD
    L((上线清单)) --> A[Architecture]
    L --> M[Machines and datacenters]
    L --> V["Volume, capacity, performance"]
    L --> R["Reliability and failover"]
    L --> MO["Monitoring and server management"]
    L --> S[Security]
    L --> AU["Automation and manual tasks"]
    L --> G[Growth issues]
    L --> X[External dependencies]
    L --> SC["Schedule and rollout planning"]
```

| 类别 | 清单里的问题（摘要） |
| --- | --- |
| Architecture | 架构草图、服务器类型、客户端请求的类型；程序化的客户端请求 |
| Machines and datacenters | 机器和带宽、数据中心、N+2 冗余、网络 QoS；新域名、DNS 负载均衡 |
| Volume estimates, capacity, performance | 流量和带宽估算、上线高峰、流量组成、6 个月后的情况；负载测试、端到端测试、最大延迟下每个数据中心的容量；对其他重要服务的影响；存储容量 |
| System reliability and failover | 机器、机架、集群下线或数据中心之间网络断开时会怎样；后端挂了怎么发现、怎么处理；怎样重启而不影响用户；负载均衡、限流、超时、重试和错误处理；数据备份恢复、灾难恢复 |
| Monitoring and server management | 监控内部状态、监控端到端行为、管理告警；**监控监控系统本身**；财务相关的重要告警和日志 |
| Security | 安全设计评审、代码审计、垃圾信息风险、认证、SSL；上线前的可见性和访问控制 |
| Automation and manual tasks | 更新服务器、数据和配置的方法与变更控制；发布流程、可重复构建、在真实流量下做 canary、分阶段发布 |
| Growth issues | 富余容量、10 倍增长、增长告警；扩展瓶颈；缓存、数据分片和重新分片 |
| External dependencies | 第三方系统、上线高峰；优雅降级；怎样避免意外压垮第三方服务 |
| Schedule and rollout planning | 硬性截止日期、外部事件、避开周一或周五；本服务和其他服务的标准操作流程 |

SRE 书还列了几种让上线更可靠的技术：**渐进和分阶段发布**、**功能开关框架**、**处理滥用的客户端行为**、**过载行为和负载测试**。

## Examples

### A lightweight checklist for a new internal service（示意）

按上面的类别，为一个中等规模的服务改写成团队可用的清单：

```markdown
## Architecture
- [ ] C4 context and container diagrams are up to date
- [ ] Every synchronous dependency is listed with its timeout and retry policy

## Capacity
- [ ] Expected peak: 50 requests/s; load test passed at 150 requests/s (3x)
- [ ] Storage growth estimated for 6 months

## Reliability
- [ ] What happens when the vector index is unavailable? (search returns keyword-only results)
- [ ] Failed messages go to a dead-letter queue; alarm when it is not empty
- [ ] Backup and restore tested once; RTO and RPO written down

## Monitoring
- [ ] Error rate, p99 latency and queue age have alarms
- [ ] Someone gets paged when the alarm fires; the alarm itself is tested

## Security
- [ ] IAM roles follow least privilege; no secrets in code or logs

## Rollout
- [ ] Canary at 5% for 30 minutes with automatic rollback on error rate
- [ ] Not released on a Friday afternoon
```

每一项都应该能回答“是 / 否”，回答“否”的就是要改进的地方。

## Gotchas

- 清单不是越长越好。SRE 书指出，工程师会绕过他们认为负担太重或价值不够的流程，尤其在赶工期时；所以 LCE 团队要持续优化上线体验，在成本和收益之间找平衡。
- PRR 可以在服务生命周期的任何阶段启动，越早介入（Early Engagement），改设计的成本越低。
- 清单要按服务的重要程度裁剪，见 [[Service Tiers and Engineering Practices]]。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Related
- [[Observability]]
- [[Canary Deployment]]
- [[Disaster Recovery]]
- [[Recovery Time Objective]]
- [[Graceful Degradation]]
- [[Dead Letter Queue]]

## Sources

- [Google SRE Book — Appendix E: Launch Coordination Checklist](https://sre.google/sre-book/launch-checklist/)
- [Google SRE Book — Chapter 27: Reliable Product Launches at Scale](https://sre.google/sre-book/reliable-product-launches/)
- [Google SRE Book — Chapter 32: The Evolving SRE Engagement Model](https://sre.google/sre-book/evolving-sre-engagement-model/)
