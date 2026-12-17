---
type: concept
user_level: Normal
aliases: ["Projective Normal Field", "Projective Normal Fields", "PNF", "投影法线场", "投影法向场", "射影法线场", "法线轴张量场"]
prerequisites: ["Normal Orientation", "Gaussian Splatting", "Surface Reconstruction", "凸优化 / 半正定锥（spectrahedron）"]
first_introduced: "2026（Kong 等，arXiv:2609.34784，Projective Normal Fields: A convex optimization method for constructing smooth UDFs）"
---

# Projective Normal Field

> **一句话**：不再为每个样本存「一个带符号的单位法线」，而是存一个「$3\times3$ 半正定、迹 1 的矩阵」—— 它表示**一条无向的轴**，以及**这条轴有多确定**。把秩一投影子松弛到凸集，法线场推断就变成**凸优化**。
>
> **注意别混**：这里的「投影」是线性代数里的**投影子**（projector，$nn^\top$），不是光学 / 透视投影（projection）。PNF 的 "projective" 取的是「射影化：把 $n$ 与 $-n$ 看成同一个点」这层意思。

## Definition

对每个样本 $i$（点云的点，或 3DGS 的高斯）给一个对称 $3\times3$ 矩阵 $P_i$，取值在集合

$$\mathcal C=\left\{X\in\mathbb S^3:\ X\succeq0,\ \operatorname{tr}(X)=1\right\}$$

- **顶点**是秩一投影子 $Q=nn^\top$（$n$ 单位法线轴）。**$(-n)(-n)^\top=nn^\top$ —— 翻号不变**（sign-invariant，表示的是**轴**不是方向）。
- 整个 $\mathcal C$ 是「秩一投影子的凸包」，即 $3\times3$ 半正定、迹 1 的**谱面体**（spectrahedron）。
- 一个**投影法线场**就是 $\mathbf P=(P_1,\dots,P_N)\in\mathcal C^N$。

**谱分解**（读一切性质都从它出发）：$P_i=U_i\,\mathrm{diag}(\lambda_{i1},\lambda_{i2},\lambda_{i3})\,U_i^\top$，$\lambda_{i1}\ge\lambda_{i2}\ge\lambda_{i3}\ge0$，$\sum_k\lambda_{ik}=1$。

| 谱长什么样 | 含义 |
| --- | --- |
| $(1,0,0)$ | 纯秩一：全部权重在一条轴 —— 法线轴无歧义 |
| $(0.5,0.5,0)$ | 两条正交轴等权：**方向证据冲突**（没有主法线） |
| $(1/3,1/3,1/3)$ | 各向同性：什么都不知道 |
| $c_i=\lambda_{i1}-\lambda_{i2}$ | **置信度**（谱间隙）：轴有多确定。$c_i=1$ 最确定，$c_i=0$ 完全歧义 |

$P_i$ 最近的秩一投影子是 $u_{i1}u_{i1}^\top$（$u_{i1}$ 为主特征向量），$\lambda_{i1}>\lambda_{i2}$ 时唯一。

## Core Principle

### 一、为什么是张量：无向法线天然就该这么表示

「法线只有轴、没有符号」这件事，用一个带符号向量 $n$ 去存是**多存了一半不该有的信息**（符号），于是每个算法都得额外处理「$\pm n$ 等价」。
$nn^\top$ 把符号**编码掉**：$n\leftrightarrow-n$ 不改变矩阵；同时它保留了「轴是哪个」的全部信息（秩一、迹 1）。

> 这与 3DGS 高斯的处境严丝合缝：协方差 $\Sigma_i$ 的**最小特征向量**给的本来就只有一条轴 —— 没有哪边是外。**PNF 是把「缺的信息」不再补（不猜符号），而是把「需要的表达」降到「只要轴」。**

### 二、凸松弛买到什么

秩一张量集合是**非凸**的（秩一约束）。PNF 把它换成它的凸包 $\mathcal C$ —— 代价是把「每条样本只有一个轴」放宽成「可以有多条轴按权重混着」（这正是上面表格里的「证据冲突」），收益是**整个问题变凸**：

- 能量里的线性项（$\operatorname{tr}(S_iP_i)$）、Frobenius 二次项（$\|P_i-A_i\|_F^2$、$\|P_i-P_j\|_F^2$）和渲染的二次项 $E_{img}$ 对 $P$ **全是凸的**；
- 如果每个样本的**锚权 $\rho_i>0$**，则 $E$ 在固定证据下**强凸**（强凸模 $\ge\min_i\rho_i$）⇒ **唯一全局极小**；
- 推论：没有局部极小陷阱，对热启动 / 初值不敏感。
- **保证的边界（必记）**：这只对「**固定证据后的那个子问题**」成立。证据（图、锚、渲染深度目标）由优化中的高斯算出来，交替过程本身没有整体收敛保证 —— 与 [[Normal Orientation]] 里「有保证和好用没在同一篇里出现过」是同一条老账。

### 三、投影是闭式的：不动特征向量，只投特征值

往 $\mathcal C$ 上做欧氏投影有一个漂亮的闭式（**谱投影**，spectral projection）：

$$X=U\,\mathrm{diag}(z)\,U^\top\ \longmapsto\ \Pi_{\mathcal C}(X)=U\,\mathrm{diag}(\hat z)\,U^\top,\qquad \hat z=\arg\min_{y\in\Delta}\|y-z\|_2^2$$

**特征向量一个都不动，只把特征值 $z$ 投到概率单纯形 $\Delta$ 上**（排序 → 阈值 → 移位，$O(3\log3)$ 的小常数闭式）。3×3 的情形手算即可：
- 若 $z$ 已在单纯形内（非负且和 = 1）→ 原样返回；
- 否则把最大的那个拉到 1、其余置 0（纯秩一）的情形最多见；
- 一般情形找 $\theta$ 使 $\sum_k\max(z_k-\theta,0)=1$。

> **为什么这是关键工程点**：投影有了闭式，**投影梯度 / projected FISTA** 就能直接跑 —— 不需求解器、不需内点法。PNF 原文与 PNFSurf 都用它，投影 FISTA 在固定子问题上比 PGD 与 projected Adam 更快过 $10^{-4}$ 停止阈值。

### 四、一个 PNF 能量长什么样（以 PNFSurf 的写法为例）

$$\mathbf P^\star=\arg\min_{\mathbf P\in\mathcal C^N}\big[E_{geom}(\mathbf P)+\lambda_{img}E_{img}(\mathbf P)\big],\qquad \lambda_{img}\ge0$$

| 项 | 形式 | 它在说什么 |
| --- | --- | --- |
| 迹项 | $\gamma_i\operatorname{tr}(S_iP_i)$，$S_i=\frac{1}{\lvert\mathcal N(i)\rvert}\sum_jd_{ij}d_{ij}^\top/s^2$ | 邻居中心到「过 $\mu_i$、法线为轴 $u$」的平面的**均方距离**（秩一时 $u^\top S_iu$）。推着 $P_i$ 去对齐邻域几何 |
| 锚项 | $\rho_i\|P_i-A_i\|_F^2$，$A_i=\eta_iQ_i^G+(1-\eta_i)A_i^{PCA}$ | 把场拉向局部先验（高斯自己的轴 $Q_i^G$ 与邻域 PCA 的混合）。**$\rho_i>0$ 是强凸与唯一解的唯一来源** |
| 空间光滑 | $\beta_s\|P_i-P_j\|_F^2$ | 邻居张量要一致（对应「二次模型的 Hessian 差」） |
| 切线抑制 | $\beta_t\|(P_i+P_j)r_{ij}\|_2^2$ | 沿边方向 $r_{ij}$ **不应有法线响应**（对应「中点梯度差」） |
| 径向一致 | $\beta_q\big(r_{ij}^\top(P_i-P_j)r_{ij}\big)^2$ | 两条张量在边方向上的**二次型要相等**（对应「中点值差」） |
| 渲染项 | $E_{img}=\frac12\sum_p\omega_p\|T_p(\mathbf P)-D_p\|_F^2$，$T_p(\mathbf P)=\sum_ib_{pi}R_mP_iR_m^\top$ | 同一像素上所有高斯的张量**混合**要等于深度法线给出的秩一目标 $D_p=\hat n_p^d\hat n_p^{d\top}$。**混合等于秩一 ⇒ 所有正权贡献者必须一致** |

- $T_p$ 对 $\mathbf P$ 是**线性**的（$b_{pi}$ 是固定 alpha 混合系数），所以 $E_{img}$ 是凸二次；
- 渲染项带来**图上不相邻的高斯之间的耦合**（同一像素的贡献者互相约束）—— 这是 PNFSurf 相对「点云 PNF」多加的那块；
- 所有项只依赖 $P$ 的张量形式，**没有一项需要选符号** —— 整个能量在 $P\to$ 归一化下不变。

### 五、和「迭代出符号」（iPSR）与「传播符号」（Hoppe）的三岔口

| | [[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points\|iPSR 2022]] | **PNF / PNFSurf 2026** | [[Hoppe 1992 — Surface Reconstruction from Unorganized Points\|Hoppe 1992]] |
| --- | --- | --- | --- |
| 存什么 | 有符号法线 $n$ | **无符号轴张量** $nn^\top$（松弛成 $P\in\mathcal C$） | 有符号法线 |
| 符号怎么办 | 从等值面向内法线「多数票」读出 | **不要符号**（翻号不变） | 图上传播一致 |
| 数学性质 | 无收敛证明（经验 5–30 轮） | 固定证据下强凸、唯一解 | 启发式 |
| 失败模式 | 稀疏薄结构碎、只出水密、不保锐边 | 「证据」错就错（图 / 锚 / 深度法线）；软张量可能是多轴混合，提轴时歧义 | 薄壳、多壳体、非平面 |
| 输出 | 水密等值面 | 「拧好」的轴场 → 喂给 UDF / 高斯朝向下游 | 有界曲面 |

**一句话**：**iPSR 把符号「迭代出来」，PNF 把符号「绕过去」。** 两条路正交 —— 一个改流程（不换表示），一个改表示（换掉了带符号的向量）。

## Prerequisites

- [[Normal Orientation]] —— 前提问题。PNF 是「无向 → 一致」的第三条路（不是传播、不是迭代，而是**不要求符号**）。
- [[Gaussian Splatting]] —— 输入侧：高斯的协方差最小特征向量只给轴；$\Sigma_i$ 的三个特征值大小决定 $n_i$ 稳不稳（最小特征值重合时轴不确定 —— 对应谱间隙 $c_i$ 的动机）。
- [[Surface Reconstruction]] —— 下游：PNF 原本是给 **UDF（无符号距离场）**用的（Kong 等 2026 的标题就是 "constructing smooth UDFs"）；「轴 + 置信度」正好是 UDF 需要的输入。
- **凸优化基础**：凸集 / 凸函数 / 强凸；半正定锥；**谱面体**（PSD + 迹约束）；Frobenius 内积；投影梯度与 FISTA 的概念。不需要会推导收敛率，但要知道「强凸 ⇒ 唯一全局极小」。
- **线性代数**：实对称矩阵谱分解、秩一矩阵、$\operatorname{tr}(AB)=\sum A_{ij}B_{ij}$。

## Historical Evolution

```text
1992  Hoppe：法线 = PCA 轴 + 图上传播的符号（本库）
        · 从此「轴」与「符号」被绑在一个向量里
  ↓
2013  Jacobson GWN：绕数阈值 0.5 要绝对朝向（本库）
        · 符号的重要性被放大到「错一个面片就出事」
  ↓
2022  iPSR：不要预测符号 —— 从等值面的向内法线迭代读出（本库）
        · 「无向 → 一致」的第一条实用路；但无收敛证明、只出水密
  ↓
2023  GCNO（Xu 等，TOG 2023，本库外）：把全局一致朝向写成绕数场正则化
2024  WNNC（Lin–Shi–Liu，TOG 2024，本库外）：绕数场与法线的负梯度一致
  ↓
2025  VAD（Kong 等，arXiv:2510.12524，本库外）：Voronoi 辅助优化的双向法线 → UDF
  ↓
2026 ★ PNF（Kong 等，arXiv:2609.34784；本库外，记名）：
        · 不再求符号：每个样本存「轴张量」P ∈ C = {X ⪰ 0, tr X = 1}
        · 在固定点云图上做【强凸】推断 ⇒ 唯一解 + 谱间隙当置信度
        · 用于构造光滑 UDF
  ↓
2026 ★ PNFSurf（Zou 等，arXiv:2612.24706；本库）：
        · 把 PNF 搬进 3DGS 的迭代训练：高斯感知的锚 + 可见性/外观引导的图
          + 渲染深度法线的像素级耦合 E_img
        · 场张量反过来拧高斯的朝向与位置（4 个损失）；图随几何刷新
        · 但：只对「固定证据的子问题」保证凸，交替整体无收敛保证
```

**这条线上没变的一句**：**「法线到底要不要符号」一直是瓶颈。** 1992–2022 都在想办法**把符号搞对**；PNF 第一次说：**不要符号，只留轴，把歧义交给谱间隙**。

## Important Papers

| 论文 | 年 | 在本页的位置 |
| --- | --- | --- |
| [[2026-12-17-Zou — PNFSurf Gaussian Surface Reconstruction Guided by Projective Normal Fields\|Zou 2026（PNFSurf）]] | 2026 | **本库一手样本**：把 PNF 用于 3DGS 表面重建；Gaussian-aware 锚、门控图、渲染项 $E_{img}$、projected FISTA；复现 PNFSurf-P/A 两套，DTU CD PGSR 0.52→0.45 / AmbiSuR 0.46→0.44 |
| Kong 等，**Projective Normal Fields: A convex optimization method for constructing smooth UDFs**（arXiv:2609.34784） | 2026 | **概念出处。** 原始 PNF：点云图上的强凸推断、谱间隙置信度、UDF 构造。⚠️ **本库无原文、未读**（只能经 PNFSurf 的转述） |
| Kong 等，VAD（arXiv:2510.12524） | 2025 | **前身。** 双向法线 + Voronoi 辅助优化 → UDF；没有用张量松弛 |
| [[Hou 2022 — Iterative Poisson Surface Reconstruction (iPSR) for Unoriented Points\|Hou 2022（iPSR）]] | 2022 | **对照路。** 同样面对无向法线，但用迭代「读出符号」而不是丢符号 |
| [[Hoppe 1992 — Surface Reconstruction from Unorganized Points\|Hoppe 1992]] | 1992 | **起点。** 带符号法线的定义者 |

## Related Concepts

- [[Normal Orientation]] —— PNF 是这一页「无向 → 一致」框架里的**第三条路**：不比符号、不给符号、**没有符号**。
- [[Surface Reconstruction]] —— PNF 原本服务 UDF（无符号距离场）构造；在 PNFSurf 里延伸到 3DGS 表面重建。
- [[Gaussian Splatting]] —— PNFSurf 的输入域：高斯的轴来自协方差最小特征向量；PNF 反过来拧 $\mu,\Sigma$ 与不透明度。
- [[Generalized Winding Number]] —— 「绕数」是对**带符号**法线场求值；PNF 的输出（轴 + 置信度）**不能直接喂 WN 场**，得先选符号或改核。
- [[Isosurface Extraction]] / [[Walk on Spheres]] —— UDF（无符号）的等值面提取（零集是两层，需要额外处理）与 UDF 下游应用。

## Technologies

- **本概念尚无独立开源实现**（截至 2026-12-17 入库：PNFSurf 项目页 `elezou.github.io/PNFSurf/` **无代码**；PNF 原文亦在「arXiv 预印本」阶段）。
- **可复用的现成积木**：投影到概率单纯形的闭式（`sort` + 阈值 + 移位，duchi 2008 类）→ 谱投影；FISTA（Beck & Teboulle 2009）；`eigh` 小矩阵谱分解；与 PGSR / AmbiSuR / SuGaR 一类 3DGS 重建后端组合。
- **相关管线位置**：3DGS 重建的「几何正则」环节（PGSR 的平面约束、2DGS 的深度法线约束的同类物）；UDF 学习的前处理（本来就是要 UDF 的，才用 PNF 的轴）。

## Game Applications

- **3DGS 资产转网格 / 碰撞体**：扫描或生成的 3DGS 重建，几何质量可以直接被 PNF 类约束拉上去（PNFSurf 的 DTU/Replica/ScanNet++/MuSHRoom 数字表明，**无需额外数据，训 15k 步时插入开启**）。对「把扫描/生成的高斯搬进 UE 做 Nanite 代理」是一条**离线的几何清洗**路径。
- **点云 → UDF 的资产序列化**：PNF 的原生输出是无符号距离场，可用于体素化 / 碰撞 / 破坏（UDF 对开曲面与薄壳更友好，因为不要求「内外」）。
- **不适用**：实时（离线优化，3DGS 训练量级）；**要求绝对朝向的下游**（背面剔除、绕数分割、双面材质——这些仍然需要符号，PNF 给不了）。
- **对 Shader 侧**：无直接影响（非运行时）。若做 3DGS 渲染的自研管线，PNF 的轴置信度 $c_i$ 可作为「法线可信度」的输入。

## Personal Knowledge

`Normal`。

**Easy 入口**：法线只有轴没有符号（高斯协方差的特征向量、PCA 切平面的特征向量）—— 做过几何的人都知道这件事。

**Normal 的核心是三条**：
1. **$nn^\top$ 把符号编码掉**：翻号不变、秩一、迹 1；$\mathcal C=\{X\succeq0,\ \operatorname{tr}X=1\}$ 是它的凸包（谱面体），把非凸的秩一约束松成凸集。
2. **谱分解 = 轴 + 置信度**：$\lambda_1\ge\lambda_2\ge\lambda_3$，$c=\lambda_1-\lambda_2$ 是「轴有多确定」；$c\to0$ 表示方向证据冲突（不是噪声，是**多轴**）。
3. **凸性换来了什么、没换来什么**：固定证据时（$\rho_i>0$）强凸 ⇒ 唯一全局极小；**但交替过程没有整体收敛保证** —— 同 PNF 论文只证明「固定场子问题」的 Thm A.1。

**Hard 的两处**：① **谱面体投影的推导**（为什么「特征值不动特征向量、只把特征值投单纯形」是 Frobenius 范数下的欧氏投影 —— 用 von Neumann 迹不等式 / 双随机松弛可得，本页未推）；② **$\lambda_{img}E_{img}$ 的耦合效应**：像素项让「同一像素上的张量混合」受约束，混合等于秩一 ⇒ 分量必须一致 —— 这条「混合的秩一性」的几何含义值得亲手算一遍 2×2 例子。

**今天最该记住的一句**：**「法线不是方向，是一条直线上的点 —— 存 $nn^\top$ 就没有符号问题；代价是要接受『多轴混合』这种半确定状态。」**

## Learning Gap

1. **PNF 原文一手未读（最大缺口）**：Kong 等 arXiv:2609.34784（本库外）。目前对 PNF 的全部了解来自 PNFSurf 的 §2/§4 与 Related work 转述 —— **「强凸推断」的原始能量、UDF 构造细节、点云图怎么建**都未见一手。记名，待检索。
2. **谱面体投影推导未手推**：$U\mathrm{diag}(z)U^\top\mapsto U\mathrm{diag}(\hat z)U^\top$ 为什么是正交投影（以及「特征向量不动」的成立条件）—— 30 分钟可补。
3. **「混合等于秩一 ⇒ 贡献者一致」的证明没看**：PNFSurf §4.3 的口头断言；直觉是「凸组合的秩一分解唯一」，但需检查权重正性条件。**这是 $E_{img}$ 合法性的关键，值得自己验。**
4. **PNF 与 iPSR 无横向实测**：不同输入域（点云 vs 高斯）、不同输出（UDF/网格）；没有同一数据同一指标的对比。**这是一条待做的实验**（拿同一份无向点云，iPSR 出 mesh、PNF 出 UDF 再提等值面）。
5. **PNF 的「提取轴」歧义未量化**：谱间隙 $c_i$ 小的样本，最近秩一张量是 $u_1u_1^\top$ 还是「没方向」？PNFSurf 的四个损失里权重 $c_i$ 只在 $L_{axis}$ 出现 —— **歧义样本在其余损失里怎么处理，原文未给统计**。
6. **PNF 的长时间行为**：图 / 锚 / 深度目标都在变，交替过程会不会振荡？PNFSurf 的 Fig 4 只测固定子问题；**训练全程的场能量轨迹没有给**。

## Next Step

1. **检索 PNF 原文（arXiv:2609.34784）**：拿到 PDF 读 §3（能量与强凸证明）+ §5（UDF 构造）。**这是本页唯一「必须有但还没有」的一手** —— 估计下一轮就能补。
2. **30 分钟手推**：3×3 投影到 $\mathcal C$ 的闭式（枚举特征值排序的阈值情形）+ 用 numpy 验证 `U diag(ΠΔ(z)) U^T` 与 `scipy.optimize` 的数值投影一致。**这是把「谱投影」变成自己的东西的最短路径。**
3. **2×2 玩具验证 Learning Gap #3**：两个张量 $P_1,P_2$ 各为秩一，算 $bP_1+(1-b)P_2$ 的谱 —— 什么时候它是秩一的（⇒ 两个轴相同），什么时候不是。**5 行 numpy 就能看得到。**
4. **（可选）读 PNFSurf 的附录 B.1**：projected FISTA 的步长选择与停止判据 $r_t\le10^{-4}$（本库已有笔记，见 [[2026-12-17-Zou — PNFSurf Gaussian Surface Reconstruction Guided by Projective Normal Fields|Zou 2026]] 的 Notes）。
5. **待办**：Learning Gap #4（与 iPSR 的横向实验）需要两边代码；iPSR 有官方代码，PNF 无 —— 等 PNF 放码后再做。

## Notes

- **建页依据（2026-12-17）**：`grep -ril "projective normal"`（Research 内）→ **0 命中**；`grep -ril "orientation tensor\|法线张量\|spectrahedron"` → **0**；`rank-one projector` 仅在 Daily 12-01 / Index / [[Chitalu 2026 — On the Singularities of Corotated Elasticity|Chitalu 2026]] 命中（且是**别的意思**：投影子作为投影算子）。**今天的前沿篇 [[2026-12-17-Zou — PNFSurf Gaussian Surface Reconstruction Guided by Projective Normal Fields|Zou 2026]] 全篇围绕这个词，却没有任何一页承载它 —— 红链点出来的。**
- **本页是第 97 个概念页**（12-15 建 [[Surface Reconstruction]] 为第 95，12-16 建 [[Maximal Coupling]] 为第 96）。**连续三天建页，且三天都是被当日新论文的红链逼出来的**（12-15 的 Shi 2026 链 `[[Surface Reconstruction]]`、12-16 的 Liao 2026 链 `[[Maximal Coupling]]`、今天的 Zou 2026 链 `[[Projective Normal Field]]`）。
- **命名**：主名取英文 `Projective Normal Field`（与 Kong 等原标题一致）；aliases 收「PNF / 投影法线场 / 投影法向场 / 法线轴张量场」。**不叫 "Normal Tensor Field"** —— 那是另一个含义（应力/结构张量场的近亲），且原文的 "projective" 特指「射影化（$n\sim-n$）」，要保留。
- **与 [[Normal Orientation]] 的分工**：那一页讲「**怎么定符号**」（图上传播 / 绕数 / 迭代）；本页讲「**不用定符号**」这条新路 —— 把存在量从「有向法线」换成「轴张量 + 谱间隙」。回填该页时会加一行「第三条路」。
- **与 [[2026-12-15-Shi — Green Reciprocity for Globally Consistent Normal Orientation|Shi 2026]] 的关系**：Shi 2026 回答「**连续世界里『哪边是外』是适定的**」；PNF 回答「**如果我们根本不要『外边』呢**」。一个把绝对朝向做深，一个把绝对朝向删掉 —— **两条 2026 年的相反方向，均来自同一个观察：无向法线「差一个符号」**。
- **术语**：$\mathcal C$ = 「PSD、迹 1 的 3×3 对称矩阵集」= 3×3 **谱面体**（spectrahedron，"spectrahedra" 在 PNFSurf 的 reference 里也有拼写变体）。$Q_i^G=n_in_i^\top$ = 高斯的**秩一投影子**（来自协方差最小特征向量）。**"projective" = 射影（把 $\pm n$ 视为同一点），不是透视投影**。
- **一个提醒（读 PNFSurf 时别被误导）**：PNFSurf 的摘要说的 "sign-invariant orientation tensors" 就是 PNF 的输出 —— 它是**张量**，不是向量；「拿到轴」要再取主特征向量 $u_{i1}$（这一步可能歧义）。
- **本库外的近邻（记名）**：VAD（Kong 2025，arXiv:2510.12524）、GCNO（Xu 等 TOG 2023）、WNNC（Lin–Shi–Liu TOG 2024）、PNF 原文（Kong 等 arXiv:2609.34784）。
