---
title: Git Commit Hash and Signing
tags:
  - CS
  - Git
  - Security
type: concept
source: reading
Status: seed
draft: false
---

## Definition

每个 commit 的那串 40 位十六进制数是**内容哈希（SHA-1）**，不是密钥：它由 Git 对 commit 的内容计算得出（确定性的，不是随机生成的，也没有任何秘密），作用是当作对象的名字和完整性校验。**签名（signature）**是另一回事：由开发者用自己的 GPG、SSH 或 S/MIME 密钥为 commit 签名，用来证明“是谁提交的”，默认并不存在，Git 不会自动生成密钥。

## Key Terms

| 中文 | English | 含义 |
| --- | --- | --- |
| 内容哈希 | Content Hash（SHA-1） | 对对象内容计算出的摘要，同样的内容永远得到同样的哈希 |
| 提交哈希 | Commit Hash / SHA | commit 对象的哈希，用作提交的 ID |
| 提交签名 | Commit Signature | 开发者用私钥对 commit 的签名，可公开验证 |
| 签名密钥 | Signing Key | 开发者自己生成的 GPG / SSH / S/MIME 密钥，公钥登记到 GitHub 账号 |
| 已验证 | Verified | GitHub 用账号里登记的公钥验证了签名 |
| 警戒模式 | Vigilant Mode | 开启后，未签名的提交也标记为 Unverified |
| 哈希过渡 | Hash Function Transition | Git 从 SHA-1 迁移到 SHA-256 的方案 |

## Hash vs Signature

```mermaid
flowchart LR
    subgraph H["提交哈希（每个 commit 都有）"]
        T[tree + parent + author + committer + message] -->|SHA-1| ID["40 位哈希<br/>确定性、无秘密"]
    end
    subgraph S["提交签名（可选）"]
        C[commit 内容] -->|"开发者的私钥签名"| SG[gpgsig 签名]
        SG -->|"GitHub 用账号里的公钥验证"| V["Verified"]
    end
```

哈希里**包含 parent 的哈希**，所以改了某个旧提交，它之后所有提交的哈希都会变，这是 Git 的历史防篡改基础，也是 [[Git History Rewriting]] 会让所有 SHA 变化的原因。

## Examples

### Same content gives the same hash

在两个互相独立的仓库里，用同样的内容、作者、时间做提交，得到完全相同的提交哈希（本地实验）：

```bash
# 仓库 h1 和 h2，相同的文件 f、作者、时间、消息
$ git rev-parse HEAD
544ccdb9748bd7baa6b404c8b3d6d2d47ecacb50     # h1
544ccdb9748bd7baa6b404c8b3d6d2d47ecacb50     # h2：一样
```

只要提交时间不同，哈希就不同：

```bash
$ GIT_COMMITTER_DATE="2024-01-02T00:00:00Z" git commit --amend --no-edit
$ git rev-parse HEAD
5aaef3f1452a74374d5e29e941cf928712d4c10e     # 不同了
```

提交对象的内容是公开可读的：

```bash
$ git cat-file -p HEAD
tree df55a7dce59d040dc7819c1e241082965a80ebd9
author a <a@x> 1704067200 +0000
committer a <a@x> 1704067200 +0000

m
```

### Signing a commit (optional)

```bash
$ git config --global user.signingkey 0A46826A!    # Pro Git 示例中的 GPG 密钥 ID
$ git commit -S -m "signed commit"
$ git tag -s v1.5 -m "my signed 1.5 tag"
$ git log --show-signature
```

SSH 密钥也可以签名（需要 Git 2.34 或更高版本）。

## Allowed Values

| 项目 | 取值 |
| --- | --- |
| 仓库的哈希算法 | `sha1`（默认）或 `sha256`；`git rev-parse --show-object-format` 可查看 |
| 签名方式 | GPG、SSH、S/MIME |
| GitHub 的验证状态 | Verified、Partially verified（仅警戒模式）、Unverified |
| 哈希长度 | SHA-1 为 40 个十六进制字符，SHA-256 为 64 个 |

## Gotchas

- **哈希不是安全凭据**，也不保密；有哈希不代表有权限。
- SHA-1 有已知的弱点：2017 年 SHAttered 攻击展示了实用的碰撞；Git 2.13.0 起默认使用加固的 SHA-1 实现，不受该攻击影响，同时 Git 项目已选定 SHA-256 作为后继，但目前默认仍是 SHA-1。
- **GitHub 不会替你签名**（它没有你的私钥），除非是在网页界面上做的操作，此时由 GitHub 用自己的 GPG 密钥签名。
- 迁移时：不改写历史的话，签名随提交一起保留；重写历史（rebase、`filter-repo`）会让原签名失效，因为提交内容变了。
- GitHub 一旦验证通过，会保存不可修改的验证记录，之后即使密钥被轮换或撤销，已验证的提交仍显示 Verified；迁到**新的 GitHub 实例**时，按文档“验证依据账号里登记的公钥”，推断作者需要把公钥重新登记到新账号，否则新实例上很可能显示 Unverified（这一点是推断，建议迁移试运行时检查一条已签名的提交）。
- 如果分支保护开启了 “Require signed commits”，推送未签名或验证失败的提交会被拒绝，见 [[GitHub Branch Protection]]。

## Connections

### Builds on
- [[Git Object Model]]

### Related
- [[Git History Rewriting]]
- [[Git Tag]]
- [[GitHub Branch Protection]]

## Sources

- [Pro Git — Signing Your Work](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)
- [About commit signature verification — GitHub Docs](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)
- [hash-function-transition](https://git-scm.com/docs/hash-function-transition)
- [Pro Git — Git Objects](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects)
