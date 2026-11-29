---
title: Decision vs Search vs Optimization Problems
tags:
  - CS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
同一个问题有三种问法：**判定（decision）**——答案是 YES/NO；**搜索（search）**——要给出一个解，没有就说 NO；**优化（optimization）**——要最好的解。P、NP 的正式定义建立在判定问题上，而 DPV 教材和课程的归约证明常用搜索版本。三种问法的难度在多项式时间内是互相等价的。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 判定问题 | Decision Problem | 输出 YES/NO |
| 搜索问题 | Search Problem | 输出一个解，或报告无解 |
| 优化问题 | Optimization Problem | 在所有解里求最大/最小目标值 |
| 实例 | Instance | 问题的一个具体输入 |
| 证书 | Certificate / Witness | 能让人快速验证 YES 的那个解 |

## 以 Independent Set 为例
| 版本 | 输入 | 输出 |
| --- | --- | --- |
| 判定 | 图 $G$，整数 $g$ | 是否存在大小 $\ge g$ 的独立集（YES/NO） |
| 搜索 | 图 $G$，整数 $g$ | 一个大小 $\ge g$ 的独立集，或 NO |
| 优化 | 图 $G$ | 最大的独立集 |

## 三种版本怎么互相转换
```mermaid
flowchart TD
    O["优化版本<br/>求最大独立集"] -->|"对 g 二分<br/>O(log n) 次判定"| D["判定版本"]
    D -->|"逐个变量/顶点试探<br/>多项式次判定"| S["搜索版本"]
    S -->|"直接看有没有解"| D
    S -->|"解的目标值"| O
```

- **优化 → 判定**：加一个阈值 $g$，问"能不能达到 $g$"。反过来，若判定版本很快，对 $g\in[0,n]$ 二分就能得到最优值，只需 $O(\log n)$ 次调用。
- **判定 → 搜索**（self-reducibility）：以 [[SAT]] 为例。先问整个公式是否可满足；若可以，令 $x_1=\text{true}$，代入化简后再问一次：仍可满足就保留，否则 $x_1=\text{false}$。逐个变量做下去，共 $n+1$ 次判定调用就能构造出一个满足赋值。
- 所以：判定版本在多项式时间内可解 ⟺ 搜索版本也可以。研究难度时可以只看判定版本。

## Gotchas
- 教材（DPV）把 NP 定义成**搜索问题**的类，并强调搜索问题要允许回答 "no solution"；传统教科书把 NP 定义成**判定问题**的类。两种说法等价，见 [[Class NP]]。
- 说"某优化问题是 NP-hard"和"某判定问题是 NP-complete"是常见的略写：优化版本通常不在 NP 里（它不是 YES/NO 问题），所以只能称 NP-hard，见 [[NP-Hard]]。
- 课程里的归约题要写的是**搜索版本**：除了实例映射 $f$，还要写把解映射回去的 $h$，见 [[Polynomial-Time Reduction]]。

## Connections
- [[Class P]]、[[Class NP]]
- [[Polynomial-Time Reduction]]

## Sources
- DPV, *Algorithms*, [Ch. 8 NP-complete Problems](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf)，§8.1 与 §8.2 对搜索问题与 NP 的定义
