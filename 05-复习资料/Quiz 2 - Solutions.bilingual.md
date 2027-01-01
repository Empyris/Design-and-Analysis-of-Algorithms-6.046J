# Quiz 2 — Solutions（小测二 · 官方解答）· 6.046J/18.410J

> **来源注**：MIT 6.046J/18.410J *Design and Analysis of Algorithms*，Spring 2015，Quiz 2 **Solutions**；授课教师 Profs. Erik Demaine, Srini Devadas, and Nancy Lynch。原件 12 页（第 11 页为 SCRATCH PAPER，第 12 页为 MIT OpenCourseWare 版权页）。页眉 `6.046J/18.410J Quiz 2 Solutions`、`Name` 与页码在以下正文中不再重复。
>
> **原件缺陷记录（不替原文圆场）**
> 1. Problem 1 (h) 的 “Alternative solution: False. There could be no solutions at all.” 在解答册中**连续重复三遍**，属排版错误。
> 2. Problem 3 证明中的两个不等式 (1)(2) 在 PDF 里**上下标与括号重叠、左右两侧字面相同**，无法作为可读证明使用；下面按正确的不等式链重述，并标出原文残缺处。
> 3. Problem 4 (c) 解答写 “There are $V = O(kV')$” —— 量名与方向都写反了，正确说法是 $|V'| = O(kV)$。
> 4. Problem 5 解答中的 “no $p_i$ drives more than $l$ days” 里 $l$ 是错字，应为 $f_i$。

---

<!-- ===== p1 ===== -->

## 封面与考试须知（与试题册同文）

**Design and Analysis of Algorithms**　Massachusetts Institute of Technology　6.046J/18.410J
Profs. Erik Demaine, Srini Devadas, and Nancy Lynch

### Quiz 2 Solutions

- 在监考人员指示之前不要打开本册；先通读全部说明。
- 本次 quiz 共 **6 道题**，含若干小问；**120 分钟**，满分 **120 分**。
- 本册共 **10 页**（含本页）。
- **闭卷**；可用**两张**双面 letter 纸（8.5 英寸 × 11 英寸）或 A4 的 crib sheet。
- 不允许 calculators 或 programmable devices；手机必须收起。
- 不要现场推导课上讲过的事实，直接引用课堂结论。
- 要求 “give an algorithm” 时，用英文或 pseudocode 描述算法，并对 correctness 与 running time 给出简短论证。
- 不要在单道题上花过多时间；分值约等于建议分钟数。
- 写出过程，会给 partial credit；评分同时看正确性与表达清晰度。书写工整。
- Good luck！

### 计分表

| Problem | Title | Points | Parts |
|---|---|---|---|
| 1 | True or False | 40 | 10 |
| 2 | Who Charged the Electric Car? | 20 | 3 |
| 3 | Planning Ahead | 10 | 1 |
| 4 | Maze Marathoner | 20 | 3 |
| 5 | 6.046 Carpool | 10 | 1 |
| 6 | Paths and/or Cycles | 20 | 2 |
| | **Total** | **120** | |

---

<!-- ===== p2 ===== -->

## Problem 1. True or False　[40 points]（10 parts）

### (a)　[4 points]

> 借用 Strassen 矩阵乘法的类似技巧，Floyd–Warshall 的运行时间可改进到 $O(V^{\log_2 7})$。

**Solution**：**False**。在那里**没法定义 negation（取负/减法）**。Strassen 的加速依赖于环（ring）上可以自由做加减；Floyd–Warshall 的 $(\min, +)$ semiring（半环）里 $\min$ 没有加法逆元，因此分块矩阵乘法式的递归拆解不成立。

### (b)　[4 points]

> 对 $E = O(V^{1.5})$ 的图，Johnson's algorithm 渐近快于 Floyd–Warshall。

**Solution**：**True**。当 $E = o(V^2)$ 时，$O(VE + V^2 \log V) = o(V^3)$，而 Floyd–Warshall 是 $\Theta(V^3)$。

### (c)　[4 points]

> 以子问题为顶点、依赖关系为边的有向图是一棵有根有向树。

**Solution**：**False**。它是 **DAG（Directed Acyclic Graph，有向无环图）**。同一个子问题一般会被多个父问题共享（例如 Fibonacci 里 $F(n-2)$ 同时被 $F(n)$ 与 $F(n-1)$ 依赖），所以图会有“汇合”，不是树。

### (d)　[4 points]

> 连通加权图中每条权重最小的边必属于某棵最小生成树。

**Solution**：**True**。它可以作为 Kruskal's algorithm 加进去的**第一条**边 —— 权重最小的边永不被成环排除。

### (e)　[4 points]

> 对 $n$ 个顶点、恰好 $n$ 条边的连通加权图，可在 $O(n)$ 时间内求出最小生成树。

**Solution**：**True**。这样的图（连通且 $|E| = |V|$）**只含一个环**，可用一次 DFS 找出该环，然后删掉环上权重最大的那条边即可 —— 剩下就是 MST。

---

<!-- ===== p3 ===== -->

### (f)　[4 points]

> 每条边容量为整数的 flow network 上，Ford–Fulkerson 的运行时间是 $O((V+E)|f|)$。

**Solution**：**True**。因为每轮迭代至少把 flow 增加 1（整数容量），所以至多 $O(|f|)$ 轮；每轮找一条 augmenting path（增广路）需要 $O(V + E)$ 时间（DFS/BFS 扫一遍残量图）。

### (g)　[4 points]

> 设 $C = (S, V \setminus S)$ 是某个 flow network 的 min cut。若把跨 $C$ 的每条边容量都严格增大，则最大流必定增大。

**Solution**：**False**。可能还存在**另一个** min cut，它跨的边没有被改动，容量不变；此时 max flow 保持不变（max-flow min-cut theorem 说 max flow 等于**所有** cut 容量的最小值）。

### (h)　[4 points]

> 每个 linear program 都有唯一最优解。

**Solution**：**False**。如果 objective function（目标函数）与某条 constraint（约束）**平行**，就可能有很多个 optimal solutions（最优解）。

**Alternative solution**：**False**。也可能**根本无解**（infeasible）。

> **原件备注**：原文此处把上面这条 Alternative solution **连写三遍**，属排版重复，译文只保留一次。

### (i)　[4 points]

> 即使 $P = NP$，3SAT 也不能在多项式时间内求解。

**Solution**：**False**。若 $P = NP$，则 $P$ 中的所有问题同时也是 NP-hard 的（因为 $NP \subseteq P$ 时，polynomial-time reduction 可以把任何 $NP$ 问题归到 $P$ 里的问题），于是这些问题都有 polynomial-time algorithms —— 3SAT 自然也在其中。

### (j)　[4 points]

> 反复选取度数最大的顶点并删除其 incident edges，是 Vertex Cover 的 2-approximation。

**Solution**：**False**：它的近似比可以差到 **log-log** 级别。参见 Lecture 17 的讲义（L17 notes）。

---

<!-- ===== p4 ===== -->

## Problem 2. Who Charged the Electric Car?　[20 points]（3 parts）

> 路网为加权无向图 $G = (V, E, w)$，带充电站的顶点集 $C \subseteq V$；求 $s$ 到 $t$ 的最短路径，要求两次充电之间行驶不超过 $m$ 英里，$s, t \in C$。

### (a)　[4 points]

> 若 $m = \infty$，在下图中画出从 Boston 到 New York 的最短路径。

**Solution**：见图。

[Figure 1（解答版）：与题面完全相同的链状加权无向图 —— 上侧权重 70、60、50、60，下侧权重 50、50、60、80，中间两处垂直短边权重 10；$m = \infty$ 时充电约束不起作用，答案就是在原图上跑的 ordinary shortest path（普通最短路径），即 Dijkstra 的结果，路径在图上以加粗形式标出。]

### (b)　[4 points]

> 若 $m = 100$，在（完全相同的）图中画出最短路径。

**Solution**：见图。

[Figure 2（解答版）：同一张图，但 $m = 100$ 的约束要求每一次“充电站到下一充电站”的累计里程不超过 100 英里，故最短路径可能被迫改用与 (a) 不同的边组合；解答在原图上以加粗形式标出这条受约束的最短路径。]

> **说明**：解答册在 (a)(b) 两处**只重印了原图**并把答案路径画在图上，未再用文字重复路径的顶点序列。上面对两图的描述按 PDF 中可辨识的权重标注还原，未替原文补写“哪条路径被加粗”。

### (c)　[12 points]

> 给出算法，满分要求 $O(VE + V^2 \log V)$。

**Solution**：算法分两步。

**第一步**：在原图 $G$ 上运行 Johnson's algorithm，得到**每一对**顶点之间的 shortest path length（最短路径长度）。记 $\delta(u, v)$ 为 $G$ 中顶点 $u$ 与 $v$ 之间最短路径的长度。

**第二步**：构造一个新图 $G'$，其顶点集就是 $C$。对新图 $G'$ 中的每一对顶点 $u$ 与 $v$：若 $\delta(u, v) \le m$，则在 $u$ 与 $v$ 之间连一条权重为 $\delta(u, v)$ 的边；否则连一条权重为 $\infty$ 的边（等价于不连）。

现在在 $G'$ 上对 Boston 与 New York 之间运行 Dijkstra's algorithm，即得最短路径。（注意：New York 与 Boston 都有充电站，因此它们本身就是 $G'$ 的顶点。）

**复杂度**：在原图 $G$ 上运行 Johnson 需要 $O(VE + V^2 \log V)$。建图 $G'$ 需 $O(E)$（准确说是枚举 $O(V^2)$ 对顶点，原文此处写作 $O(E)$，属笔误；但被 Johnson 的项支配，不影响总量级）。在 $G'$ 上运行 Dijkstra 需要 $O(V^2 + V \log V)$ —— 因为 $G'$ 是 dense（稠密）图，用数组实现更合适。总计 $O(VE + V^2 \log V)$。

---

<!-- ===== p5 ===== -->

## Problem 3. Planning Ahead　[10 points]（1 part）

> 有 $N$ 个 pset，第 $i$ 个需 $d_i$ 天、每逾期一天罚 $c_i$；不可并行；求使总罚分最小的顺序，分析运行时间并证明正确性。

**Solution**：按 $d_i / c_i$ **递增**排序，然后按这个顺序做 problem sets。耗时 $O(N \log N)$。

**证明**：若序列未按此排序，则可以通过**交换相邻元素**改进。

设相邻两个 pset 为 $i$ 在前、$j$ 在后。记它们之前已经花掉的时间为 $T$（$T$ 与 i、j 的先后无关，因此可以在比较中消掉）。这两种相邻顺序的罚分分别为

```math
\text{order } i \to j:\quad c_i (T + d_i) + c_j (T + d_i + d_j)
```

```math
\text{order } j \to i:\quad c_j (T + d_j) + c_i (T + d_j + d_i)
```

两式相减（前者减后者），$T$ 项全部抵消：

```math
\big[c_i d_i + c_j d_i + c_j d_j\big] - \big[c_j d_j + c_i d_j + c_i d_i\big] = c_j d_i - c_i d_j
```

因此

```math
\text{order } i \to j \text{ 更优} \iff c_j d_i \lt c_i d_j \iff \frac{d_i}{c_i} \lt \frac{d_j}{c_j}
```

也就是说：**相邻**两个 pset 若违反 $d_i/c_i$ 的递增次序，交换它们一定不会变差。由于任何排序都可以通过相邻交换排成递增序（bubble-sort 的交换论证），而每一步都不增加总罚分，故按 $d_i/c_i$ 递增排序最优。

> **原件残缺说明**：官方解答原文此处给出两行标号 (1)(2) 的不等式，但 PDF 中上下标与括号相互重叠、两行左右两侧字面完全相同，**无法读出可信的中间步骤**。上面按标准 exchange argument（交换论证）重写，结论与原文一致（原文结论为按 $d_i/c_i$ 递增排序、$O(N \log N)$）。

---

<!-- ===== p6/p7 ===== -->

## Problem 4. Maze Marathoner　[20 points]（3 parts）

> $m$ 个青少年在 $s$，要全部到达 $t$；每夜每人可停留或走一条边；边 $e$ 容量 $c(e)$ 表示同一夜至多 $c(e)$ 人通过。求最少夜晚数。

### (a)　[3 points]

> 迷宫是一条长度 $|E|$ 的单路径，所有边容量为 1。恰好需要多少夜？

**Solution**：

```math
|E| + m - 1 \quad\text{或}\quad |V| + m - 2
```

写成 $Em$ 或 $Vm$ 的解答只能拿 partial credit（部分分）。

> **推理（按题意补足，原文只给答案）**：这是一个流水线（pipeline）问题 —— 第一个人要走 $|E|$ 夜，之后每夜到一个人，所以总共 $|E| + (m-1)$ 夜；再用 $|E| = |V| - 1$ 换成顶点数写法即为 $|V| + m - 2$。

### (b)　[7 points]

> 假定有 magic algorithm 能在 $k^\alpha T(V,E,m)$ 时间内判定“能否在 $\le k$ 夜内全部逃出”。用它算出最少夜晚数。

**Solution**：做 **binary search（二分查找）**。用 sequential scan（顺序扫描）只能拿 partial credit。

由 (a) 可知，所需夜晚数的上界可界为 $O(E + m)$（也可以写成 $O(V + m)$ 或 $O(Em)$）。因此需要运行 magic algorithm $O(\log(E + m))$ 次。每次运行不超过 $O((E+m)^\alpha T(V,E,m))$ 时间。所以总运行时间为

```math
O\left((E+m)^{\alpha} \log(E+m)\, T(V,E,m)\right)
```

**Common mistake 1**：把运行时间写成 $O(k^\alpha \log(E+m) T(V,E,m))$。$k$ 不应出现在运行时间里 —— 你必须先找出 $k$ 的上界。

**Common mistake 2**：用顺序扫描，写成 $O((E+m)^\alpha T(V,E,m))$。求和算错了：正确是

```math
\sum_{i=1}^{n} i^{\alpha} = O(n^{\alpha+1})
```

---

<!-- ===== p8 ===== -->

### (c)　[10 points]

> 给出这个 “magic” algorithm 并分析复杂度。提示：构造 $G' = (V', E')$，$V' = \{(v,i) \mid v \in V,\ 0 \le i \le k\}$。

**Solution**：建模为 max-flow 问题。构造图 $G' = (V', E')$，其中

```math
V' = \{(v, i) \mid v \in V,\ 0 \le i \le k\}
```

对一切 $0 \le i \le k-1$，把 $(v, i)$ 连到 $(v, i+1)$，容量为 $\infty$（或取 $m$）—— 这表示青少年可以在这个顶点**过夜停留**。

对原图中的每条边 $(u, v)$，把 $(u, i)$ 连到 $(v, i+1)$，容量为 $c((u, v))$ —— 这表示在一夜之内至多有 $c((u, v))$ 个青少年能从 $u$ 走到 $v$。

新源 $s'$ 取顶点 $(s, 0)$，新汇 $t'$ 取顶点 $(t, k-1)$。若从 $s'$ 到 $t'$ 的 max flow 不小于 $m$，则所有人能在 $k$ 夜内逃出。

**Runtime**：以下两种都算对。

- $G'$ 中有 $|V'| = O(kV)$ 个顶点、$|E'| = O(k(V + E))$ 条边。用 Edmonds-Karp，总时间为 $O(V' E'^2) = O(k^3 V (V+E)^2)$。
- 若用 Ford–Fulkerson，注意到当 flow 达到 $m$ 就可以停，所以至多 $m$ 轮迭代。运行时间为 $O(m(V' + E')) = O(mk(V+E))$。

**Common mistake 1**：把 $(v, i)$ 连到 $(u, i)$，而不是 $(v, i)$ 连到 $(u, i+1)$。

**Common mistake 2**：漏掉从 $(v, i)$ 到 $(v, i+1)$ 的边。

这两种做法都等价于**直接在原图上**跑 max flow —— 因为原图可能存在很长的路径（长度 $> k$），同时容量很大（$> m$）；此时原图上的 max flow 会超过 $m$，但青少年实际上**无法**在 $k$ 夜内逃出。

---

<!-- ===== p9 ===== -->

## Problem 5. 6.046 Carpool　[10 points]（1 part）

> $n$ 个人、$m$ 天；第 $i$ 天想拼车的人是 $S_i$，司机 $d_i \in S_i$；每人 $j$ 最多开 $f_j$ 天。求可行安排，否则输出 “no”。

**Solution**：先建图，顶点为：

1. 一个 super source（超级源）$s$ 与一个 super sink（超级汇）$t$；
2. 每个想拼车的人对应一个顶点 $p_i$；
3. 每个上课日对应一个顶点 $d_j$。

然后建边：

1. 从 $s$ 到 $p_i$，容量为 $f_i$；
2. 若第 $j$ 天第 $i$ 人需要拼车，则从 $p_i$ 到 $d_j$，容量为 1；
3. 对所有 $j$，从 $d_j$ 到 $t$，容量为 1。

最后跑 $s$ 到 $t$ 的 max flow，得到 $f$。若 $|f| = m$，则对每条 $(p_i, d_j)$ 上 flow 非零的边，输出“第 $j$ 天由第 $i$ 人开车”。若 $|f| \lt m$，则输出 no valid assignment（无可行安排）。

**直观理解（原文 “At a high level” 段）**：整张图表示**司机与他要开车的日子之间的一个 matching（匹配）**。从 $s$ 到 $p_i$ 的容量保证 $p_i$ 开车不超过 $f_i$ 天（由 flow conservation，流守恒）。$p_i$ 到 $d_j$ 的 flow 非零意味着 $p_i$ 在第 $d_j$ 天开车。$d_j$ 到 $t$ 的容量为 1，保证**每一天最多只有 1 个司机**被指派（同样由流守恒）。若 $|f| = m$，则每个 $d_j$ 都有入流，因此每一天都有合法司机；若 $|f| \lt m$，则至少有一个 $d_j$ 没有入流，即没有分配到司机 —— 由 flow 的 maximality（最大性），说明不存在合法安排。

**复杂度**：Ford–Fulkerson 运行在 $O(nm^2)$：因为这是一个 bipartite graph（二分图），边数至多 $nm + 2$，而 max flow 被 $m$ 界住（最多 $m$ 轮增广，每轮 $O(nm)$）。若用 Edmonds-Karp，则是 $O((n+m)(nm)^2) = O(n^3 m^2 + n^2 m^3)$，反而更慢。

> **原件笔误**：原文此段写 “no $p_i$ drives more than $l$ days”，其中 $l$ 是错字，应为 $f_i$。

---

<!-- ===== p10 ===== -->

## Problem 6. Paths and/or Cycles　[20 points]（2 parts）

> Hamiltonian path：有向图中恰好访问每个顶点一次的路径。

### (a)　[10 points]

> 给出多项式时间算法，判定有向图 $G$ 是否**含有环或含有 Hamiltonian path（或两者）**。

**Solution**：直接对 $G$ 跑 DFS。若存在环，DFS 会重复访问某个顶点，从而报告该环。若不存在环，则该图是 **DAG**。

若图是 DAG，则对它做 topological sort（拓扑排序）。如果图中每个顶点都有**完整且唯一**的排序，那么该图含有 Hamiltonian path，接受该图。

### (b)　[10 points]

> 证明“判定 $G'$ 是否**同时**含环与 Hamiltonian path”是 NP-hard：从 HAMILTONIAN PATH 归约。

**Solution**：从 $G$ 构造 $G' = (V', E')$：

```math
V' = \{u_1, u_2, u_3\} \cup V
```

```math
E' = \{(u_1, u_2),\ (u_2, u_3),\ (u_3, u_1)\} \cup \{(u_1, v) : v \in V\} \cup E
```

> **原件笔误**：原文写作 `{(u_1, V ) : v ∈ V}`，即为 $(u_1, v)$ 对每个 $v \in V$。

$G'$ 中**总是**含有一个长度为 3 的环 $(u_1, u_2, u_3)$。对 $G$ 中的任意 Hamiltonian path $P$，$(u_2, u_3, u_1, P)$ 是 $G'$ 中的一条 Hamiltonian path。反过来，$G'$ 中的任意 Hamiltonian path $P'$ 必须是 $(u_2, u_3, u_1, P)$ 的形式，其中 $P$ 是 $G$ 的一条 Hamiltonian path。因此在所有情形下，求解 $B(G')$（含环且含 Hamiltonian path）**等价于**求解 $G$ 上的 Hamiltonian Path 问题，归约成立。

**Alternative solution**：用 (a) 的“环或 Hamiltonian Path”算法当 oracle。把 HAMILTONIAN PATH 的输入图喂给这个算法。若算法接受，则原图也被接受。若算法拒绝，我们再用 DFS 判断图中是否有环：若 DFS 找不到环而该算法却接受（矛盾），则接受；否则拒绝。

---

<!-- ===== p11 ===== -->

## SCRATCH PAPER（草稿纸）

（空白页。）
