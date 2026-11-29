---
title: Horn-SAT
tags:
  - CS
type: concept
source: omscs
Status: seed
draft: true
---
## Definition
**Horn 子句**：**至多一个正 literal** 的子句，如 $(\bar a\lor\bar b\lor c)$，可读作蕴含 $(a\land b)\to c$。**Horn-SAT** 判定一个 Horn 公式是否可满足，**线性时间**可解，是 [[SAT]] 里另一个易解的子类（另一个是 [[2SAT]]）。

## Key Terms
| 中文 | English | 含义 |
| --- | --- | --- |
| Horn 子句 | Horn Clause | 至多一个正 literal |
| 头 | Head | 子句里唯一的正 literal |
| 体 | Body | 子句里的负 literal |
| 单位传播 | Unit Propagation | 由单 literal 子句强制赋值并化简 |
| 最小模型 | Minimal Model | 真变量集合最小的满足赋值 |

## 算法
1. **默认全部为假**。
2. 若有**单位子句**（只有一个 literal，且是正的，如 $(c)$），必须把它设为真，然后化简：含 $c$ 的子句已满足，删掉；含 $\bar c$ 的子句去掉 $\bar c$。结果仍是 Horn 公式。重复。
3. 若出现**空子句**，不可满足。
4. 若所有剩余子句都含负 literal，把剩下的变量全设为假即可满足。

例：$(c)\land(\bar c\lor d)\land(\bar d\lor\bar e)$。传播 $c=T$ ⟹ $(d)$ ⟹ $d=T$ ⟹ $(\bar e)$ 剩下 ⟹ 其余全假，$e=F$。赋值 $c=d=T,e=F$。

```mermaid
flowchart LR
    U["单位子句 (c)"] -->|"c = 真"| P["(¬c ∨ d) 变成 (d)"]
    P -->|"d = 真"| Q["(¬d ∨ ¬e) 变成 (¬e)"]
    Q --> R["剩下的全设假<br/>e = 假"]
```

## 为什么容易
Horn 公式里每个变量只会被"强制为真"，不会有"二选一"的选择。每一步传播都是**被逼的**，没有分支，所以不需要回溯。这与 [[3SAT]] 里的 $(a\lor b\lor c)$ 要在三个里选一个形成对比。

## Gotchas
- 至多**一个正** literal，不是"至多一个 literal"。
- 这个算法给出的是**最小模型**：真变量最少。

## Connections
- [[SAT]]、[[2SAT]]、[[2SAT vs 3SAT]]

## Sources
- Wikipedia: [Horn-satisfiability](https://en.wikipedia.org/wiki/Horn-satisfiability)
