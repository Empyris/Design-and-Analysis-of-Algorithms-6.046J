# Quiz 1 — Solutions（小测一 · 官方解答）· 6.046J/18.410J

> **来源注**：MIT 6.046J/18.410J *Design and Analysis of Algorithms*，Spring 2015，Quiz 1 **Solutions**，发布日期 March 16, 2015；授课教师 Profs. Erik Demaine, Srini Devadas, and Nancy Lynch。原件 13 页（末页为 MIT OpenCourseWare 版权页）。原件每页页眉重复 `6.046J/18.410J Quiz 1 Solutions`、`Name` 与页码，以下正文不再重复页眉，仅标注页号。正文中 `Solution:` 后为官方解答原文的译文；`Common mistake:` 为官方列出的**典型错误**，属于解答内容的一部分，逐条保留。

---

<!-- ===== p1 ===== -->

## 封面与考试须知（与试题册同文）

**Design and Analysis of Algorithms（算法设计与分析）**　Massachusetts Institute of Technology　6.046J/18.410J
Profs. Erik Demaine, Srini Devadas, and Nancy Lynch　March 16, 2015

### Quiz 1 Solutions

- 在监考人员指示之前不要打开本册；先通读全部说明。
- 本次 quiz 共 **7 道题**，含若干小问；**120 分钟**，满分 **120 分**。
- 本册共 **12 页**（含本页）。
- **闭卷**；可用**一张**双面 letter 纸（8.5 英寸 × 11 英寸）或 A4 的 crib sheet。
- 不允许 calculators（计算器）或 programmable devices（可编程设备）；手机必须收起。
- 不要浪费时间现场推导课上学过的事实，直接引用课堂结论。
- 要求“give an algorithm”时，用英文或 pseudocode 描述算法，并对 correctness 与 running time 给简短论证。
- 不要在单道题上花过多时间；分值约等于建议分钟数。
- 写出过程，会酌情给 partial credit；评分同时看答案正确性与表达清晰度。书写工整。
- Good luck！

### 计分表

| Problem | Title | Points | Parts |
|---|---|---|---|
| 1 | True or False | 40 | 10 |
| 2 | Fast Fourier Transform | 5 | 1 |
| 3 | Yellow Brick Road | 10 | 1 |
| 4 | Amortized Analysis | 15 | 1 |
| 5 | Verifying Polynomial Multiplication | 15 | 4 |
| 6 | Dynamic Programming | 15 | 2 |
| 7 | Median of Sorted Arrays | 20 | 3 |
| | **Total** | **120** | |

---

<!-- ===== p2 ===== -->

## Problem 1. True or False　[40 points]（10 parts）

> 题目要求：对下列陈述圈出 T 或 F，并简要解释理由。

### (a)　[4 points]

> 在所有区间长度相等的条件下，基于 earliest start time 的 greedy algorithm 总能选出数量最多的 compatible intervals。

**Solution**：**True**。这个算法与 earliest finish time algorithm（最早结束时间算法）**等价**。

### (b)　[4 points]

> weighted interval scheduling 可以用 dynamic programming 在 $O(n \log n)$ 时间内求解。

**Solution**：**True**。该算法在 recitation（复习课）中讲过。

### (c)　[4 points]

> 把数组按每 3 个一组划分、求每组中位数、递归求这些中位数的中位数、partition、再递归，就能得到线性时间的中位数查找算法。

**Solution**：**False**。其递推式为

```math
T(n) = T(n/3) + T(2n/3) + O(n)
```

这个递推**不能**解出 $T(n) = O(n)$ —— 因为 $1/3 + 2/3 = 1$，递归树每一层的代价不再按几何级数衰减，而是每层都保持 $\Theta(n)$，总代价退化到 $\Theta(n \log n)$。要得到线性时间算法，数组必须按**至少 5 个一组**来划分。

### (d)　[4 points]

> 若在 divide-and-conquer convex-hull algorithm 中使用那个显然的 $\Theta(n^2)$ merge algorithm，整体时间复杂度会是 $\Theta(n^2 \log n)$。

**Solution**：**False**。时间复杂度满足递推式

```math
T(n) = 2T(n/2) + \Theta(n^2)
```

由 Master Theorem（主定理）解得 $T(n) = \Theta(n^2)$：合并项 $\Theta(n^2)$ 的代价已经压过递归项，递归树呈几何递减，总代价由根层主导。

### (e)　[4 points]

> Van Emde Boas sort 可以把 $n = \lg u$ 个数在 $O(\lg u \cdot \lg\lg\lg u)$ 时间内排好序。

**Solution**：**False**。插入 vEB 树、再逐个求出所有 successor，总共需要 $n \lg\lg u$ 时间；把 $n = \lg u$ 代入，用 $u$ 表示就是

```math
\lg u \cdot \lg\lg u
```

而题目写的是 $\lg u \cdot \lg\lg\lg u$，量级不符。

---

<!-- ===== p3 ===== -->

### (f)　[4 points]

> 在 $0$ 到 $u-1$ 之间的 $n$ 个整数上，Van Emde Boas 结构以 $O(\lg\lg u)$ 最坏情况时间支持 successor queries，占用 $O(n)$ 空间。

**Solution**：**False**。vEB 树要占用 $\Theta(u)$ 空间，**不是** $O(n)$；否则就必须引入 randomization（随机化）才能把空间压下来。

### (g)　[4 points]

> 在 potential method 中，potential energy 永远不应变成负值。

**Solution**：**True**。若势能允许为负，摊还代价的下界就不再成立 —— 把「未来」的代价预支成负势能，摊还界会失去意义。

### (h)　[4 points]

> 用 linear-time median finding 保证 worst-case $O(n \log n)$ 的 quicksort algorithm，需要 $\Theta(n)$ 辅助空间。

**Solution**：**False**。它可以用 $O(\log n)$ 的 auxiliary space 实现 —— 递归只需要栈上存下每层的划分边界，深度是 $O(\log n)$；中位数查找本身可以原地做。

### (i)　[4 points]

> 在 skip list 中查找以 high probability 花费 $\Theta(\log n)$ 时间，但以非零概率可能花费 $\Omega(2^n)$ 时间。

**Solution**：**True**。skip list 的高度可以取**任意值**（只要随机选择给出了非零概率），因此存在非零概率出现极端高的层数。

**Alternative solution（另一种判分口径）**：也可以判 **False** —— 因为我们可以把 skip list 的高度限制在 $O(n)$ 或 $O(\lg n)$，从而把最坏情况代价压到 $O(n)$。

**Common mistake 1**：认为“每个元素至少被访问一次，所以代价是 $O(n)$”。错在忽略了还要沿 skip list “climb up（向上爬）”。

**Common mistake 2**：认为最坏情况是“没有任何元素被 promote（提升）”，或者“所有元素都提升到同一层” —— 这两种情形下 skip list 会退化成 linked list。

### (j)　[3 points]

> 给定 $H = \{h_1, h_2, h_3\}$，每个 $h$ 把 $U = \{A, B, C, D\}$ 映射到 $\{0, 1, 2\}$，问该函数族是否 universal。

**Solution**：**False**。键 $A$ 与 $C$ 的 collision probability（碰撞概率）是 $2/3$。逐格查表：$h_1(A) = 1,\ h_1(C) = 1$（碰撞）；$h_2(A) = 0,\ h_2(C) = 0$（碰撞）；$h_3(A) = 2,\ h_3(C) = 1$（不碰撞）。因此

```math
\Pr_{h \in H}[h(A) = h(C)] = \frac{2}{3}
```

universal 要求对任意两个不同键有 $\Pr[h(x) = h(y)] \le 1/3$（本表值域大小为 3），$2/3$ 违反该界。

> **原文核对提示**：官方解答原文只写 “A and C collide with probability 2/3” 与结论 False，未逐格列举；上面的表内核对是按题面表格算出的。

---

<!-- ===== p4 ===== -->

## Problem 2. Fast Fourier Transform (FFT)　[5 points]（1 part）

> Ben 取 $a = (0, 1)$、$b = (0, 1)$，两者都表示 $0 + x$，算出
> $A = F(a) = B = F(b) = (1, -1)$，$C = A \ast B = (1, 1)$，$c = F^{-1}(C) = (1, 0)$。
> 于是 $c$ 表示 $1 + 0 \cdot x$，明显错误。用一句话指出错误，不需计算。

**Solution**：所得多项式是 **2 次**的，所以 Ben 必须给 $a$ 与 $b$ 补零（pad with zeroes）—— 或者等价地说，Ben 至少需要 **3 个采样点**才能做这次 FFT。他只用 2 个采样点，长度不足以承载 2 次乘积的 3 个系数，混叠（aliasing）把真实结果卷了回来。

下面给出正确的计算（解答不要求写出来）。取 $a = b = (0, 1, 0, 0)$，则

```math
A = F(a) = B = F(b) = (1, -i, -1, i)
```

```math
C = A \ast B = (1, -1, 1, -1)
```

```math
c = F^{-1}(C) = (0, 0, 1, 0)
```

它表示 $x^2$，正确。取 $a = b = (0, 1, 0)$ 也可以。

**Common mistake 1**：把 $A \ast B$ 当成 convolution（卷积）来算 —— 在频域这一步应当是 **element-wise multiplication（逐点相乘）**。

**Common mistake 2**：认为 Ben 应当把 $b$ 反转（reverse）。

这两种错误都混淆了 convolution、polynomial multiplication 与 FFT 计算之间的关系。若**直接**（不用 FFT）计算 convolution，确实需要把第二个向量反转。FFT 提供了更快的路径来计算 convolution 与 polynomial multiplication（这两件事是同一件事）：用 FFT 时应当对两个**原始**向量做变换（不做反转），变换之后只做 element-wise multiplication（而不是 convolution）—— 这一步 Ben 做对了。

---

<!-- ===== p5 ===== -->

## Problem 3. Yellow Brick Road　[10 points]（1 part）

> 维护按时间排序的 $n$ 个事件 $e_0, e_1, \ldots, e_{n-1}$；支持 `MARK-YELLOW(i)`、`MARK-GREY(i)`、`NEXT-YELLOW(i)`（找出最小的 $j \gt i$ 使 $e_j$ 为黄色）。要求最坏情况时间尽可能快。

**Solution**：初始化需要 $O(n \lg\lg n)$ 时间，把所有黄色元素插入一棵 vEB tree（van Emde Boas 树）$V$。

更重要的是，每个操作只需 $O(\lg\lg n)$ 时间：

- 用户要求 `MARK-YELLOW(i)` 时，调用 `V.insert(i)`，耗时 $O(\lg\lg n)$；
- 用户要求 `MARK-GREY(i)` 时，调用 `V.delete(i)`，耗时 $O(\lg\lg n)$；
- 用户要求 `NEXT-YELLOW(i)` 时，调用 `V.successor(i)`，耗时 $O(\lg\lg n)$。

另一个较慢的解法用 AVL tree 代替 vEB 树，每个操作 $O(\lg n)$。

**Common mistake 1**：声称操作耗时 $O(\lg\lg u)$。本题的 universe 大小**恰好是 $n$**，而 $u$ 这个符号在题面里根本没有定义。

**Common mistake 2**：把黄色与灰色元素**插入同一个**数据结构，却不加 augmentation（增广信息）来记录“子树里是否还存在黄色元素”。这样 `NEXT-YELLOW` 的最坏情况会退化到 $O(n)$。

**Common mistake 3**：用 skip list 记录所有黄色元素。某些操作会是 $O(\lg n)$ with high probability，但 worst case 是 $O(n)$。

**Common mistake 4**：用层数上限为 2 的 skip list、doubly linked list（双向链表）或 hash table。某些操作最坏情况为 $O(n)$。

---

<!-- ===== p6 ===== -->

## Problem 4. Amortized Analysis　[15 points]（1 part）

> 维护 $n$ 个互不相同整数的集合 $S$，支持 `INSERT(x, S)` 与 `REMOVE-BOTTOM-HALF(S)`（删除最小的 $\frac{n}{2}$ 个整数）。要求给出算法与两操作的最坏情况复杂度，再做摊还分析使插入摊还 $O(1)$、删除摊还常数。

**Solution**：

用一个 **singly linked list（单链表）**存这些整数。

- 实现 `INSERT(x, S)`：把新整数追加到链表末尾，耗时 $\Theta(1)$。
- 实现 `REMOVE-BOTTOM-HALF(S)`：用课上讲过的 median finding algorithm 找出中位数，然后再遍历一遍链表，删掉所有**小于或等于**中位数的数，耗时 $\Theta(n)$。

设 `REMOVE-BOTTOM-HALF(S)` 的运行时间被 $cn$ 界住（$c$ 为常数）。做摊还分析，取势函数

```math
\Phi = 2cn
```

于是**一次插入**的摊还代价是

```math
1 + \Delta\Phi = 1 + 2c = \Theta(1)
```

而 **`REMOVE-BOTTOM-HALF(S)`** 的摊还代价是

```math
cn + \Delta\Phi = cn + \left(-2c \times \frac{n}{2}\right) = 0
```

这里 $\Delta\Phi = -2c \cdot \frac{n}{2} = -cn$，恰好抵消掉删除操作本身的 $\Theta(n)$ 代价 —— 因为删除掉一半元素后，势能随之降了一半。

---

<!-- ===== p7 ===== -->

## Problem 5. Verifying Polynomial Multiplication　[15 points]（4 parts）

> 给定
> $p(x) = a_n x^n + a_{n-1} x^{n-1} + \cdots + a_0$，
> $q(x) = b_n x^n + b_{n-1} x^{n-1} + \cdots + b_0$，
> $r(x) = c_{2n} x^{2n} + c_{2n-1} x^{2n-1} + \cdots + c_0$，
> 检验是否对所有 $x$ 有 $p(x) \cdot q(x) = r(x)$。用 FFT 可在 $O(n \log n)$ 内完成；本题要求用 randomization 做到 $O(n)$。

### (a)　[5 points]

> 描述一个 $O(n)$ 时间的随机化算法：两边相等时输出 YES；不相等时以至少 $\frac{1}{2}$ 的概率输出 NO。

**Solution**：从 $[1, 4n]$ 中随机取一个值 $a$，检查是否

```math
p(a) q(a) = r(a)
```

若两边相等则输出 **YES**，否则输出 **NO**。三个次数为 $O(n)$ 的多项式在单点求值各需 $O(n)$（Horner 法则），所以总运行时间是 $O(n)$。

### (b)　[2 points]

> 证明算法满足性质 1。

**Solution**：如果对一切 $x$ 都有 $p(x) \cdot q(x) = r(x)$，那么对**任意**输入 $a$，两边求值当然相同，于是算法必然输出 YES。

---

<!-- ===== p8 ===== -->

### (c)　[3 points]

> 证明算法满足性质 2。（提示：$d$ 次多项式至多有 $d$ 个根。）

**Solution**：令

```math
s(x) = r(x) - p(x) \cdot q(x)
```

它是一个**次数为 $2n$** 的多项式（$r$ 的次数是 $2n$，$p \cdot q$ 的次数也是 $2n$，最高次项可能抵消，故次数不超过 $2n$），因此至多有 $2n$ 个根。于是

```math
\Pr\{s(a) = 0\} \le \frac{2n}{4n} = \frac{1}{2}
```

因为 $a$ 是从大小为 $4n$ 的集合里均匀选出的 —— 只有恰好踩中那至多 $2n$ 个根时算法才会误判。

### (d)　[5 points]

> 设计一个以至少 $1 - \varepsilon$ 的概率正确的随机化算法，用 $n$ 与 $1/\varepsilon$ 分析。

**Solution**：把 (a) 部分**重复运行 $m$ 次**，当且仅当**所有** $m$ 次都输出 YES 时才输出 YES。也就是说，用重复（repetition）来放大成功概率。

单次检验的失败概率至多 $\frac{1}{2}$，重复 $m$ 次后（各次独立取随机点）失败概率至多 $\left(\frac{1}{2}\right)^m$。要让它不超过 $\varepsilon$，需

```math
\left(\frac{1}{2}\right)^m \le \varepsilon
\quad\Longrightarrow\quad
m \ge \log \frac{1}{\varepsilon}
```

总运行时间为 $O(n \log(1/\varepsilon))$。

---

<!-- ===== p9 ===== -->

## Problem 6. Dynamic Programming　[15 points]（2 parts）

> 菜园为 $n$ 行 $m$ 列网格，格子 $(i,j)$ 的食材 tastiness 为正数 $T_{i,j}$。站在 $(i,j)$ 上，从相对该格的四个象限各挑一种食材，菜品 tastiness 为四者之积。要求 $O(nm)$ 的 DP 算法。

### (a)　[10 points]

> 定义 $TL_{i,j} = \max\{T_{a,b} \mid 1 \le a \le i,\ 1 \le b \le j\}$，对 $1 \lt i \lt n$、$1 \lt j \lt m$ 在 $O(nm)$ 内求出所有 $TL_{i,j}$。

**Solution**：计算 $TL_{i,j}$ 时，注意到最大值可能就取在格子 $(i, j)$ 本身；如果不是，它必定落在从 $(1,1)$ 到 $(i, j-1)$ 的矩形里，或者落在从 $(1,1)$ 到 $(i-1, j)$ 的矩形里，或者两者都可行。这三种**相互重叠**的情形合起来覆盖了我们要求的那个矩形。于是有递推式

```math
TL_{i,j} = \max\{T_{i,j},\ TL_{i-1,j},\ TL_{i,j-1}\}
```

**Base cases（边界情形）**：对所有合法的 $i, j$，取

```math
TL_{0,j} = TL_{i,0} = 0
```

每个状态的计算是 $O(1)$ 时间；共有 $nm$ 个状态，所以整个算法是 $O(nm)$。

---

<!-- ===== p10 ===== -->

### (b)　[5 points]

> 利用 (a) 的想法得到 $O(nm)$ 的“最美味菜品”算法。

**Solution**：(a) 中我们算的是 **top-left 象限**的 range maximum（区间最大值）。其余三个象限可以类似地定义区间最大值：

```math
BL_{i,j} = \max\{T_{a,b} \mid i \le a \le n,\ 1 \le b \le j\}
```

```math
TR_{i,j} = \max\{T_{a,b} \mid 1 \le a \le i,\ j \le b \le m\}
```

```math
BR_{i,j} = \max\{T_{a,b} \mid i \le a \le n,\ j \le b \le m\}
```

每一个都能仿照 $TL$ 的做法在 $O(nm)$ 时间内算出（只是扫描方向改成从右下往左上 / 从右上往左下等）。

要计算 Child 教授站在格子 $(i, j)$（$1 \lt i \lt n$，$1 \lt j \lt m$）时能做出的最美味菜品，现在只需计算乘积

```math
TL_{i-1,\,j-1} \cdot BL_{i+1,\,j-1} \cdot TR_{i-1,\,j+1} \cdot BR_{i+1,\,j+1}
```

然后取所有乘积中的最大值。这一步可以在 $O(nm)$ 时间内完成（枚举所有候选站位，每个 $O(1)$）。

---

<!-- ===== p11 ===== -->

## Problem 7. Median of two sorted arrays　[20 points]（3 parts）

> 给定两个已排序、互不相交的数组 $A$（大小 $m$）、$B$（大小 $n$），求所有数的中位数。

### (a)　[3 points]

> 给出 $\Theta(m+n)$ 的朴素算法。

**Solution**：把两个已排序数组 merge（合并）起来（耗时 $O(m+n)$），然后用 linear-time selection（线性时间选择）求中位数。

### (b)　[10 points]

> 若 $m = n$，给出 $\Theta(\lg n)$ 的算法。

**Solution**：取 $A$ 的中位数 $m_1$ 与 $B$ 的中位数 $m_2$。

- 若 $m_1 = m_2$，直接返回 $m_1$。
- 若 $m_1 \gt m_2$，删掉 $A$ 的后半段与 $B$ 的前半段。
- 若 $m_1 \lt m_2$，情形对称。

这样我们得到两个规模为 $n/2$ 的子数组，重复上述过程，直到两个数组都小于某个常数为止。每次规模减半，故递归深度为 $\Theta(\lg n)$。

---

<!-- ===== p12 ===== -->

### (c)　[7 points]

> 对任意 $m, n$ 给出 $O(\lg(\min\{m, n\}))$ 的算法。

**Solution**：不失一般性（without loss of generality）设 $|A| = m \gt n = |B|$。我们可以安全地删掉

```math
A\left[0 : \frac{m-n}{2}\right]
\quad\text{与}\quad
A\left[\frac{m+n}{2} : m-1\right]
```

因为这些元素中**任何一个都不可能是** $A + B$ 的中位数 —— 它们前面（或后面）已经堆了太多必然排在中位数之前（或之后）的元素。经过这一步，我们得到两个大小约为 $n$ 的数组，然后运行 (b) 部分的算法。复杂度为 $\Theta(\lg(\min\{m, n\}))$。
