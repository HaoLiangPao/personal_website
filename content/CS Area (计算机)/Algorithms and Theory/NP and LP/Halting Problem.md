---
title: Halting Problem
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Undecidability
  - 停机问题
draft: true
---
## Definition
**停机问题（Halting Problem）**：给一个程序 $P$ 和它的输入 $I$，判断 $P(I)$ 最终会停下来，还是永远运行下去。Turing（1936）证明：**不存在**任何算法能对所有 $(P,I)$ 给出正确答案。这样的问题叫**不可判定（undecidable）**。不可判定比 NP-complete 更"难"：NP-complete 问题只是不知道有没有多项式算法，指数时间总能解；停机问题根本没有算法。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 停机问题 | Halting Problem | 判断程序在给定输入上会不会停 |
| 不可判定 | Undecidable | 不存在对所有输入都正确且会停的算法 |
| 对角线论证 | Diagonalization | 让程序拿自己当输入，推出矛盾 |
| 反证法 | Proof by Contradiction | 假设算法存在，推出矛盾 |

## 证明：自指造成矛盾
假设存在算法 `Halts(P, I)`（下面是伪代码，`Halts` 本身不存在，无法运行）：$P(I)$ 会停就返回 true，否则返回 false，而且它自己总会停。用它构造一个程序：

```python
def Paradox(J):
    if Halts(J, J):      # J 拿自己当输入会停？
        while True:      # 那我就永远不停
            pass
    else:
        return           # J(J) 不停，那我就停
```

问：`Paradox(Paradox)` 停不停？

| 假设 | `Halts(Paradox, Paradox)` 返回 | `Paradox(Paradox)` 实际 | 结果 |
| --- | --- | --- | --- |
| 它会停 | true | 进入死循环，不停 | 矛盾 |
| 它不停 | false | 直接 return，停了 | 矛盾 |

两种情况都矛盾，所以 `Halts` 不可能存在。课程里这两个程序叫 Terminator 和 Harmful，结构相同。

```mermaid
flowchart TD
    A["假设 Halts(P, I) 存在"] --> B["构造 Paradox(J)：<br/>Halts(J, J) 为真就死循环，否则停"]
    B --> C{"Paradox(Paradox) 停吗？"}
    C -->|"停"| D["Halts 返回 true → 死循环 → 不停"]
    C -->|"不停"| E["Halts 返回 false → return → 停"]
    D --> F["矛盾：Halts 不存在"]
    E --> F
```

## 在复杂度图里的位置
- **NP-hard**：[[SAT]] 可以归约到停机问题。给一个公式 $f$，构造程序"逐个枚举全部 $2^n$ 个赋值，找到满足的就停，全部失败就死循环"。$f$ 可满足 ⟺ 这个程序会停。构造是多项式时间的（只是写出程序，不运行它），所以停机问题至少和 SAT 一样难。
- **不在 NP**：NP 里的问题都能在指数时间内解（枚举所有多项式长的证书），停机问题连算法都没有。
- 所以停机问题是"NP-hard 但不是 NP-complete"的例子（Ed #662 的复杂度图也这样画）。

## Gotchas
- **"对某个具体程序能判断"不矛盾**。很多程序一眼能看出会停；不可判定说的是没有**一个**算法能对**所有**程序都判断对。
- 归约方向：证明停机问题 NP-hard，是把 **SAT 归约到停机**（SAT → Halting），不是反过来。
- "跑一会儿看停不停"不是算法：没停的时候，你无法区分"还没跑完"和"永远不停"。
- 课程只要求理解证明思路和它在复杂度图中的位置，不考可计算性理论的形式化（图灵机定义等）。

## Connections
- [[NP-Hard]]：停机问题是 NP-hard 但不在 NP 的标准例子
- [[Class NP]]、[[P vs NP]]、[[Polynomial-Time Reduction]]
- 进一步（考后）：Rice 定理、可计算性理论

## Sources
- CS6515 讲课 NP5: Halting Problem（slide：Undecidability、HP: Undecidable、HP: Paradox）；Ed #662（复杂度图）
- A. M. Turing, [On Computable Numbers, with an Application to the Entscheidungsproblem](https://doi.org/10.1112/plms/s2-42.1.230), *Proc. London Math. Soc.*, 1936（原始证明）
- Wikipedia: [Halting problem](https://en.wikipedia.org/wiki/Halting_problem)
