---
title: GitHub Enterprise Cloud vs Server
tags:
  - CS
  - GitHub
type: concept
source: reading
Status: seed
draft: false
---

## Definition

GitHub Enterprise 是一个企业**套餐（plan）**，有两种**部署方式（deployment option）**：**GitHub Enterprise Cloud（GHEC）**由 GitHub 托管，你在网页上直接用；**GitHub Enterprise Server（GHES）**是自托管版本，你在自己的基础设施上运行 GitHub。官方文档的说法是，购买 GitHub Enterprise 之后，两种都可以使用。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 企业云版 | GitHub Enterprise Cloud（GHEC） | GitHub 托管的企业版，在 GitHub.com 或 GHE.com 上 |
| 企业服务器版 | GitHub Enterprise Server（GHES） | 自托管的 GitHub，以虚拟机镜像（virtual appliance）交付 |
| 数据驻留 | Data Residency | 选择公司代码和数据存放在哪个地区 |
| GHE.com | GHE.com | 启用数据驻留的企业所在的专用子域名 |
| 企业账号 | Enterprise Account | 集中管理多个组织的账号，GHEC 的关键特性 |
| 托管用户 | Enterprise Managed Users（EMU） | 账号由公司的身份提供商创建和管理，只能访问本企业的资源 |
| 身份提供商 | IdP（Identity Provider） | 如 Entra ID、Okta、PingFederate |
| 虚拟设备 | Virtual Appliance | GHES 的交付形式：一个自包含的虚拟机镜像 |
| 热补丁 | Hotpatch | GHES 不停机的小更新，与完整升级包相对 |

## Where Each One Runs

```mermaid
flowchart TD
    GE["GitHub Enterprise 套餐"] --> C["GitHub Enterprise Cloud（GHEC）<br/>GitHub 托管"]
    GE --> S["GitHub Enterprise Server（GHES）<br/>你自己托管"]
    C --> C1["github.com<br/>数据默认存在美国"]
    C --> C2["GHE.com + 数据驻留<br/>可选 EU / 澳大利亚 / 美国 / 日本"]
    S --> S1["本地机房: Hyper-V / OpenStack KVM / VMware ESXi"]
    S --> S2["公有云: AWS / GCP / Azure"]
```

## Comparison

| 维度 | GHEC | GHES |
| --- | --- | --- |
| 谁运行 | GitHub | 你的团队（管理员需要懂 Linux 运维） |
| 升级 | GitHub 负责，不需要安排停机维护 | 管理员负责安装升级包或热补丁 |
| 新功能 | 最新功能（如 Copilot）直接可用 | 大多数功能先发布在 GitHub.com，之后通过版本发布到 GHES |
| 数据位置 | 默认在美国；选数据驻留可指定地区 | 在你选择的基础设施里 |
| 网络和安全控制 | GitHub 的云上控制 | 你定义的防火墙、网络策略、IAM、监控、VPN |
| 账号和认证 | SAML；可用 Enterprise Managed Users；SCIM 配置账号 | 外部认证可用 CAS、LDAP 或 SAML |
| 多组织管理 | 企业账号集中管理 | 企业账号也可用（同一套 Enterprise 套餐） |
| 可用性和备份 | GitHub 负责 | 备份工具做快照；可配置被动副本做故障切换，主动副本做扩展 |
| 典型用途 | 不想自己运维 | 受监管、需要完全掌控的企业 |

GHES 官方文档说它“适合受合规监管的企业”，运行在你的基础设施上，由你定义访问和安全控制。同时文档也指出，如果主要的合规要求是**数据必须留在某个地区**，可以考虑带数据驻留的 GHEC。

## Examples

### How you tell which one you are on

- URL 是 `github.com`（或你们企业专用的 `*.ghe.com` 子域名）：GHEC。
- URL 是公司内部域名，比如 `github.example-corp.com`：很可能是 GHES。具体要问你们的管理员。
- 文档页面可以选择版本：GitHub Docs 提供 “GitHub Enterprise Cloud” 和 “GitHub Enterprise Server 3.x” 不同版本的页面，选错版本会看到你们并没有的功能。

### URL patterns (placeholders)

```text
https://github.com/your-org/repo                 GHEC（github.com）
https://your-company.ghe.com/your-org/repo       GHEC with data residency（GHE.com 子域名）
https://github.example-corp.com/your-org/repo    GHES（自托管，内部域名）
```

### Enterprise Managed Users

在 EMU 下，GitHub 用户名由 IdP 提供的标识符规范化生成，个人资料的姓名和邮箱由 IdP 提供，用户不能自己修改。托管用户不能创建公开内容，也不能和企业之外的人协作。

## Allowed Values

| 项目 | 取值 |
| --- | --- |
| GHEC 数据驻留地区 | EU（包含挪威和瑞士的 Azure 区域）、Australia、US、Japan |
| GHES 支持的虚拟化环境 | Microsoft Hyper-V、OpenStack KVM、VMware ESXi |
| GHES 支持的云 | AWS、GCP、Microsoft Azure |
| GHEC 企业类型 | 个人账号企业（Enterprise with personal accounts）；托管用户企业（Enterprise with managed users） |
| EMU 合作 IdP | Entra ID、Okta、PingFederate |

## Why It Matters for Migrations

- [[GitHub Repository Transfer]] 只能在**同一个实例**内进行；GHES 到 GHEC 不能用 Transfer。
- [[GitHub Enterprise Importer]] 的目标必须是 GHEC，来源包括 GHES 3.4.1 及以上版本和 GitHub.com；**目标是 GHES 时不能用 GEI**，需要用 [[Git Mirror Push]] 只迁移 Git 数据。
- 用户、团队的管理方式（EMU 由 IdP 管理，还是手工管理）决定了 [[GitHub Teams]] 在新环境里怎么建。

## Gotchas

- “GitHub Enterprise” 不等于 “GHES”，也不等于 “GHEC”，它是套餐名；说“我们用 GitHub Enterprise”时，要再问是哪种部署。
- GHES 的版本号很重要：功能、迁移工具（如 GEI 需要 3.4.1 及以上）的可用性都随版本变化。
- 本表来自官方文档对两种部署的概述，具体价格、功能清单以官方页面为准。

## Connections

### Related
- [[GitHub Enterprise Importer]]
- [[GitHub Repository Transfer]]
- [[GitHub Teams]]

## Sources

- [About GitHub Enterprise Server — GitHub Docs](https://docs.github.com/en/enterprise-server@latest/admin/overview/about-github-enterprise-server)
- [About GitHub Enterprise Cloud — GitHub Docs](https://docs.github.com/en/enterprise-cloud@latest/admin/overview/about-github-enterprise-cloud)
- [About GitHub Enterprise Cloud with data residency — GitHub Docs](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/about-github-enterprise-cloud-with-data-residency)
- [About Enterprise Managed Users — GitHub Docs](https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/understanding-iam-for-enterprises/about-enterprise-managed-users)
- [About GitHub Enterprise Importer — GitHub Docs](https://docs.github.com/en/migrations/using-github-enterprise-importer/understanding-github-enterprise-importer/about-github-enterprise-importer)
