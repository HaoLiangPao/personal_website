---
title: RSA Pitfalls
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: false
---
## Definition
课程（RA2 "RSA: Potential Pitfalls"）列出的几种教科书式 RSA 用错的情形。它们说明：数学上正确的 RSA，消息选得不好也会泄露信息，所以实际系统要做随机填充（padding）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 填充 | Padding | 加密前给消息加随机比特 |
| 中国剩余定理 | Chinese Remainder Theorem (CRT) | 由各模数下的余数还原原数 |
| 小指数 | Small Exponent | 如 $e=3$ |

## 三个陷阱
| 陷阱 | 发生条件 | 后果 | 对策 |
| --- | --- | --- | --- |
| $m$ 与 $N$ 不互质 | $\gcd(m,N)>1$ | $\gcd(m,N)$ 就是 $p$ 或 $q$，等于分解了 $N$ | 概率极小，可先检查 |
| $m$ 太小 | $m^e<N$ | $c=m^e$ 没有被取模，直接开 $e$ 次方得 $m$ | 加随机填充让 $m$ 变大 |
| 同一 $m$ 发给 $e$ 个人 | $e=3$，三个不同 $N_i$ | 用 CRT 拼出 $m^3$ 再开方 | 每次加不同随机填充 |

```mermaid
flowchart TD
    A["要发送 m"] --> B{"gcd(m, N) = 1 ?"}
    B -->|否| X1["泄露 p 或 q"]
    B -->|是| C{"m^e 大于 N 吗"}
    C -->|否| X2["c = m^e 未取模<br/>开方即得 m"]
    C -->|是| D{"同一 m 发给多人<br/>且 e 很小"}
    D -->|是| X3["CRT 攻击"]
    D -->|否| OK["安全, 前提是分解困难"]
```

## Examples
- $N=77$，$m=14$：$\gcd(14,77)=7$，Eve 只要做一次 GCD 就拿到因子 7。（注意：解密本身仍然正确，$14^{7\cdot43}\equiv14$，问题在泄密，不在解不开。）
- $e=3,\ N=77,\ m=4$：$4^3=64<77$，密文就是 64，$\sqrt[3]{64}=4$。

## Gotchas
- 用 Euler 定理证明正确性需要 $\gcd(m,N)=1$；但按 DPV 用 Fermat 分别模 $p$、$q$ 的证明，所有 $m<N$ 都能正确解密。考题问"解密是否正确"和问"是否安全"是两件事。
- CRT 在课程里不是必学内容；助教在 Ed 说可以用，但练习题按讲课里的技巧设计即可。

## Connections
- [[RSA Algorithm]]、[[Euler Theorem]]、[[Euclidean Algorithm]]

## Sources
- CS6515 Ed Lessons RA2：RSA Potential Pitfalls
- DPV [Ch. 1](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap1.pdf) §1.4.2
