---
title: 3SAT to Subset Sum
tags:
  - CS
  - OMSCS
type: concept
source: omscs
Status: growing
draft: true
---
## Definition
**3SAT → Subset Sum**：把 [[3SAT]] 公式变成一组**很大的十进制数**和一个目标 $t$，使得公式可满足 ⟺ 存在子集和为 $t$。思路：**用数位编码约束**，每一位对应一个变量或一个子句，且保证不进位。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| 变量位 | Variable digit | 保证每个变量恰好选 $x$ 或 $\bar x$ 之一 |
| 子句位 | Clause digit | 记录该子句被几个真 literal 满足 |
| 填充数 | Filler / Slack number | 把子句位补到目标值 |
| 进位 | Carry | 必须避免，十进制下这里不会发生 |

## 构造
设 $n$ 个变量、$m$ 个子句，每个数有 $n+m$ 位十进制数字：前 $n$ 位是变量位，后 $m$ 位是子句位。

| 数 | 变量位 | 子句位 |
| --- | --- | --- |
| $v_i$（$x_i$ 为真） | 第 $i$ 位 = 1 | 若 $x_i$ 出现在子句 $j$，第 $j$ 位 = 1 |
| $v_i'$（$x_i$ 为假） | 第 $i$ 位 = 1 | 若 $\bar x_i$ 出现在子句 $j$，第 $j$ 位 = 1 |
| $s_j$ | 全 0 | 第 $j$ 位 = 1 |
| $s_j'$ | 全 0 | 第 $j$ 位 = 1 |

**目标 $t$**：变量位全为 1，子句位全为 **3**。共 $2n+2m$ 个数。这是课程 NP4 的版本（slide「3SAT Subset-Sum: Buffers」：$t$ 的子句位放 3，$s_j,s_j'$ 的子句位都放 1）。

## 为什么这样可行
- **变量位**：只有 $v_i,v_i'$ 在第 $i$ 位是 1，要凑出 1，必须**恰好选一个**，对应选 $x_i$ 为真或为假。
- **子句位**：选中的 $v$ 里有 $c\in\{0,1,2,3\}$ 个 literal 满足该子句，再加上填充数 $s_j,s_j'$ 的贡献 $0\sim2$。目标是 3：
  - $c\ge1$：需要填充 $3-c\in\{0,1,2\}$，用 0 个、1 个或 2 个填充数凑出 ✓。
  - $c=0$：填充最多 2 < 3，凑不出 ✗。
  所以**子句位能凑到 3 ⟺ 至少一个 literal 为真**。
- **不进位**：每一位的和最多 $3+2=5<10$，十进制下不会进位，位与位互不干扰。

## 例子
公式 $f=(x\lor y)\land(\bar x\lor y)$，$n=m=2$。数位顺序：$[x][y][C_1][C_2]$。

| 数 | 值 |
| --- | --- |
| $v_x$ | 1010 |
| $v_x'$ | 1001 |
| $v_y$ | 0111 |
| $v_y'$ | 0100 |
| $s_1$、$s_1'$ | 0010、0010 |
| $s_2$、$s_2'$ | 0001、0001 |
| **目标 $t$** | **1133** |

满足赋值 $x=T,y=T$：选 $v_x$（1010）与 $v_y$（0111），和是 1121。$C_1$ 位还差 1，选 $s_1$；$C_2$ 位还差 2，选 $s_2$ 与 $s_2'$。总和 $1121+0010+0002=$ **1133** ✓。

这个构造用脚本核对过：对 400 个随机的小 3SAT 公式，「公式可满足」与「Subset Sum 实例有解」的结果全部一致。

### 另一种等价写法
有的资料把两个填充数设为 1 和 2、子句位目标设为 4（填充可以凑出 0、1、2、3）。同样正确，但**考试按课程版本**：目标的子句位是 3，填充数都是 1。

## 复杂度
共 $2n+2m$ 个数，每个 $n+m$ 位，构造时间 $O((n+m)^2)$。**位数是多项式的**，数值是指数的——这正是 [[Pseudo-Polynomial Time]] 的 $O(nt)$ DP 在这些实例上不是多项式时间的原因。

## 数位结构
```mermaid
flowchart LR
    V["变量位 x1 ... xn<br/>目标 1：恰好选 x 或 ¬x"] --- C["子句位 C1 ... Cm<br/>目标 3：真 literal 数 + 填充 = 3"]
    C --> OK["每位互不进位<br/>最大和 3 + 2 = 5 < 10"]
```

## Gotchas
- 课程版本：子句位目标 **3**，两个填充数都是 1。填充最多补 2，所以至少要有 1 个真 literal。如果把目标改成 4 而填充数仍是 1 和 1，就要求至少 2 个真 literal，归约就错了；用 1 和 2 当填充时目标才是 4。
- 子句至多 3 个 literal 保证子句位最大和是 $3+2=5<10$，十进制下不进位。「不进位」是 IFF 证明里必须写出来的一句。
- 变量位目标是 1，不能大于 1。
- 子句里 literal 个数不足 3 个也可以，此时 $c$ 的上界更小，仍然满足 $c\ge1$ 才能凑到 3。
- DPV 教材里没有这条直接归约，而是走 3SAT → 3DM → ZOE → Subset Sum；这条是课程 lecture 里的直接版本。

## Connections
- [[Subset Sum]]、[[3SAT]]、[[Zero-One Equations]]

## Sources
- DPV, *Algorithms*, [Ch. 8](https://people.eecs.berkeley.edu/~vazirani/algorithms/chap8.pdf) §8.3（ZOE → Subset Sum 路径）
- 课程复习页：[[CS6515 Graduate Algorithms]]（3SAT → Subset Sum，十进制数位版本）
- CS6515 讲课 NP4: Knapsack，slide 5–12（3SAT Subset-Sum: Input / Variables / Clauses / Buffers / Correctness）
