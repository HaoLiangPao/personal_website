---
title: DORA Metrics
tags:
  - CS
  - Software Engineering
  - DevOps
type: concept
source: reading
Status: seed
draft: true
---

## Definition

DORA（DevOps Research and Assessment）是 Google Cloud 下的一个研究项目，由 Nicole Forsgren、Jez Humble 和 Gene Kim 创立。DORA 官网称它是同类研究中**规模最大、持续时间最长**的项目，用行为科学的方法研究：哪些工作方式（能力）通过影响软件交付表现，进而影响组织目标和个人幸福感。研究成果每年以报告形式发布。

DORA Metrics 是这个研究用来衡量**软件交付表现**的一组指标。现在的版本有五个，分成**吞吐（throughput）**和**不稳定性（instability）**两类。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 变更前置时间 | Change Lead Time | 一个变更从提交到版本控制，到部署进生产环境所用的时间 |
| 部署频率 | Deployment Frequency | 一段时间内的部署次数，或两次部署之间的间隔 |
| 失败部署恢复时间 | Failed Deployment Recovery Time | 一次需要立即干预的失败部署，恢复所用的时间 |
| 变更失败率 | Change Fail Rate | 部署后需要立即干预（回滚或热修复）的部署比例 |
| 部署返工率 | Deployment Rework Rate | 因生产事故而产生的计划外部署所占比例 |
| 吞吐 / 不稳定性 | Throughput / Instability | 两类指标的分组 |

## The Five Metrics

```mermaid
flowchart LR
    subgraph T["Throughput 吞吐"]
        T1[Change lead time]
        T2[Deployment frequency]
        T3[Failed deployment recovery time]
    end
    subgraph I["Instability 不稳定性"]
        I1[Change fail rate]
        I2[Deployment rework rate]
    end
    T --> P[软件交付表现]
    I --> P
    P --> O["组织表现<br/>团队成员的幸福感"]
```

DORA 的研究反复发现：**速度和稳定性不是此消彼长的关系**。对大多数团队，这些指标是相关的，表现好的团队五个都好，表现差的五个都差。

## How the Metrics Evolved

```mermaid
timeline
    title DORA 交付指标的演变
    2014 : 四个变量
    2015 : 吞吐与稳定性
    2018 : 加入可用性
    2021 : 扩展为可靠性
    2023 : 重新定义恢复时间
    2024 : 五个指标
```

| 年份 | 变化 |
| --- | --- |
| 2014 | 第一次研究用四个变量：部署频率、变更前置时间、平均恢复时间（MTTR）、变更失败率。统计上变更失败率没有和其他三个构成同一个“IT 表现”，所以当年的定义只用了三个 |
| 2015 | 分成吞吐（部署频率、前置时间）和稳定性（MTTR、变更失败率）两组；研究否定了“速度以稳定为代价”的说法 |
| 2018 | 加入“可用性”衡量运营健康，改称“软件交付与运营表现” |
| 2021 | 可用性扩展为可靠性（还包括延迟、性能、可扩展性）。当年的报告把可靠性称为“第五个指标”，DORA 后来说明这个说法不准确，因为它衡量的是运营表现，不是交付表现 |
| 2023 | MTTR 改名并重新定义为失败部署恢复时间 |
| 2024 | 加入部署返工率，形成现在的五个指标，分成吞吐和不稳定性两组 |

2023 年的改名有明确理由：旧的“平均恢复时间（MTTR）”不区分故障是由软件变更引起的，还是由外部因素（如数据中心宕机）引起的；新定义只关注“变更导致的问题”，在统计上和其他交付指标更一致。

## Examples

### Computing the metrics from a deployment log

下面用一周、一个服务的五次部署做计算（数据是示意，脚本实际运行过）：

```python
from datetime import datetime as dt
from statistics import median

DEPLOYS = [
    # id, first commit,       deployed to prod,  needed immediate fix?, recovered at,     unplanned (incident fix)?
    ("d1", "2025-03-03 09:10", "2025-03-03 15:40", False, None,               False),
    ("d2", "2025-03-04 10:00", "2025-03-05 11:00", True,  "2025-03-05 11:45", False),
    ("d3", "2025-03-05 11:20", "2025-03-05 11:40", False, None,               True),   # hotfix for d2
    ("d4", "2025-03-06 08:30", "2025-03-06 17:30", False, None,               False),
    ("d5", "2025-03-07 13:00", "2025-03-07 16:00", False, None,               False),
]

def t(s): return dt.strptime(s, "%Y-%m-%d %H:%M")
def hours(a, b): return (t(b) - t(a)).total_seconds() / 3600

lead_times = [hours(c, d) for _, c, d, *_ in DEPLOYS]
failed = [(d, r) for _, _, d, f, r, _ in DEPLOYS if f]
print(f"Deployment frequency          : {len(DEPLOYS)} per week")
print(f"Change lead time (median)     : {median(lead_times):.1f} h")
print(f"Change fail rate              : {len(failed) / len(DEPLOYS):.0%}")
print(f"Failed deployment recovery    : {median(hours(d, r) for d, r in failed) * 60:.0f} min (median)")
print(f"Deployment rework rate        : {sum(u for *_, u in DEPLOYS) / len(DEPLOYS):.0%}")
```

```text
Deployment frequency          : 5 per week
Change lead time (median)     : 6.5 h
Change fail rate              : 20%
Failed deployment recovery    : 45 min (median)
Deployment rework rate        : 20%
```

d2 部署后出了问题（变更失败），45 分钟后由 d3 热修复恢复；d3 是为事故做的计划外部署，所以计入返工率。

## Allowed Values

| 指标 | 类别 | 单位 / 形式 |
| --- | --- | --- |
| Change lead time | 吞吐 | 时间（常用中位数） |
| Deployment frequency | 吞吐 | 次数 / 时间段，或部署间隔 |
| Failed deployment recovery time | 吞吐 | 时间 |
| Change fail rate | 不稳定性 | 比例 |
| Deployment rework rate | 不稳定性 | 比例 |

## How to Improve

DORA 指南给出的常见做法是**减小每次变更的批量**：变更越小，越容易理解、越容易通过交付流程，出问题也越容易恢复。建议的步骤：

1. 用 DORA Quick Check 为这个应用建立基线；
2. 讨论交付流程里的摩擦点，必要时画出交付流程；
3. 全团队承诺改进最大的瓶颈；
4. 把承诺变成计划，可以包括更具体的领先指标，例如代码评审花多久、测试质量如何；
5. 做；
6. 用 Quick Check、讨论和回顾检查进展；
7. 重复。

## Gotchas

DORA 指南列出的常见陷阱：

- **把指标当目标**：忽视古德哈特定律（Goodhart's law），例如规定“到年底每个应用每天部署多次”，会促使团队刷数据。
- **一个指标说了算**：复杂系统要用多个有张力的指标。
- **拿行业当借口**：例如受监管行业声称合规要求让一切无法改变。
- **不可比的比较**：指标应按应用或服务计算，把手机应用和大型机系统放在一起比会误导。
- **各管各的指标**：开发、运维、发布团队应共享五个指标，否则会互相指责。
- **互相竞争**：目标是团队自身的进步，不是和别的团队比。
- **只顾测量、不做改进**：为精确采集数据去集成多个系统，前期投入可能不值得；可以先从讨论和 Quick Check 开始。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Related
- [[DORA Capabilities]]
- [[Canary Deployment]]
- [[Recovery Time Objective]]

## Sources

- [DORA — Software delivery performance metrics](https://dora.dev/guides/dora-metrics/)
- [DORA — A history of DORA's software delivery metrics](https://dora.dev/guides/dora-metrics/history/)
- [DORA — Research program](https://dora.dev/research/)
- [Wikipedia — DevOps Research and Assessment](https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment)
