---
title: LP Standard Form
tags:
  - CS
  - OMSCS
type: howto
source: omscs
Status: growing
draft: true
---
## Definition
**标准形（standard form）**：DPV 把标准形定为
$$\max\ c^\top x\quad\text{s.t.}\quad Ax\le b,\ \ x\ge0.$$
任何 [[Linear Programming|LP]] 都可以转换成标准形，转换保持最优值。很多算法（simplex、对偶）都以标准形为前提。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 标准形 | Standard Form | max、$\le$ 约束、变量非负 |
| 松弛变量 | Slack Variable | 把 $\le$ 变成等式的辅助变量 |
| 无符号限制变量 | Unrestricted / Free Variable | 可正可负的变量 |
| 拆分 | Splitting | 把自由变量写成 $x=x^+-x^-$ |

## 转换规则
| 原来 | 转成 |
| --- | --- |
| $\min c^\top x$ | $\max(-c)^\top x$（最优值取负） |
| $a^\top x\ge b$ | $(-a)^\top x\le -b$ |
| $a^\top x=b$ | $a^\top x\le b$ 且 $(-a)^\top x\le -b$ |
| $x_i\le0$ | 换元 $x_i'=-x_i\ge0$ |
| $x_i$ 无符号限制 | $x_i=x_i^+-x_i^-$，两者 $\ge0$ |
| $x<100$（严格） | **不允许** |

## 例子
把 $\min\ 2x_1-x_2$，约束 $x_1+x_2\ge3$，$x_1-x_2=1$，$x_1\ge0$，$x_2$ 无符号限制，转成标准形：
1. 换 $x_2=x_2^+-x_2^-$。
2. 目标：$\max\ -2x_1+x_2^+-x_2^-$。
3. $x_1+x_2^+-x_2^-\ge3\ \to\ -x_1-x_2^++x_2^-\le-3$。
4. $x_1-x_2^++x_2^-=1\ \to\ x_1-x_2^++x_2^-\le1$ 和 $-x_1+x_2^+-x_2^-\le-1$。
5. $x_1,x_2^+,x_2^-\ge0$。

## 为什么要转
- 对偶的构造有统一公式，见 [[LP Duality]]。
- [[Simplex Algorithm]] 的"起点在原点"这类简化依赖 $x\ge0$。

## 转换流程
```mermaid
flowchart TD
    A["任意 LP"] --> B["min → max<br/>目标取负"]
    B --> C["≥ → ≤<br/>两边乘 -1"]
    C --> D["= → 两个 ≤"]
    D --> E["x ≤ 0 → 换元<br/>x 无符号限制 → x+ - x-"]
    E --> F["标准形<br/>max c^T x, Ax ≤ b, x ≥ 0"]
```

## Gotchas
- 转换 min → max 后，最后别忘了把最优值**取负**。
- 等式改成两个不等式会增加约束数量；对偶里对应的变量是自由的（可正可负）。
- 严格不等式没办法转换，LP 里就不会出现。

## Connections
- [[Linear Programming]]、[[LP Duality]]

## Sources
- DPV, *Algorithms*, [Ch. 7](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap7.pdf) §7.1.4（Variants of linear programming，标准形）
