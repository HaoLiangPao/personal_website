---
title: C4 Model
tags:
  - CS
  - Software Engineering
  - Architecture
type: concept
source: reading
Status: seed
draft: true
---

## Definition

C4 Model 是 Simon Brown 提出的一种画软件架构图的方法，由两部分组成：

- **一组分层的抽象**：软件系统（software system）、容器（container）、组件（component）、代码（code）。
- **一组分层的图**：系统上下文图、容器图、组件图、代码图；另外还有三种辅助图：系统全景图、动态图、部署图。

官网的比喻是“代码的地图”：像用 Google Maps 那样，按需要放大或缩小到不同的细节层次。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 软件系统 | Software System | 最高层的抽象，交付给用户价值的整体 |
| 容器 | Container | **不是 Docker**：一个应用或一个数据存储，系统运行时需要它在运行 |
| 组件 | Component | 容器内部的一组相关功能，有明确接口 |
| 系统上下文图 | System Context Diagram | 系统在中间，周围是用户和它交互的其他系统 |
| 容器图 | Container Diagram | 系统内部有哪些应用和数据存储、用什么技术、怎么通信 |
| 组件图 | Component Diagram | 一个容器内部的组件 |
| 部署图 | Deployment Diagram | 容器在某个环境里如何部署 |
| 图例 | Key / Legend | 解释形状、颜色、线型的说明 |

## Why

官网列出的临时画图常见问题：符号不解释或不一致；元素的目的含糊；缺少关系，或关系没有标签；用“业务逻辑”这类空泛的词；缩写不解释；缺少技术选型；**混合了不同的抽象层次**。多张图放在一起时还会出现：符号和命名在图之间不一致，不知道按什么顺序读。

## Levels

```mermaid
flowchart TD
    C1["1. System Context<br/>系统和它的用户、外部系统"] -->|放大一个系统| C2["2. Container<br/>应用和数据存储、技术、通信"]
    C2 -->|放大一个容器| C3["3. Component<br/>容器内部的组件"]
    C3 -->|放大一个组件| C4["4. Code<br/>类图、ER 图"]
```

| 图 | 范围 | 主要元素 | 读者 | 官网建议 |
| --- | --- | --- | --- | --- |
| System Context | 一个软件系统 | 这个系统；直接相连的人和外部系统 | 所有人，包括非技术人员 | **推荐所有团队画** |
| Container | 一个软件系统 | 系统内的容器；直接相连的人和系统 | 架构师、开发、运维和支持人员 | **推荐所有团队画** |
| Component | 一个容器 | 容器内的组件 | 架构师和开发者 | 不推荐，除非确实有价值；长期文档考虑自动生成 |
| Code | 一个组件 | 类、接口、函数、数据库表 | 架构师和开发者 | 不推荐用于长期文档，IDE 一般可以按需生成 |

官网的原话是：不需要画全部 4 层，只画有价值的；**对大多数团队来说，系统上下文图和容器图就够了**。容器图很少涉及集群、负载均衡、复制、故障切换等部署细节，因为它们因环境而异，应画在每个环境一张的部署图里。

## What Counts as a Container

官网的例子包括：服务端 Web 应用、浏览器里的单页应用、桌面应用、移动应用、批处理或命令行程序、**一个 serverless 函数（如 AWS Lambda）**、数据库 schema、**blob 存储（如一个 S3 bucket）**、文件系统、一个 shell 脚本。

- Java 的 JAR、C# 的 assembly、模块**通常不是**容器：它们是组织代码的方式，容器是运行时的边界。
- S3、RDS 这类托管服务：你不运行服务本身，但你拥有和负责自己的 bucket 和 schema，所以官网建议把它们画成**容器**。
- 服务端渲染为主的 Web 应用是一个容器；如果服务端还下发大量 JavaScript（如单页应用），就画成两个容器，因为它们是两个进程空间，通过 JSON/HTTPS 之类的方式通信。

## Notation Rules

- 每张图有标题，说明类型和范围，例如 “System Context diagram for My Software System”。
- 每张图有图例。
- 每个元素写明类型（Person、Software System、Container、Component）和一句简短描述。
- **每个容器和组件写明技术。**
- 每条线是单向的，并且有标签；标签要具体，**尽量不要只写 “Uses”**。
- 容器之间的关系（通常是进程间通信）标出技术或协议。
- C4 不规定颜色，用什么颜色都可以，只要一致，并考虑黑白打印和色盲读者。

## Examples

下面两张图是示意：一个“内部文档搜索”系统，结构和技术是为了说明画法选的，不是某个真实系统。

### System context

```mermaid
C4Context
    title System Context diagram for Document Search
    Person(user, "Employee", "Searches internal documents")
    System(search, "Document Search", "Finds passages in company documents")
    System_Ext(sp, "SharePoint", "Where documents are authored")
    Rel(user, search, "Searches with", "HTTPS")
    Rel(search, sp, "Copies documents from", "Microsoft Graph API")
```

### Container

```mermaid
C4Container
    title Container diagram for Document Search
    Person(user, "Employee")
    Boundary(b, "Document Search", "software system") {
        Container(api, "Search API", "Python, AWS Lambda", "Answers search requests")
        ContainerDb(idx, "Search index", "Amazon OpenSearch", "Chunks and vectors")
        ContainerQueue(q, "Ingestion queue", "Amazon SQS FIFO", "Documents to process")
        Container(worker, "Ingestion worker", "Python, AWS Lambda", "Chunks and embeds documents")
        ContainerDb(raw, "Raw documents", "Amazon S3", "Original files")
    }
    Rel(user, api, "Searches with", "HTTPS/JSON")
    Rel(api, idx, "Queries", "k-NN search")
    Rel(raw, q, "Object-created events", "S3 event notification")
    Rel(q, worker, "Delivers messages to")
    Rel(worker, idx, "Writes chunks to", "HTTPS")
```

上下文图只有三个元素，非技术人员也能看懂；容器图才出现 Lambda、SQS、S3、OpenSearch 这些技术。

### Diagrams as code

除了 Mermaid，C4 官网也展示了 Structurizr DSL：先描述模型，再声明要画哪些视图。官网的最小例子：

```text
workspace {
    model {
        u = person "User"
        ss = softwareSystem "Software System"
        u -> ss "Uses"
    }
    views {
        systemContext ss {
            include *
        }
    }
}
```

## Allowed Values

| 图的类型 | Mermaid 关键字 |
| --- | --- |
| System Context | `C4Context` |
| Container | `C4Container` |
| Component | `C4Component` |
| Dynamic | `C4Dynamic` |
| Deployment | `C4Deployment` |

常用元素：`Person`、`Person_Ext`、`System`、`System_Ext`、`SystemDb`、`SystemQueue`、`Container`、`ContainerDb`、`ContainerQueue`、`Component`，以及 `Boundary`、`System_Boundary`、`Enterprise_Boundary`。关系用 `Rel(from, to, label, technology)`。

## Gotchas

- **“Container” 和 Docker 容器不是一回事。** 官网也承认这个名字因为容器化流行而容易混淆，团队可以改用自己的术语。
- 不要在一张图里混合层次：容器图里画出类，读者就不知道自己在看哪一层。
- Mermaid 的 C4 支持在官方文档里标为与 C4-PlantUML 兼容的语法，**布局不是全自动的**，要靠语句顺序和 `UpdateLayoutConfig` 调整。在本地校验时还发现，它的解析器很宽松，缺了右括号也不会报错，所以写完要看一眼渲染结果。
- 架构图的价值在于沟通：官网列出的用途包括团队内外沟通、新人上手、架构评审、风险识别和威胁建模。

## Connections

### Part of
- [[Development Process/index|Development Process]]

### Related
- [[Architecture Decision Record]]
- [[Production Readiness Review]]
- [[Organizational Knowledge for Agents]]

## Sources

- [C4 model — official website by Simon Brown](https://c4model.com/)
- [C4 model — Introduction](https://c4model.com/introduction)
- [C4 model — Diagrams](https://c4model.com/diagrams)
- [C4 model — System context diagram](https://c4model.com/diagrams/system-context)
- [C4 model — Container diagram](https://c4model.com/diagrams/container)
- [C4 model — Container (abstraction)](https://c4model.com/abstractions/container)
- [C4 model — Notation](https://c4model.com/diagrams/notation)
- [Mermaid — C4 Diagrams](https://mermaid.js.org/syntax/c4.html)
- [Structurizr DSL — Example](https://docs.structurizr.com/dsl/example)
