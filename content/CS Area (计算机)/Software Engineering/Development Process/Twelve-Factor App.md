---
title: Twelve-Factor App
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

The Twelve-Factor App 是一套构建 SaaS（软件即服务）应用的方法论，由参与过数百个应用开发和部署的作者总结。它的目标：

- 用声明式的方式自动化环境搭建，降低新人加入的时间和成本；
- 与底层操作系统有清晰的契约，在不同执行环境之间可移植；
- 适合部署到现代云平台，不需要管理服务器；
- 让开发和生产环境的差异最小，支持持续部署；
- 不大改工具、架构或开发方式就能扩展。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 十二要素应用 | Twelve-Factor App | 构建 SaaS 应用的 12 条原则 |
| 后端服务 | Backing Service | 应用通过网络使用的服务，如数据库、队列、缓存 |
| 配置 | Config | 随部署（staging、生产、开发）变化的一切 |
| 环境变量 | Environment Variable（env var） | 本方法论推荐的配置存放位置 |
| 构建 / 发布 / 运行 | Build / Release / Run | 严格分开的三个阶段 |
| 可处置性 | Disposability | 快速启动、优雅关闭 |
| 开发生产一致 | Dev/prod Parity | 开发、staging、生产尽量相似 |

## The Twelve Factors

| # | 要素 | 一句话 |
| --- | --- | --- |
| I | Codebase | 一份代码库，纳入版本控制，多次部署 |
| II | Dependencies | 显式声明并隔离依赖 |
| III | Config | 把配置存在环境里 |
| IV | Backing services | 把后端服务当作附加的资源 |
| V | Build, release, run | 严格分开构建和运行阶段 |
| VI | Processes | 以一个或多个无状态进程运行应用 |
| VII | Port binding | 通过端口绑定对外提供服务 |
| VIII | Concurrency | 通过进程模型横向扩展 |
| IX | Disposability | 快速启动和优雅关闭，提高健壮性 |
| X | Dev/prod parity | 开发、staging、生产尽量相似 |
| XI | Logs | 把日志当作事件流 |
| XII | Admin processes | 管理任务作为一次性进程运行 |

```mermaid
flowchart LR
    C["I. Codebase<br/>II. Dependencies"] --> B[Build：构建产物]
    CFG["III. Config<br/>环境变量"] --> R
    B --> R[Release：产物 + 配置]
    R --> RUN["Run：VI 无状态进程<br/>VII 端口绑定、VIII 横向扩展<br/>IX 快速启停"]
    RUN --> BS[("IV. Backing services<br/>数据库、队列、缓存")]
    RUN --> LOG["XI. Logs → 事件流"]
```

## Examples

### Factor III: config in the environment

配置是**随部署变化的一切**：数据库等后端服务的连接信息、外部服务的凭据（例如 Amazon S3）、每次部署特有的值（如主机名）。检验标准：**代码库能不能随时开源，而不泄露任何凭据？**

```python
import os

DATABASE_URL = os.environ["DATABASE_URL"]            # differs per deploy, never committed
SEARCH_ENDPOINT = os.environ["SEARCH_ENDPOINT"]
MAX_CHUNK_SIZE = int(os.environ.get("MAX_CHUNK_SIZE", "1000"))
```

```text
# staging
DATABASE_URL=postgres://staging-db.internal:5432/app
# production
DATABASE_URL=postgres://prod-db.internal:5432/app
```

这里的“配置”**不包括**应用内部的配置，如路由表或模块的连接方式，它们在各部署之间不变，放在代码里更好。本方法论也不建议把环境变量打包成 “development / test / production” 这样的命名组，因为部署变多后（staging、qa、某人的个人环境）会组合爆炸；每个变量应该独立管理。

### Factor X: the three gaps

| 差距 | 传统应用 | 十二要素应用 |
| --- | --- | --- |
| 时间：多久部署一次 | 几周 | 几小时 |
| 人员：写代码的人和部署的人 | 不同的人 | 同一批人 |
| 工具：开发和生产环境 | 差异大（例如本地用 Nginx、SQLite、macOS，生产用 Apache、MySQL、Linux） | 尽量相同 |

后端服务（数据库、队列、缓存）是最需要一致的地方：本地用 SQLite、生产用 PostgreSQL，正是 [[Integration Test]] 里提到的“测试通过、生产出错”的来源之一。

## Gotchas

- 十二要素针对的是以服务形式运行的应用（Web 应用、SaaS），不是所有软件都适用，例如桌面软件或嵌入式系统。
- 环境变量也不是放凭据的唯一选择，云平台通常有专门的密钥管理服务；原则是**凭据不进代码库**。
- 无状态进程（VI）意味着会话等状态要放进后端服务；把状态留在进程内存里，横向扩展和重启都会出问题。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Related
- [[Containerization]]
- [[Docker]]
- [[Production Readiness Review]]
- [[Scalability]]

## Sources

- [The Twelve-Factor App](https://12factor.net/)
- [The Twelve-Factor App — III. Config](https://12factor.net/config)
- [The Twelve-Factor App — X. Dev/prod parity](https://12factor.net/dev-prod-parity)
