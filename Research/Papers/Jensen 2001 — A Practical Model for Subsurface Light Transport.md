---
type: paper
title: "A Practical Model for Subsurface Light Transport"
authors: [Henrik Wann Jensen, Stephen R. Marschner, Marc Levoy, Pat Hanrahan]
year: 2001
published: "2001-08（SIGGRAPH 2001）"
venue: "SIGGRAPH '01，pp. 511–518；8 页"
url: "https://graphics.stanford.edu/papers/bssrdf/bssrdf.pdf"
code: ""
project_page: "https://graphics.stanford.edu/papers/bssrdf/"
category: [subsurface-scattering, bssrdf, diffusion, appearance-measurement, rendering]
importance: A
historical_importance: 5
game_relevance: 5
production_readiness: Industry Adopted
user_level: Normal
status: unread
aliases: [Jensen 2001, BSSRDF, 次表面散射偶极子, dipole diffusion, A Practical Model for Subsurface Light Transport]
tags: [subsurface-scattering, bssrdf, diffusion, dipole, skin, marble, stanford]
---

# Jensen 2001 — A Practical Model for Subsurface Light Transport

## TL;DR

**BRDF 有一个前提，写在它的定义域里：光从哪个点进来，就从哪个点出去（$x_o = x_i$）。** 对金属成立；对皮肤、牛奶、大理石、蜡、叶片——**不成立**。本篇就是把这条前提拆掉的那篇论文，也是"一种材质 = 三个数（$\sigma_a$、$\sigma'_s$、$\eta$）"这个工程约定的出生地。

技术上它做了一件很"不 2001 年"的事：**把医学物理里的偶极子扩散近似搬进图形学，然后补上一项精确的单次散射**。效果：大理石胸像（130 万三角形）从蒙特卡洛的 **1250 分钟**压到 **5 分钟**（250×），而且几乎看不出差别。

**它最该被记住的一句，是它自己写下的边界**：模型只对**半无限均匀平板**成立。任意几何靠"局部平坦"近似，而曲率大的地方要用一个补丁——**把查询距离钳到 $1/\sigma'_t$**。**这不是解决，是"模型算不了就钳住查询"**，而 25 年后游戏里的皮肤仍然带着这个疤。

## Problem

### 一、BRDF 让所有东西"变硬"

任何 BRDF 都假设光在**同一个表面点**进出。这对金属没问题（光根本进不去），但对半透明材质有一个致命后果：**表面特征无法相互渗透**。

原文的措辞很直接：即使用很复杂的全局光照算法，*"using the BRDF creates a hard, distinctly computer-generated appearance because it does not locally blend surface features such as color and geometry"*。

翻译成今天的话：**皮肤的阴影边界不会变软、手指边缘不会透红、牛奶不会在杯壁下缘发亮。** 这不是精度不够，是**模型里根本没有"从别处出来"这条路**。

### 二、全模拟算不动

求解完整 RTE（[[Linear Transport Theory]]）当然对。但高散射介质里一个光子平均散射**上百次**（皮肤典型的 albedo 0.95、$g=0.85$），路径采样的效率崩塌。1999 年 Dorsey 用光子图做风化石头，2000 年 Pharr-Hanrahan 用散射函数——都对，都慢。

### 三、所以问题不是"怎么算得更准"，是"能不能换一个方程"

这篇的核心判断是：**当散射次数足够多时，辐射度分布会趋于各向同性，于是你不再需要方向和位置，只需要两个矩。** 这就是扩散近似。**换的不是求解器，是方程。**

## Historical Context

```text
1977  Nicodemus et al. —— BSSRDF 的严格定义；BRDF 被明确写成它的"同点近似"
        ↓
1983/1993  Hanrahan & Krueger —— 均匀受光的平板里，单次散射有解析式
        （但他们仍然输出一个 BRDF：只算"进和出在同一点"的那部分）
        ↓
1992  Farrell, Patterson & Wilson（医学物理）—— 偶极子模型测组织光学参数
        · 图形学之外，且只处理垂直入射
        ↓
1995  Stam —— 扩散近似做云的多次散射（多网格解扩散方程，不是解析解）
        ↓
1999  Dorsey et al. —— 光子图做完整次表面（风化石头）
        ↓
2000  Pharr & Hanrahan —— 散射函数，Monte Carlo 评估非线性散射方程
        ↓
2001  ★ 本篇 —— 偶极子进图形学：精确单次散射 + 解析多次散射 + 任意几何采样 + 测量法
        ↓
2005  Donner & Jensen —— 多极子（薄板）+ 频率空间 KM 卷积（多层）；本篇 Future Work 的第一条被兑现（[[Donner 2005 — Light Diffusion in Multi-Layered Translucent Materials|Donner 2005]]）
        ↓
2007  d'Eon & Luebke —— 预积分皮肤：把本篇的 $R_d(r)$ 离线积成一张纹理
        ↓
2015  Burley（Disney）—— 归一化的实用 SSS，游戏引擎的默认
```

**这条线值得注意的一点**：扩散近似在图形学里其实**先用在云上（Stam 1995）**，六年后才用在皮肤上。而偶极子这个具体构造在**医学物理里已经存在九年（Farrell 1992）**。**本篇的贡献不是发明扩散或偶极子，是把两者接上图形学的三件缺失物：精确单次散射、任意几何的采样、以及一套能测参数的流程。**

## Previous Work（三类，各缺一块）

| 路线 | 代表 | 缺什么 |
|---|---|---|
| **BRDF + Lambert 兜底** | 几乎所有 2001 年前的着色模型 | 没有"从别处出来"，于是没有颜色渗透、没有软阴影边界 |
| **解析单次散射** | Hanrahan-Krueger 1993 | 只有一阶；仍然是 BRDF（同点进出）；只对均匀受光平板 |
| **全数值模拟** | Dorsey 1999（光子图）、Pharr-Hanrahan 2000 | 对高散射介质极慢；需要完整 3D 介质描述与大量内存 |

**本篇的位置**：把第二类的"精确"和第三类的"物理"拼起来，用第一类付得起的价格。

## Core Idea

### 一、BSSRDF 与 BRDF 的差别只有一个坐标

$$dL_o(x_o,\omega_o) = S(x_i,\omega_i;\,x_o,\omega_o)\,d\Phi_i(x_i,\omega_i)$$

$$f_r(\omega_i,\omega_o) = S\big|_{x_o=x_i}$$

**这不是"更精确的 BRDF"，是定义域大了一维。** 一旦允许 $x_o \ne x_i$，出射辐射度就变成**对入射点的一个面积分**：

$$L_o(x_o,\omega_o)=\int_A\int_{2\pi} S\,L_i(x_i,\omega_i)\,(\mathbf n\cdot\omega_i)\,d\omega_i\,dA(x_i)$$

> **工程后果**：着色从"一个点 + 一个法线"变成"一个点 + 一个法线 + **一次面积搜索**"。所有实时 SSS 的复杂度都来自这次面积搜索——而所有的近似，都是在想办法把这次搜索换掉（换成模糊、换成 LUT、换成屏幕空间）。

### 二、两项拼接：$S = S^{(1)} + S_d$

| 项 | 处理 | 为什么 |
|---|---|---|
| **单次散射 $S^{(1)}$** | **精确**：沿折射后的出射射线积分（把 Hanrahan-Krueger 从 BRDF 提升成 BSSRDF） | 它带方向性、衰减极快（$1/\sigma_t$），近似它没有意义，也不贵 |
| **多次散射 $S_d$** | **扩散近似 + 偶极子** | 它已经把方向信息抹平了，只需两个矩；而它衰减慢（$1/\sigma_{tr}$），是"软"和"透"的来源 |

**两个平均自由程不是同一个数**，这是全文最容易漏掉的一句：

- 单次散射的特征长度是 $1/\sigma_t$（消光自由程）；
- 扩散的特征长度是 $1/\sigma_{tr}=1/\sqrt{3\sigma_a\sigma'_t}$（**有效输运自由程**）。

对半透明材质 $\sigma_a \ll \sigma'_s$，于是 $\sigma_{tr} \ll \sigma_t$——**扩散项衰减得慢得多，所以"远处的软光"全部来自多次散射，而"边缘的硬光"来自单次散射。两项缺一不可**（正文特意用 albedo = 0.5 的大理石做了这个对照）。

### 三、偶极子不是物理，是一个边界条件的解

推导只两步：

1. **把辐射度压成两个矩**：$L(x,\omega)=\frac{1}{4\pi}\phi(x)+\frac{3}{4\pi}\omega\cdot\mathbf E(x)$（通量 + 通量向量）。代回 RTE 就得到扩散方程 $D\nabla^2\phi=\sigma_a\phi$，其中 $D=1/(3\sigma'_t)$。
2. **解边界条件**：表面处的净内向通量为零 ⇒ $\phi(x_s)-2AD\,(\mathbf n\cdot\nabla)\phi(x_s)=0$，其中

$$A=\frac{1+F_{dr}}{1-F_{dr}},\qquad F_{dr}\approx-\frac{1.440}{\eta^2}+\frac{0.710}{\eta}+0.668+0.0636\eta$$

（$\eta=1.3$ 时 $F_{dr}\approx0.445$，$A\approx2.60$；$\eta=1.5$ 时 $A\approx3.95$。）

**偶极子就是满足这个边界条件的最简构造**：一个**正**的实光源放在表面下 $z_r=1/\sigma'_t$ 处，一个**负**的虚光源放在表面上方 $z_v=z_r+4AD$ 处。两个点源的通量场叠加，就自动让表面上的净通量为零。

$$R_d(r)=\frac{\alpha'}{4\pi}\left[\frac{(\sigma_{tr}d_r+1)\,e^{-\sigma_{tr}d_r}}{\sigma'_t\,d_r^3}+z_v\frac{(\sigma_{tr}d_v+1)\,e^{-\sigma_{tr}d_v}}{\sigma'_t\,d_v^3}\right]$$

$$S_d(x_i,\omega_i;x_o,\omega_o)=\frac{1}{\pi}F_t(\eta,\omega_i)\,R_d(\|x_i-x_o\|)\,F_t(\eta,\omega_o)$$

> **为什么"负光源"是合法的**：它不是"负能量"，是**镜像法**——和静电学里把导体平面换成镜像电荷是同一个数学动作。**需要的只是让边界条件成立，不需要每个源都有物理意义。**
>
> **这一条值得单独记住**：图形学里大量"看起来不讲物理"的构造（负光源、warped-area、虚构的虚拟光源），合法性都来自"它满足某条约束"，而不是"它对应某个实物"。

### 四、把它压回一个 BRDF：$R_d$ 的半球积分

如果假设入射光照均匀，可以把 BSSRDF 沿表面对积掉，得到一个**只依赖约化 albedo $\alpha'$ 与 $A$** 的总漫反射率：

$$R_d=\frac{\alpha'}{2}\left(1+e^{-\frac{4}{3}A\sqrt{3(1-\alpha')}}\right)e^{-\sqrt{3(1-\alpha')}}$$

**这一步是全部实时化的源头**：它说明"整块材质的软硬"可以被压缩成两个参数的函数。d'Eon 2007 的预积分皮肤、Burley 2015 的归一化 SSS，都是在这条式子上做文章。

## Technical Approach

### 渲染：两次采样，两种分布

- **扩散项**：按密度 $\sigma_{tr}e^{-\sigma_{tr}d}$ 在 $x_o$ 周围抽一个表面点，等价于"按指数衰减的重要性采样"——**大部分样本落在 $1/\sigma_{tr}$ 以内，远处靠少量样本**；
- **单次散射**：沿折射后的出射射线抽一个距离 $s'_o=\log(\xi)/\sigma_t(x_o)$，再算入射方向的折射距离（Snell 修正）。**这一项必须沿射线采，因为入射与出射折射光线必须相交**；
- **任意几何**：单次散射用一条**不折射的 shadow ray** 近似（前提：光源远大于平均自由程）；扩散项假定**局部平坦**，光源永远放在 $x_i$ 正下方 $1/\sigma'_t$ 处。

### 测量：一束聚焦白光 + HDR 相机 + 一个约束

1. 用聚焦白光打一点，3-CCD 相机在固定角度拍整个表面；
2. 曝光 1 ms 到 4 s 拍一组、合成 HDR（动态范围约 $10^5$）；
3. 只取过光点、垂直于视线的一条 1D 剖面；
4. 用一块 Spectralon（反射率 >0.99）做参考，消掉未知常数；
5. 用式 4 拟合 $\sigma_a$ 与 $\sigma'_s$。

**但第 5 步单独做是病态的**——原文写得很坦白：*"we found this fitting problem to be ill-conditioned enough that the uncertainty in the resulting parameters led to too much uncertainty in the appearance of the material, especially the total diffuse reflectance."*

于是他们**额外测总漫反射率 $R$，把它当约束**再做最小二乘。**"四个参数可测"是靠加一条约束换来的，不是曲线拟合的自然结果。**

测出来的表（11 种材质，RGB 三通道的 $\sigma_a$ / $\sigma'_s$ + $\eta$）里，有两行值得单看：

| 材质 | $\sigma_a$ (R/G/B, mm⁻¹) | $\sigma'_s$ (R/G/B) | 说明 |
|---|---|---|---|
| **Skin1** | 0.032 / 0.17 / 0.48 | 0.74 / 0.88 / 1.01 | **红光吸收最少 ⇒ 走得最远** |
| **Marble** | 0.0021 / 0.0041 / 0.0071 | 2.19 / 2.62 / 3.00 | 中性偏暖，白大理石 |
| Ketchup | 0.061 / **0.97 / 1.45** | 0.18 / 0.07 / 0.03 | 绿蓝几乎全吸收 ⇒ 只剩红 |

**顺手算一遍皮肤的三个长度**（这一步比记公式有用）：

| 通道 | $\sigma'_t=\sigma_a+\sigma'_s$ | 输运自由程 $1/\sigma'_t$ | 扩散长度 $1/\sigma_{tr}$ |
|---|---|---|---|
| R | 0.772 mm⁻¹ | 1.30 mm | **3.67 mm** |
| G | 1.05 mm⁻¹ | 0.95 mm | 1.37 mm |
| B | 1.49 mm⁻¹ | 0.67 mm | **0.68 mm** |

> **红光的扩散长度是蓝光的 5.4 倍。** 这就是"次表面让阴影边缘发红"的全部物理原因——**不是美术调色，是红光在皮肤里能走到 3.7 毫米外再出来，而蓝光 0.7 毫米就被吸收完了。**

## Key Contribution

1. 把 BSSRDF 从"理论对象"变成"可以塞进光线追踪器的模型"：精确单次散射 + 偶极子扩散 + 两项的采样策略；
2. 一套**可复制的测量流程**，输出 11 种真实材质的参数——**这是"材质 = 三个数"这个工程约定的实证基础**；
3. 明确给出向 BRDF 退化的路径（半球积分），从而让"实时近似"有了合法的起点。

## Why It Works（数字）

同一台双 800 MHz Pentium III，4 spp，1024 像素宽：

| 场景 | BRDF | **BSSRDF** | 全蒙特卡洛 | 光子图（Dorsey，折算） |
|---|---|---|---|---|
| 大理石胸像（130 万三角形，背光） | 2 min | **5 min** | **1250 min** | ~12 min |
| 皮肤人脸 | 7 min | 17 min | — | — |
| 一杯牛奶 | 2 min | 4 min | — | — |

> **250× 的加速，来自"换方程"而不是"优化求解器"**。全蒙特卡洛在皮肤上根本不可行（散射上百次）；而 BSSRDF 的成本几乎与散射次数无关——**因为扩散方程里根本没有"散射次数"这个变量**。
>
> **注意牛奶那组只贵 2 倍**：多花的时间主要是面积搜索（每次着色要抽一个表面点），不是方程本身。**这提示一件事：这套模型的成本瓶颈在"面积搜索"，而不在"扩散求解"。所有后续的实时化（预积分、屏幕空间模糊）动的都是搜索，不是方程。**

## Limitations（四处冷水）

**冷水一：模型只对半无限均匀平板成立，任意几何靠补丁。**

正文写得很清楚：*"The BSSRDF model derived in the theory section only applies to semi-infinite homogeneous media. A similar derivation is not possible in the presence of arbitrary geometry and texture variation."*

工程上的补法有两条，都很诚实也很粗糙：

1. **局部平坦假设**：不管表面朝哪，光源永远放在 $x_i$ 正下方 $1/\sigma'_t$ 处。**曲率被完全忽略**；
2. **把距离钳到 $1/\sigma'_t$**：原文理由是"消除尖边处光源可以任意靠近 $x_o$ 的奇点"。**这是一个数值补丁，不是模型修正**——在手指、耳朵、薄片这些曲率半径与 $1/\sigma'_t$ 同量级的地方，它一定会错。

> **"模型算不了就钳住查询"是一个值得记住的手法**：它比崩溃好，比正确差，而它的误差恰好集中在**特征尺寸 ≈ 平均自由程**的地方——也就是最像生物组织的地方。

**冷水二：只有一层。**

作者在 Future Work 里第一句就是 *"we plan to extend the model to multiple layers"*。而真实皮肤是**表皮 + 真皮 + 皮下脂肪**，叶片是**角质层 + 栅栏组织 + 海绵组织**。单层模型能给出"软"，给不出"薄层下的血色"。

> **这是游戏里"脸总像蜡"的结构性原因**：UE 的 Subsurface Profile 是单层的，而真实的红是被上面那层半透明角质层滤过的。**这不是参数没调好，是模型少了一层。**

**→ 2005 年的兑现**：[[Donner 2005 — Light Diffusion in Multi-Layered Translucent Materials|Donner & Jensen 2005]] 用多极子（薄板）+ 频率空间 Kubelka-Munk 卷积（多层）+ 三层皮肤（**表皮 0.03 mm / 上真皮 0.05 mm / 血真皮 ∞**，Table 3）给出离线的多层解；Fig. 8 直接把本篇偶极子参数与三层模型放在同一头扫描上对比：**偶极子高估散射、脸呈蜡感；多层更清晰且保留背光耳朵的透光**。**但实时侧至今仍是单层（UE `Subsurface Profile`）。**

**冷水三：测量是病态的，靠外部约束救回来。**

见上文。**这条对"复现"极其重要**：如果你照论文的式 4 去拟合自己的测量数据而没有总反射率约束，你会得到一组"能拟合曲线但渲染出来不对"的参数。**论文把这一点写在正文里，很多人抄公式时漏掉了。**

**冷水四：纹理只是"表面变化"，不是体积变化。**

原文：*"We only consider texture variation at the surface — effects due to volumetric texture variation would require a full participating media simulation."* 扩散项统一取入射点的参数（这是它能"自然混合纹理"的原因），单次散射项才逐点取参数。

> **这条今天仍然成立**：所有实时 SSS 都是"表面参数的空间变化"，没有一个是"体内参数的空间变化"。所以**一块有内部结构的材质（玉的絮、冰的气泡、肉的纹理）用任何实时 SSS 都做不对**——不是精度问题，是这些方法里没有体积。

## Game Development Relevance

**最高。这条线就是今天游戏里 `Subsurface Profile` 那四个滑杆的祖先，而且它解释了那些滑杆为什么长这样。**

### 一、三代近似，冻结的东西不同

| 代 | 代表 | 做法 | 买到 | 卖掉 |
|---|---|---|---|---|
| 全模拟 | 光子图 / 路径追踪 | 随机游走 | 任意几何、任意层、任意体积纹理 | 慢 100–1000× |
| **解析扩散** | **本篇（2001）** | 偶极子 + 精确单次散射 | **250×**，可测参数，物理正确 | 曲率（钳距离）、多层、薄物体 |
| 预积分 | d'Eon 2007 / UE `Preintegrated Skin` | 把 $R_d(r)$ 按 $N\cdot L$ 与曲率离线积成 LUT | **实时**，逐像素 | 只保"整体软硬"，各向异性与厚度信息丢失 |
| 屏幕空间模糊 | 各类"SSS blur" | 深度感知的可分模糊 | 几乎免费 | **它不是散射，是把颜色抹开**——厚度不可知 |

> **第四行要单独说**：很多引擎里的 "SSS" 实际上是"按深度加权的高斯模糊"。它能让边缘变软（因为模糊），但它**没有"光从别的点出来"这个机制**——所以逆光下耳朵不会发红、薄处不会发亮。**判据：如果你的 SSS 实现不能让逆光的手指透红，那它不是输运模型。**

### 二、三个可观察后果，缺一个就是假的

次表面散射在画面上只有三种表现，而**每一种对应模型里的一项**：

| 现象 | 来自 | 缺了它会怎样 |
|---|---|---|
| 阴影边界变软 | 扩散项（$1/\sigma_{tr}$ 量级的横向输运） | 边缘硬、像塑料 |
| 颜色跨特征渗透 | 逐通道 $\sigma_a$ 不同（红光走得远） | 阴影里发灰不发红 |
| 薄处逆光发亮 | 单次散射 + 短路径的扩散 | 耳朵/手指/叶片边缘死黑 |

**这三条可以直接当验收清单用**：换一套 SSS 参数，拍这三处，哪一条没变就是哪一项没生效。

### 三、一条能直接改参数的判据

**该不该做 SSS，看平均自由程与特征尺寸之比，不看材质类别。**

- 塑料：$\sigma'_s$ 高但 $\sigma_a$ 也高（不透）⇒ 自由程短且被吸收 ⇒ **不需要 SSS**；
- 玻璃：$\sigma_a$ 低但 $\sigma'_s$ 也低（不散射）⇒ 自由程长但方向不变 ⇒ **那是折射，不是 SSS**；
- 皮肤 / 蜡 / 大理石 / 牛奶：**高散射 + 低吸收** ⇒ 自由程与特征尺寸同量级 ⇒ **必须要**。

> 这条判据能挡掉两类常见错误：**给所有材质都挂 SSS**（塑料挂了只会变脏），以及**用 SSS 去做玻璃**（该做折射与吸收，不是扩散）。

## Unreal Engine Relevance

- **三个 shading model 是同一物理的三档**：`Subsurface`（固定半径的简化透射，最便宜）、`Preintegrated Skin`（d'Eon 的曲率预积分，本质是本篇 $R_d$ 的 LUT 化）、`Subsurface Profile`（逐材质四参数，最接近本篇）。**它们不是"新旧关系"，是"冻结程度不同"。**
- **落点判断**：换 profile 的收益集中在**薄处与阴影边界**，不在正面。所以验证要拍**手指边缘 / 耳廓 / 鼻翼下方阴影**三处特写——拍正脸看不出差别。
- **`Two-sided Foliage` 是薄物体近似**：叶片厚度 ≪ 平均自由程，扩散模型退化，这时"透射"比"散射"更贴切。**这也是为什么树叶不该用 Subsurface Profile。**
- **不能照搬的**：多层。UE 的 profile 是单层——这就是"脸像蜡"的结构原因（见冷水二）。想改善只能叠两个材质层或用自定义 shader 近似表皮。2005 年 [[Donner 2005 — Light Diffusion in Multi-Layered Translucent Materials|Donner & Jensen 2005]] 给了离线的三层解（见冷水二）。

## Technology Evolution

```text
【线：次表面散射的四十年】
1977  Nicodemus —— BSSRDF 定义；BRDF 被写成它的同点近似
1983  Hanrahan-Krueger（SIGGRAPH '93 正式版）—— 平板里的解析单次散射，但仍是 BRDF
1992  Farrell et al.（医学物理）—— 偶极子测组织光学参数（只处理垂直入射）
1995  Stam —— 扩散近似做云的多次散射（数值解，非解析）
2001  ★ 本篇 —— 偶极子 + 精确单次散射 + 任意几何采样 + 测量法
        · 大理石胸像 1250 min → 5 min（250×）
        · 参数 = σa, σ's, η 三个数（+ 可选相位）
2005  Donner & Jensen —— 多极子（薄板）+ 多层 + 折射率失配 + 粗糙表面（本篇 Future Work 第一条被兑现）
2007  d'Eon & Luebke —— 预积分皮肤：Rd(r) 离线积成 LUT ⇒ 实时
2015  Burley（Disney）—— 归一化 SSS：把"能量守恒"写进近似里
2018  Christensen & Burley —— 路径追踪里的近似（对标离线正确性）
2026  ★ 皮肤反解（Marquez-Balduque）—— 把 shader 的 d 当未知量反解
        · 注意：它反解的是"有效参数"，不是 σs——本页这条线的现代形态
```

```text
【线：一条近似的三种死法（都在"平均自由程 vs 特征尺寸"这条轴上）】
特征尺寸 ≫ 1/σ't   →  BRDF 够用（大块不透明物体）
特征尺寸 ≈ 1/σ't   →  要 BSSRDF（皮肤、蜡、大理石）
特征尺寸 ≪ 1/σ't   →  扩散失效（薄片、叶片、泡沫）⇒ 换"透射"模型
曲率半径 ≈ 1/σ't   →  偶极子失效（手指、耳朵）⇒ 钳距离，误差留在这里
```

## Relationships

### Based On

- [[Linear Transport Theory]] 的随机游走框架——**本页是它四个特例之一**（"次表面散射 / 毛发 / 云烟 / 微面"那一行）；
- [[Participating Media]] 的 RTE：本篇用的就是同一个方程，只是**加了两个约束**（有界介质 + 表面边界条件）。**扩散近似是 RTE 在"二阶矩截断"下的结果**；
- **Farrell et al. 1992（医学物理）**——偶极子构造的直接来源，本篇的贡献是"补上精确单次散射 + 任意几何 + 可测流程"。

### Extends

- **Hanrahan-Krueger 1993**：把他们的解析单次散射从 BRDF 提升成 BSSRDF（允许 $x_o \ne x_i$）。

### Contrasts

- [[BRDF]]：**不是"更好的 BRDF"，是定义域大了一维。** 见下方"概念页"一节的量化判据；
- **光子图 / 全路径追踪**：同一个方程，两种解。**250× 的差距不来自工程优化，来自"扩散方程里没有散射次数这个变量"**；
- **屏幕空间模糊式 SSS**：那只是"把颜色抹开"，没有"从别的点出来"的机制。

### Related

- [[Microgeometry]]——同一条"表面之下还有东西"的线，但那个是**几何**（法线/位移），这个是**输运**（能量）。**两者一起构成"表面不是二维的"这个母题的两个分支**；
- [[Hair Rendering]]——另一个细长散射体的特例（Kajiya-Kay / Marschner / 2026 Spaghetti）；
- [[2026-11-12-Marquez-Balduque — A Lightweight Differentiable Method for Real-Time Skin Rendering and Digitization|皮肤反解 2026]]——本篇的现代下游：它反解的 $d$ 就是这里的 $\sigma'_s$ 在某个 shader 里的"有效版本"；
- [[Multiple Scattering and Energy Compensation]]——微面侧的同类问题（多次散射丢能量 vs 次表面侧多次散射丢方向）。

### Followed By

- **d'Eon 2007 预积分**（实时化）→ **Burley 2015 归一化**（能量守恒）→ **2026 反解**（从测量到参数）。
- **多层（Future Work 第一条）已兑现（离线）**：[[Donner 2005 — Light Diffusion in Multi-Layered Translucent Materials|Donner & Jensen 2005]] —— 多极子薄板 + 折射率失配 + 频率空间 KM 卷积 + 三层皮肤；**待观察**：多层实时化（至今在实时侧没有干净解）、以及"体内纹理"（冷水四）。

## Personal Knowledge State

**Normal，且这一篇的"可读层"特别厚。**

- **可读层（≈35 分钟）**：§2.1 的两步推导（两项展开 → 扩散方程）+ 图 3（偶极子）+ 式 4 + 图 5(b) 的参数表。**带走三句话**：BRDF 是 $x_o=x_i$ 的切片；偶极子是边界条件的解不是物理；红光在皮肤里走 3.7 mm 而蓝光只有 0.7 mm。
- **需要的前置**：[[Participating Media]] 的 $\sigma_a/\sigma_s/\sigma_t$ 与自由程（Easy 域）；[[BRDF]] 的定义（Easy）；散度定理的直觉（够用即可，不必推）。
- **暂不读**：单次散射的 Snell 修正细节、测量的 HDR 合成——都不是本篇的思想所在。

## Learning Value

**最高（★ 它给的是"一个模型的定义域在哪"这条读法）**：

1. 这个模型的**自变量**是什么？（这里是 $x_i$ 与 $x_o$ 两个点——BRDF 只有一个）
2. 它**在哪一步**把某个自变量消掉了？（这里：散射次数够多 ⇒ 方向信息被抹平 ⇒ 只留两个矩）
3. 消掉之后，**什么情况下那个自变量会回来**？（这里：曲率半径 ≈ 平均自由程时，方向信息没被抹平 ⇒ 偶极子失效）

第 3 条是这篇最实用的地方——**它的所有 limitation 都可以从"哪一步的假设被违反"推出来，不需要背。**

## Visualization

![[Research/Files/Pictures/Jensen 2001 — 图1 BRDF 与 BSSRDF 的散射路径对比.png]]

**读图**：左（a）是 BRDF——光在**一个点**进入、在**同一个点**射出，所有出射方向都从同一个位置发散。右（b）是 BSSRDF——光进点与出点**不同**，中间在介质里拐了几道弯。**这两张小人书一样的图就是整篇论文的论点**：多的不是精度，是"出点"这个自由度。**注意 (b) 里出射方向是从几个不同的位置发散的——这一处差异，就是"颜色渗透"与"阴影变软"的全部来源。**（图 1，Jensen et al. 2001）

![[Research/Files/Pictures/Jensen 2001 — 图3 入射光线转成偶极子光源.png]]

**读图**：这是全文唯一一张"机制图"。表面下方是介质（灰），上方是空气。**实线圈**是正光源（在表面下 $z_r=1/\sigma'_t$）发出的等通量面；**虚线圈**是负的镜像光源（在表面上 $z_v=z_r+4AD$）发出的。两者叠加后，**在表面处净内向通量为零**——这就是边界条件被满足的样子。入射光线（左上）与出射光线（右上）只是示意，**真正被这张图解释的是"为什么一个虚构的负光源可以让漫反射率有一个闭式"**。（图 3，Jensen et al. 2001）

![[Research/Files/Pictures/Jensen 2001 — 图11 同一张脸的 BRDF 与 BSSRDF 对比.png]]

**读图**：同一张脸、同一组光，上（BRDF）下（BSSRDF）。**看三处**：① **鼻翼下方的阴影**——上图是硬边、发灰，下图边界散开且**偏红**；② **嘴唇**——上图唇线与皮肤的过渡是刀切的，下图是渐变的；③ **皮肤质感**——上图能看到毛孔级的高频细节（因为每个点独立着色），下图被"抹"掉了一层，**而这一层抹掉恰恰是对的**：真实的皮肤在一个像素尺度上本来就被散射糊掉了。**这张图最反直觉的地方是：BSSRDF 看起来"更模糊、细节更少"，而它更真。**（图 11，Jensen et al. 2001）

![[Research/Files/Pictures/Jensen 2001 — 图9 大理石胸像的 BSSRDF 与各分量.png]]

**读图**：背光的大理石胸像。(a) BRDF / (b) BSSRDF / (c) 全蒙特卡洛——(b) 与 (c) 几乎无法区分，而 (a) 的头发与肩部是死黑的。下面一行是**分量拆解**：(d) 单次散射、(e) 扩散项、(f) Fresnel 项。**关键在 (d) 与 (e) 的差异**：(d) 只出现在**轮廓边缘**（光只走了一个自由程），(e) 是**整块弥漫**的（光走了 $1/\sigma_{tr}$ 那么远）。**这两张图并排，就是"两个平均自由程不是同一个数"的视觉证据**——也是为什么两项都不能省。（图 9，Jensen et al. 2001）

## Notes

- **一处容易被抄漏的推导**：$R_d(r)$ 里的 $z_v$ 出现在**分子**上（$z_v(\sigma_{tr}d_v+1)$），而不是分母——因为负光源对**通量**的贡献是负的，但对**出射度**（沿法线的梯度）的贡献带着 $z_v$ 这个几何因子。抄公式时如果把它当"第二项"对称地写，数值会在近距离处符号错。
- **$F_{dr}$ 的拟合式只在 $1.0\le\eta\le2.0$ 附近可信**：它是"对实测漫反射的有理近似"（Egan & Hilgeman 1979），$\eta$ 超出这个范围（比如水下、钻石）不能直接用。
- **与 [[2026-11-13-Leonard — Real-Time Volumetric Light Transport Inference without a Path|HaloRT]] 的一次远距离呼应**：两篇都在做"用一个更便宜的方程换掉原方程"，但方向相反——HaloRT 把**估计量**删掉（换成推断），本篇把**方程**换掉（RTE → 扩散）。**共同点是：新方程里少了一个自变量**（HaloRT 少的是"样本数"，本篇少的是"散射次数"）。**"让某个变量从方程里消失"，比"让这个变量算得更快"高一个数量级——这是两天连着撞到的同一件事。**
- **今天读它的一处额外收获**：$\sigma'_s=\sigma_s(1-g)$ 这个 $(1-g)$ 因子，是"前向散射不算散射"的数学表述——因为前向散射不改变通量的净方向。**这条对做体积雾同样成立**：把 $g$ 从 0 调到 0.8，有效散射系数掉到 1/5，于是"雾看起来稀了"，但消光没变。**很多人调雾时把"变透"和"变亮"混在一起，根因就在这个 $(1-g)$。**
