---
title: Carmichael Numbers
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
aliases:
  - Pseudoprimes
  - 卡迈克尔数
draft: false
---
## Definition
**Carmichael 数**是这样的合数 $N$：对**所有**与 $N$ 互质的 $z$，都有 $z^{N-1}\equiv1\pmod N$。也就是说它**没有非平凡 Fermat 证据**，Fermat 测试只有在随机抽到与 $N$ 不互质的 $z$ 时才能识破它。它们无穷多，但极其稀少。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 卡迈克尔数 | Carmichael Number | 骗过所有互质底数的合数 |
| 伪质数 | Pseudoprime | 对某个底数通过测试的合数 |
| 底数 | Base | 测试中选的 $z$ |

## Examples
- 最小的 Carmichael 数是 $561=3\cdot11\cdot17$。在 $1..560$ 中，与 561 互质的 320 个数**全部**满足 $z^{560}\equiv1$；只有 240 个不互质的数是证据。
- 10000 以内的 Carmichael 数：561, 1105, 1729, 2465, 2821, 6601, 8911。
- 对比：341 = 11·31 只是**以 2 为底**的伪质数（$2^{340}\equiv1$），换底数 3 就露馅（$3^{340}\equiv56$），所以它不是 Carmichael 数。

（以上均用 Python 3.13 暴力核对。）

| 合数类型 | 非平凡证据 | Fermat 测试 $k$ 轮 |
| --- | --- | --- |
| 普通合数 | 至少一半 | 误判 $\le 2^{-k}$ |
| Carmichael 数 | 没有 | 几乎总误判 |

```mermaid
flowchart LR
    A["合数 N"] --> B{"有非平凡证据吗"}
    B -->|有| C["至少一半 z 是证据<br/>Fermat 测试有效"]
    B -->|没有| D["Carmichael 数<br/>Fermat 测试失效"]
    D --> E["需要 Miller-Rabin"]
```

## Gotchas
- "伪质数"一般指对某个底数通过；"Carmichael"是对所有互质底数都通过。
- 课程分析 Fermat 测试时明确**忽略** Carmichael 数；但助教在 Ed 说范围内的内容都可能考，判断题可能问"Fermat 测试对所有合数误判率都 $\le 1/2$"——这是错的。

## Connections
- [[Fermat Primality Test]]、[[Fermat Little Theorem]]

## Sources
- CS6515 Ed Lessons RA2：No Non-Trivial Witnesses?、Addendum Pseudoprimes
- DPV [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.3 方框 *Carmichael numbers*
