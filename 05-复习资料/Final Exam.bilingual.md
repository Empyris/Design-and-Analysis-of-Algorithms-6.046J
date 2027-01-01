# Final Exam（期末考试）· 6.046J/18.410J Design and Analysis of Algorithms

> **来源注**：MIT 6.046J/18.410J *Design and Analysis of Algorithms*，Spring 2015，**Final Exam**，考试日期 May 20, 2015；授课教师 Profs. Erik Demaine, Srini Devadas, and Nancy Lynch。原件 19 页（第 17、18 页为 SCRATCH PAPER 草稿纸，第 19 页为 MIT OpenCourseWare 版权页）。原件每页页眉重复 `6.046J/18.410J Final Exam`、`Name` 与页码，以下不再重复，仅标注页号。
>
> **原件缺陷记录（不替原文圆场）**：① Problem 1 (j) 的时间界印作 $O(\text{diam}^2 d)$，其中多出来的 $d$ 无定义（$\Delta$ 与 $d$ 在原文中另有含义），标准结论应为 $O(\text{diam}^2)$ 时间、$O(E + \text{diam}\cdot n)$ 消息；② Problem 1 (l) 前两句写 “Alice, Bob, and Charlie”，末句突然变成 “Charles”，同一人两个名字；③ Problem 2 的标题 “Überstructure” 在 PDF 中提取为 `U¨berstructure`（元音变音的编码问题），实际就是 Überstructure。

---

<!-- ===== p1 ===== -->

## 封面与考试须知

**Design and Analysis of Algorithms（算法设计与分析）**　Massachusetts Institute of Technology　6.046J/18.410J
Profs. Erik Demaine, Srini Devadas, and Nancy Lynch　May 20, 2015

### Final Exam

- 在监考人员指示之前**不要打开**本册；先通读全部说明。
- 本次考试共 **9 道题**，含若干小问；**180 分钟**，满分 **180 分**。
- 本册共 **18 页**（含本页）。
- **闭卷**；可用**三张**双面 letter 纸（8.5 英寸 × 11 英寸）或 A4 的 crib sheet。不允许 calculators 或 programmable devices；手机必须收起。
- 不要浪费时间现场推导课上学过的事实，直接引用课堂结论。
- 要求 “give an algorithm” 时，用英文或 pseudocode 描述，并对 correctness 与 running time 给出简短论证。除非有助于说明，不需要画图或举例。
- 不要在单道题上花过多时间；分值约等于建议分钟数。
- 写出过程，会给 partial credit；评分同时看正确性与表达清晰度。书写工整。
- Good luck！

### 计分表

| Q | Title | Points | Parts | Grade | Q | Title | Points | Parts | Grade |
|---|---|---|---|---|---|---|---|---|---|
| 1 | True or False | 56 | 14 | | 6 | Be the Computer（当一回计算机） | 14 | 3 | |
| 2 | Überstructure（超结构） | 10 | 1 | | 7 | Startups are Hard（创业不易） | 20 | 3 | |
| 3 | Meancorp | 15 | 2 | | 8 | Load Balancing（负载均衡） | 15 | 2 | |
| 4 | Forgetful Forrest（健忘的 Forrest） | 15 | 3 | | 9 | Distributed Coloring（分布式着色） | 20 | 3 | |
| 5 | Piano Recital（钢琴独奏会） | 15 | 3 | | | **Total** | **180** | | |

Name（姓名）：_______________

---

<!-- ===== p2 ===== -->

## Problem 1. True or False　[56 points]（14 parts）

**要求**：对下列陈述圈出 T 或 F，并简要解释理由。

### (a)　[4 points]

设算法 $A$ 有两个步骤，两步都成功时 $A$ 才成功。若这两步成功的概率分别是 $p_1$ 与 $p_2$，那么 $A$ 成功的概率是 $p_1 p_2$。

### (b)　[4 points]

如果 divide-and-conquer convex hull algorithm（分治凸包算法，Lecture 2）用 $\Theta(n^2)$ 的策略来找出 maximum tangent（上切线）与 minimum tangent（下切线），那么整个算法将运行在 $\Theta(n^2 \log n)$ 时间内。

### (c)　[4 points]

为了让 “paranoid” quicksort（偏执版快排，Lecture 3）获得期望 $\Theta(n \log n)$ 的运行时间，我们要求递归的 divide step（划分步骤）把数组切成两个子数组，**每个子数组的大小至少是原数组的 $\frac{1}{4}$**。

### (d)　[4 points]

含 $n$ 个元素的 binary min-heap（二叉最小堆）支持 $O(\log n)$ amortized（摊还）时间的 INSERT，以及 $0$ 摊还时间的 DELETE-MIN。

---

<!-- ===== p3 ===== -->

### (e)　[4 points]

hash family（哈希族）$H = \{h_1, h_2\}$ 是 **universal（全域的）**，其中 $h_1, h_2 : \{1, 2, 3\} \to \{0, 1\}$ 由下表定义：

| | 1 | 2 | 3 |
|---|---|---|---|
| $h_1$ | 0 | 1 | 0 |
| $h_2$ | 1 | 0 | 1 |

（例如 $h_1(3) = 0$。）

### (f)　[4 points]

回想那个 $O(n^3 \lg n)$ 的矩阵乘法式最短路径算法 —— 我们把矩阵乘法算子对 $(*, +)$ 换成了 $(+, \min)$。如果我们改为把算子对换成 $(+, *)$，那么算出来的就是每一对顶点之间**所有路径权重之积**。

### (g)　[4 points]

把加权无向图 $G$ 的所有边权取负（negating），再求 minimum spanning tree，得到的就是原图 $G$ 的 **maximum-weight spanning tree（最大权生成树）**。

### (h)　[4 points]

在边权互不相同的图中，**第二小**权重的 spanning tree（生成树）是唯一的。

---

<!-- ===== p4 ===== -->

### (i)　[4 points]

在 Floyd–Warshall 算法的递归式

```math
d_{uv}^{(k)} = \min\left\{d_{uv}^{(k-1)},\ d_{uk}^{(k-1)} + d_{kv}^{(k-1)}\right\}
```

中，$d_{uv}^{(k)}$ 表示从顶点 $u$ 到顶点 $v$、**至多含 $k$ 条边**的最短路径长度。

### (j)　[4 points]

考虑一个基于任意无向图 $G = (V, E)$ 的进程网络，其中有一个 distinguished vertex（特意指定的顶点）$v_0 \in V$。每个顶点 $v \in V$ 上的进程初始持有一个正整数 $x_v$。目标是让 $v_0$ 上的进程算出最大值 $\max_{v \in V} x_v$。存在一个 asynchronous distributed algorithm（异步分布式算法），用 $O(\text{diam}^2)$ 时间与 $O(E + \text{diam} \cdot n)$ 消息解决该问题。

> **原件笔误**：原文此处写作 $O(\text{diam}^2 d)$，多出的 $d$ 无定义，应为 $\text{diam}^2$。

### (k)　[4 points]

假设某 file server（文件服务器）在保存文件内容之外还保存每个文件的 hash。当你从服务器下载文件时，也下载该 hash 并确认它与文件匹配。只要 hash function 具有 collision resistance（抗碰撞性），这个系统就能**安全地验证**下载的文件没有被对手修改过。

---

<!-- ===== p5 ===== -->

### (l)　[4 points]

假设 Alice、Bob、Charlie 各自秘密生成 $a$、$b$、$c$，并分别公开 $g^a \bmod p$、$g^b \bmod p$、$g^c \bmod p$，其中 $p$ 是素数。那么 Alice、Bob、Charlie 三人可以各自算出 $g^{abc} \bmod p$，作为只有他们三人知道的 shared secret（共享密钥）。

> **原件笔误**：原文前两句用 “Charlie”，末句写成 “Charles”，同一人两个名字。

### (m)　[4 points]

最好的 cache-oblivious algorithm（缓存无关算法）所用的 memory transfers（内存传输次数），**总是至少**等于同一问题最好的 external-memory algorithm（外存算法）所用的传输次数。

### (n)　[4 points]

如果某问题存在一个 time-optimal（时间最优）的 divide-and-conquer algorithm，那么该算法在 cache-oblivious model 中关于 memory transfers 也一定是最优的。

---

<!-- ===== p6 ===== -->

## Problem 2. Überstructure（超结构）　[10 points]（1 part）

设计一个数据结构，维护 $n$ 个元素构成的 dynamic set（动态集合）$S$，满足下列操作与时间界：

| 操作 | 效果 | 时间界 |
|---|---|---|
| 1. INSERT(x, S) | 把 $x$ 插入 $S$ | $O(\log n)$ expected amortized |
| 2. DELETE(x, S) | 从 $S$ 删除 $x$ | $O(\log n)$ expected amortized |
| 3. SUCCESSOR(x, S) | 找出 $S$ 中大于 $x$ 的最小元素 | $O(\log n)$ worst-case |
| 4. FIND-MIN(S) | 返回 $S$ 中最小元素 | $O(1)$ worst-case |
| 5. SEARCH(x, S) | 若元素 $x$ 在 $S$ 中则返回 TRUE | $O(1)$ expected |

**要求**：描述这些操作在你的数据结构上如何实现，并论证其运行时间。

---

<!-- ===== p7 ===== -->

## Problem 3. Meancorp　[15 points]（2 parts）

你负责 Meancorp 的工资数据库，它把全部员工工资存在一棵按工资排序的 **2-3 tree** 中。Meancorp 要定期向 Department of Fairness（公平部）提交关于公司低收入员工工资的报告。现在要求你实现一个新的数据库操作 AVERAGE(x)：返回所有工资**不超过 $x$** 的员工的平均工资。

### (a)　[10 points]

每个节点上需要额外存什么信息？描述如何用这些额外信息在 $O(\lg n)$ 时间内回答一次 AVERAGE(x) 查询。

### (b)　[5 points]

描述如何修改 INSERT 来维护这些信息，并简要论证 INSERT 的最坏情况运行时间仍是 $O(\lg n)$。

---

<!-- ===== p8 ===== -->

## Problem 4. Forgetful Forrest（健忘的 Forrest）　[15 points]（3 parts）

Forrest Gump 教授非常健忘，所以给他自己的约会都用自动日历提醒。对每一个事件的每一次提醒，他都有 50% 的概率真正记住该事件（由一次独立的 coin flip（抛硬币）决定）。

### (a)　[5 points]

假设对 $n$ 个事件中的每一个，我们都给 Forrest 发 $k$ 次提醒。Forrest 会记住的约会数目的**期望值**是多少？用 $k$ 与 $n$ 表示你的答案。

### (b)　[5 points]

假设只对**一个**事件给 Forrest 发 $k$ 次提醒。$k$ 应当如何相对于 $n$ 取值，才能让 Forrest 以 high probability（高概率，即 $1 - 1/n^{\alpha}$）记住该事件？

### (c)　[5 points]

假设对 $n$ 个事件中的每一个都发 $k$ 次提醒。$k$ 应当如何相对于 $n$ 取值，才能让 Forrest 以 high probability（即 $1 - 1/n^{\alpha}$）**记住全部**事件？

---

<!-- ===== p9 ===== -->

## Problem 5. Piano Recital（钢琴独奏会）　[15 points]（3 parts）

Chopin 教授马上要开钢琴独奏会，为了准备，他想尽可能多学曲子。一共有 $m$ 首曲子可学，第 $i$ 首需要 $p_i$ 小时学会。Chopin 教授总共只有 $T$ 小时可以自学（超过就会无聊）。此外他还有 $n$ 位钢琴老师，第 $j$ 位老师愿意教学至多 $t_j$ 小时。老师们都很严格：每位老师**只教一首曲子**，并且只有在**没有别的老师**教这首曲子的情况下才肯教。

因此，要学会第 $i$ 首曲子，Chopin 教授可以：(1) 完全自学，从他的 $T$ 小时自学预算中花掉 $p_i$；或者 (2) 选择一位专属老师 $j$（该老师不再用于任何其他曲子），一起学 $\min\{p_i, t_j\}$ 小时；如果还有剩余时间（即 $p_i \gt t_j$），就用 $p_i - t_j$ 小时的自学预算补完剩下的部分。（只学一首曲子的一部分是没用的。）

### (a)　[6 points]

假设 Chopin 教授决定**恰好学 $k$ 首**曲子。证明：他只需考虑 $p_i$ 最小的 $k$ 个与 $t_j$ 最大的 $k$ 个。

---

<!-- ===== p10 ===== -->

### (b)　[5 points]

在 (a) 的结论下，给出一个高效的 greedy algorithm，判定 Chopin 教授能否恰好学会 $k$ 首曲子。论证其 correctness。

### (c)　[4 points]

把 (b) 当作 black box，给出一个高效算法求 Chopin 教授最多能学多少首曲子。分析其运行时间。

---

<!-- ===== p11 ===== -->

## Problem 6. Be the Computer（当一回计算机）　[14 points]（3 parts）

考虑下面这个 flow network 及初始 flow $f$。我们将执行**一轮** Edmonds–Karp 算法。

[Figure 1：一个有向容量/流网络，顶点为 $s, 2, 3, 4, 5, 6, 7, t$。按“容量:流量”记法，各边为 —— $s \to 2$：$10{:}10$；$s \to 3$：$2{:}3$；$s \to 4$：$13{:}15$；$2 \to 5$：$7{:}9$；$2 \to 6$：$1{:}15$；$2 \to 3$：$2{:}4$；$3 \to 6$：$7{:}7$；$3 \to 4$：$1{:}4$；$4 \to 6$：$4{:}6$；$4 \to 7$：$14{:}30$；$5 \to 6$：$0{:}15$；$5 \to t$：$7{:}10$；$6 \to t$：$8{:}9$；$7 \to 6$：$0{:}15$；$7 \to t$：$10{:}10$。该 flow 的当前值为 $4 + 3 + 15 = 22$（自 $s$ 流出的三条边之和）。]

### (a)　[5 points]

画出 $G$ 关于 $f$ 的 residual graph（残量图）$G_f$。（答题区已按原图布局给出 8 个空白圆圈，位置对应 $s,2,3,4,5,6,7,t$。）

### (b)　[4 points]

列出**最短** augmenting path（增广路）上的顶点 —— 即边数最少的增广路。

### (c)　[5 points]

执行这次 augmentation（增广）。结果 flow 的值是多少？

---

<!-- ===== p12 ===== -->

## Problem 7. Startups are Hard（创业不易）　[20 points]（3 parts）

为了你的新创公司 Uber for Algorithms，你要给员工分配项目。你有 $n$ 个项目构成的集合 $P$，以及 $m$ 个员工构成的集合 $E$。每个员工 $e$ 只能做一个项目；而每个项目 $p \in P$ 都有一个员工子集 $E_p \subseteq E$，必须把 $E_p$ 里的员工**全部**指派给 $p$ 才能完成 $p$。我们要解的 decision problem（判定问题）是：能否把员工指派给项目，使得（至少）$k$ 个项目可以完成。

### (a)　[5 points]

给出一个直接的（straightforward）算法，检查是否存在某 $k$ 个项目的子集可以被完成，从而解决该判定问题。用 $m$、$n$、$k$ 分析其时间复杂度。

### (b)　[5 points]

你在 (a) 中的算法是 **fixed-parameter tractable（固定参数可解）**的吗？简要解释。

---

<!-- ===== p13 ===== -->

### (c)　[10 points]

从 **3D matching（三维匹配）**归一（reduction）证明该问题是 NP-hard 的。回忆 3D matching 问题：给定三个集合 $X, Y, Z$，各含 $m$ 个元素；一个三元组集合 $T \subseteq X \times Y \times Z$；以及一个整数 $k$。目标是判定是否存在 $T$ 的一个（至少）含 $k$ 个**互不相交**三元组的子集 $S \subseteq T$。

---

<!-- ===== p14 ===== -->

## Problem 8. Load Balancing（负载均衡）　[15 points]（2 parts）

假设你需要完成 $n$ 个 job（作业），完成第 $i$ 个 job 需要时间 $t_i$。给你 $m$ 台 identical machines（完全相同的机器）$M_1, M_2, \ldots, M_m$ 来跑这些 job。每台机器一次只能跑一个 job，且每个 job 必须完全在同一台机器上跑完。如果你把作业集合 $J_j \subseteq \{1, 2, \ldots, n\}$ 分配给机器 $M_j$，那么它需要 $T_j = \sum_{i \in J_j} t_i$ 的时间。目标是把这 $n$ 个 job 在 $m$ 台机器之间划分，使得 $\max_j T_j$ 最小。

### (a)　[5 points]

为该问题描述一个贪心近似算法。

### (b)　[10 points]

证明你在 (a) 中给出的算法是 **2-approximation algorithm**（2-近似算法）。

**Hint**：先给出最优解 OPT 的一个理想下界；再考虑 $T$ 最大的那台机器 $M_e$，以及最后被加到它上面的那个 job $i^*$。

---

<!-- ===== p15 ===== -->

## Problem 9. Distributed Coloring（分布式着色）　[20 points]（3 parts）

考虑一个无向图 $G = (V, E)$，其中每个顶点的 degree 至多为 $\Delta$。定义一个新图 $G' = (V', E')$，它是 $G$ 与一个大小为 $\Delta + 1$ 的 clique（团）的 **Cartesian product（笛卡尔积）**。具体地，$V'$ 是对所有顶点 $v \in V$ 与所有满足 $0 \le i \le \Delta$ 的整数 $i$ 组成的数对 $(v, i)$ 的集合；$E'$ 由两类边构成：

1. 对每条边 $\{u, v\} \in E$，对一切 $0 \le i \le \Delta$，在 $E'$ 中有一条连接 $(u, i)$ 与 $(v, i)$ 的边。（于是每个下标 $i$ 都形成 $G$ 的一个副本。）
2. 对每个顶点 $v \in V$，对一切满足 $0 \le i, j \le \Delta$ 且 $i \ne j$，在 $E'$ 中有一条连接 $(v, i)$ 与 $(v, j)$ 的边。（于是每个 $v$ 都形成 $(\Delta + 1)$-clique。）

下面给出 $\Delta = 3$ 时这一变换的一个例子：

[Figure 1：图 $G$ —— 原文给出的示例图，其顶点度数均不超过 $\Delta = 3$。]
[Figure 2：$G$ 与大小为 4 的 clique 的 Cartesian product $G'$ —— 即把 $G$ 复制 4 层（下标 $i = 0,1,2,3$），同层的边照搬，同时每个顶点的 4 个副本之间两两相连，构成 4-clique。]

### (a)　[8 points]

设 $S$ 是 $G'$ 的任意 **maximal independent set（极大独立集）**（即再加入任何顶点都会破坏独立性）。证明：对每个顶点 $v \in V$，$S$ 中**恰好含有一个**形如 $(v, i)$ 的顶点（共 $\Delta+1$ 个候选）。**Hint**：用 Pigeonhole Principle（抽屉原理）。

---

<!-- ===== p16 ===== -->

### (b)　[8 points]

现在考虑一个基于图 $G$ 的 synchronous network of processes（同步进程网络），其中每个顶点都知道度数上界 $\Delta$。给出一个分布式算法，求出 $G$ 的一个 vertex $(\Delta+1)$-coloring（顶点着色），也就是一个从 $V$ 到颜色集 $\{0, 1, \ldots, \Delta\}$ 的映射，使相邻顶点颜色不同。每个顶点上的进程应当输出自己的颜色。论证 correctness。

**Hint**：把 (a) 与 Luby's algorithm 结合起来。

### (c)　[4 points]

分析用这种方式解决着色问题的期望时间与通信开销，**包含 Luby's algorithm 自身的开销**。

---

<!-- ===== p17 ===== -->

## SCRATCH PAPER（草稿纸）

（空白页。）

---

<!-- ===== p18 ===== -->

## SCRATCH PAPER（草稿纸）

（空白页。）
