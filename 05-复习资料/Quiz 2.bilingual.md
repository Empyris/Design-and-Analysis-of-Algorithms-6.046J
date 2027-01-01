# Quiz 2（小测二）· 6.046J/18.410J Design and Analysis of Algorithms

> **来源注**：MIT 6.046J/18.410J *Design and Analysis of Algorithms*，Spring 2015，Quiz 2，考试日期 April 16, 2015；授课教师 Profs. Erik Demaine, Srini Devadas, and Nancy Lynch。原件 11 页（第 10 页为 SCRATCH PAPER 草稿纸，第 11 页为 MIT OpenCourseWare 版权页）。原件每页页眉重复 `6.046J/18.410J Quiz 2`、`Name` 与页码，以下正文不再重复页眉，仅标注页号。
>
> **原件缺陷记录（不替原文圆场）**：Problem 1 (h) 的 “Alternative solution: False. There could be no solutions at all.” 在题面中**连续重复了两遍**（解答册中重复三遍），属排版错误，译文只保留一次并标注。

---

<!-- ===== p1 ===== -->

## 封面与考试须知

**Design and Analysis of Algorithms（算法设计与分析）**　Massachusetts Institute of Technology　6.046J/18.410J
Profs. Erik Demaine, Srini Devadas, and Nancy Lynch　April 16, 2015

### Quiz 2

- 在监考人员指示之前**不要打开**本册；先通读全部说明。
- 本次 quiz 共 **6 道题**，含若干小问；**120 分钟**，满分 **120 分**。
- 本册共 **10 页**（含本页）。
- **闭卷（closed book）**；可用**两张**双面 letter 纸（8.5 英寸 × 11 英寸）或 A4 的 crib sheet（备忘小抄）。
- 不允许 calculators（计算器）或 programmable devices（可编程设备）；手机必须收起。
- 不要浪费时间现场推导课上学过的事实，直接引用课堂结论。
- 要求 “give an algorithm” 时，用英文或 pseudocode 描述算法，并对 correctness（正确性）与 running time（运行时间）给出简短论证。除非有助于说明，不需要画图或举例。
- 不要在单道题上花过多时间；分值约等于建议分钟数。
- 写出过程，会酌情给 partial credit（部分分）；评分同时看正确性与表达清晰度。请书写工整。
- Good luck！

### 计分表

| Problem | Title | Points | Parts | Grade | Initials |
|---|---|---|---|---|---|
| 1 | True or False（判断题） | 40 | 10 | | |
| 2 | Who Charged the Electric Car?（谁给电动车充的电？） | 20 | 3 | | |
| 3 | Planning Ahead（提前规划） | 10 | 1 | | |
| 4 | Maze Marathoner（迷宫马拉松选手） | 20 | 3 | | |
| 5 | 6.046 Carpool（6.046 拼车） | 10 | 1 | | |
| 6 | Paths and/or Cycles（路径与/或环） | 20 | 2 | | |
| | **Total** | **120** | | | |

Name（姓名）：_______________

---

<!-- ===== p2 ===== -->

## Problem 1. True or False　[40 points]（10 parts）

**要求**：对下列陈述圈出 T 或 F，并简要解释理由。

### (a)　T　F　[4 points]

借用 Strassen 矩阵乘法算法（Strassen's matrix multiplication algorithm）中的类似技巧，Floyd–Warshall 算法的运行时间可以改进到 $O(V^{\log_2 7})$。

### (b)　T　F　[4 points]

对满足 $E = O(V^{1.5})$ 的图 $G = (V, E)$，Johnson's algorithm（Johnson 算法）在渐近意义上比 Floyd–Warshall 更快。

### (c)　T　F　[4 points]

考虑这样一个 digraph（有向图）：每个顶点代表 dynamic program（动态规划）中的一个 subproblem（子问题），当且仅当子问题 $p$ 依赖（递归调用）子问题 $q$ 时，存在一条从 $p$ 到 $q$ 的边。那么这个图是一棵 **directed rooted tree（有根有向树）**。

### (d)　T　F　[4 points]

在一个 connected, weighted graph（连通加权图）中，每一条 **weight 最小**的边都必定属于某棵 minimum spanning tree（最小生成树）。

### (e)　T　F　[4 points]

对一个有 $n$ 个顶点、**恰好 $n$ 条边**的连通加权图，可以在 $O(n)$ 时间内找出 minimum spanning tree。

---

<!-- ===== p3 ===== -->

### (f)　T　F　[4 points]

对一个每条边都是 **integer capacity（整数容量）**的 flow network（流网络），Ford–Fulkerson 算法的运行时间是 $O((V + E)|f|)$，其中 $|f|$ 是 maximum flow（最大流）。

### (g)　T　F　[4 points]

设 $C = (S, V \setminus S)$ 是某个 flow network 中的 min cut（最小割）。如果我们**严格增大**跨越 $C$ 的每一条边的 capacity，那么这个网络的 maximum flow **必定增大**。

### (h)　T　F　[4 points]

每一个 linear program（线性规划）都有**唯一**的最优解（optimal solution）。

> **原件备注**：此处原文重复了两遍 “Alternative solution: False. There could be no solutions at all.”，译文只保留一次。另一条常见判法为：False —— 可能**根本无解**。

### (i)　T　F　[4 points]

即使 $P = NP$，3SAT 也不能在 polynomial time（多项式时间）内求解。

### (j)　T　F　[4 points]

反复选取 degree（度数）最大的顶点、并删除与之 incident（关联）的所有边，是 Vertex Cover（顶点覆盖）问题的一个 **2-approximation algorithm（2-近似算法）**。

---

<!-- ===== p4 ===== -->

## Problem 2. Who Charged the Electric Car?（谁给电动车充的电？）　[20 points]（3 parts）

Musk 教授正开着他的 Nikola 电动车从 Boston 前往 New York。他想走 shortest path（最短路径），但他的车只能开 $m$ 英里就需要充电。幸运的是，从 Boston 到 New York 的路上有 Furiouscharger 充电站，可以**瞬时**把电池充满。

路网以 weighted undirected graph（加权无向图）$G = (V, E, w)$ 的形式给出，并附带带有充电站的顶点子集 $C \subseteq V$。每个权重 $w(e)$ 表示道路 $e$ 的（正）长度。目标是在**两次充电之间行驶不超过 $m$ 英里**的约束下，找出从节点 $s \in V$ 到节点 $t \in V$ 的最短路径。假定 $s, t \in C$。

### (a)　[4 points]

若 $m = \infty$，在下面的图中画出从 Boston 到 New York 的最短路径。充电站用圆圈标出。

[Figure 1：链状加权无向图。左端为 New York，右端为 Boston，两者之间的横向道路分成 4 段，每段都有上下两条平行边，自上而下 / 自左而右的权重标注依次为 70、60、50、60（上侧）与 50、50、60、80（下侧）；在中间两处各有权重 10 的垂直短边，把同一段的上下两条边连通成一个“蝶形”回路。中间与两端共 5 个顶点画成圆圈，表示它们都是 charging stations（充电站）。]

### (b)　[4 points]

若 $m = 100$，在下面这张（完全相同的）图中画出从 Boston 到 New York 的最短路径。

[Figure 2：图形与 Figure 1 完全相同（权重同为 70/60/50/60 与 50/50/60/80，垂直短边同为 10），只是限制条件从 $m = \infty$ 改为 $m = 100$：任意两次充电之间累计里程不得超过 100 英里。]

### (c)　[12 points]

给出求解该问题的算法。要拿到满分，你的算法应当运行在 $O(VE + V^2 \log V)$ 时间内。

---

<!-- ===== p5 ===== -->

## Problem 3. Planning Ahead（提前规划）　[10 points]（1 part）

你现在有 $N$ 个 pset（problem set，习题集）已经到期，但你一个都还没开始，所以它们全都要 late（逾期）。每个 pset 需要 $d_i$ 天完成，并且每逾期一天要付 $c_i$ 的 penalty（罚分）。于是如果 pset $i$ 最终晚了 $t$ 天完成，它就会产生 $t \cdot c_i$ 的罚分。假定一旦你开始做一个 pset，就必须一直做到完成它，而且你不能同时做多个 pset。

举例来说，假设你有三个 problem sets：6.003 需要 3 天、罚分 12 分/天；6.046 需要 4 天、罚分 20 分/天；6.006 需要 2 天、罚分 4 分/天。最优顺序是 6.046、6.003、6.006，产生的罚分为

```math
20 \cdot 4 + 12 \cdot (4 + 3) + 4 \cdot (3 + 4 + 2) = 200
```

**要求**：给出一个 greedy algorithm（贪心算法），输出一个使所有 pset 的**总罚分最小**的排序。分析运行时间并证明 correctness。

---

<!-- ===== p6 ===== -->

## Problem 4. Maze Marathoner（迷宫马拉松选手）　[20 points]（3 parts）

一组 $m$ 个青少年需要逃出一个迷宫，迷宫表示为 directed graph（有向图）$G = (V, E)$。所有青少年都从同一个公共顶点 $s \in V$ 出发，都要到达位于 $t \in V$ 的唯一出口。每天夜里，每个青少年可以选择**留在原地**，或者**沿一条边走到相邻顶点**（走一条边恰好需要一个夜晚）。然而每条边 $e \in E$ 都有一个关联的 capacity（容量）$c(e)$，意思是同一个夜晚**至多**有 $c(e)$ 个青少年能穿过这条边。目标是最小化所有青少年逃出、到达目标 $t$ 所需的**夜晚数**。

### (a)　[3 points]

先看一个特殊情形：迷宫只是从 $s$ 到 $t$ 的一条长度为 $|E|$ 的**单一路径**，且所有边的容量都是 1（见下图）。青少年逃出恰好需要多少个夜晚？

[Figure 3：一条从左向右的链，左端为源点 $s$（圆圈），右端为汇点 $t$（圆圈），中间串联若干顶点；每条有向边上方标注容量 1，共有 $|E|$ 条这样的边；在 $s$ 处标注 $m$，表示 $m$ 个青少年全部从 $s$ 出发。]

### (b)　[7 points]

一般情形更复杂。先假定我们有一个 “magic” algorithm（魔法算法），它能算出青少年是否可以在**不超过 $k$ 个夜晚**内全部逃出。这个魔法算法运行在 polynomial time 内：$k^{\alpha} T(V, E, m)$，其中 $\alpha = O(1)$。

**要求**：通过调用这个魔法算法，给出一个计算**最少夜晚数**的算法。用 $V$、$E$、$m$、$\alpha$ 与 $T(V, E, m)$ 分析你的时间复杂度。

---

<!-- ===== p7 ===== -->

### (c)　[10 points]

现在给出那个 “magic” algorithm，并分析它的时间复杂度。

**Hint（提示）**：把问题转化为 max-flow（最大流）问题 —— 构造图 $G' = (V', E')$，其中

```math
V' = \{(v, i) \mid v \in V,\ 0 \le i \le k\}
```

那么 $E'$ 应该是什么？

---

<!-- ===== p8 ===== -->

## Problem 5. 6.046 Carpool（6.046 拼车）　[10 points]（1 part）

你宿舍里的 $n$ 个人想在 6.046 的 $m$ 天里拼车去 34-101。第 $i$ 天，只有某个子集 $S_i$ 的人真的想拼车（也就是来上课），而司机 $d_i$ 必须从 $S_i$ 中选出。每个人 $j$ 愿意开车的天数有限，为 $f_j$。

**要求**：给出一个算法，为每一天 $i$ 找出一个司机安排 $d_i \in S_i$，使得没有任何人 $j$ 需要开车超过其上限 $f_j$。（如果不存在这样的安排，算法应输出 “no”。）

**Hint（提示）**：用 network flow。

举例：对下面这个 $n = 3$、$m = 3$ 的输入，算法可以把 Penny 安排到 Day 1 与 Day 2，把 Leonard 安排到 Day 3。

| Person | Day 1 | Day 2 | Day 3 | Driving limit |
|---|---|---|---|---|
| 1（Penny） | X | X | X | 2 |
| 2（Leonard） | X | X | | 1 |
| 3（Sheldon） | X | X | | 0 |

---

<!-- ===== p9 ===== -->

## Problem 6. Paths and/or Cycles（路径与/或环）　[20 points]（2 parts）

有向图 $G = (V, E)$ 上的 **Hamiltonian path（哈密顿路径）**是一条恰好访问 $V$ 中每个顶点一次的路径。考虑 Hamiltonian path 的下列变体：

### (a)　[10 points]

给出一个 polynomial-time algorithm，判定一个有向图 $G$ **是否含有环（cycle）或 Hamiltonian path（或两者都有）**。

### (b)　[10 points]

证明：判定一个有向图 $G'$ 是否**同时**含有环与 Hamiltonian path 是 **NP-hard** 的 —— 办法是从 HAMILTONIAN PATH 问题（给定图 $G$，判定它是否有 Hamiltonian path）给出一个 reduction（归约）。（回想 recitation 上讲过：HAMILTONIAN PATH 问题是 NP-complete 的。）

---

<!-- ===== p10 ===== -->

## SCRATCH PAPER（草稿纸）

（空白页，供打草稿使用。）
