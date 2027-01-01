# Final Exam — Solutions（期末考试 · 官方解答）· 6.046J/18.410J

> **来源注**：MIT 6.046J/18.410J *Design and Analysis of Algorithms*，Spring 2015，Final Exam **Solutions**；授课教师 Profs. Erik Demaine, Srini Devadas, and Nancy Lynch。原件 21 页（第 19、20 页为 SCRATCH PAPER，第 21 页为 MIT OpenCourseWare 版权页）。页眉 `6.046J/18.410J Final Solutions`、`Name` 与页码不再重复。
>
> **原件缺陷记录（不替原文圆场）**
> 1. Problem 1 (j) 题面与解答都写 $O(\text{diam}^2 d)$，多出的 $d$ 无定义，解答却照抄该式判 True；应为 $O(\text{diam}^2)$。
> 2. Problem 1 (l) 题面里同一人被写成 “Charlie” 与 “Charles” 两种名字。
> 3. Problem 3 (a) 解答末尾 “$O(\lg n))$” 多了一个右括号。
> 4. Problem 5 (b) 解答写“需要动用 $T_{n-k+i} - P_i$ 的共享（自学）时间”——符号方向反了：当 $P_i \gt T_{n-k+i}$ 时需要的自学时间是 $P_i - T_{n-k+i}$（正值），原文写成负值。
> 5. Problem 8 (b) 替代证明里 “there are $a = im l$ jobs” 是排版乱码，应为 $a = \lfloor n/m \rfloor$；同段 $S_k \le T_j$ 的推导中若干下标亦残缺。
> 6. Problem 6 (a) 的解答残量图**只印出了每条边的容量数字**（`2#`、`7#` 等），边的箭头方向在 PDF 文本层与图像层都无法可靠复原，故译文只保留可辨识的数字，不臆造连接关系。

---

<!-- ===== p1 ===== -->

## 封面与考试须知（与试题册同文，略去重复的逐条须知）

**Design and Analysis of Algorithms**　Massachusetts Institute of Technology　6.046J/18.410J
Profs. Erik Demaine, Srini Devadas, and Nancy Lynch

### Final Exam Solutions

- 考试共 **9 道题**，**180 分钟**，满分 **180 分**；本册共 **18 页**（含本页）。
- **闭卷**；可用**三张**双面 letter 纸（8.5 英寸 × 11 英寸）或 A4 的 crib sheet。不允许 calculators 或 programmable devices；手机必须收起。
- 不要现场推导课上学过的事实，直接引用课堂结论。
- 要求 “give an algorithm” 时，用英文或 pseudocode 描述，并对 correctness 与 running time 给出简短论证。
- 不要在单道题上花过多时间；分值约等于建议分钟数。写出过程，会给 partial credit。

### 计分表

| Q | Title | Points | Parts | Q | Title | Points | Parts |
|---|---|---|---|---|---|---|---|
| 1 | True or False | 56 | 14 | 6 | Be the Computer | 14 | 3 |
| 2 | Überstructure | 10 | 1 | 7 | Startups are Hard | 20 | 3 |
| 3 | Meancorp | 15 | 2 | 8 | Load Balancing | 15 | 2 |
| 4 | Forgetful Forrest | 15 | 3 | 9 | Distributed Coloring | 20 | 3 |
| 5 | Piano Recital | 15 | 3 | | **Total** | **180** | |

---

<!-- ===== p2 ===== -->

## Problem 1. True or False　[56 points]（14 parts）

### (a)　[4 points]

> 算法 $A$ 分两步，两步都成功才成功；两步成功概率为 $p_1$、$p_2$，则 $A$ 成功概率为 $p_1 p_2$。

**Solution**：**False**。除非这两步相互**独立**（independent）。

### (b)　[4 points]

> 若分治凸包算法用 $\Theta(n^2)$ 的策略找上下切线，整体将是 $\Theta(n^2 \log n)$。

**Solution**：**False**。递归式会变成

```math
T(n) = 2T\!\left(\frac{n}{2}\right) + \Theta(n^2)
```

其解为 $T(n) = \Theta(n^2)$（$\Theta(n^2)$ 项主导，$\log n$ 层不累积成额外对数因子）。

### (c)　[4 points]

> paranoid quicksort 要拿到期望 $\Theta(n \log n)$，要求划分后每个子数组至少是原数组的 $1/4$。

**Solution**：**False**。只要是原数组的**某个固定常数比例**（constant fraction），就能得到该界。$1/4$ 只是其中一种方便的说法。

### (d)　[4 points]

> 含 $n$ 个元素的 binary min-heap 支持 $O(\log n)$ 摊还 INSERT 与 $0$ 摊还 DELETE-MIN。

**Solution**：**True**。与课上 2-3 tree 的 insert/delete 摊还分析同理。

---

<!-- ===== p3 ===== -->

### (e)　[4 points]

> hash family $H = \{h_1, h_2\}$（$h_1, h_2 : \{1,2,3\} \to \{0,1\}$，取值见题面表格）是 universal 的。

**Solution**：**False**。考虑元素 $1$ 与 $3$：$h_1$ 与 $h_2$ **都**使它们碰撞，因此从 $H$ 中均匀随机选一个 hash function，$1$ 与 $3$ 碰撞的概率是 $1$ —— 大于 universal hashing 所允许的 $1/2$（因为只有 2 个 hash bucket）。

### (f)　[4 points]

> 把矩阵乘法算子对 $(+, \min)$ 换成 $(+, *)$，算出的就是每对顶点之间**所有路径权重之积**。

**Solution**：**False**。如果图中有环，某些顶点对之间存在**无穷多条**路径，那么乘积应当是 $\pm\infty$；然而只要原矩阵所有元素有限（例如一个 complete graph（完全图）），矩阵乘法算法算出的仍然是**有限值**。

### (g)　[4 points]

> 把边权全部取负再求 MST，得到原图的 maximum-weight spanning tree。

**Solution**：**True**。

### (h)　[4 points]

> 边权互不相同的图中，第二小权重的生成树唯一。

**Solution**：**False**，可以构造反例（原文未给出具体反例图）。

---

<!-- ===== p4 ===== -->

### (i)　[4 points]

> Floyd–Warshall 递归式中 $d_{uv}^{(k)}$ 表示 $u$ 到 $v$、**至多含 $k$ 条边**的最短路径长度。

**Solution**：**False**。$d_{uv}^{(k)}$ 表示 $u$ 到 $v$、**只以 $\{1, 2, \cdots, k\}$ 这些顶点作为中间节点**（intermediate nodes）的最短路径长度。

### (j)　[4 points]

> 基于任意无向图 $G = (V,E)$ 的异步分布式系统，$v_0$ 要算出 $\max_{v} x_v$；存在用 $O(\text{diam}^2 d)$ 时间、$O(E + \text{diam}\cdot n)$ 消息的算法。

**Solution**：**True**。（原文照抄题面里那个多出来的 $d$；按标准结论时间应为 $O(\text{diam}^2)$。）

利用 Problem 10-2（即 PSet 10 第 2 题）的算法，可以在给定的时间与消息界内构造一棵以 $v_0$ 为根的 BFS tree。根进程随后可以 broadcast（广播）一个信号，告知所有进程树已构造完成。接着各进程可以用这棵树 convergecast（汇聚）它们的取值，在消息沿树向上移动的过程中顺带算出 max。broadcast 与 convergecast 两个阶段都不超过构造 BFS 树的时间 / 消息界。

### (k)　[4 points]

> 文件服务器同时保存文件与它的 hash；下载时校验 hash 与文件是否匹配。只要 hash function 抗碰撞，就能安全验证文件未被对手修改。

**Solution**：**False**。这个方案**不安全**：对手可以把文件和**该文件的** hash 一并替换掉，你根本无法分辨。

---

<!-- ===== p5 ===== -->

### (l)　[4 points]

> Alice、Bob、Charlie 各自秘密持有 $a, b, c$ 并公开 $g^a, g^b, g^c \bmod p$，则三人都能算出 $g^{abc} \bmod p$ 作为共享密钥。

**Solution**：**False**。例如 Alice 只知道 $a$、$g^b$、$g^c$，她能算出 $g^{ab}$ 与 $g^{ac}$，但算不出 $g^{abc}$。

### (m)　[4 points]

> 最好的 cache-oblivious algorithm 的 memory transfers 数，总是至少等于同一问题最好的 external-memory algorithm 的传输数。

**Solution**：**True**。用 LRU 把隐式的内存传输**显式化**（make implicit memory transfers explicit），即可把任意 cache-oblivious 算法转换成外存算法，且传输数不变差。

### (n)　[4 points]

> 若某问题存在 time-optimal 的分治算法，该算法在 cache-oblivious model 中关于 memory transfers 也最优。

**Solution**：**False**。反例：**binary search（二分查找）**——它在比较次数意义下是时间最优的，但访存模式对 cache 极不友好（每一层都跳到远处的内存块），在 cache-oblivious model 中远非访存最优。

---

<!-- ===== p6 ===== -->

## Problem 2. Überstructure　[10 points]（1 part）

**Solution**：用一个 **balanced binary search tree**（平衡二叉搜索树）加一个 **hash table**（哈希表）。在平衡 BST 的根节点上**增补**（augment）一个字段，存放当前最小元素的值。

**INSERT**：把元素同时插入平衡 BST 与 hash table。若该元素比当前 min 更小，则更新根节点存放的 min 值。插入树需要 $O(\log n)$ 最坏情况时间，插入 hash table 需要 $O(1)$ 期望摊还时间，合计 $O(\log n)$ expected amortized。（事实上，以高概率，插入 hash table 至多需要 $O(\log n)$。）

**DELETE**：在树和 hash table 中都找到该元素并从两者中删除。按需对树做 rebalance（再平衡），并在**被删除的正是最小元素**时更新根节点的 min 值。删除（含再平衡）花费 $O(\log n)$；求最小元素用 BST 也是 $O(\log n)$。

**FIND-MIN**：直接返回根节点存放的 min 值，$O(1)$ 最坏情况。

**SEARCH**：检查该元素是否存在于 hash table 中，$O(1)$ 期望时间。

> **说明**：原文未单独讨论 SUCCESSOR 的实现细节；按本结构，SUCCESSOR 就在平衡 BST 上做一次 $O(\log n)$ 最坏情况的搜索。

---

<!-- ===== p7 ===== -->

## Problem 3. Meancorp　[15 points]（2 parts）

### (a)　[10 points]

**Solution**：每个节点 $x$ 应当存两个量：

- `x.size` —— 以 $x$ 为根的子树的大小；
- `x.sum` —— 以 $x$ 为根的子树中所有 key 值之和。

对给定的值 $x \gt 0$，令 $S_x$ 为所有**小于等于 $x$** 的 key 构成的集合，令 $A_x$ 与 $B_x$ 分别为 $S_x$ 的**和**与**大小**。

$A_x$ 可以这样算：令 $u$ 为 key 大于 $x$ 的**最小**叶子。在 2-3 tree 上用 SEARCH 从根找到 $u$ 只需 $O(\lg n)$ 时间。现在考察从根到 $u$ 的那条路径 —— 显然 $A_x$ 就是这条路径**左侧**所有叶子之和。因此 $A_x$ 可以通过把路径上每个节点的**左兄弟** $y$ 的 `y.sum` 累加得到。这样的 $y$ 只有 $\lg n$ 个，所以算 $A_x$ 只需 $O(\lg n)$ 时间。

$B_x$ 的算法完全相同，只是累加的不是 `y.sum` 而是 `y.size`。因此算 $B_x$ 也是 $O(\lg n)$ 时间。

所以 AVERAGE($x$) $= A_x / B_x$ 可以在 $O(\lg n)$ 时间内回答。（原文此处印作 “$O(\lg n))$”，多一个右括号。）

### (b)　[5 points]

**Solution**：维护 `x.size` 的做法与 recitation、homework 中讲过的一样。维护 `x.sum` 完全同理：插入节点 $x$ 时，对 $x$ 的**每个祖先** $y$，把 `y.sum` 增加 `x.key`。当某节点分裂（split）时，对分裂出的两个节点及其父节点重新计算 `x.sum` 属性。因此 INSERT 的最坏情况运行时间仍是 $O(\lg n)$。

---

<!-- ===== p8 ===== -->

## Problem 4. Forgetful Forrest　[15 points]（3 parts）

### (a)　[5 points]

**Solution**：这些事件全都相互独立，因此可以直接用 linearity of expectation（期望的线性性）。每个事件被记住的概率是 $1 - 2^{-k}$，所以期望被记住的约会数为

```math
n\left(1 - 2^{-k}\right)
```

### (b)　[5 points]

**Solution**：这个问题等价于「要抛多少次硬币才能以高概率抛出正面」。连续 $k$ 次反面（tails）的概率是 $1/2^k$。因此恰好 $\alpha \lg n$ 次抛硬币就足够，即

```math
k = \alpha \lg n
```

### (c)　[5 points]

**Solution**：我们至少必须发 $k = \Omega(\lg n)$ 次提醒 —— 因为要让**单个**事件以高概率被记住就需要这么多次。

若取 $k = (\alpha + 1)\lg n$ 次提醒，则每个事件被记住的概率是 $1 - 1/n^{\alpha+1}$。由 union bound（并集界），全部事件都被记住的概率是 $1 - 1/n^{\alpha}$。所以所需提醒次数为

```math
k = O(\lg n)
```

---

<!-- ===== p9 ===== -->

## Problem 5. Piano Recital　[15 points]（3 parts）

### (a)　[6 points]

**Solution**：假设存在一组老师与曲子的选择，能学会 $k$ 首曲子。令 $P_k$ 为 $p_i$ 最小的 $k$ 首曲子的集合。如果我们的选择里有一首曲子不属于 $P_k$，那么必定有一首属于 $P_k$ 的曲子不在最终选择中。把**代价较高**的那首（$\notin P_k$）换成**代价较低**的那首（$\in P_k$），新的选择仍然合法 —— 因为如果原来较大的时间需求都能被满足，新的更小的时间需求当然也能被满足。如此反复交换，直到所选曲子全都 $\in P_k$。

同样地，我们也可以不断把老师换成时间更长的那些，直到他们恰是 $t_j$ 最大的 $k$ 位。

---

<!-- ===== p10 ===== -->

### (b)　[5 points]

**Solution**：先把所有老师与曲子**按升序**排好，记两个有序表为 $P$ 与 $T$。可以看出：若存在解，则也存在一个解使 $P_1$ 配 $T_{n-k+1}$、$P_2$ 配 $T_{n-k+2}$，依此类推。

于是对每个 $1 \le i \le k$，贪心算法检查 $P_i$ 与 $T_{n-k+i}$ 的关系：

- 若 $P_i \le T_{n-k+i}$，那么这首曲子**不需要**动用共享（自学）时间；
- 若不是（即 $P_i \gt T_{n-k+i}$），则需要动用 $P_i - T_{n-k+i}$ 的共享时间。

把这些值累加起来。最后，若所需共享时间总量 $\gt T$，返回 false；否则返回 true。

除初始排序外，该过程耗时 $O(k)$。

> **原件笔误**：原文此处写“需要动用 $T_{n-k+i} - P_i$ 的共享时间”，符号方向反了（在 $P_i \gt T_{n-k+i}$ 时该值为负）；上面按正确的 $P_i - T_{n-k+i}$ 译出。

### (c)　[4 points]

**Solution**：注意，若 $k_{\max}$ 是能学会的最大曲目数，那么对任何 $k \le k_{\max}$ 也都能学会 $k$ 首。这提示我们对 $k$ 做 **binary search**。

二分过程中我们尝试 $O(\log n)$ 个不同的 $k$ 值，每次检查花 $O(n)$ 时间，因此二分共 $O(n \log n)$。排序也花 $O(n \log n)$，所以整体为

```math
O(n \log n)
```

---

<!-- ===== p11 ===== -->

## Problem 6. Be the Computer　[14 points]（3 parts）

> 给定 flow network 与初始 flow $f$（各边容量:流量见试题册 Figure 1），执行**一轮** Edmonds–Karp。

### (a)　[5 points]

> 画出 $G$ 关于 $f$ 的 residual graph $G_f$。

**Solution**：见原解答图。

[Figure 1（解答版残量图）：解答在原图布局上重新标注了 15 条边的**残量容量**，印出的数字依次包含 2、2、7、10、1、7、2、2、15、3、14、1、7、1、2、8、13、2、1、4、15、10、16、14 等。**原件在此处只保留了裸数字，箭头方向与哪条数字属于哪条边无法从 PDF 可靠复原**；做题时请按残量图的定义逐边计算：对每条原边 $(u,v)$，正向残量 $= c(u,v) - f(u,v)$，反向残量 $= f(u,v)$（仅当后者 $\gt 0$ 时才画反向边）。]

### (b)　[4 points]

> 列出最短（边数最少）增广路的顶点。

**Solution**：

```math
s \to 3 \to 2 \to 5 \to t
```

或

```math
s \to 3 \to 2 \to 6 \to t
```

---

<!-- ===== p12 ===== -->

### (c)　[5 points]

> 执行这次增广，结果的 flow 值是多少？

**Solution**：**26**。这条增广流（augmenting flow）的值为 **1**。

> **核算（不是原文内容，供核对）**：原 flow 值为 $s$ 出边之和 $4 + 3 + 15 = 22$；增广 1 单位后为 23，与解答给出的 26 不一致 —— 唯一可能的解释是解答把初始 flow 值取作 25 或把某条出边的流量读作别的数。**此处原文数字对不上，请以上课讲义里的同类例题做法为准。**

---

<!-- ===== p13 ===== -->

## Problem 7. Startups are Hard　[20 points]（3 parts）

### (a)　[5 points]

**Solution**：对每个 $k$ 个项目的子集（共 $\binom{n}{k}$ 个），检查是否有某个员工被一个以上项目需要。做法很简单：依次遍历这 $k$ 个项目 $p$，把 $E_p$ 中的员工标记为“需要”，若某个员工被标记**两次**，则该子集失败。只要有一个 $k$ 项目子集可以完成，输出 “yes”，否则输出 “no”。

时间复杂度为 $\binom{n}{k} \cdot m$：一共有 $\binom{n}{k}$ 个大小为 $k$ 的子集，每个子集花 $O(m)$ 时间（除最后一个之外，每个员工只被标记一次）。渐近地就是

```math
\binom{n}{k}\, m
```

### (b)　[5 points]

**Solution**：**不是** fixed-parameter tractable。FPT 算法的要求是 $n^{O(1)} f(k)$ 形式的复杂度；而在我们的运行时间里，$n$ 上的**指数随 $k$ 增长**（$\binom{n}{k}$ 里 $n$ 的次数是 $k$）。

---

<!-- ===== p14 ===== -->

### (c)　[10 points]

**Solution**：令 $T$ 中每个三元组 $(x, y, z)$ 变成一个**项目**，它需要的员工集合为

```math
E_{(x,y,z)} = \{e_x, e_y, e_z\}
```

于是项目数 $n = |T|$，员工集合 $= X \cup Y \cup Z$，员工数 $m = |X| + |Y| + |Z|$。两个问题中的 $k$ 取同一个值。matching 的大小**等于**可完成的项目数 —— 因为两个问题建模的都是 disjo intness（互不相交性）：若能完成 $k$ 个项目，就能找到大小 $k$ 的子集 $S$，反之亦然。该归约耗时多项式时间。

---

<!-- ===== p15 ===== -->

## Problem 8. Load Balancing　[15 points]（2 parts）

### (a)　[5 points]

**Solution**：记 $J_j$ 为机器 $M_j$ 要跑的作业集合，$T_j$ 为 $M_j$ 的总忙碌时间（即 $T_j = \sum_{i \in J_j} t_i$）。初始时 $J_j = \emptyset$，对所有 $j$ 有 $T_j = 0$。

对 $i = 1, \ldots, n$：把作业 $i$ 分配到使 $T_j = \min_{1 \le k \le m} T_k$ 的那台机器 $M_j$ 上 —— 也就是

```math
J_j = J_j \cup \{i\},\qquad T_j = T_j + t_i
```

最后输出各 $J_j$。

用一台按当前总运行时间排序的 min-heap 维护这些机器，可以在 $O(n \lg m)$ 时间内完成。

**Alternative solution**：把作业按**非递增**顺序排序，不妨设排好后依次是 $t_1 \ge t_2 \ge \cdots \ge t_n$，令

```math
J_j = \{t_k : k \equiv j \pmod{m}\}
```

（即按轮转把排好序的作业分给各机器。）这个算法的若干变体（不同的排序顺序与分配方式）同样可行。排序花 $O(n \lg n)$ 时间。

---

<!-- ===== p16 ===== -->

### (b)　[10 points]

**Solution**：最优解的一个下界是

```math
L = \max\left(\frac{1}{m}\sum_{i=1}^{m} t_i,\ \max_{1 \le i \le n} t_i\right)
```

因为最好情况也不过是把作业**按分数**均分，而且总得跑不短于最长那个作业的时间。

现在设 $M_T$ 是运行时间最长的那台机器，$i^*$ 是贪心算法**最后**被加到 $M_T$ 上的作业。令 $T_j^*$ 为分配 $i^*$ **之前**各机器 $j$ 的总运行时间之最小值，即 $T_T^* = \min_j T_j^*$。于是

```math
m \cdot T_T^* \le \sum_{j=1}^{m} T_j^* = \sum_{i \le i^*} t_i \le \sum_{i=1}^{n} t_i \le m \cdot L
```

因此 $T_T^* \le L$。把它们合起来：

```math
T_T = T_T^* + t_{i^*} \le L + t_{i^*} \le 2L \le 2\,\mathrm{OPT}
```

所以这是一个 **2-approximation algorithm**。

**Alternative solution 的证明**：取上面定义的同一个下界 $L$。考虑最长的作业 $t_n$，令 $k \equiv n \bmod m$，并令 $S_k = T_k - t_n$。必须对所有 $j$ 都有 $S_k \le T_j$：对 $j \gt k$，我们只添加了不小于 $S_k$ 中每个元素的元素；对 $j \lt k$，$J_j$ 里有 $a = \lfloor n/m \rfloor$ 个作业，而由于作业已排序，$J_j$ 中前 $a-1$ 个作业都大于 $J_k$ 中前 $a-1$ 个作业，故 $S_k \le T_j$。于是

```math
\sum_{i=1}^{n} t_i = t_n + \sum_{j \ne k} T_j + S_k \ge t_n + m S_k
```

因此 $m S_k \le \sum_{i=1}^{n} t_i$，即 $S_k \le L$。又 $t_n \le L$，故 $t_n + S_k \le 2L \le 2\,\mathrm{OPT}$。

> **原件说明**：原文此段 “$a = im l$ jobs”、以及 $\sum$ 指标 `j=# k` 等均为排版乱码，上面按 $\lfloor n/m \rfloor$ 与该替代解的标准推导重述。

---

<!-- ===== p17 ===== -->

## Problem 9. Distributed Coloring　[20 points]（3 parts）

### (a)　[8 points]

**Solution**：$S$ 中**不可能多于一个**形如 $(v, i)$ 的顶点 —— 因为同一个 $v$ 的所有 $\Delta + 1$ 个副本在 $G'$ 中两两相连，同时取两个就破坏了 independence（独立性）。

下面反设存在某个顶点 $u$，使 $S$ 中**没有**任何形如 $(u, i)$ 的顶点。那么由 maximality（极大性），每个形如 $(u, i)$ 的顶点必定有一个 $G'$ 中的邻居在 $S$ 中。那个邻居不可能是 $(u, *)$ 的形式，所以只能是某个满足 $(u, v) \in E$ 的顶点 $v$ 对应的 $(v, i)$。

于是 $\Delta+1$ 个形如 $(u, i)$ 的顶点，各自都对应一个 $S$ 中形如 $(v, i)$（且 $(u, v) \in E$）的邻居。由于 $u$ 在 $G$ 中至多有 $\Delta$ 个邻居，由 Pigeonhole Principle（抽屉原理），必存在两个不同的下标 $i_1, i_2$ 与**同一个** $v$，使得 $(v, i_1)$ 与 $(v, i_2)$ **都**在 $S$ 中。这与「$S$ 至多含一个形如 $(v, *)$ 的顶点」矛盾。

> **原件表述混乱**：原文此句写成 “$(u, i_1)$ is a $G'$-neighbor of $(v, i_2)$, $(u, i_2)$ is a $G'$-neighbor of $(v, i_1)$”，下标对不上；应为 $(v, i_1)$ 与 $(u, i_1)$ 相邻、$(v, i_2)$ 与 $(u, i_2)$ 相邻。

---

<!-- ===== p18 ===== -->

### (b)　[8 points]

**Solution**：“颜色”从 $\{0, 1, \ldots, \Delta\}$ 中选取。

让 $G$ 的节点**模拟** $G'$ 上的一个 MIS 算法：具体地，$G$ 中顶点 $u$ 对应的进程，同时模拟 $G'$ 中形如 $(u, i)$ 的 $\Delta + 1$ 个节点。算法为 $G'$ 产出一个 MIS $S$，每个 $G$ 的节点得知它模拟的那些节点中哪些落在 $S$ 里。由 (a)，对每个 $G$ 的顶点 $u$，恰好存在唯一的颜色 $i$ 使 $(u, i) \in S$；$u$ 对应的进程就选这个颜色 $i$。

显然这个策略至多用 $\Delta + 1$ 种颜色。要说明 $G$ 中相邻顶点不会同色：反设相邻的 $u$ 与 $v$ 被染成同一颜色 $i$，那就意味着 $(u, i)$ 与 $(v, i)$ **都**在 $S$ 中；但 $(u, i)$ 与 $(v, i)$ 在 $G'$ 中相邻，这与 $S$ 的独立性矛盾。

**Alternative solution**：不少同学的做法是直接在 $G$ 上**依次**跑 $\Delta + 1$ 遍 Luby's MIS。第 $i$ 遍中，胜出者被染成颜色 $i$，然后在跑下一遍之前**只**把这些胜出者删掉。这个做法是对的，但它漏掉了一些关于「相邻两遍如何同步开始」的细节；而且性能比上面的推荐解法差不少。

### (c)　[4 points]

**Solution**：开销就是 $G'$ 上解 MIS 的开销；最后的着色决定是 local（本地的），不需要额外轮次。

**Time（轮数）**：$G'$ 上解 MIS 的期望时间是 $O(\lg(n \cdot \Delta))$ —— 因为 $G'$ 的节点数是 $n(\Delta + 1)$。这个 $O(\lg(n \cdot \Delta))$ 界可化简为

```math
O(\lg n)
```

**Communication（消息数）**：期望消息数为 $O(E \lg n)$ —— 对应 $O(\lg n)$ 轮、每轮在每条边的两个方向上都发消息。

---

<!-- ===== p19 ===== -->

## SCRATCH PAPER（草稿纸）

（空白页。）

---

<!-- ===== p20 ===== -->

## SCRATCH PAPER（草稿纸）

（空白页。）
