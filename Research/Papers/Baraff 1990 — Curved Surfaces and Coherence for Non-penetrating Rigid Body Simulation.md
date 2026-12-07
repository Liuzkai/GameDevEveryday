---
type: paper
title: "Curved Surfaces and Coherence for Non-penetrating Rigid Body Simulation"
authors: ["David Baraff"]
year: 1990
published: "1990-08（SIGGRAPH '90, Dallas）"
venue: "ACM SIGGRAPH 1990；Computer Graphics 24(4):19–28，10 页"
url: "https://www.cs.cmu.edu/~baraff/papers/sig90.pdf"
code: "论文未给"
project_page: ""
category: ["Physics", "Contact Dynamics", "Rigid Body Dynamics", "Collision Detection", "Constraint Solving", "Historical"]
importance: A
historical_importance: 4
game_relevance: 5
production_readiness: "Industry Adopted（**见证者/缓存**这条线被所有引擎吸收；标题里那个曲面解析力公式没有——它在平面贴平面处退化，见 Limitations）"
user_level: Normal
status: unread
aliases: [Baraff 1990, Curved Surfaces, Coherence, 几何连贯, witness, 见证者, extreme distance, 极值距离, 特征函数, characteristic function]
tags: [physics, contact, collision-detection, coherence, caching, siggraph-1990]
---

# Baraff 1990 — 缓存有两种：一种能查票，一种只能被相信

## TL;DR

**标题有两个词，论文的两半分得很干净，而且只有后一半活了下来。**

- **Curved Surfaces**：把接触力公式从多面体推广到"任意二阶可微曲面 + 切向完全自由"。做法是把约束函数 $\chi$ 在穿透时改用**极值距离**（而不是最小距离），于是 $\chi$ 在三种状态下连续可微。**但附录 E 自己承认：两个曲面在极值点处的高斯曲率若都趋零（平面贴平面），雅可比行列式趋零，$\dot p_a,\dot p_b$ 发散。**——**公式恰好在最常见的那种接触上退化。**
- **Coherence**：把上一帧算出来的**见证者**（witness）当这一帧的起点。命中率 **99.21% / 99.60%**（Table 1 两次仿真）。**这一半没有退化问题，它成了之后三十六年所有引擎的窄相骨架。**

三个可以搬走的判据：

1. **最小距离答不了"多深"。** 穿透后最小距离恒为 0（图 4 右侧那个 `min. dist. = 0` 就是陷阱），且它在刚接触那一刻不可微。要一个在"分离 / 接触 / 穿透"三态下都连续可微的量，只能分段换定义。
2. **缓存有两种：能查票的证书，和只能被相信的初值。** 本文缓存的是分离平面所嵌的面/边、极值点及其速度——**这些都能花 $O(n)$ 或次线性时间重新验一遍**。[[Catto 2005 — Iterative Dynamics with Temporal Coherence|Catto 2005]] 缓存的 $\lambda$ 验不了，错了只表现为"这一帧没解完"。**同样是跨帧复用，风险差一个量级。**
3. **有摩擦的 LCP 是 NP-hard 这件事，1990 年就写下来了。** 原文 §3：无摩擦 ⇒ PSD ⇒ 有高效算法（并**当场撤回自己 1989 年的启发式解法**）；有摩擦 ⇒ 非 PSD ⇒ NP-hard ⇒ *"heuristic solution methods may indeed be necessary for practical simulations"*。**工程界 2005 年做的那个选择，在 1990 年已经被作者本人授权过一次。**

## Problem

### 一、两个问题被塞进同一篇论文

非穿透刚体仿真永远由两块组成，本文开头就把它们并列：

1. **碰撞与接触的检测**（谁跟谁碰上了，碰在哪）；
2. **接触力的确定**（碰上了，力多大）。

多面体的第 2 块在 1989 年已被**作者自己**做到"最一般的形式"——切向完全自由（本文 [1]；*Analytical Methods for Dynamic Simulation of Non-penetrating Rigid Bodies*，SIGGRAPH '89。**本库无该篇页面**，今天的认识来自本文 §1–§3 的一手转述与 [[Baraff 1991 — Coping with Friction for Non-penetrating Rigid Body Simulation|Baraff 1991]] 的回溯）。**曲面不行**。原文把已有的曲面解法一句话清点掉：

> *For example, if two curved surfaces are restricted to roll without slipping, the contact force between them is easily determined. Similar restrictions such as rolling with a specified slip velocity also have simple analytical solutions.*

也就是说：**曲面上，以前只解得出"滚而不滑"和"给定了滑移速度"这两种被绑住的情况。切向自由的一般情形没有解。**

> *The general case of non-penetration between curved surfaces without any constraint on the tangential movement poses a much more difficult problem; the extension from polyhedra to curved surfaces is not straightforward. We present a formulation of the contact forces between curved surfaces that are completely unconstrained in their tangential movement. **We have not encountered a formulation for this problem in any previous literature.***

### 二、第 1 块的困难不是"算得慢"，是"问题被问错了"

第二块难在数学，第一块难在**问题的形状**。原文对计算几何与机器人两个邻居各给了一句判词，两句都很锋利：

> *In both cases, the emphasis is on developing the best algorithm for solving a single problem, either static or dynamic. In contrast, dynamic simulation involves the solution of a sequence of static problems, one per time step.*

**"单个问题的最优算法"与"一串相关问题的最优算法"不是同一个问题。** 这是全文的枢纽，也是 Coherence 那一半存在的理由。

于是它顺手把当时最强的距离算法（Gilbert–Johnson–Keerthi 1988，本文 [8]）放到一边，理由只有一句：

> *However, we are not interested in the value of the minimum distance per se.*

**不是 GJK 不够快，是它答的那个问题不是这里要问的**——这一点在下一节变成整个曲面力公式的入口。

## Historical Context

1990 年这个位置，前后左右的牌是这样摆的：

| 年 | 工作 | 它把"接触"当成什么 |
|---|---|---|
| 1987 | Featherstone《Robot Dynamics Algorithms》（本文 [6]） | 约束方程的**标准推导**——本文 §3 直接引用它做回顾 |
| 1988 | Cundall，DEM 的分离平面更新（[5]） | 已经在**跨步更新**分离平面了，但靠"数值方法逐步修正等距关系"，不是靠缓存 |
| 1988 | Moore & Wilhelms，碰撞检测与响应（[13]） | 二分法求碰撞时刻——本文 §8 的对照组 |
| 1988 | Gilbert–Johnson–Keerthi（[8]） | 最小距离的**最优单例算法**——被本文以"问错了问题"绕开 |
| 1989 | Baraff，解析法（[1]） | 多面体 + 切向自由做到头；**解 LCP 用的是启发式** |
| **1990** | **本文** | **曲面力公式 + 见证者缓存**；**同时撤回 1989 的启发式**（见下） |
| 1990 | Baraff，TR 90-1112（本文 [2]） | **有摩擦的不一致性判定 NP-完全**——以技术报告形式先在本文被引用 |
| 1991 | Baraff，SIGGRAPH '91 | 上一条正式发表 + 摩擦的两个近似（$\varepsilon$ 正则 / 盒式锥） |

**这张表里有一处需要更正本库的旧账。** [[Contact Dynamics]] 的时间线把"一致性判定 NP-完全"记在 **1991**。本文 §3 的原文是：

> *A recent result [2] shows that finding a solution to equation (6) in the presence of friction is also NP-hard.*

而 [2] 是 **Cornell TR 90-1112, 1990**。所以准确的说法是：**结论 1990 年就有了（技术报告），1991 年才是期刊/会议版**。**这不是小事**——它意味着本文作者在写这篇论文时，已经知道"有摩擦就别想解对"，而他仍然在同一篇论文里给出了曲面力公式。**知道路被堵死之后仍然把路修到最后一米，是这篇论文的性格。**

### 一个自我撤回，值得单独记

§3 在推导完 $\chi\ge0 \Rightarrow \ddot\chi\ge0 \Rightarrow f\ddot\chi=0$ 之后，作者的立场是这样转的：

> 无摩擦时，式 (6) 是 **PSD 线性互补问题**，也等价于 PSD 二次规划；*Efficient numerical algorithms exist … and **we advocate their use over the heuristic solution method**.*
>
> 有摩擦时，*it is known that equation (6) is no longer necessarily PSD. Finding the solution of a non-PSD linear complementarity problem or quadratic program is **NP-hard**.* ⇒ *Thus, **heuristic solution methods may indeed be necessary** for practical simulations.*

**"我们以前提的启发式"（指 1989）在无摩擦的情形下被作者自己否掉了，只在有摩擦的情形下被"赦免"。** 这条赦免令是后来十五年工程实践的全部法理依据——[[Catto 2005 — Iterative Dynamics with Temporal Coherence|Catto 2005]] 只写了 *We wish to avoid the NP-hard problems faced by Baraff [2]*，**没写这赦免是谁先给的**。

## Previous Work

- **解析法 vs 非解析法**（Barzel–Barr 1988 / Baraff 1989）：本文站在解析法一侧，理由是"力必须能被算出来，而不是被弹簧模拟出来"。
- **多面体接触**（[1, 6, 11, 12]）：本文的直接起点。多面体的 $\chi$ 好写，因为接触点是**物体上的固定点**；曲面坏就坏在这一点（图 7）。
- **Cundall 的 DEM 分离平面**（[5]）：本文承认它先做了跨步更新，但明确划清界限——Cundall 靠"数值方法让平面维持等距关系"，本文靠"缓存平面所嵌的面/边，下一帧直接用旧的那个"。**区别是"继续算"与"不重算"。**
- **Lötstedt 1984**（本文 [12]）：*coherence based methods can be exploited to reduce the computational expense of solving equation (6)*——**注意这句：连贯性在 1990 年就已经被指向"求解 LCP"而不只是"检测碰撞"。** 后来 [[Catto 2005 — Iterative Dynamics with Temporal Coherence|Catto 2005]] 做的 warm start，在这个意义上不是新想法，是这条线在四十年后的极端形态。
- **Murty 的 LCP 专著**（[14]）：非 PSD 那条 NP-hard 判词的出处。

## Core Idea

### ① 特征函数：把"不许穿透"写成一个标量，然后求两次导

对每个接触点定义一个**特征函数** $\chi(t)$，只要求它在局部有效：

$$\chi(t)\begin{cases}<0 & \text{局部穿透}\\ =0 & \text{局部接触}\\ >0 & \text{局部分离}\end{cases}$$

不许穿透就是 $\chi\ge0$。$\chi$ 本身与力无关，$\dot\chi$ 是相对速度，**$\ddot\chi$ 是接触力的线性函数**——这是整条推导能成立的全部秘密：**求两次导，几何就变成了力的线性约束**。

$$\ddot\chi_i\ge0,\qquad f_i\,\ddot\chi_i=0,\qquad f_i\ge0\qquad(1\le i\le N)$$

三条合起来是标准的互补条件：**要么分开（$\ddot\chi>0$，则 $f=0$），要么推着（$f>0$，则 $\ddot\chi=0$），不许拉。**

多面体情形下 $\chi$ 是一句就写完的：$\chi=\hat n\cdot(p_a-p_b)$，$p_a$ 是顶点、$p_b$ 是面上任取一点。**曲面情形下这个式子还在，但它已经不是那个意思了**——因为 $p_a,p_b$ 不再是物体上的定点。

### ② 极值距离：为了让它可微，必须让它在穿透后继续变小

这是全文最漂亮的一步，也是最能搬走的一步。

想用"距离"当 $\chi$。最小距离有两个致命缺陷，原文把它们并排写出来：

1. **穿透后它不会变负**——它恒等于 0（图 4 右侧那个 `min. dist. = 0`）；
2. **它在刚接触那一刻不可微**。

于是改用**极值距离**（extreme distance），按状态分段定义：

$$\text{extreme distance}=\begin{cases}\text{最小距离} & \text{分离}\\ 0 & \text{接触}\\ \textbf{最大距离} & \text{穿透}\end{cases}$$

![[Research/Files/Pictures/Baraff 1990 — 图4 极值距离的三种取值.png]]
**读图**：三态。左：分离，极值距离 = 最小距离（$p_a$ 在上曲面、$p_b$ 在下曲面，两点连线垂直于两面）。中：接触，极值距离 = 0（两点重合）。右：穿透，**极值距离取最大距离**——注意右下角那个 `min. dist. = 0` 的箭头：**最小距离此时仍然是 0，它看不出穿进去多深；而两个曲面的"最远点对"随穿透加深而变大，这才是可用的量。**（图 4，Baraff 1990）

分段定义换来的是符号正确且连续可微：

$$\chi(t)=\nabla G(p_b,t)\cdot(p_a(t)-p_b(t))$$

分离时 $\nabla G$ 与 $p_a-p_b$ 同向 ⇒ $\chi>0$；穿透时反向 ⇒ $\chi<0$；$|\chi|$ 是极值距离乘上 $\lVert\nabla G\rVert$。**符号不是从距离的数值里读出来的，是从梯度的朝向里读出来的**——这是它能跨过零点还不丢导数的原因。

> **判据：一个量如果在某个状态下"被截断到零"，它就不再能描述那个状态。** 想描述穿透深度，就得允许它继续下降——**代价是它在接触点处必须换一次定义，而换定义的地方正是不可微的候选处。**

### ③ 见证者：把"答案"缓存下来，而不是把"过程"缓存下来

第二半的入口是一句定义：

> *A **witness** is some piece of information that can be used to quickly answer a decision problem. We will utilize coherence by **caching witnesses** from one time step to the next.*

关键在"**decision problem**"四个字。它缓存的不是中间量、不是迭代历史，而是**一个能一句话回答是非的证据**：

| 要回答的是非题 | 见证者是什么 | 下一帧怎么用 |
|---|---|---|
| 这对凸多面体分离吗？ | 分离平面所嵌的**一个面**或**各一条边** | 直接用同一个面/边重造平面，**不做任何数值计算**；再取各自最近的顶点/边，通常**次线性**验完 |
| 这对凸多面体穿透吗？ | 穿进去的**顶点**，或相交的**边 + 面** | 直接拿它验穿透 |
| 这两个曲面分离吗？ | **极值点 $p_a,p_b$ 及它们的速度 $\dot p_a,\dot p_b$** | 线性外推 $p_a(t_0+\Delta t)=p_a+\Delta t\,\dot p_a$ 当初值，非线性求解器"几次迭代就收敛" |
| 什么时候碰上的？ | $\chi,\dot\chi,\ddot\chi$ 三个当前值 | 二次模型求根（式 21），**常加速度下精确** |

![[Research/Files/Pictures/Baraff 1990 — 图9 缓存见证者与分离平面.png]]
**读图**：A、B 两凸多面体被虚线平面隔开。B 上那三个实心点就是**被缓存的见证者**——上一帧证明分离时用过的那条边/那个面。这一帧不重新搜索，**先用它造平面、再用它验**；验过了就结束，验不过才回落到从头找（"cache miss"）。（图 9，Baraff 1990）

**这就是本文与"缓存中间结果"的根本区别**：分离平面是一个**证书**——拿它去验，$O(n)$ 就能判定真伪。**证书错了不会静默，它会当场失效，然后你重算。**

## Technical Approach

### 极值点的四个条件（E1–E4）

$p_a,p_b$ 由方程组隐式定义，不是显式公式：

$$\begin{aligned}E_1 &: \nabla F(p_a,t)+\lambda_2\nabla G(p_b,t)=0 &&\text{两面法线共线}\\ E_2 &: F(p_a,t)=0 &&p_a\text{ 在 }A\text{ 上}\\ E_3 &: G(p_b,t)=0 &&p_b\text{ 在 }B\text{ 上}\\ E_4 &: (p_b-p_a)+\lambda_1\nabla G(p_b,t)=0 &&\text{位移与法线共线}\end{aligned}$$

**注意 $\lambda$ 在这里的用法**：不是拉格朗日乘子意义上的力，而是"共线"这个几何条件的比例因子。方程数 4 个向量方程、未知数 $p_a,p_b,\lambda_1,\lambda_2$ 共 8 个标量——正好定解。

### 为什么 $\ddot\chi$ 这么难算：接触点不是物体上的定点

![[Research/Files/Pictures/Baraff 1990 — 图7 接触点在世界与物体空间同时移动.png]]
**读图**：三段。左：初始接触，$p_a$、$p_b$ 各在两面最近处。中：整块刚体运动之后（虚线为原位），两面的**接触位置**也随之变了。右：把物体摆回原位再看——**极值点在物体自身表面上滑动了**（箭头 + 空心圆是旧位置）。**所以 $\dot p_a$ 不是"刚体上一点的速率"，它还要加上"点在曲面上滑动"的那一项。**（图 7，Baraff 1990）

这一条决定了整篇论文的技术难度。多面体的 $p_a$ 是顶点，$\dot p_a$ 就是刚体运动学一句话；曲面的 $p_a$ 是**随 $t$ 变化的隐函数**，只能用隐函数定理：

$$\dot p_{ax}(t)=-\frac{J}{K},\qquad J=\frac{\partial(E_1,E_2,E_3,E_4)}{\partial(p_{ax},p_{ay},p_{az},p_{bx},p_{by},p_{bz},\lambda_1,\lambda_2)},\qquad K=\frac{\partial(E_1,E_2,E_3,E_4)}{\partial(t,p_{ay},\dots,\lambda_2)}$$

而 $\ddot\chi$ 还要再求一次导，也就要求 $J,K$ 这两个 $8\times8$ 行列式的导数。原文给出的数字值得记：

> *In its present form, the Jacobian determinant contains **more than 1,000 terms of seven factors each**; the derivative would contain far more terms.*

**一千多项、每项七个因子**——这是符号计算的死路。作者的解法是换坐标系：把法线转到 $z$ 轴，把两张曲面写成 $z=f(x,y)$ 与 $z=g(x,y)$，未知量从 8 个降到 4 个（$p_{ax},p_{ay},p_{bx},p_{by}$），行列式从 $8\times8$ 降到 $4\times4$。

**但真正的收益不是降维，而是"某些东西消失了"**：

> *The real advantage of the new formulation is that **the second derivatives of $p_{ax},p_{ay},p_{bx},p_{by}$ are not required** when computing $\ddot\chi$.*

二阶导在 $\ddot f,\ddot g$ 的展开里抵消掉了（附录 C 式 47），最后剩下的是一个"相当简单"的符号表达式。

> **判据：当一条推导复杂到写不下来时，先找"哪一项其实会被约掉"，再决定换不换坐标。** 换坐标在这里是手段，**约掉才是目的**——原文的顺序恰好相反地写了（先说降维，再说约掉），读的时候不要把重点读反。

### 碰撞时刻：用二次模型，而不是线性

求 $t_c$ 的老办法是二分（[13]）与 regula falsi（[1]）。本文指出两者在**常加速度**下会系统性地高估或低估，而常加速度在仿真里"frequently"出现。于是用 $\chi$ 的泰勒二次截断直接求根：

$$t=t_0+\frac{-\dot\chi(t_0)\pm\sqrt{\dot\chi(t_0)^2-2\ddot\chi(t_0)\chi(t_0)}}{\ddot\chi(t_0)}$$

取大于 $t_0$ 的最小实根；无实根或 $\ddot\chi\approx0$ 时退回 Newton；收敛慢时插一步二分保鲁棒。**对多面体（$\chi$ 是距离的线性度量），常加速度下一次到位。**

### 结果：只有一张表，而且它讲的是缓存

| 仿真 | 物体构成 | 时间步 | 缓存命中 | 缓存未命中 | CPU 分钟（HP 835） |
|---|---|---|---|---|---|
| Jack | 97 多面体 + 6 曲面，60 次不连续 | 1,475 | 5,243 | 42 | 2.1 |
| Dice | 89 多面体 + 102 曲面，343 次不连续 | 4,162 | 345,793 | 1,384 | 78.6 |

**这笔账自己会说话**：

- 命中率 **$5243/5285=99.21\%$** 与 **$345793/347177=99.60\%$**——**见证者几乎从不过期**。
- 每步见证者数 **3.55 → 83.1（×23.4）**；每步耗时 **85 ms → 1,133 ms（×13.3）**；而物体数只从 **103 → 191（×1.85）**。
- 也就是说：**代价跟着"变了多少"，不跟着"场景有多大"。** 这正是 coherence 这个词的定量含义，也是三十年后所有引擎宽相/窄相仍然按这个逻辑写的原因。

## Key Contribution

三件，按寿命排序：

1. **见证者范式**（最耐久）：把一个"跨步问题序列"里的每步，都变成"验证上一帧的证书，验不过才重算"。**这是 broad phase、narrow phase、contact manifold 三层的共同祖先。**
2. **极值距离**（最可搬）：为了让约束函数在穿透后仍然可微，允许"距离"在穿透后改用最大距离。**[[Subsurface Scattering]] 里的"厚度"、SDF 里的"内部距离"，都在解决同一个问题——符号必须由朝向给，不能由数值给。**
3. **曲面力公式**（最短命）：真的做出来了，但只对"有限个接触点 + 二阶可微 + 无边界"成立，且在零曲率处退化（见 Limitations）。**它对今天的引擎几乎无直接影响，但它是"把接触几何从多边形推广到任意曲面"这件事的第一次完整回答。**

## Why Works

### 为什么证书可以缓存而初值不行

因为**验证的代价低于求解的代价**。分离平面的验证是 $O(n)$（甚至次线性，如果连最近顶点也一起缓存）；而"这个 $\lambda$ 是不是解"的验证，代价等于再解一遍。

$$\text{cache 的经济学}=\frac{\text{重算的代价}}{\text{验证的代价}}\quad\text{（分母为}\infty\text{ 时这个缓存没有意义）}$$

**这就是本文与 [[Catto 2005 — Iterative Dynamics with Temporal Coherence|Catto 2005]] 的分水岭，而两篇标题里都有 coherence 这个词**：

| | Baraff 1990 | Catto 2005 |
|---|---|---|
| 缓存什么 | **几何证书**（面/边、极值点） | **对偶变量** $\lambda$ |
| 存在哪一层 | 窄相（求解器之前） | 求解器内部 |
| 错了的表现 | **证书当场失效**，回落重算 | **静默**：只是这一帧没解完 |
| 能否验证 | 能（$O(n)$ / 次线性） | 不能（验证 = 重解） |
| 失效的代价 | 一次 cache miss（Table 1 里 0.8% / 0.4%） | **答案错，而且看起来像对的** |

> **判据：跨帧复用的东西，如果验证它比重新算它还贵，那它就不是缓存，是赌博。** 本文赌的是几何，而且给自己留了查票口；[[Catto 2005 — Iterative Dynamics with Temporal Coherence|Catto 2005]] 赌的是对偶变量，没留。

### 为什么"每步一个序列"这个观察如此值钱

因为它把**复杂度的时间维度**打开了。单个碰撞检测问题的最优解是 $O(\log n)$ 甚至 $O(1)$（给定好数据），但那是**离线**的答案；仿真要的是**在线**的答案，而在线问题里，"上一帧的答案"是一个免费的先验。**所有增量算法（增量 Delaunay、增量 PCA、warm start、TAA 的历史缓冲）都是这句话的不同写法。**

## Limitations

四处，前三处作者自己写了，第四处是本文自己承认但没展开的。

1. **平面贴平面处退化（附录 E，最致命）。** *An examination of the Jacobian shows that its condition depends on the **Gaussian curvatures** of $F$ and $G$ at the extremal points. As long as at least one of the two curvatures is non-zero the Jacobian determinant is non-zero. However, **if both curvatures become zero or near zero** at the extremal points, the Jacobian also becomes zero or near zero and $\dot p_a$ and $\dot p_b$ diverge.*
   **翻译：两个平面接触时，公式除以零。** 而平面贴平面是游戏里最常见的接触。**这就是为什么这套曲面公式没有进引擎，而多面体公式进了。**
2. **不支持一维及以上的接触区域。** *We have not developed a constraint for contact regions of dimension one or higher.* 圆柱立在平面上 ⇒ 接触区是一个圆 ⇒ 无穷多接触点 ⇒ 本文的方法失效（多面体可以用接触多边形的顶点绕开，曲面不能）。
3. **只做静止接触（resting contact），碰撞冲量沿用旧法。** *Contact impulses are calculated and applied prior to considering contact forces.* 碰撞那一刻仍然走 1989 那套。
4. **"practicality" 不等于实时。** 原文的措辞是 *These numerical results also show the **practicality** of the method*。**78.6 CPU 分钟 / 4,162 步 ≈ 1.13 s/步**（HP 835，1990）——比实时慢三个数量级。**这篇论文从头到尾没有声称实时，是后来的人把"缓存"这件事拿去做了实时。**

## Game Development Relevance

- **接触流形的持久化**：PhysX 的 persistent contact manifold、Chaos 的 contact cache、Bullet 的 manifold point、Unity 的 contact pair——**全都是"见证者"的后代**。今天引擎里那些 `ContactPoint.id`、`feature index`，就是本文"缓存的边/面"。
- **为什么 id 一旦错乱就会抖**：因为 id 是 warm start 的键。id 变了 ⇒ $\lambda$ 张冠李戴 ⇒ 冲量注错方向。**本文的判据解释了为什么"接触点标识符必须在生成时就存在"**（[[Catto 2005 — Iterative Dynamics with Temporal Coherence|Catto 2005]] 用入射边编号，是同一个纪律在另一层的实现）。
- **为什么曲面碰撞体在引擎里总要被凸分解**：不是图省事——**凸多面体是本文公式唯一"永远不退化"的输入**（曲率为零但有面/边结构可用）。
- **为什么高速物体要 CCD**：本文 §7 明说不处理"一步穿过去"：*We choose not to treat the case where an object passes completely through another object in one time step.* **连贯性假设的边界就是"位移不能太大"，而子弹恰好越界。**

## Unreal Engine Relevance

- **Chaos 的 contact cache + Contact Offset**：缓存的是几何关系（本文那一层），穿透靠位置投影推出来（不是本文那一层）。**两层混在一起是 UE 物理手感"黏"的主要来源之一**。
- **PCG / 地形碰撞**：地形是高度场，与凸多面体的接触点天然是"面/边"结构 ⇒ 走的是多面体分支，**曲面公式用不上**——这解释了为什么引擎不做"任意隐式曲面"的碰撞。
- **如果要在 UE 里试这套东西**：`UPhysicsConstraintComponent` 无法承载；正确的位置是自定义 `Chaos::FPBDCollisionConstraint` 的 manifold 维护逻辑，**也就是重新实现窄相，不是调参**。

## Technology Evolution

### 三代缓存，一条判据

```text
1990  Baraff      几何见证者     存在窄相      可验证（O(n)/次线性）   错了当场失效
2000s 引擎        接触流形 + id   窄相→求解器   可验证（id 存在即可）   错了 warm start 失效
2005  Catto       对偶变量 λ      求解器内部    不可验证（验证=重解）   错了静默，答案错得像对的
2026  ?           ?               ?             ?                      ?
```

**读法**：三层缓存的风险是递增的，收益也是递增的。**几何缓存省下的是一次搜索；对偶缓存省下的是整次求解。** 工程上之所以敢往风险大的那层走，是因为 1990 年那一层已经把风险降到了 0.4–0.8% 的 miss 率——**底层的可靠性是上层敢赌博的前提**。

这条线也解释了本库 12-06 记下的那条 Watchlist（"有状态求解器：warm start 之后帧间状态成了正确性的一部分"）：**状态不是从 2005 年开始的，是从 1990 年开始的；变的只是状态能不能被查票。**

### 与相邻时间线的关系

- **接触线**：[[Contact Dynamics]]（力怎么定义）与 [[Constraint Solving]]（约束怎么被满足）都在 1990 年之前把"精确"做到了头，本文是**第一次系统性地承认"精确"不该是目标**——比 [[Catto 2005 — Iterative Dynamics with Temporal Coherence|Catto 2005]] 早十五年。
- **碰撞检测线**：遮挡剔除（Occlusion Culling）的层级包围体、[[Level of Detail]] 的增量更新，用的是同一条"上一帧的先验"逻辑；本文是它在物理侧的原始形态。
- **与 NTC / LightOpt 那条线无关**，不要强行连线。

## Relationships

### Based On

- [[Baraff 1991 — Coping with Friction for Non-penetrating Rigid Body Simulation|Baraff 1991]] 的**前身**（多面体 + 切向自由的解析形式，本文 [1] = 1989 那篇的直接延续）。注意年份方向：**多面体的摩擦问题晚于本文一年**，本文自己不含摩擦。
- Featherstone 1987（本文 [6]）：约束方程的推导直接引用，**这本书本库至今未入库**（老账）。

### Extends

- [[Contact Dynamics]]：把"接触 = LCP"这套语言从多面体推广到曲面，并第一次给出"离散序列"视角。
- [[Constraint Solving]]：**第五条路线（增量/缓存）的源头**。

### Related

- [[Sequential Impulses]]：**同一条判据的两个时代**——它缓存 $\lambda$（不可验证），本文缓存证书（可验证）。
- [[Catto 2005 — Iterative Dynamics with Temporal Coherence|Catto 2005]]：标题里都有 coherence，含义相差一层（几何 vs 对偶）。
- [[Subsurface Scattering]]：**同一个"符号不能靠数值靠朝向"的问题**——那里是厚度的正负，这里是穿透的深浅。
- 遮挡剔除（Occlusion Culling）/ [[Level of Detail]]：增量算法家族的非物理成员。

### Contrasts

- [[Baraff 1994 — Fast Contact Force Computation for Nonpenetrating Rigid Bodies|Baraff 1994]]：**同一个作者，四年后走反方向**——那篇把精确做到了工程极限（枢轴 + 索引集合），本文则第一次说"别算对"。**两篇放在一起看，才知道 1991 年那个 NP-完全结论对作者本人的影响有多大。**

### Followed By

- 1991 Baraff《Coping with Friction》：正式发表 TR 90-1112 的结论 + 两个摩擦近似。
- 2005 Catto：把 coherence 从几何搬到对偶。
- 现代引擎的 persistent manifold（无单一论文，工程共识）。

## Personal Knowledge State

`Normal`。已建立的连接：

- **"证书 vs 初值"这条判据是新的**，之前库里的"缓存"全被当成一件事（warm start）。今天把它分成了两层，并且给出了分层的依据：**验证代价 < 重算代价**。
- **"截断到零的量失去描述力"**：与 [[Mesh Simplification]] 里"布尔判据没有价、不可排序"是同一族问题——**一旦某个量在边界上被压成常数，它就不再携带信息**。
- **未建立**：没有亲手算过一次 $\ddot\chi$，对"$8\times8$ 行列式 1000 项"这个量级只有文字感受，没有手感。

## Learning Value

**这一篇的价值不在曲面，在两个判据上。** 建议的读法：**先读 §3（LCP + NP-hard 的自陈）与 §7（见证者），跳过 §4–§6 的推导**——那三节是为了给"曲面"这两个字交差，而历史已经判定那部分不通用。附录 E 必读，它是全文最诚实的一页。

与 [[Catto 2005 — Iterative Dynamics with Temporal Coherence|Catto 2005]] 并读，顺序：**先 1990 再 2005**，因为"缓存"这个概念是从可验证的一端长出来的，反过来读会以为缓存天生就是赌博。

## Visualization

![[Research/Files/Pictures/Baraff 1990 — 图6 特征函数的三种符号.png]]
**读图**：与图 4 同三个构型，但这次画出的是 $\nabla G(p_b,t)$ 与 $\chi$ 的符号。**左**：两面分开，梯度由 $B$ 指向 $A$，$\chi>0$。**中**：相切，梯度垂直于接触点，$\chi=0$。**右**：穿透，$p_a$ 落到 $p_b$ 的另一侧，于是 $(p_a-p_b)$ 与梯度**反向**，$\chi<0$。**这张图回答的是"符号从哪来"**：不是从距离的数值（穿透后最小距离仍是 0），而是从**梯度与位移的点积**——所以它能跨过零点还不丢导数。（图 6，Baraff 1990）

（图 4 与图 7 已嵌在 Core Idea / Technical Approach；图 9 已嵌在 Core Idea。本节只放正文没用到的这一张，避免同图重复嵌入。）

## Notes

- **入库于 2026-12-07**，由"经典线连发"决定：连续第二日无新批次（周末提交侧为空），按 §36 no-filler 只做经典线。
- **选题触发**：12-06 的 [[Catto 2005 — Iterative Dynamics with Temporal Coherence|Catto 2005]] 笔记在 Watchlist 里写下"**有状态求解器**——warm start 之后帧间状态成了正确性的一部分"，而本文正是这条线的起点，且**早十五年**。**本库第五次"由账本而不是由批次决定选题"。**
- **一处旧账更正**：`Contact Dynamics` 时间线把"一致性判定 NP-完全"记在 1991；本文 §3 引用的 [2] 是 **Cornell TR 90-1112 (1990)** ⇒ 结论 1990 年已有，1991 为正式发表。**已在 Contact Dynamics 就地加注**（不改写原行，保留可追溯的差异）。
- **一处账本核实**：Featherstone 1987 仍为零篇（本文 [6] 再次引用）。**按 Kajiya 规则，书类文献不占选题位，只在完全空窗时试。**
- **PDF 来源**：`cs.cmu.edu/~baraff/papers/sig90.pdf`，一次 200（Baraff 的 CMU 归档稳定可用，1996 那篇也是同一路径）。
- **未做 HTML**（§25 三问全不满足：MD + 三张原图已足够）。
