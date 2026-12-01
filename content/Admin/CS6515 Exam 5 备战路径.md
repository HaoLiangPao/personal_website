---
title: CS6515 Exam 5 备战路径
tags:
  - Admin
  - OMSCS
draft: true
---

# CS6515 Exam 5 备战路径（RSA、NP + LP、Graph、累计复习框架）

> [!warning] 不发布
> 这页引用了 Ed 上的课程材料（帖子编号、OH 内容），只给自己看，保持 `draft: true`。

## 考试事实（2026-11-29 为止）

| 项 | 内容 | 出处 |
| --- | --- | --- |
| 开考 | 12 月 3 日（周四）开放，窗口到下周一早上 8:00 ET 截止 | OH 11/25；Exam 4 的规律 |
| 题型 | 没有 free-response；会出 MCQ、多选、填数字、下拉式 piece-part 题 | #813 |
| 工具 | 没有纸质草稿纸，只有数字 scratchpad；calculator「可能会给，还没定」 | #833，OH 11/25 |
| RSA 怎么考 | 考 **mechanics**。讲课视频里内嵌的 quiz 就是最好的样题；Carmichael 只需要知道它存在 | OH 11/25，1:15 和 1:21 |
| RSA 三类题 | ① 大指数取模 ② 用 Euclid / Ext-Euclid 求逆元 ③ 已知 $p,q,e$ 求 $d$（或反过来） | OH 10/21，5:16–15:00 |
| 不考 | Bloom Filters（RA3） | #817 |

## 路径总览

```mermaid
flowchart TD
    S0["0 总览<br/>10 分钟"] --> S1["1 模运算与模幂<br/>题型一"]
    S1 --> S2["2 GCD 与逆元<br/>题型二"]
    S2 --> S3["3 Fermat 与 Euler"]
    S3 --> S4["4 RSA 协议<br/>题型三"]
    S4 --> S5["5 质数测试<br/>概念判断题"]
    S5 --> S6["6 讲课 quiz 与 Ed 练习"]
    S6 --> S7["7 题库 RSA 全部 28 题"]
    S7 --> S8["8 错题回到对应笔记"]
    S8 --> S9["9 Practice Final 计时"]
```

每一阶段都是：先读笔记（只看 Definition、Examples 和 Gotchas），**再做对应的题库 subtopic**，做错了马上回到笔记。

## 阶段明细

| 阶段 | 先读（原子笔记） | 读完要能做到 | 题库 subtopic | 时间 |
| --- | --- | --- | --- | --- |
| 0 总览 | [[RSA and Modular Arithmetic Overview]] | 说出主线：RSA = 模幂 + 逆元 + Euler | — | 10 分钟 |
| 1 模运算与模幂 | [[Modular Arithmetic]] → [[Modular Exponentiation]] → [[Reducing Exponents with Fermat and Euler]] | 30 秒内判断能不能降指数；先找短循环（例如 $2^5\equiv1 \pmod{31}$） | Fermat exponent reduction (3)、fast modular exponentiation (3) | 40 分钟 |
| 2 GCD 与逆元 | [[Euclidean Algorithm]] → [[Multiplicative Inverse]] → [[Extended Euclidean Algorithm]] | 手算 Ext-Euclid，不搞错参数顺序和负数；选择题直接代选项验证 | Euclid GCD (2)、modular inverse (3)、extended Euclid (1) | 40 分钟 |
| 3 定理 | [[Fermat Little Theorem]] → [[Euler Theorem]] | 说出 FLT 和 Euler 的前提；会算 $\varphi(p)$、$\varphi(pq)$ | Fermat's little theorem (1)、Euler's theorem (1)、Euler phi (1) | 25 分钟 |
| 4 RSA | [[RSA Algorithm]] → [[RSA Pitfalls]] | $d$ 是模 $\varphi$ 求逆、解密是模 $N$；拿到题先验证 $ed\equiv1$ | RSA keygen (3)、encryption (1)、decryption (1)、keygen pitfalls (1)、correctness (1)、security (1) | 40 分钟 |
| 5 质数测试 | [[Fermat Primality Test]] → [[Carmichael Numbers]] → [[Running Time of Number-Theoretic Algorithms]] | 判断题：单侧错误、「至少一半是证据」、所有操作都是 $O(n^3)$、朴素模幂是指数时间 | Fermat primality test (3)、Carmichael numbers (1)、random primes (1) | 25 分钟 |

## 阶段 6：官方样题（最接近真题）

1. **讲课里内嵌的 quiz**（Tim 说这些是最好的样题）：
   - RA1：Basic Fact、Modular Exp. Naive / Fast、Ext. Euclid（求 $7^{-1} \bmod 360$）
   - RA2：Euler's Totient Quiz、RSA Exercise（$p=13,q=31$，求最小的 $e$、公钥和 $d$）
2. **Ed #817 RSA Practice Problems Q1–Q10**：**在纯文本编辑器里**手算，模拟考场没有纸的情况，每题限 3 分钟。答案已经核对过：4, 4, 1, 36, 11, 3, 18, 3, 103, 8。注意 Q10 的密钥本身不合法。
3. **Ed #552 Mod Math Supplement** 的 Danger zone 一节：模运算里不能做除法、开方，也不能混用不同的模数。

## 阶段 7–8：题库

- 打开 [题库](https://haoliangpao.github.io/personal_website/interactive/cs6515/question-bank.html)，topic 选 **RSA**，一共 28 题：难度 1 有 12 题、难度 2 有 10 题、难度 3 有 6 题。题型有 single、multi、num、tf。
- 先做难度 1 和 2，再做难度 3。做错的题进 mistake list，按它的 subtopic 回到上表对应阶段的笔记。
- 想完整跑一遍流程，可以用 [RSA 互动复习](https://haoliangpao.github.io/personal_website/interactive/cs6515/rsa-modular-arithmetic.html)。

## NP + LP 部分（Exam 4 已考过，复习为主）

Exam 5 没有 free-response，所以 NP 不会让你写完整归约证明，考的是**判断**：问题属于哪个类、归约方向推出什么、课程那 5 条归约的构造细节。LP 和 RSA 一样考 **mechanics**：转标准形、写对偶、判断三种结局、Max-SAT 近似比。

### 知识库对照（2026-11-29 审核）

逐个核对了 Ed 上 NP1–NP5、LP1–LP4 的 slide 目录，每个讲课主题都有对应笔记：

| 讲课 | 主题 | 笔记 |
| --- | --- | --- |
| NP1 Definitions | P、NP（search 版定义）、SAT、Coloring / MST / Knapsack 是否在 NP、NP-complete、归约 | [[Class P]]、[[Class NP]]、[[SAT]]、[[NP-Complete]]、[[Polynomial-Time Reduction]]、[[Proving NP-Completeness]]、[[Decision vs Search vs Optimization Problems]] |
| NP2 3SAT | SAT → 3SAT，5-SAT quiz，大子句 | [[3SAT]]、[[SAT to 3SAT]] |
| NP3 Graph Problems | 3SAT → IS，IS → Clique，IS → VC | [[3SAT to Independent Set]]、[[Independent Set to Vertex Cover and Clique]] |
| NP4 Knapsack | 3SAT → Subset Sum（buffer），Knapsack NP-complete | [[3SAT to Subset Sum]]、[[Knapsack NP-Completeness]]（新） |
| NP5 Halting Problem | 不可判定、自指悖论 | [[Halting Problem]]（新） |
| LP1 Linear Programming | Max-flow as LP、标准形、转换、顶点、simplex | [[Linear Programming]]、[[LP Standard Form]]、[[Simplex Algorithm]]、[[Max-Flow Min-Cut as LP Duality]] |
| LP2 Geometry | 最优在顶点、infeasible、unbounded、可行性检查 | [[Checking LP Feasibility and Unboundedness]]（新） |
| LP3 Duality | 写对偶、weak / strong duality、检查 unbounded | [[LP Duality]]、[[Weak and Strong Duality]] |
| LP4 Max-SAT Approximation | 1/2、Ek-SAT、ILP NP-hard、LP 松弛、$1-1/e$、best of 2 = 3/4 | [[Max-SAT Approximation]]、[[Integer Linear Programming]]、[[LP Relaxation and Rounding]] |

本次修正：[[3SAT to Subset Sum]] 原来写的是「填充数 1 和 2、子句位目标 4」，和课程不一致。按 NP4 slide 改成「填充数都是 1、目标 **3**」，并用脚本对 400 个随机公式核对过。

### 路径

```mermaid
flowchart TD
    N0["N0 总览"] --> N1["N1 复杂度类<br/>判断题"]
    N1 --> N2["N2 归约方向"]
    N2 --> N3["N3 五条课程归约<br/>构造细节"]
    N3 --> N4["N4 LP 标准形<br/>与三种结局"]
    N4 --> N5["N5 写对偶"]
    N5 --> N6["N6 Max-SAT 近似"]
    N6 --> N7["N7 讲课 quiz<br/>+ Exam 4 回看"]
    N7 --> N8["N8 题库 NP 42 + LP 49"]
```

| 阶段 | 先读（原子笔记） | 读完要能做到 | 题库 subtopic | 时间 |
| --- | --- | --- | --- | --- |
| N0 总览 | [[NP and LP Overview]]、[[Reduction Tree of NP-Complete Problems]] | 默写归约树和 13 个 source problem 的名字 | — | 10 分钟 |
| N1 复杂度类 | [[Class P]] → [[Class NP]] → [[NP-Hard]] → [[NP-Complete]] → [[P vs NP]] → [[Halting Problem]] | 给一个问题，判断在不在 NP、是不是 NP-hard；优化版（Max IS、优化 Knapsack）不在 NP；Halting 是 NP-hard 但不在 NP | Complexity classes (10)、NP verification (2) | 30 分钟 |
| N2 归约方向 | [[Polynomial-Time Reduction]] → [[Proving NP-Completeness]] | A → B 时：B ∈ P ⟹ A ∈ P；A NP-hard ⟹ B NP-hard；反过来都推不出。IFF 要两个方向，还要处理 NO | Reduction direction & proofs (11) | 30 分钟 |
| N3 五条归约 | [[SAT to 3SAT]] → [[3SAT to Independent Set]] → [[Independent Set to Vertex Cover and Clique]] → [[3SAT to Subset Sum]] → [[Knapsack NP-Completeness]] | 数得出规模：长度 $k$ 的子句 → $k-2$ 个子句、$k-3$ 个新变量；IS 图最多 $3m$ 个点、$g=m$；VC 预算 $b=n-g$；SSS 有 $2n+2m$ 个数、$n+m$ 位、$t=1\ldots1\,3\ldots3$ | Course reductions (3SAT→IS, IS→VC/Clique, 3SAT→SS) (19) | 50 分钟 |
| N4 LP 基础 | [[Linear Programming]] → [[LP Standard Form]] → [[Checking LP Feasibility and Unboundedness]] → [[Simplex Algorithm]] | 1 分钟内转标准形；无界还取决于目标；最优在顶点；simplex 最坏指数，但 LP ∈ P | Standard form & geometry (10)、LP algorithms & complexity (9) | 35 分钟 |
| N5 对偶 | [[LP Duality]] → [[Weak and Strong Duality]] → [[Complementary Slackness]] | 2 分钟内写出对偶并数对变量和约束个数；背 primal × dual 组合表；判断无界 = primal 可行 + dual 不可行 | Duality (20) | 40 分钟 |
| N6 Max-SAT | [[Max-SAT Approximation]] → [[Integer Linear Programming]] → [[LP Relaxation and Rounding]] | 背 4 个数：随机赋值 $1/2$（Ek-SAT 是 $1-2^{-k}$），LP 舍入 $1-1/e$，两者取好 $3/4$；短子句用 LP 好，长子句用随机好；ILP 是 NP-hard | ILP, relaxation & Max-SAT (10) | 30 分钟 |

### N7：官方样题和自己的旧答案

1. **讲课里内嵌的 quiz**（和 RSA 一样，它们是最接近的样题）：
   - NP1：SAT Example、SAT in NP、MST、Knapsack Complexity
   - NP2：5-SAT → 3-SAT
   - NP3：Max Independent Set
   - NP4：Subset-Sum in P?
   - LP1：Linear Algebra View、Converting to Standard Form
   - LP3：Quiz: Dual LP（数对偶的变量和约束个数）、Dual LP Constraints
2. **Exam 4 和 HW 里自己写过的 free-response**：不用重写，只看每题「选了哪个 source problem、归约方向、IFF 两个方向各用了哪句话」，用来做 N2、N3 的判断题。
3. NP / LP 的 Ed practice problems 和 Format Quiz 4：限时做选择题部分。

### N8：题库

题库 topic 选 **NP**（42 题）和 **LP**（49 题）。先做难度 1–2，错题回到上表对应阶段的笔记；LP 的 mechanics 题在 scratchpad 里手写，不要心算。

### NP + LP 考场清单

- [ ] 判断"在 NP"：先问是不是 search / 判定版本；优化版默认不在 NP。
- [ ] 归约方向：要证明 B 难，就从已知难的 A 归约**到** B（A → B）。
- [ ] 3SAT → SSS 的目标是 $1\ldots1\,3\ldots3$；IS 的目标是子句数 $m$。
- [ ] 写对偶前，先把 primal 变成 $\max$、$\le$、$x\ge0$。
- [ ] "dual 不可行"只能推出 primal 无界**或**不可行，要先确认 primal 可行。
- [ ] 近似比：$1/2$、$1-2^{-k}$、$1-1/e\approx0.632$、$3/4$。

## Graph 部分（GR1–GR4、MF1–MF5、DP3 最短路）

题库里 Graph 有 123 题，是最大的一块。Exam 5 没有 free-response，图论题考的是**判断**：跑一遍 DFS 写出 pre / post、给场景选 black box、说出运行时间、判断 MST / 最小割的性质。课程的 black box 清单（Ed #386）和图论指引（#385）是标准答案的依据。

### 知识库对照（2026-11-29 新建）

逐个核对了 Ed 上 GR1–GR4、MF1–MF5、DP3 的 slide 目录，每个讲课主题都有对应笔记。新目录 `Algorithms and Theory/Graph Algorithms/`，除 [[2SAT]] 外都是本次新增：

| 讲课 | 主题 | 笔记 |
| --- | --- | --- |
| GR1 SCC | 无向 / 有向 DFS、pre / post、边分类、判环、拓扑排序、DAG 结构、SCC 元图、SCC 算法与 Key Fact、BFS / Dijkstra | [[Depth-First Search]]、[[DFS Edge Classification]]、[[Topological Sort]]、[[Strongly Connected Components]]、[[Breadth-First Search]]、[[Dijkstra Algorithm]] |
| GR2 2-SAT | 简化单 literal 子句、蕴含图、SCC、剥 sink SCC 的算法与证明 | [[2SAT]]（**修正**：补上课程的"剥 sink SCC"版本） |
| GR3 MST | 树的性质、Kruskal、割性质及证明、Prim | [[Minimum Spanning Tree]]、[[Cut Property]]、[[Kruskal Algorithm]]、[[Prim Algorithm]] |
| GR4 PageRank | $k$ 步转移、平稳分布、二部 / 多 SCC / 遍历、随机冲浪者、sink 页面 | [[Markov Chain]]、[[PageRank]] |
| MF1 Ford-Fulkerson | 问题形式化、环与反平行边、残量网络、FF、$O(mC)$ | [[Max-Flow Problem]]、[[Residual Network]]、[[Ford-Fulkerson Algorithm]] |
| MF2 Max-Flow Min-Cut | 验证最大流、$st$-割、两个方向的证明 | [[Max-Flow Min-Cut Theorem]] |
| MF3 Image Segmentation | 最大化 → $L-w'$ → 最小割，建网络 | [[Image Segmentation via Min-Cut]] |
| MF4 Edmonds-Karp | BFS 增广、层不下降、每条边最多删 $n/2$ 次、$O(nm^2)$ | [[Edmonds-Karp Algorithm]] |
| MF5 Max-Flow Generalization | 带下界的可行流、$s'$ / $t'$ 归约、饱和 ⟺ 可行、最大可行流 | [[Max-Flow with Demands]] |
| DP3 Shortest Paths | Bellman-Ford DP 与负环、Floyd-Warshall DP 与负环、两者比较 | [[Bellman-Ford Algorithm]]、[[Floyd-Warshall Algorithm]]、[[Shortest Path Algorithms Comparison]] |

总览：[[Graph Algorithms Overview]]（含 black box 速查表）。

本次截图核对的课程版本：
- **FW 基例**：$D(0,s,t)=w(s,t)$（有边）否则 $\infty$，**对角线不先设 0**（和 DPV 一样，和 CLRS / Wikipedia 不同）。脚本比较过：非对角线和负环判据完全一致，只有"$D(n,s,s)$ 等于多少"不同。
- **BF**：子问题是"**最多** $i$ 条边"，$0\le i\le n-1$；负环判据 $D(n,z)<D(n-1,z)$，只能发现从 $s$ 可达的负环（DP3 slide 20）。
- **2SAT**：先删单 literal 子句；Key fact "$S$ 是 sink SCC ⟺ $\bar S$ 是 source SCC"；取 sink SCC 设为真、删掉 $S$ 和 $\bar S$、重复。
- **PageRank**：$\alpha$ 是**跟随链接**的概率，$1-\alpha$ 随机跳转；sink 页面常用随机跳转处理。
- **带下界的流**：$c'(e)=c(e)-d(e)$，$s'$ 连向每个顶点。

### 路径

```mermaid
flowchart TD
    G0["G0 总览 + black box 表"] --> G1["G1 DFS / 拓扑 / SCC<br/>31 题"]
    G1 --> G2["G2 2SAT<br/>6 题"]
    G2 --> G3["G3 最短路<br/>25 + DP 3 题"]
    G3 --> G4["G4 MST<br/>19 题"]
    G4 --> G5["G5 最大流<br/>26 题"]
    G5 --> G6["G6 Markov / PageRank<br/>9 题"]
    G6 --> G7["G7 黑盒与运行时间<br/>7 题"]
    G7 --> G8["G8 讲课 quiz"]
```

| 阶段 | 先读（原子笔记） | 读完要能做到 | 题库 subtopic（题数） | 时间 |
| --- | --- | --- | --- | --- |
| G0 总览 | [[Graph Algorithms Overview]] | 背出 12 个 black box 的输入要求和运行时间，尤其 Dijkstra $O((n+m)\log n)$、BF $O(nm)$、FW $O(n^3)$、FF $O(mC)$、EK $O(nm^2)$ | — | 15 分钟 |
| G1 遍历 | [[Depth-First Search]] → [[DFS Edge Classification]] → [[Topological Sort]] → [[Strongly Connected Components]] → [[Breadth-First Search]] | 按字母序手跑 DFS 写出 pre / post；只看区间判断边类型；post 最大的在 source SCC，post 最小的**不一定**在 sink SCC；SCC 第一趟在 $G^R$ | DFS & edge classification (20)、Topological sort & DAGs (4)、SCC (5)、BFS & connectivity (2) | 60 分钟 |
| G2 2SAT | [[2SAT]] 的「课程版本」一节 | 写出 $(a\lor b)$ 的两条边；判据是 $x,\bar x$ 同一 SCC；按 sink SCC 赋值 | 2-SAT (6) | 20 分钟 |
| G3 最短路 | [[Dijkstra Algorithm]] → [[Bellman-Ford Algorithm]] → [[Floyd-Warshall Algorithm]] → [[Shortest Path Algorithms Comparison]] | 写出 BF 和 FW 的子问题、基例、递推；说出两种负环判据和"可达"的区别；负权时 Dijkstra 的反例；加常数不行 | Shortest paths (18)、Weight transformations (7)；DP topic 下的 Bellman-Ford / Floyd-Warshall (1)、Bellman-Ford DP (1)、Floyd-Warshall (1) | 60 分钟 |
| G4 MST | [[Minimum Spanning Tree]] → [[Cut Property]] → [[Kruskal Algorithm]] → [[Prim Algorithm]] | 割性质的前提（$X$ 不跨割）；环性质要"严格"最重；边权单调变换 MST 不变 | MST (19) | 40 分钟 |
| G5 最大流 | [[Max-Flow Problem]] → [[Residual Network]] → [[Ford-Fulkerson Algorithm]] → [[Max-Flow Min-Cut Theorem]] → [[Edmonds-Karp Algorithm]] → [[Image Segmentation via Min-Cut]] → [[Max-Flow with Demands]] | 手建残量网络；割容量只算 $L\to R$；FF 的 $C$ 是最大流值；EK 轮数 $O(nm)$ 的理由；图像分割的边 $s\to i$ 是 $f_i$；带下界归约的四步 | Max flow & min cut (13)、Image segmentation (min cut) (6)、Max flow with demands (7) | 60 分钟 |
| G6 Markov / PageRank | [[Markov Chain]] → [[PageRank]] | 遍历 = 强连通 + 非周期 ⟹ 唯一 $\pi$；二部链不收敛；$\alpha$ 的方向；sink 页面的处理 | Markov chains & PageRank (9) | 25 分钟 |
| G7 综合 | 回到 [[Graph Algorithms Overview]] 的规则一节 | 能判断一个做法是否"修改了黑盒"；运行时间写最紧的界 | Black boxes & runtimes (7) | 30 分钟 |

题库合计：Graph 123 题（31 + 6 + 25 + 19 + 26 + 9 + 7），另有 DP topic 下的最短路 3 题。

### 题库的新筛选（2026-11-30）

- **Subtopic** 下拉框对应上表最后一列，按阶段做题时直接选它。
- **范围**：「只做考试范围」跳过 10 道 extra 题（超出讲课范围，比如 Carmichael 数的识别、Klee-Minty、closest pair）；「跳过解题写作规则题」再去掉 8 道考 free-response 写法的题（Exam 5 没有 free-response）；「只做讲课 quiz 同型题」是 35 道和讲课内嵌 quiz 考同一技能的题。
- 选项默认打乱顺序，答案和解释里的字母会跟着换。

### G8：讲课里内嵌的 quiz（官方样题）

- DP3：Naive Approach、All Pairs: Base Case、Case: i not on path、Recurrence: i is on path、All Pairs: Running Time
- GR1：Topological Ordering Quiz、SCC Quiz、SCC Algorithm
- GR2：SAT Problem Quiz
- MF1：Quiz: Max-Flow Example
- MF2：Quiz: Verifying Max-Flow
- MF5：Feasible Flow Example、Reduction Example
- GR3、GR4、MF3、MF4 没有内嵌 quiz。MF1 slide 18 有一份 Ford-Fulkerson 的完整 walkthrough（补充材料）。

### Graph 考场清单

- [ ] DFS 题：先确认起点和邻居顺序（通常字母序），再写 pre / post；判断边只看区间嵌套。
- [ ] "post 最小的点在 sink SCC" 是**错**的；"post 最大的点在 source SCC" 是对的。SCC black box 的元图是 sink → source，拓扑排序的 order 是 source → sink。
- [ ] 有负权就不能用 Dijkstra；BF 只发现**从 $s$ 可达**的负环，FW 看对角线发现所有负环。
- [ ] MST：割性质要求 $X$ 不跨割；环性质要求**严格**最重；所有边加常数 MST 不变，最短路会变。
- [ ] 割的容量只算 $L\to R$；FF 的 $O(mC)$ 里 $C$ 是**最大流值**；EK 是 $O(nm^2)$，单位容量时 FF 更快。
- [ ] PageRank 的 $\alpha$ 是**跟随链接**的概率。

## DC + FFT 部分（DC1–DC5）

Exam 5 没有 free-response，DC 不会让你设计算法，考的是：认得出递推式并解出来、知道哪个黑盒能用以及它的前提、FastSelect 和 Karatsuba 的关键数字。**FFT 在考试范围内**，属于 DC 模块（讲课 DC4–DC5），题库里单独列为 FFT topic。它和 RSA、LP 一样考 **mechanics**：单位根、偶奇拆分、点数和 padding、逆变换（OH 11/25；Ed #842：以讲课 quiz 为模型）。

### 知识库对照（2026-11-30 新建）

逐个核对了 Ed 上 DC1–DC5 的 slide 目录，新建目录 `Divide and Conquer/`（12 篇，`draft: true`），并重写了已发布的 [[Master Theorem]]。

| 讲课 | 主题 | 笔记 |
| --- | --- | --- |
| DC1 Fast Integer Multiplication | 复数乘法的 Gauss 技巧、朴素 4 次 vs 改进 3 次、运行时间 | [[Fast Integer Multiplication]]（新） |
| DC2 Linear-Time Median | 中位数问题、QuickSort / QuickSelect、好 pivot、随机 pivot、代表性样本、FastSelect、组大小 3 / 7 | [[QuickSelect]]、[[FastSelect]]（新） |
| DC3 Solving Recurrences | 展开、几何级数、General Recurrence $aT(n/b)+O(n)$ | [[Solving Recurrences]]（新）、[[Master Theorem]]（重写） |
| DC4 FFT Part 1 | 多项式乘法、卷积、点值表示、正负配对、偶奇拆分、复数与单位根 | [[Polynomial Multiplication]]、[[Roots of Unity]]、[[Fast Fourier Transform]]（新） |
| DC5 FFT Part 2 | FFT 伪代码与运行时间、用 FFT 做多项式乘法、矩阵视角、逆 FFT、求和引理的证明 | [[Fast Fourier Transform]]、[[Inverse FFT]]（新） |
| 黑盒名单（Ed #148） | Binary Search、Merge Sort、FastSelect、Fast Multiply | [[Divide and Conquer Black Boxes]]、[[Binary Search]]、[[Merge Sort]]（新） |

**课程版本（讲课截图 + Ed 更正，Ed 优先）**：
- FastSelect：讲课写 $T(n/5)+T(\tfrac34n)+O(n)$；**Ed #846（staff，11/27）更正为 $T(n/5)+T(7n/10)+O(n)$**，$3n/4$ 是好 pivot 的标准，$7n/10$ 比它更好。好 pivot 的计数公式和取整规则也在 #846。
- 4 个黑盒的输入、输出、常见修改按 Ed #148，全部 1-indexed；Binary Search 返回"第一个遇到的"匹配。
- FFT 下标从 0 开始（Ed #844）。
- DC3 的 General Recurrence 只讲合并代价 $O(n)$ 的情形，按 $a$ 与 $b$ 比较。
- $\omega_n=(1,\tfrac{2\pi}{n})=e^{+2\pi i/n}$，和 `numpy.fft.fft` 的符号相反。

**修正**：原来的 Master Theorem 正文是一段没有出处的第一人称英文帖子，而且有笔误（如 `O(n\log_4^3)`），已经整篇重写。

### 路径

```mermaid
flowchart TD
    D0["D0 总览与黑盒"] --> D1["D1 解递推式"]
    D1 --> D2["D2 快速乘法"]
    D2 --> D3["D3 选择问题"]
    D3 --> F1["F1 多项式与单位根"]
    F1 --> F2["F2 FFT 与逆 FFT"]
    F2 --> D7["D7 讲课 quiz"]
    D7 --> D8["D8 题库 DC 30 + FFT 14"]
```

| 阶段 | 先读（原子笔记） | 读完要能做到 | 题库 subtopic | 时间 |
| --- | --- | --- | --- | --- |
| D0 总览 | [[Divide and Conquer Overview]] → [[Divide and Conquer Black Boxes]] | 背出 4 个黑盒的输入、输出、运行时间和前提；知道 FFT、随机 QuickSelect 不是 D&C 黑盒 | Black boxes (2) | 15 分钟 |
| D1 递推式 | [[Solving Recurrences]] → [[Master Theorem]] | 30 秒内解 $aT(n/b)+O(n^d)$；两个子问题大小不同时看比例和 | Master theorem (8)、Recurrences (2)、Geometric series (1)、Growth rates (1)、Log identities (1) | 35 分钟 |
| D2 快速乘法 | [[Fast Integer Multiplication]] | 写出 $A$、$B$、$C$ 三个乘积和 $C-A-B$；$3T(n/2)+O(n)=O(n^{1.59})$ | Karatsuba (3) | 20 分钟 |
| D3 选择 | [[QuickSelect]] → [[FastSelect]] → [[Binary Search]] → [[Merge Sort]] | 说出 FastSelect 的两次递归 $T(n/5)$ 和 $T(7n/10)$；按定义数好 pivot（排名 $n-\lfloor3n/4\rfloor$ 到 $\lfloor3n/4\rfloor+1$）；组大小 3 是 $O(n\log n)$、7 是 $O(n)$；二分找最左、最右和插入位置 | FastSelect (6)、Binary search variants (3) | 40 分钟 |
| F1 多项式与单位根 | [[Polynomial Multiplication]] → [[Roots of Unity]] | 乘积 $2d$ 次要 $2d+1$ 个点，补到 2 的幂；背四个性质：正负配对、平方、求和为 0、$(\omega^j)^{-1}=\omega^{n-j}$ | representations、number of points、padding、roots of unity (2)、4th roots of unity、roots of unity sum、why roots of unity（各 1） | 30 分钟 |
| F2 FFT | [[Fast Fourier Transform]] → [[Inverse FFT]] | 手算 4 点 FFT；递归传 $\omega^2$；逆变换 = 用 $\omega^{-1}$ 做 FFT 再除以 $n$ | even/odd split、± pairing、FFT recurrence、inverse FFT（各 1）、FFT runtime (2) | 40 分钟 |

### D7：讲课里内嵌的 quiz（官方样题）

- DC1：Naive: Pseudocode、Improved: Pseudocode，以及 lesson 开头页上的一道乘法算法运行时间题（要求先写递推式再解）
- DC2：Simple Recurrence
- DC3 没有内嵌 quiz
- DC4：Quiz: PM: Example（手算卷积）、Complex roots practice
- DC5：Quiz: Inverses（单位根的逆元）、Quiz: Sum of Roots

### D8：题库

题库 topic 选 **DC** 和 **FFT**。超出范围的题（closest pair、counting inversions、$T(\sqrt n)$）已标 extra，黑盒名单这类 free-response 写法题标了 `frq-rules`，两类都不会出现在测试里。DC 实际进测试的是 24 题，FFT 14 题。FFT 手算题在 scratchpad 里写，按 $j$ 列出 $s_j$、$t_j$、$\omega^j$。

### DC + FFT 考场清单

- [ ] Master Theorem：比较 $a$ 和 $b^d$；两个子问题大小不同就不能直接套，看比例和是否 $<1$。
- [ ] FastSelect 有**两次**递归：$T(n/5)$ 找 pivot，$T(7n/10)$ 往一边走（讲课写 $3n/4$，Ed #846 更正为 $7n/10$）。
- [ ] 数好 pivot：$|A_{<p}|\le3n/4$ 且 $|A_{>p}|\le3n/4$，向下取整；等于 $p$ 的值先去掉。
- [ ] Binary Search 要求有序；无序数组先排序就是 $O(n\log n)$。黑盒返回"第一个遇到的"匹配，不一定是最左的。
- [ ] 多项式乘法：$d$ 次乘 $d$ 次需要 $2d+1$ 个点，取不小于它的 2 的幂。
- [ ] $\omega_n=e^{2\pi i/n}$；$\omega_n^{n/2}=-1$；$(\omega_n^j)^{-1}=\omega_n^{n-j}$；$n\ge2$ 时所有根之和为 0。
- [ ] 逆 FFT：用 $\omega^{-1}$ **并且**除以 $n$。

## 阶段 9：累计部分

Exam 5 是累计考试，RSA 只是其中一块。剩下的时间分给各模块，比例可以参照题库的题量：Graph 123、LP 49、NP 42、DP 30、DC 30、RSA 28、FFT 14。

| 模块 | 材料 |
| --- | --- |
| Graph | 见上面的「Graph 部分」 |
| DC | 见上面的「DC + FFT 部分」 |
| DP | 互动复习页 + 题库对应 topic |
| NP / LP | 见上面的「NP + LP 部分」 |
| FFT | 见上面的「DC + FFT 部分」；另加 Ed 的 FFT Practice Problems |
| 综合 | **Practice Cumulative Exam**（Canvas 的 Quizzes 标签，约 52 题）：计时做，做不出的先跳过 |

## 考场手算清单

- [ ] 先把底数取模，再看能不能降指数（只有 $\gcd=1$ 才能降），然后找短循环，最后才用重复平方。
- [ ] 选择题先**代入选项验证**，不要从头推。
- [ ] 求逆元前先确认 $\gcd=1$；答案写成 $0..N-1$ 里的数。
- [ ] RSA：模 $\varphi(N)$ 求 $d$，模 $N$ 加密和解密。
- [ ] 判断题里的「always」默认输入都合法（black box 的前提成立）。
- [ ] 太费时的题先跳过，最后回来做。
