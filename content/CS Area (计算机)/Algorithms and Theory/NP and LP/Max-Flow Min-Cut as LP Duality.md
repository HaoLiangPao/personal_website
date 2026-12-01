---
title: Max-Flow Min-Cut as LP Duality
tags:
  - CS
type: concept
source: omscs
Status: seed
draft: true
---
## Definition
**最大流**可以直接写成 LP，它的 **dual 就是最小割**。因此最大流最小割定理是 [[Weak and Strong Duality|强对偶]] 在网络上的特例：最大流的值 = 最小割的容量。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 流 | Flow | 每条边一个变量 $f_e$ |
| 容量 | Capacity | 边上限 $c_e$ |
| 割 | Cut | 把图分成含 $s$ 和含 $t$ 两部分 |
| 流守恒 | Flow Conservation | 除 $s,t$ 外，流入 = 流出 |

## Primal：最大流 LP
设网络 $G=(V,E)$，源 $s$、汇 $t$，容量 $c_e$：
$$\max\ \sum_{e\text{ 离开 }s}f_e\quad\text{s.t.}\quad 0\le f_e\le c_e,\ \ \sum_{\text{进入 }v}f_e=\sum_{\text{离开 }v}f_e\ (v\ne s,t).$$

## Dual：最小割 LP（直觉）
对偶变量：
- 每个容量约束 $f_e\le c_e$ 一个变量 $d_e\ge0$：表示"这条边被割"。
- 每个守恒等式一个自由变量 $p_v$：表示点 $v$ 在 $s$ 侧还是 $t$ 侧的"势"。

对偶 LP（取 $p_s=1$、$p_t=0$）：
$$\min\ \sum_e c_ed_e\quad\text{s.t.}\quad d_{(u,v)}\ge p_u-p_v,\ \ d\ge0.$$
若 $p_v\in\{0,1\}$，则 $d_e=1$ 当且仅当边从 $s$ 侧指向 $t$ 侧，即 **这条边被割**；目标就是被割边的容量和 = 割的容量。DPV 证明 dual 的最优值恰好是最小割。

```mermaid
flowchart LR
    P["Primal<br/>max flow"] -->|"LP 对偶"| D["Dual<br/>min cut"]
    P -->|"弱对偶"| W["任何流 ≤ 任何割"]
    P -->|"强对偶"| S["最大流 = 最小割"]
```

## 例子的直觉
$s\to a$ 容量 3，$a\to t$ 容量 2，$s\to t$ 容量 1。最大流 = 2（经过 a）+ 1（直连）= 3。割 $S=\{s,a\}$，$T=\{t\}$ 的容量是 $c(a,t)+c(s,t)=2+1=3$。最大流 = 最小割 = 3。

## Gotchas
- 对偶 LP 的最优解**可以取整数**（在整数容量下），这是最大流问题的特殊结构；一般 ILP 没有这种性质，见 [[LP Relaxation and Rounding]]。
- DPV 指出 simplex 在这个 LP 上的一步相当于在残量网络里选一条 $s$–$t$ 路径（§7.2.3）。
- 对偶的精确形式（尤其是对守恒约束的符号）细节较多，考试里通常只要求知道"最大流 LP 的 dual 是最小割"。

## Connections
- [[LP Duality]]、[[Weak and Strong Duality]]、[[Linear Programming]]
- 组合证明和算法：[[Max-Flow Min-Cut Theorem]]、[[Ford-Fulkerson Algorithm]]（图算法部分）

## Sources
- DPV, *Algorithms*, [Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf) §7.2 与 §7.4（"the dual ... to be none other than the minimum-cut"）
