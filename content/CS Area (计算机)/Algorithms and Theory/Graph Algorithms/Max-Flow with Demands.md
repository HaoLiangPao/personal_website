---
title: Max-Flow with Demands
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**带下界的最大流（Max-Flow with Demands）**：每条边除了容量 $c(e)$，还有一个**需求（下界）** $d(e)$，要求 $d(e)\le f(e)\le c(e)$。满足所有约束（加流守恒）的流叫**可行流（feasible flow）**。课程 MF5 的做法：把"是否存在可行流"**归约**成一个普通最大流问题，看新网络的最大流能否**饱和**所有从 $s'$ 出发的边。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 需求 / 下界 | Demand $d(e)$ | 这条边至少要有的流量，$0\le d(e)\le c(e)$ |
| 可行流 | Feasible Flow | 满足 $d\le f\le c$ 和守恒的流 |
| 饱和流 | Saturating Flow | 新网络里流值 $=D=\sum_e d(e)$ 的流 |
| 入需求 / 出需求 | $d^{\text{in}}(v)$ / $d^{\text{out}}(v)$ | 进入 / 离开 $v$ 的边的需求之和 |

## 归约（课程 MF5 slide 3–7，截图核对过前两步）
给定 $G$、$c$、$d$、$s$、$t$，构造 $G'$、$c'$：
1. **原边**：每条 $e\in E$ 放进 $G'$，容量 $c'(e)=c(e)-d(e)$（先把下界那部分"预付"掉）。
2. **新点**：加超级源 $s'$ 和超级汇 $t'$。
3. **新边**：对每个 $v\in V$，加 $s'\to v$，容量 $d^{\text{in}}(v)$；加 $v\to t'$，容量 $d^{\text{out}}(v)$。
4. **再加一条边**：$t\to s$，容量 $\infty$（让原来的 $s\to t$ 流可以循环回来，使 $s,t$ 也守恒）。

令 $D=\sum_{e\in E}d(e)$。**引理**：$G$ 有可行流 ⟺ $G'$ 有饱和流（最大流 $=D$）。
- ⟸：$f(e)=g(e)+d(e)$。容量：$d\le f\le c$。守恒：在 $G'$ 里 $v$ 的守恒式，$s'$ 那条边补上了 $d^{\text{in}}(v)$，$t'$ 那条边补上了 $d^{\text{out}}(v)$，消掉后正好是 $f$ 在 $v$ 的守恒。
- ⟹：反过来令 $g(e)=f(e)-d(e)$，$s'$、$t'$ 的边全部填满，$t\to s$ 上放 $\text{size}(f)$。

```mermaid
flowchart LR
    sp(("s'")) -->|"d_in(v)"| v["v"]
    v -->|"d_out(v)"| tp(("t'"))
    u["u"] -->|"c(e) - d(e)"| v
    t["t"] -->|"∞"| s["s"]
```

## 找最大的可行流（slide 14）
先用上面的方法得到一个可行流 $f$，再在 $G$ 的**带下界残量网络**上从 $s$ 到 $t$ 继续增广：正向边容量 $c(e)-f(e)$，反向边容量 $f(e)-d(e)$（只能退到下界为止）。

## 例子（脚本跑过）
边上标 $(d,c)$：$s\to a\,(1,4)$，$s\to b\,(0,3)$，$a\to b\,(2,3)$，$a\to t\,(0,2)$，$b\to t\,(1,4)$。
- $D=1+2+1=4$。$G'$ 上 $s'\to t'$ 的最大流 = 4 = $D$，饱和，所以有可行流。
- 脚本得到的可行流：$f(sa)=2,\ f(sb)=0,\ f(ab)=2,\ f(at)=0,\ f(bt)=2$，流值 2。检查 $a$：进 2 出 2；$b$：进 2 出 2；每条边都在 $[d,c]$ 里。
- 暴力枚举所有整数流，最大可行流值是 6（$sa=4,\ ab=2,\ at=2,\ sb=2,\ bt=4$）。从流值 2 的可行流出发，在带下界的残量网络上增广可以到 6。

## Gotchas
- $s'\to v$ 的容量是**进入** $v$ 的需求和，$v\to t'$ 是**离开** $v$ 的需求和，方向别反。理由：$f$ 进入 $v$ 时已经"预付"了 $d^{\text{in}}(v)$，要由 $s'$ 补进来。
- 必须加 $t\to s$ 的 $\infty$ 边；没有它，$s$ 和 $t$ 的需求无法平衡，可能误判为不可行。
- 判据是 $G'$ 的最大流**等于** $D$，不是"大于 0"。
- 规模：$G'$ 有 $n+2$ 个点、$m+2n+1$ 条边；跑一次 EK 是 $O(n(n+m)^2)$。
- 和 [[Linear Programming]] 的联系：带下界的流仍是 LP，加的只是 $f_e\ge d_e$ 这类约束。

## Connections
- [[Max-Flow Problem]]、[[Residual Network]]、[[Ford-Fulkerson Algorithm]]、[[Edmonds-Karp Algorithm]]
- 归约的思路和 NP 部分一样是"把新问题变成已会解的问题"：[[Polynomial-Time Reduction]]
- 总览：[[Graph Algorithms Overview]]

## Sources
- CS6515 讲课 MF5（slide 1–15：Max-Flow with Demands、Feasible Flow Example、Reduction Overview、Reduction: Vertices、Original Edges、New Edges、One More Edge、Saturating Flows、Saturating ⇔ Feasible、f is Valid、f Constraints、Max Feasible Flow、Reduction Example）；slide 6 "New Edges" 截图核对了 $c'(e)=c(e)-d(e)$ 和 $s'$ 连向每个顶点
- Kleinberg & Tardos, *Algorithm Design*, §7.7 Circulations with Demands and Lower Bounds
- 例子用脚本 `~/.cache/cs6515-graph/verify.py` 第 G 部分跑过
