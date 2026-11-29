---
title: Max-SAT Approximation
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**Max-SAT**：给 CNF 公式，找一个赋值使**满足的子句数最多**（[[SAT]] 的优化版，NP-hard）。**3/4 近似**：把"随机赋值"和"LP 松弛 + 随机舍入"两个算法各跑一次，取更好的那个，期望至少满足 $\tfrac34\text{OPT}$ 个子句。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 最大可满足性 | Max-SAT | 最大化满足的子句数 |
| 随机赋值 | Random Assignment | 每个变量独立等概率真/假 |
| 随机舍入 | Randomized Rounding | 以 LP 值为概率设变量为真 |
| 期望 | Expectation | 随机算法的平均满足数 |

## 算法 1：随机赋值（1/2 近似）
每个变量独立地以 1/2 概率为真。一个含 $k$ 个 literal（变量互不相同）的子句不被满足的概率是 $2^{-k}$，所以被满足的概率是 $1-2^{-k}\ge\tfrac12$。期望满足数 $\ge\tfrac12m\ge\tfrac12\text{OPT}$。**子句越长越好**。

## 算法 2：LP 松弛 + 随机舍入（$1-\tfrac1e$ 近似）
**LP**：变量 $y_i\in[0,1]$（变量 $x_i$ 取真的"程度"）、$z_j\in[0,1]$（子句 $j$ 被满足的"程度"）：
$$\max\sum_jz_j\quad\text{s.t.}\quad z_j\le\sum_{i\in C_j^+}y_i+\sum_{i\in C_j^-}(1-y_i),\ \ 0\le y_i,z_j\le1.$$
$C_j^+$ 是子句 $j$ 中以正文字出现的变量，$C_j^-$ 是以负文字出现的。LP 最优值 $\sum z_j^*\ge\text{OPT}$（LP 是 ILP 的松弛）。

**舍入**：以概率 $y_i^*$ 令 $x_i$ 为真。含 $k$ 个 literal 的子句 $j$：被满足的概率 $\ge1-\big(1-\tfrac{z_j^*}{k}\big)^k\ge\big(1-(1-\tfrac1k)^k\big)z_j^*\ge(1-\tfrac1e)z_j^*$。
- 第一个不等号：$\prod(1-\ell_i)\le\big(\tfrac1k\sum(1-\ell_i)\big)^k$（AM-GM），且 $\sum\ell_i\ge z_j^*$（$\ell_i$ 是各 literal 为真的概率）。
- 第二个：$1-(1-z/k)^k$ 关于 $z\in[0,1]$ 是凹函数，在 $z=0$ 和 $z=1$ 处不低于连线。
- **子句越短越好**（$k=1$ 时 $1$，$k$ 大时趋于 $1-\tfrac1e\approx0.632$）。

## 取长补短：两个算法的平均 ≥ 3/4
| $k$ | 算法 1：$1-2^{-k}$ | 算法 2：$1-(1-\tfrac1k)^k$ | 平均 |
| --- | --- | --- | --- |
| 1 | 0.500 | 1.000 | **0.750** |
| 2 | 0.750 | 0.750 | **0.750** |
| 3 | 0.875 | 0.704 | 0.789 |
| 4 | 0.938 | 0.684 | 0.811 |
| $k\to\infty$ | 1 | $1-\tfrac1e\approx0.632$ | $\to0.816$ |

对每个子句，两个算法被满足的概率之平均都 $\ge\tfrac34z_j^*$（$z_j^*\le1$，所以算法 1 的 $1-2^{-k}\ge(1-2^{-k})z_j^*$）。所以
$$\mathbb E\big[\max(N_1,N_2)\big]\ \ge\ \tfrac12\mathbb E[N_1+N_2]\ \ge\ \tfrac34\sum_jz_j^*\ \ge\ \tfrac34\,\text{OPT}.$$
即 **3/4 近似**。可以用条件期望法（method of conditional probabilities）去随机化，得到确定性算法。

```mermaid
flowchart TD
    F["Max-SAT 公式"] --> A1["算法 1<br/>随机赋值"]
    F --> A2["算法 2<br/>LP 松弛 + 随机舍入"]
    A1 --> N1["N1：满足子句数"]
    A2 --> N2["N2：满足子句数"]
    N1 & N2 --> M["取 max(N1, N2)<br/>期望 ≥ 3/4 · OPT"]
```

## Gotchas
- 3/4 是比值 ≥ 的写法，见 [[Approximation Algorithm]] 的约定对照。
- **LP 的最优值 $\sum z_j^*$ 是 OPT 的上界**，分析里用它当"OPT"的替代。
- 随机算法给的是**期望**保证；取 max 后的期望仍然满足。

## Connections
- [[SAT]]、[[LP Relaxation and Rounding]]、[[Approximation Algorithm]]
- [[Integer Linear Programming]]

## Sources
- Wikipedia: [Maximum satisfiability problem](https://en.wikipedia.org/wiki/Maximum_satisfiability_problem)（1/2、$1-1/e$、3/4 近似）
- 本篇的概率分析为标准推导，用上面的逐 $k$ 数值核对
