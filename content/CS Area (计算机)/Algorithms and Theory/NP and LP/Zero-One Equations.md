---
title: Zero-One Equations
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - ZOE
draft: true
---
## Definition
**ZOE（零一方程组）**：给 $m\times n$ 的 0/1 矩阵 $A$，找 0/1 向量 $x=(x_1,\dots,x_n)$，使 $Ax=\mathbf 1$（全 1 向量）。没有就 NO。它是 [[Integer Linear Programming]] 的特例，[[NP-Complete]]。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 零一方程 | Zero-One Equations | $Ax=\mathbf 1$，$x\in\{0,1\}^n$ |
| 精确覆盖 | Exact Cover | 每行被恰好一个所选列覆盖，等价的集合视角 |
| 进制 | Base | 把 0/1 向量当作某进制的数 |

## 例子
$$A=\begin{pmatrix}1&0&0&0\\0&0&0&1\\0&1&1&0\\1&0&0&0\\0&1&0&0\end{pmatrix}$$
找 $x\in\{0,1\}^4$ 使每行之和 = 1。第 1、4 行都只含第 1 列 ⟹ $x_1=1$；第 5 行只含第 2 列 ⟹ $x_2=1$；第 3 行 $x_2+x_3=1$ ⟹ $x_3=0$；第 2 行只含第 4 列 ⟹ $x_4=1$。解 $x=(1,1,0,1)$。

## 在归约树里
| 归约 | 做法 |
| --- | --- |
| 3DM → ZOE | 列 = 三元组，行 = 元素。见 [[3D Matching]] |
| ZOE → ILP | 加 $0\le x_i\le 1$；每个等式拆成两个 $\le$（$\ge$ 要乘 $-1$）。见 [[Integer Linear Programming]] |
| ZOE → Subset Sum | 把每列当作**$n+1$ 进制**的数，目标是全 1 的数。见 [[Subset Sum]] |
| ZOE → Rudrata Cycle | DPV §8.3 的配对边 gadget |

### ZOE → Subset Sum 的细节
把第 $j$ 列读成 $n+1$ 进制数 $a_j$，目标 $t=\underbrace{11\cdots1}_{m\text{ 位}}$（$n+1$ 进制）。选若干列相加，每一位上最多加 $n$ 次 1，不会超过 $n<n+1$，**不会进位**；所以"和 = $t$" ⟺ 每一位恰好为 1 ⟺ $Ax=\mathbf 1$。若用二进制就会进位，出错。

## 与其他问题的关系
```mermaid
flowchart LR
    DM["3D Matching"] -->|"列 = 三元组"| ZOE["ZOE"]
    ZOE -->|"n+1 进制"| SSS["Subset Sum"]
    ZOE -->|"0≤x≤1，等式拆成两个 ≤"| ILP["ILP"]
    ZOE -->|"配对边 gadget"| RC["Rudrata Cycle"]
```

## Gotchas
- ZOE 的变量只能取 0 或 1。把它放宽到实数就是 LP，是 P 里的问题。
- 进制必须大于列数，否则会因进位出现假解。

## Connections
- [[3D Matching]]、[[Subset Sum]]、[[Integer Linear Programming]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.1 与 §8.3（ZOE → Subset Sum 的 carry 讨论）
