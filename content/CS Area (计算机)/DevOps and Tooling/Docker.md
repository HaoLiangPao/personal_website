---
title: Docker
tags:
  - CS
  - DevOps
type: concept
source: reading
Status: growing
draft: false
---

## Definition

Docker 提供构建、分发和运行容器镜像的工具与运行时，让应用打包后以隔离的容器运行。Docker Engine 是客户端-服务器结构：长期运行的守护进程 `dockerd` 负责创建和管理镜像、容器、网络和卷等 Docker 对象，命令行客户端（CLI）通过 API 向它发命令。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 镜像 | Image | 不可变的标准化包，用来创建容器 |
| 容器 | Container | 镜像的运行实例 |
| Docker 守护进程 | Docker Daemon（`dockerd`） | 管理镜像和容器的后台服务 |
| Docker 客户端 | Docker Client（`docker`） | 向守护进程发命令的命令行工具 |
| Compose 文件 | Compose File（`compose.yaml`） | 声明多容器应用的服务、网络和卷 |
| 默认网络 | Default Network | Compose 为应用创建的网络，服务可用服务名互相访问 |
| 服务名解析 | Service Name DNS | 同一网络里按服务名解析容器地址 |

## Examples

### A Compose file

官方示例：两个服务，前端暴露端口，两个服务通过网络互联，后端用卷保存数据（`flocker` 驱动来自官方示例）：

```yaml
services:
  frontend:
    image: example/webapp
    ports:
      - "443:8043"
    networks:
      - front-tier
      - back-tier
    configs:
      - httpd-config
    secrets:
      - server-certificate

  backend:
    image: example/database
    volumes:
      - db-data:/etc/data
    networks:
      - back-tier

volumes:
  db-data:
    driver: flocker
    driver_opts:
      size: "10GiB"
```

| 字段 | 含义 |
| --- | --- |
| `services.<name>` | 一个服务，名称同时是同一网络里的 DNS 名 |
| `image` | 服务用的镜像 |
| `ports` | `"主机端口:容器端口"` 的映射 |
| `networks` | 服务加入的网络；不写时加入默认网络 |
| `volumes` | 持久化数据的挂载 |
| `configs` / `secrets` | 配置和机密，与镜像分开管理 |

### Reaching another service by name

同一个 Compose 网络里的服务按服务名互相访问，不需要 IP。例如在 `frontend` 容器里，后端的主机名就是 `backend`。

## Allowed Values

| 项目 | 说明 |
| --- | --- |
| 默认网络 | 名为 `<项目名>_default` 的 bridge 网络，所有服务自动加入 |
| `ports` 写法 | `"HOST:CONTAINER"` |
| 生产环境的常见调整 | 去掉绑定应用代码的 volume、改端口绑定、调整环境变量、设置 `restart: always` 之类的重启策略 |

## Architecture

```mermaid
flowchart LR
    CLI["docker CLI / Docker Compose<br/>（客户端）"] -->|API| D["Docker daemon（dockerd）"]
    D --> I[Images]
    D --> C[Containers]
    D <-->|"pull / push"| R[(Registry)]
```

## Docker Compose

Docker Compose 用声明式的 `compose.yaml` 在一个文件里定义多个相互依赖的容器服务，并用 Compose CLI 创建和启动全部服务。

- 默认情况下，Compose 为应用创建一个 bridge 网络（名为 `<项目名>_default`），所有服务加入其中，并按服务名通过内置 DNS 互相发现，例如 reverse proxy 通过 `app:8000` 访问应用容器。
- Compose 的定义可以在开发、CI、staging 和 production 复用。Docker 文档说最简单的上线方式是在单个服务器上运行；需要扩展时，可以在 Swarm 集群上运行 Compose 应用。
- 用于生产时通常要调整配置：去掉把代码绑定进容器的 volume、改端口绑定、调整环境变量、设置 `restart: always` 之类的重启策略。

Compose 负责启动和连接容器，但不自动提供跨节点调度、复杂故障恢复或多主机平台治理，这些需要 [[Kubernetes]] 或 [[Amazon ECS]] 之类的编排平台。

## Connections

### Broader concept
- [[Containerization]]

### Orchestration alternatives
- [[Amazon ECS]]
- [[Kubernetes]]

### Deployment
- [[Rolling Deployment]]
- [[Blue-Green Deployment]]

## Sources

- [Docker Engine overview](https://docs.docker.com/engine/)
- [How Compose works](https://docs.docker.com/compose/intro/compose-application-model/)
- [Networking in Compose](https://docs.docker.com/compose/how-tos/networking/)
- [Use Compose in production](https://docs.docker.com/compose/how-tos/production/)
