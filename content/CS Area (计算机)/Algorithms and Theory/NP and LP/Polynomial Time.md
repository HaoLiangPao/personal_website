---
title: Polynomial Time
tags:
  - CS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
一个算法是**多项式时间（polynomial time）**的，如果存在常数 $k$，使得对任何长度为 $n$ 的输入，它的运行步数是 $O(n^k)$。这里的 $n$ 是输入的**编码长度（比特数）**，不是输入里某个数的大小。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 输入规模 | Input Size | 把输入写下来所需的比特数 |
| 多项式时间 | Polynomial Time | $O(n^k)$，$k$ 为常数 |
| 指数时间 | Exponential Time | 形如 $2^{n}$，$n$ 在指数上 |
| 高效 | Efficient | 理论里通常指多项式时间 |

## 为什么用"多项式"当作"高效"
1. **对组合封闭**：多项式时间算法调用多项式时间子程序多项式次，结果仍是多项式。这正是[[Polynomial-Time Reduction|归约]]能工作的原因。
2. **与具体计算模型无关**：图灵机、RAM 之间的转换只带来多项式开销。
3. **增长速度的分水岭**：下表对比几个规模下的步数。多项式增长在 $n=100$ 时仍是可算的数量级，指数增长已经是天文数字。

| $n$ | $n^2$ | $n^3$ | $2^n$ |
| --- | --- | --- | --- |
| 10 | 100 | 1,000 | 1,024 |
| 50 | 2,500 | 125,000 | $\approx 1.1\times10^{15}$ |
| 100 | 10,000 | 1,000,000 | $\approx 1.3\times10^{30}$ |

## 多项式的封闭性
```mermaid
flowchart LR
    A["算法 A<br/>O(n^2)"] -->|"调用 B 共 O(n) 次"| B["子程序 B<br/>O(n^3)"]
    B --> T["总时间 O(n^2 · n^3) = O(n^5)<br/>仍是多项式"]
```

## Gotchas
- **数的大小 ≠ 输入长度**。整数 $t$ 写成二进制只要 $\log_2 t$ 位，所以一个 $O(t)$ 的算法对输入长度来说是指数的。这就是 [[Pseudo-Polynomial Time]]（伪多项式）：Subset Sum 的 $O(nt)$ 动态规划不是多项式时间。
- 判断一个数是不是质数的朴素算法（试除到 $\sqrt{N}$）是 $O(\sqrt N)$，对 $\log N$ 位的输入也是指数。
- $n^{100}$ 严格说是多项式，但没人能跑。"多项式 = 高效"是理论上的约定，不是工程保证。

## Connections
- [[Class P]]
- [[Pseudo-Polynomial Time]]
- [[Running Time of Number-Theoretic Algorithms]]：按比特数衡量大整数运算

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1–8.2（多项式时间与 "efficient"）
