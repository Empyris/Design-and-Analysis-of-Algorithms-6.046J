# Quiz 1（小测一）· 6.046J/18.410J Design and Analysis of Algorithms

> **来源注**：MIT 6.046J/18.410J *Design and Analysis of Algorithms*，Spring 2015，Quiz 1，考试日期 March 12, 2015；授课教师 Profs. Erik Demaine, Srini Devadas, and Nancy Lynch。原件 12 页（第 13 页为 MIT OpenCourseWare 版权页）。原件每页页眉依次重复 `6.046J/18.410J Quiz 1`、`Name` 与页码 —— 以下正文不再重复页眉，仅在每页开头标注页号。

---

<!-- ===== p1 ===== -->

## 封面与考试须知

**Design and Analysis of Algorithms（算法设计与分析）**
Massachusetts Institute of Technology（麻省理工学院）　6.046J/18.410J
Profs. Erik Demaine, Srini Devadas, and Nancy Lynch
March 12, 2015

### Quiz 1

- 在监考人员指示你打开之前，**不要打开**这本试题册。先通读全部说明。
- 本次 quiz 共 **7 道题**，含若干小问。你有 **120 分钟**，满分 **120 分**。
- 本试题册共 **12 页**（含本页）。
- 本次 quiz 为 **closed book（闭卷）**。你可以使用**一张**双面 letter 纸（8.5 英寸 × 11 英寸）或 A4 的 crib sheet（备忘小抄）。
- **不允许**使用 calculators（计算器）或 programmable devices（可编程设备）。手机必须收起。
- 不要浪费时间现场推导我们课上讲过的事实，直接引用课堂结论即可。
- 当本题要求你“give an algorithm（给出算法）”时，用**英文或 pseudocode（伪代码）**描述你的算法，并对 correctness（正确性）与 running time（运行时间）给出简短论证。除非有助于把解释讲清楚，否则**不需要**画图或举例。
- 不要在**任何单道题**上花过多时间。一般地，一道题的分值就是建议你花在上面的分钟数。
- **写出你的过程**，因为会给出 partial credit（部分分）。评分不仅看答案是否正确，也看你表达得是否清楚。请书写工整。
- Good luck（祝好运）！

### 计分表

| Problem | Title | Points | Parts | Grade | Initials |
|---|---|---|---|---|---|
| 1 | True or False（判断题） | 40 | 10 | | |
| 2 | Fast Fourier Transform（快速傅里叶变换） | 5 | 1 | | |
| 3 | Yellow Brick Road（黄砖路） | 10 | 1 | | |
| 4 | Amortized Analysis（摊还分析） | 15 | 1 | | |
| 5 | Verifying Polynomial Multiplication（验证多项式乘法） | 15 | 4 | | |
| 6 | Dynamic Programming（动态规划） | 15 | 2 | | |
| 7 | Median of Sorted Arrays（有序数组的中位数） | 20 | 3 | | |
| | **Total** | **120** | | | |

Name（姓名）：_______________

---

<!-- ===== p2 ===== -->

## Problem 1. True or False（判断题）　[40 points]（10 parts）

**要求**：对下列每个陈述圈出 **T** 或 **F**，以表明该陈述为真或为假，并简要解释理由（briefly explain why）。

### (a)　T　F　[4 points]

在**所有区间长度相等**（all equal-sized intervals）的前提下，基于最早开始时间（earliest start time）的 greedy algorithm（贪心算法）总能选出数量最多的 compatible intervals（相容区间）。

### (b)　T　F　[4 points]

weighted interval scheduling（加权区间调度）问题可以用 dynamic programming（动态规划）在 $O(n \log n)$ 时间内求解。

### (c)　T　F　[4 points]

如果把一个数组划分成**每 3 个一组**，求出每组的中位数，再递归地求这些中位数的中位数，然后 partition（划分），再递归下去，那么我们可以得到一个**线性时间**的 median-finding algorithm（中位数查找算法）。

### (d)　T　F　[4 points]

如果在 divide-and-conquer convex-hull algorithm（分治凸包算法）中使用那个显然的 $\Theta(n^2)$ merge algorithm（合并算法），那么整体的时间复杂度会是 $\Theta(n^2 \log n)$。

### (e)　T　F　[4 points]

Van Emde Boas sort（先把所有数插入、找出最小值，然后反复调用 SUCCESSOR）可以把 $n = \lg u$ 个数在 $O(\lg u \cdot \lg\lg\lg u)$ 时间内排好序。

---

<!-- ===== p3 ===== -->

### (f)　T　F　[4 points]

在 $0$ 到 $u-1$ 之间的 $n$ 个整数上，Van Emde Boas 结构支持 successor queries（后继查询），worst-case time（最坏情况时间）为 $O(\lg\lg u)$，占用 $O(n)$ space（空间）。

### (g)　T　F　[4 points]

在用于 amortized analysis（摊还分析）的 potential method（势能方法）中，potential energy（势能）**永远不应变成负值**。

### (h)　T　F　[4 points]

使用 linear-time median finding（线性时间中位数查找）从而在 worst-case $O(n \log n)$ 时间内运行的 quicksort algorithm（快速排序算法），需要 $\Theta(n)$ 的 auxiliary space（辅助空间）。

### (i)　T　F　[4 points]

在 skip list（跳表）中查找，以 high probability（高概率）花费 $\Theta(\log n)$ 时间，但**以非零概率**可能花费 $\Omega(2^n)$ 时间。

### (j)　T　F　[3 points]

下面这组 hash functions（哈希函数）$H = \{h_1, h_2, h_3\}$ 是 universal（全域的）：其中每个 hash function 都按下表把 key universe（键全域）$U = \{A, B, C, D\}$ 映射到值域 $\{0, 1, 2\}$。

| $x$ | $A$ | $B$ | $C$ | $D$ |
|---|---|---|---|---|
| $h_1(x)$ | 1 | 0 | 1 | 1 |
| $h_2(x)$ | 0 | 1 | 0 | 1 |
| $h_3(x)$ | 2 | 2 | 1 | 0 |

---

<!-- ===== p4 ===== -->

## Problem 2. Fast Fourier Transform (FFT)（快速傅里叶变换）　[5 points]（1 part）

Ben Bitdiddle 想用 FFT 把两个多项式相乘。在他那个平凡例子中，Ben 取

```math
a = (0, 1), \qquad b = (0, 1)
```

两者都表示多项式 $0 + x$，然后他算出：

```math
A = F(a) = B = F(b) = (1, -1)
```

```math
C = A \ast B = (1, 1)
```

```math
c = F^{-1}(C) = (1, 0)
```

于是 $c$ 表示 $1 + 0 \cdot x$ —— 这显然是错的。

**要求**：用**一句话**指出 Ben 的错误所在，不需要任何计算。（Ben 发誓说 FFT 变换 $F$ 与逆 FFT 变换 $F^{-1}$ 他都算对了。）

---

<!-- ===== p5 ===== -->

## Problem 3. Yellow Brick Road（黄砖路）　[10 points]（1 part）

Gale 教授正在开发一款新的 Facebook 应用，名为“Yellow Brick Road”，用来维护用户的时间线（timeline）；这里时间线表示为按时间排序的 $n$ 个（不可变的）事件列表

```math
e_0, e_1, \ldots, e_{n-1}
```

（在 Facebook 里，事件永远不能被删除；本题中也不必担心插入操作。）这款应用允许用户把某个事件 $e_i$ 标记为 **yellow（黄色，重要）**或者 **grey（灰色，不重要）**；初始时所有事件都是灰色。应用还允许用户跳到**当前屏幕上事件 $e_i$（它可能是黄色也可能是灰色）之后的下一个黄色事件**。

更形式化地，你必须支持以下操作：

1. `MARK-YELLOW(i)`：把 $e_i$ 标为黄色。
2. `MARK-GREY(i)`：把 $e_i$ 标为灰色。
3. `NEXT-YELLOW(i)`：找出满足 $j \gt i$ 且 $e_j$ 为黄色的最小下标 $j$。

**要求**：给出你能设计出的**最快**数据结构来解决这个问题，衡量标准是 worst-case time（最坏情况时间）。你的数据结构越快越好。

**Hint（提示）**：用你在 6.006 或 6.046 中见过的某个 data structure 作为 building block（构建模块）。

---

<!-- ===== p6 ===== -->

## Problem 4. Amortized Analysis（摊还分析）　[15 points]（1 part）

设计一个 data structure，维护一个包含 $n$ 个**互不相同**整数的集合 $S$，并支持以下两种操作：

1. `INSERT(x, S)`：把整数 $x$ 插入 $S$。
2. `REMOVE-BOTTOM-HALF(S)`：从 $S$ 中删除**最小的** $\frac{n}{2}$ 个整数。

**要求**：描述你的算法，并给出这两种操作的 worst-case time complexity（最坏情况时间复杂度）。然后做一个 amortized analysis（摊还分析），使 `INSERT(x, S)` 的 amortized（摊还）时间为 $O(1)$，而 `REMOVE-BOTTOM-HALF(S)` 的摊还时间为常数。

---

<!-- ===== p7 ===== -->

## Problem 5. Verifying Polynomial Multiplication（验证多项式乘法）　[15 points]（4 parts）

本题探讨**如何校验两个多项式乘积**。具体来说，给定三个多项式：

```math
p(x) = a_n x^n + a_{n-1} x^{n-1} + \cdots + a_0
```

```math
q(x) = b_n x^n + b_{n-1} x^{n-1} + \cdots + b_0
```

```math
r(x) = c_{2n} x^{2n} + c_{2n-1} x^{2n-1} + \cdots + c_0
```

我们要检验是否**对所有** $x$ 都有

```math
p(x) \cdot q(x) = r(x)
```

借助 FFT，我们可以直接把 $p(x) \cdot q(x)$ 算出来，并在 $O(n \log n)$ 时间内完成校验。本题的目标则相反：**用 randomization（随机化）做到 $O(n)$ 时间**。

### (a)　[5 points]

描述一个 $O(n)$ 时间的随机化算法来检验是否 $p(x) \cdot q(x) = r(x)$，并且满足以下两条性质：

1. 如果两边**相等**，算法输出 **YES**。
2. 如果两边**不相等**，算法以**至少** $\frac{1}{2}$ 的概率输出 **NO**。

### (b)　[2 points]

证明你的算法满足**性质 1**。

---

<!-- ===== p8 ===== -->

### (c)　[3 points]

证明你的算法满足**性质 2**。

**Hint（提示）**：回想 Fundamental Theorem of Algebra（代数基本定理）：一个 $d$ 次多项式**至多**有 $d$ 个根（roots）。

### (d)　[5 points]

设计一个随机化算法来检验是否 $p(x) \cdot q(x) = r(x)$，要求它以**至少** $1 - \varepsilon$ 的概率正确。用 $n$ 与 $1/\varepsilon$ 来分析你的算法。

---

<!-- ===== p9 ===== -->

## Problem 6. Dynamic Programming（动态规划）　[15 points]（2 parts）

Child 教授正用她的菜园做菜。菜园排布成一个 $n$ 行 $m$ 列的 grid（网格）。每个格子 $(i, j)$（$1 \le i \le n$，$1 \le j \le m$）里长着一种食材，其 tastiness（美味度）由正值 $T_{i,j}$ 给出。Child 教授不喜欢“照菜谱做菜”。为了准备晚餐，她会站在某个格子 $(i, j)$ 上，并从**相对于该格子的四个象限**中各挑一种食材。她那道菜的 tastiness 是所选四种食材 tastiness 的**乘积**。

**要求**：帮 Child 教授找出一个 $O(nm)$ 的 dynamic programming 算法，使她那道菜的 tastiness 最大。

这里相对于格子 $(i, j)$ 的四个象限定义如下：

```math
\text{top-left} = \{\text{all cells } (a, b) \mid a \lt i,\ b \lt j\}
```

```math
\text{bottom-left} = \{\text{all cells } (a, b) \mid a \gt i,\ b \lt j\}
```

```math
\text{top-right} = \{\text{all cells } (a, b) \mid a \lt i,\ b \gt j\}
```

```math
\text{bottom-right} = \{\text{all cells } (a, b) \mid a \gt i,\ b \gt j\}
```

由于 Child 教授需要让四个象限都非空，她只能站在满足 $1 \lt i \lt n$ 且 $1 \lt j \lt m$ 的格子 $(i, j)$ 上。

### (a)　[10 points]

定义 $TL_{i,j}$ 为格子 $(i, j)$ 的 **top-left（左上）象限**中的最大 tastiness 值：

```math
TL_{i,j} = \max\{T_{a,b} \mid 1 \le a \le i,\ 1 \le b \le j\}
```

找出一个 dynamic programming 算法，在 $O(nm)$ 时间内对所有 $1 \lt i \lt n$ 与 $1 \lt j \lt m$ 计算 $TL_{i,j}$。

---

<!-- ===== p10 ===== -->

### (b)　[5 points]

利用 (a) 中的想法，得到一个 $O(nm)$ 的算法来找出 tastiest dish（最美味的菜）。

---

<!-- ===== p11 ===== -->

## Problem 7. Median of two sorted arrays（两个有序数组的中位数）　[20 points]（3 parts）

求一个已排序数组的中位数很容易：返回中间那个元素即可。但如果给你**两个**已排序数组 $A$ 与 $B$，大小分别为 $m$ 与 $n$，而你要找出 $A$ 与 $B$ 中**所有数**的中位数呢？你可以假定 $A$ 与 $B$ 是 disjoint（不相交）的。

### (a)　[3 points]

给出一个运行时间为 $\Theta(m + n)$ 的 naive（朴素）算法。

### (b)　[10 points]

如果 $m = n$，给出一个运行时间为 $\Theta(\lg n)$ 的算法。

---

<!-- ===== p12 ===== -->

### (c)　[7 points]

对任意 $m$ 与 $n$，给出一个运行时间为 $O(\lg(\min\{m, n\}))$ 的算法。

**Don't spend too much time on this question!（不要在这道题上花太多时间！）**
