---
type: paper
title: "Light Diffusion in Multi-Layered Translucent Materials"
authors: ["Craig Donner", "Henrik Wann Jensen"]
year: 2005
published: "2005-07"
venue: "ACM Transactions on Graphics 24(3), 1032–1039（SIGGRAPH 2005 会议录）；DOI 10.1145/1073204.1073308，8 页 8 图"
url: "https://doi.org/10.1145/1073204.1073308"
doi: "10.1145/1073204.1073308"
code: ""
project_page: ""
category: ["rendering", "subsurface-scattering", "translucency", "diffusion-theory", "layered-materials", "skin-rendering", "classic"]
importance: A
historical_importance: 5
game_relevance: 3
production_readiness: "Research（2005；离线 Monte Carlo 光线追踪，Pentium IV 2.8 GHz 每图 1–5 分钟；1000 对偶极子预处理 5 s → <1 s；无代码）"
user_level: Normal
status: unread
aliases: ["Light Diffusion in Multi-Layered Translucent Materials", "multipole diffusion", "多极子扩散", "多层半透明材质的光扩散", "Donner & Jensen 2005", "Donner 2005 多层"]
tags: [subsurface-scattering, translucency, diffusion-theory, multipole, layered-materials, skin-rendering, cuticle, foliage, marble, parchment, classic]
---

# Donner & Jensen — Light Diffusion in Multi-Layered Translucent Materials (2005)

## TL;DR

**偶极子（[[Jensen 2001 — A Practical Model for Subsurface Light Transport|Jensen 2001]]）只对「半无限均匀单层」成立；薄板会透光、皮肤是多层、表面是粗糙的——三个假设一个都不成立。本文把偶极子推广成多极子：在平板上下两个 Robin 边界条件之间镜出一列无穷多对偶极子（$n=0$ 就退回偶极子）；上下折射率失配时用两个外推距离（式 16）；多层用频率空间的 Kubelka-Munk 卷积合成（式 18–22，可递归到任意层）；粗糙表面把 Fresnel 换成 Torrance-Sparrow 的漫反射平均（式 23–26）。结果是：羊皮纸（~1 mm ≈ 4 mfp）透射率 偶极子 3.3% vs 多极子 22.6% vs 蒙特卡洛 21.5%；三层皮肤（表皮 0.03 mm / 上真皮 0.05 mm / 血真皮 ∞）不再像 Jensen 2001 偶极子那样「蜡」。**

- **三个被打破的假设**：半无限（薄板 ⇒ 偶极子高估反射、算错透射）；单层（皮肤 / 叶片 / 纸 / 漆是多层，每层折射率不同）；光滑表面（真实表面有粗糙度）。
- **多极子（§2.1，式 9–13）**：下表面边界条件 $\varphi+2AD\,\partial\varphi/\partial z=0$（$z=d$）⇒ 通量在 $d+z_b$ 处为零 ⇒ 把上表面的偶极子对镜像于 $z=d+z_b$，再镜像回来 ⇒ 无穷列：
  $$z_{r,i}=2i(d+2z_b)+\ell,\qquad z_{v,i}=2i(d+2z_b)-\ell-2z_b,\quad i=-n,\dots,n$$
  $R(r)$ 与 $T(r)$ 就是 $2n+1$ 对偶极子贡献的求和（式 12–13）。**$n=0$ 即偶极子。**
- **折射率失配（§2.2，式 16）**：上下界面的 $A^{(0)}\ne A^{(d)}\Rightarrow z_b$ 不同；镜像间距改成 $d+z_b^{(0)}+z_b^{(d)}$：$z_{r,i}=2i(d+z_b^{(0)}+z_b^{(d)})+\ell$，$z_{v,i}=2i(\cdot)-\ell-2z_b^{(0)}$。
- **多层（§2.3，式 17–22）**：单层剖面 $T(r),R(r)$ 先做（离散）傅里叶变换；界面多次往返是几何级数 $\Rightarrow$
  $$T_{12}=\frac{\mathbf T_1\mathbf T_2}{1-\mathbf R_2\mathbf R_1},\qquad R_{12}=\mathbf R_1+\frac{\mathbf T_1\mathbf R_2\mathbf T_1}{1-\mathbf R_2\mathbf R_1}$$
  （式 21–22，频域；假设 $\mathbf R_1\mathbf R_2<1$），递归代入可得任意层数；这是 **Kubelka 1954 的频率空间版**。
- **粗糙表面（§2.4，式 23–26）**：把式 (5) 的 Fresnel 项换成 Torrance-Sparrow BRDF 的漫反射平均 $\rho_d$（MC 预计算一次）⇒ $A=(1+\rho_d)/(1-\rho_d)$（式 24）；$S_d$ 里的两个 Fresnel 透射换成 $\rho_{dt}=1-\int_{2\pi} f_r(\omega_o,\omega_i)(\omega_i\cdot n)\,d\omega_i$（式 25–26）。**越粗糙 ⇒ 进入介质的光越少、白色的表面反射越多 ⇒ 半透明颜色去饱和。**
- **数字（Table 1–3）**：2 mfp 反射 偶极子 90.2% vs 多极子 49.8% vs MC 51.6%，透射 26.5% / 48.1% / 49.8%；10 mfp 83.4 / 83.8 / 90.2 与 13.8 / 13.8 / 3.0；20 mfp 89.0 / 89.0 / 90.2 与 6.0 / 5.9 / 0.7。**偶极子的反射率对厚度恒为 90.2%（它假设半无限、不认透射）。**
- **代价**：1000 对偶极子（预处理 5 s 到 <1 s）；Pentium IV 2.8 GHz 每图 1–5 分钟；PDF 8 页 8 图；无代码（2005）。
- **冷水**：只对**平面平板**有效（任意几何靠式 27 按法线混合 R/T）；扩散理论要求**每层至少几个 mfp**；粗糙表面 $\rho_{dt}$ 近似（透射光假设为漫射）；纹理只能是 albedo 图；Tuchin 的组织光学参数不能直接搬成偶极子参数。
- **一句话定位**：**Jensen 2001 的 Future Work 第一条（多层）的兑现**；它把「扩散」从「半无限单层」推到「薄板 + 多层 + 折射率失配 + 粗糙表面」，也把「每层改血浓度 / 黑色素」写进了结论 —— 二十年后 [[2026-12-26-Liu — Controllable Biophysical Human Faces|Liu et al. 2025]] 把同一族色素变成了生成模型的连续条件。

![[Research/Files/Pictures/Donner 2005 — 图1 偶极子与多极子的镜像配置.png]]
**读图**：左 = 半无限偶极子（入射源在 $\ell$ 深处为正，镜像在 $-z_v$ 为负，$z_b$ 是外推距离）；右 = 薄板多极子（上下两个边界各镜一次，得到无穷列 $z_{r,i},z_{v,i}$，间距 $2(d+2z_b)$）。**整篇论文的几何直觉都在右图这一列镜像里。**（Fig. 1，Donner & Jensen 2005）

## Problem

**Jensen 2001 的偶极子是在三个假设上导出的，而这三个假设恰好是真实半透明材质最常见的三种形态。**

1. **半无限**：偶极子假设「进入介质的光要么被吸收、要么回到表面」。**薄板会透光**——光从下表面出去，回到上表面的就少了 ⇒ 偶极子**高估反射**、且**根本算不对透射**（它甚至不预测透射）。Fig. 2 的 2 mfp 平板就是极端例子。
2. **单层**：Jensen 2001 的 Future Work 第一句就是 *we plan to extend the model to multiple layers*。真实皮肤是表皮 + 真皮 + 皮下脂肪；叶片、纸、漆都是多层，**每层的折射率还可能不同**。已有的「分层扩散」工作（Keijzer et al. 1988，医学物理）解界面边界条件，**得到非解析解、不能扩到 2–3 层以上，也拿不到渲染要的稳态反射 / 透射剖面**。
3. **光滑表面**：真实表面有粗糙度；粗糙表面的 BRDF 决定了有多少光能进入介质 —— 这应该改变边界条件里的反射项，而不是只改高光。

> **要的东西很具体**：给定每层一组 $(\sigma_a,\sigma_s,\eta,g,d)$，要能高效算出**稳态反射剖面 $R(r)$ 与透射剖面 $T(r)$**，精度接近 MC，能直接塞进已有的偶极子渲染器（Jensen & Buhler 2002 的采样框架不变）。

除此之外，全文还多了一个「参数直觉」的诉求（§4 结尾）：偶极子的三个有效参数是为「半无限样本的整体外观」设计的，**不适合被直接改成多层参数**；而每层自己的属性（**比如血浓度、黑色素**）才是有物理直觉的编辑维度。

## Historical Context

- **1982 Blinn**：第一个在图形学里模拟次表面散射（ dusty surfaces 的上下文）。
- **1992 Haase & Meyer**：Kubelka-Munk 理论模拟颜料里的散射；**1993 Hanrahan & Krueger**：分层材质里的单次散射；**2001 Stam**：粗糙表面边界平板的**总**反射 / 透射。**共同点：光只在一个表面点散射（输出仍是 BRDF / 总 R,T），没有空间剖面。**
- **1999 Dorsey et al.**（光子图做风化石头）、**1999 Jensen et al.**（湿材质路径追踪）、**2000 Pharr & Hanrahan**（散射方程 MC 评估）、**2004 Krishnaswamy & Baranoski**（光谱 + 物理参数的 MC）—— 一般、准确，**但对高散射介质（扩散主导）太慢**。
- **2001 Jensen et al.**：偶极子扩散近似 —— 第一次让高散射介质的次表面散射「可算、可采样、可测参数」；**2002 Jensen & Buhler** 分级渲染（实用加速）；**2003 Mertens et al.** 可形变物体的交互渲染；**2004 Chen et al.** shell texture functions（薄壳 + 厚基底的图像空间方法，但预处理依赖光子追踪，代价高）。
- **扩散理论的「平行宇宙」（医学物理 / 生物光学）**：Farrell & Patterson 1992（偶极子 + 外推距离）、Patterson et al. 1989（源深 $\ell=1/\sigma'_t$）、Contini et al. 1997 与 Wang 1998（**平板的多极子**，但**假设上下非散射介质折射率相同**）、Keijzer et al. 1988（分层扩散的边界条件，非解析）。
- **本文的缝隙**：把「平板多极子」（Contini / Wang）**接上折射率失配、粗糙表面与多层合成**，并证明它能在 2005 年的机器上 1–5 分钟出一张图。

## Previous Work

| 路线 | 代表 | 做到 | 缺 |
|---|---|---|---|
| 解析单次散射 / 两流 | Blinn 1982、Haase & Meyer 1992、Hanrahan & Krueger 1993、Stam 2001 | 便宜、可解析 | 光只在一点进出；没有空间扩散剖面 |
| 全数值模拟 | Dorsey 1999、Jensen 1999、Pharr & Hanrahan 2000、Krishnaswamy & Baranoski 2004 | 任意几何 / 任意层 / 一般性 | 高散射介质里慢 100–1000× |
| 偶极子扩散 | Jensen 2001、Jensen & Buhler 2002、Mertens 2003、Chen 2004 | 高散射介质的 250× 加速；可采样 | **半无限、单层、光滑**；薄板与多层失效 |
| 平板多极子（医学物理） | Contini 1997、Wang 1998 | 平板 R/T 剖面 | **只处理上下折射率相同的匹配边界**；未接图形学渲染 |
| 分层扩散（医学物理） | Keijzer et al. 1988 | 界面边界条件 | 非解析；层数 ≤2–3；无稳态剖面 |

## Core Idea

### ① 偶极子：一条边界条件、两个虚拟源

把 Jensen 2001 的式子按本文记号重写（式 2–8）：

$$S_d(x_i,\omega_i;x_o,\omega_o)=\frac1\pi F_t(x_i,\omega_i)\,R(\|x_i-x_o\|_2)\,F_t(x_o,\omega_o)\qquad(2)$$

$$R(r)=\alpha'\frac{z_r(1+\sigma_{tr}d_r)e^{-\sigma_{tr}d_r}}{4\pi d_r^3}-\alpha'\frac{z_v(1+\sigma_{tr}d_v)e^{-\sigma_{tr}d_v}}{4\pi d_v^3}\qquad(3)$$

- $\sigma_{tr}=\sqrt{3\sigma_a\sigma'_t}$，$\sigma'_t=\sigma_a+\sigma'_s$，$\alpha'=\sigma'_s/\sigma'_t$，$D=1/(3\sigma'_t)$。
- 边界条件（式 5 → 6）：$\varphi(r)-2AD\,\partial\varphi(r)/\partial z=0$ 于 $z=0$；$A=(1+F_{dr})/(1-F_{dr})$（式 7）；$F_{dr}$ 用 Egan et al. 1973 的多项式（式 8，分 $\eta<1$ / $\eta>1$ 两支）。
- 外推距离 $z_b=2AD$：**通量在表面上方 $z_b$ 处线性外推为零**。正源在 $\ell=1/\sigma'_t$ 深处、负源在 $-(2z_b+\ell)$ 处 ⇒ 偶极子。

### ② 薄板：多极子（式 9–13）

对厚度 $d$ 的平板，下表面有与上表面**同形**的边界条件：

$$\varphi(r)+2AD\frac{\partial\varphi(r)}{\partial z}=0\quad\text{at }z=d\qquad(10)$$

（这里先假设上下非散射介质折射率相同。）两边条件同时满足的办法只有一个：**无穷次镜像**（先关于 $z=d+z_b$ 镜，再关于 $z=z_b$ 镜，……），得到 $2n+1$ 对偶极子（式 11）：

$$z_{r,i}=2i(d+2z_b)+\ell,\qquad z_{v,i}=2i(d+2z_b)-\ell-2z_b,\quad i=-n,\dots,n$$

反射剖面与透射剖面分别是它们的和（式 12–13）：

$$R(r)=\sum_{i=-n}^{n}\alpha'\Big[\frac{z_{r,i}(1+\sigma_{tr}d_{r,i})e^{-\sigma_{tr}d_{r,i}}}{4\pi d_{r,i}^3}-\frac{z_{v,i}(1+\sigma_{tr}d_{v,i})e^{-\sigma_{tr}d_{v,i}}}{4\pi d_{v,i}^3}\Big]$$

$$T(r)=\sum_{i=-n}^{n}\alpha'\Big[\frac{(d-z_{r,i})(1+\sigma_{tr}d_{r,i})e^{-\sigma_{tr}d_{r,i}}}{4\pi d_{r,i}^3}-\frac{(d-z_{v,i})(1+\sigma_{tr}d_{v,i})e^{-\sigma_{tr}d_{v,i}}}{4\pi d_{v,i}^3}\Big]$$

- **$n=0$ 就是偶极子**（式 3）。
- 每个偶极子的贡献随距离衰减 ⇒ 实际需要的 $n$ 取决于板厚与光学参数；论文用 **1000 对偶极子** 保精度。
- 偶极子的透射是「按同表面的直线距离」硬算的（原文：*assuming the points are on the same surface*）—— **方向与形状全错**，见 Fig. 2。

### ③ 折射率失配：两个外推距离（式 14–16）

当上下界面的折射率比不同（皮肤、叶片都是），$A^{(0)}\ne A^{(d)}$，两个外推点不同：

$$\varphi-2A^{(0)}D\frac{\partial\varphi}{\partial z}=0\ (z=0),\qquad \varphi+2A^{(d)}D\frac{\partial\varphi}{\partial z}=0\ (z=d)\qquad(14\text{–}15)$$

镜像间距必须同时照顾两边：

$$z_{r,i}=2i\big(d+z_b^{(0)}+z_b^{(d)}\big)+\ell,\qquad z_{v,i}=2i\big(d+z_b^{(0)}+z_b^{(d)}\big)-\ell-2z_b^{(0)}\qquad(16)$$

$A^{(0)}=A^{(d)}$ 时退化为式 11。

### ④ 多层：频率空间的 Kubelka-Munk（式 17–22）

**先卷积**：入射通量 $\Phi$ 与透射剖面 $T$ 卷积得辐出度剖面（式 17）；两层直接串起来是 $T_{12}=T_1*T_2$（式 18）—— 但这**不完整**：穿过层 1 的光可能在层 2 里散射回层 1、再散射回层 2（界面多次往返）。把每次往返都写上（式 19）：

$$T_{12}=T_1*T_2+T_1*R_2*R_1*T_2+T_1*R_2*R_1*R_2*R_1*T_2+\cdots$$

**转到频域**（式 20）：卷积变乘积，级数是几何级数（$\mathbf R_1\mathbf R_2<1$）⇒

$$\mathbf T_{12}=\frac{\mathbf T_1\mathbf T_2}{1-\mathbf R_2\mathbf R_1}\qquad(21),\qquad \mathbf R_{12}=\mathbf R_1+\frac{\mathbf T_1\mathbf R_2\mathbf T_1}{1-\mathbf R_2\mathbf R_1}\qquad(22)$$

- 递归代入 $R_1$ 或 $T_1$ 即可任意层；反变换回空间域得 $R(r),T(r)$。
- **公式与 Kubelka 1954 相同，但用在频率空间** —— 原文说也可以看作「把多极子近似当成算子形式的散射函数」（Pharr & Hanrahan 2000）。
- 成立前提：扩散理论在每层内成立（**每层至少几个 mfp**）；层间交互只计多次散射。
- 精度特征（Fig. 3）：**近源最准**（正是最重要的地方），远源略偏但强度已很低。Table 2 是「加不加 KM 修正」的对照：不加修正（no-KM）会系统性低估反射（例如 Fig. 3 左：65.6% vs MC 85.1%；加 KM 81.4%），中间那组甚至低估到 71.5%（MC 94.8%，KM 97.8%）。

### ⑤ 粗糙表面：把 Fresnel 换成 BRDF 的漫反射平均（式 23–26）

- 假设微面模型（Torrance-Sparrow，式 23）：$f_r=DGF/[4(\omega_i\cdot n)(\omega_o\cdot n)]$。
- 光滑时漫反射 Fresnel 是式 8 的 $F_{dr}$；粗糙时用**漫反射平均** $\rho_d$ 代替 —— Torrance-Sparrow 没有解析式，MC 采一次（对给定材质只做一次）⇒ $A=\dfrac{1+\rho_d}{1-\rho_d}$（式 24）。
- $S_d$ 里的两个 Fresnel 透射换成漫透射函数（式 25–26）：

$$\rho_{dt}(x,\omega_o)=1-\int_{2\pi}f_r(x,\omega_o,\omega_i)(\omega_i\cdot n)\,d\omega_i$$

（数值积分制小表；假设所有未被 BRDF 反射的光都漫射进入介质 —— 原文承认这是近似，因透射光有方向分布，但扩散模型用不到它。）
- **可观察后果**：粗糙度 ↑ ⇒ 表面直接反射 ↑、进入介质的光 ↓ ⇒ **次表面分量 ↓、颜色去饱和**（Fig. 7 大理石 $0.1/0.5/1.0$：从「油亮」到「干燥」）。
- **最终外观 = 扩散模型 + 粗糙表面的 BRDF 反射**。

## Technical Approach

### 渲染流程（§3）

- 每一层用多极子（或制表）算 $R,T$ → 频域按式 21–22 合成 → 反变换得总 $R,T$ 剖面。
- **没有解析的傅里叶变换** ⇒ 用**离散傅里叶变换**生成制表剖面（§3）；这对「极薄、高散射、需要大量偶极子对」的层尤其划算（不用每像素重算多极子）。较厚、少散射的单层可以直接用解析多极子。
- 采样：沿用 Jensen 2001 的直接采样散射剖面的 MC 光线追踪器。
- **反射 / 透射的混合（式 27）**：复杂薄几何用入射点、着色点法线 $n_l,n_s$ 加权 $P_d(r)=\frac12(n_s\cdot n_l+1)R_d(r)+\frac12(1-n_s\cdot n_l)T_d(r)$ —— 同向只取反射、反向只取透射。作者说更高精度应改用光子追踪或多重网格扩散求解。
- **纹理（§3.1）**：要么逐点卷积各层的空间变化剖面（贵）；要么沿用「albedo 图」路线：① 纹理先与 R（和 T）剖面卷积（按扩散模糊纹理）；② 归一化纹理使平均为白（保证颜色来自扩散过程而非纹理）；③ 渲染时用剖面算有效扩散，再乘归一化纹理。

### 实验与读数（§4）

**Table 1 — 偶极子 vs 多极子 vs 蒙特卡洛（Fig. 2 的三块板；自由程均 1 mm）**

| 厚度 | 反射 MC | 反射 多极子 | 反射 偶极子 | 透射 MC | 透射 多极子 | 透射 偶极子 |
|---|---|---|---|---|---|---|
| 2 mfp | 51.6% | **49.8%** | 90.2% | 49.8% | **48.1%** | 26.5% |
| 10 mfp | 83.4% | **83.8%** | 90.2% | 13.8% | **13.8%** | 3.0% |
| 20 mfp | 89.0% | **89.0%** | 90.2% | 6.0% | **5.9%** | 0.7% |

**读表要点**：偶极子对三种厚度都报 90.2% 反射 —— 它**根本不知道板有多厚**；薄板反射被高估近 1.8×、透射被低估近 1/2。20 mfp 时偶极子反射反而对了（趋近半无限），但透射仍错 8×（0.7% vs 6.0%）。多极子三档全对。

**Table 2 — 两层材料的卷积 + 频率空间 KM 修正（Fig. 3 的三种材质）**

| 材质 | 反射 MC | 反射 KM | 反射 no-KM | 透射 MC | 透射 KM | 透射 no-KM |
|---|---|---|---|---|---|---|
| Fig. 3 左（厚低散射上层 + 薄高散射下层） | 85.1% | **81.4%** | 65.6% | 1.15% | **0.90%** | 0.42% |
| Fig. 3 中（薄低散射上层 + 薄高散射下层） | 94.8% | **97.8%** | 71.5% | 3.5% | **3.5%** | 8.4% |
| Fig. 3 右（薄高散射上层 + 很厚基底） | 82.1% | **78.0%** | 67.9% | 0.0% | **0.0%** | 0.0% |

**读表要点**：不加 KM 修正（只做 $T_1*T_2$）在三种材质上全部大幅低估反射（65.6 / 71.5 / 67.9 vs 85.1 / 94.8 / 82.1）—— **界面多次往返不是小项**。

**Table 3 — 三层皮肤的光学参数（Tuchin 2000；Fig. 8 用）**

| 层 | $\sigma_a$ R / G / B (mm⁻¹) | $\sigma_s$ R / G / B (mm⁻¹) | $\eta$ | $g$ | $d$ (mm) |
|---|---|---|---|---|---|
| 表皮 epidermis | 2.1 / 2.1 / 5.0 | 48.0 / 60.0 / 65.0 | 1.4 | 0.0 | **0.03** |
| 上真皮 upper dermis | 0.16 / 0.19 / 0.30 | 32.0 / 40.0 / 46.0 | 1.34 | 0.25 | **0.05** |
| 血真皮 bloody dermis | 0.085 / 1.0 / 25.0 | 4.5 / 4.7 / 4.8 | 1.4 | 0.8 | **∞**（半无限） |

**读表要点**：表皮与上真皮**极薄（0.03 / 0.05 mm）、高散射、低吸收**；血真皮**厚、强吸收（尤其 G/B）**。**这就是「薄层下的血色」的数值形态**：顶层负责把光散开、底层负责吸走非红光。

**其余关键读数（§4）**：

- **羊皮纸（Fig. 4）**：约 1 mm 厚 ≈ **4 mfp**，背光照明。透射率：偶极子 **3.3%**、多极子 **22.6%**、MC **21.5%** —— 偶极子把羊皮纸渲得「太暗」。
- **玉佛 + 白漆（Fig. 5）**：玉上喷一层高散射白漆 ⇒ 反射变白、到达玉的光衰减（更不透明）；**但透射光仍是绿的**（仍穿过玉）。多层能同时给出这两件事。
- **树叶（Fig. 6）**：厚吸收层 + 薄高散射层（吸收参数取自 Fukshansky 1993、层结构取自 Hemenger 1977）；**正反面反射显著不同、透射几乎相同**（双色性 bicolor）；用厚度图 + bump 图做叶脉（厚度图当位移图用、增大扩散距离）；**没有用任何纹理**，颜色全来自多次散射。
- **大理石（Fig. 7）**：粗糙度 0.1 / 0.5 / 1.0；小图单独给出次表面分量与粗糙度分量；越粗糙 ⇒ 次表面分量越少、颜色越去饱和。
- **皮肤（Fig. 8）**：XYZRGB 高分辨率头部扫描；上排 = 表皮 / 上真皮 / 血真皮各自的反射与透射贡献 + 表面粗糙度 + 三层合成；下排 = 加纹理后的结果；对比图用 **Jensen 2001 的偶极子参数**：**偶极子高估散射量，脸呈蜡感、半透明得像抹了油**；多层模型因更好近似「高散射表皮 + 真皮 vs 血真皮」而**不那么糊**，同时保留次表面透视（阴影里渗光、背光耳朵）。
- **性能**：MC 光线追踪器；2.8 GHz Pentium IV；单图 **1–5 分钟**；预处理（生成散射剖面）**5 秒到 <1 秒**（1000 对偶极子）。

## Key Contribution

1. **薄板的多极子扩散近似**（式 11–13）：把偶极子镜像成无穷列，$n=0$ 退回偶极子；反射与透射都给对（Table 1）。
2. **折射率失配的多极子**（式 16）：上下界面 $A^{(0)}\ne A^{(d)}$ 时改镜像间距 —— 处理皮肤 / 叶片这类多层异折射率结构的前提。
3. **频率空间的 Kubelka-Munk 多层合成**（式 18–22）：卷积定理把界面多次往返变成几何级数、闭式求和，**可递归到任意层** —— 此前分层扩散只有医学物理的非解析解。
4. **粗糙表面的边界条件**（式 23–26）：用 BRDF 的漫反射平均换掉 Fresnel，给出「粗糙度 ⇒ 次表面分量下降、颜色去饱和」的定量机制。
5. **三层皮肤模型（Tuchin 参数，Table 3）**：第一次用实测组织光学参数渲人脸，并证明它比 Jensen 2001 偶极子少「蜡感」——**单层不是精度问题，是结构问题**。
6. **工程可用**：1000 对偶极子、DFT 制表、预处理 <1 s、每帧 1–5 min —— 在 2005 年是可承受的离线方案。

## Why It Works

- **两个边界条件用镜像法同时满足**：扩散方程是线性的，边界条件是 Robin（$\varphi\mp 2AD\,\partial\varphi/\partial n=0$）；对平板，离一个界面 $2z_b$ 的镜像满足一个界面的零通量条件，再对另一界面镜像 ⇒ 无穷列、几何间距；贡献随距离指数衰减 ⇒ 有限截断可靠。
- **多层在频域是乘积**：卷积定理把「面与面的卷积」变成「频域的乘法」，界面往返的级数求和给出 $1/(1-\mathbf R_2\mathbf R_1)$ —— 只要 $\mathbf R_1\mathbf R_2<1$（物理上意味着层间不会共振放大）。
- **近场准确**：近似在远距离略偏（Fig. 3），但远距离的强度已很低；对渲染而言，误差落在几乎看不见的地方。
- **每层参数有物理直觉**：$\sigma_a,\sigma_s,g,d$ 逐层可读、可改（「血浓度」「黑色素」）—— 这是 Jensen 2001 的「有效三参数」给不了的。
- **粗糙表面只改边界条件**：内部扩散模型不变，只把进入 / 离开表面的 Fresnel 项换成 BRDF 的漫反射平均 ⇒ 低成本获得了「粗糙度让半透明去饱和」的正确趋势。
- **极限检查**：$n=0$ 退化为偶极子；$A^{(0)}=A^{(d)}$ 退化为式 11；单层（无第二层）退化为式 17 —— 三个退化都成立。

## Limitations

**论文自陈**：

- **只对平面平板严格成立**：剖面只对平板有效，任意几何只能是近似；式 27 的按法线混合 R/T 不知道自己与光源之间的几何（作者说高精度需求应改用 MC 光子追踪或多重网格扩散）。
- **扩散理论有适用域**：要求每层至少几个 mfp；薄层需要更多偶极子（原文用 1000 对）。
- **粗糙表面的透射近似**：$\rho_{dt}$ 假设所有没被反射的光都**漫射**进入介质，忽略透射光的 BRDF 方向分布（引 Stam 2001 承认这一点）；Torrance-Sparrow 的 $\rho_d$ 无解析式，靠 MC 求一次。
- **纹理**：只能处理 albedo 图形式的纹理（假设表面局部均匀）；逐点卷积各层剖面「很贵」；归一化白纹理的做法**放弃了纹理颜色对扩散颜色的贡献**（作者明说他们没用「按多极子 R/T 归一化」那条路）。
- **参数不能直接搬**：偶极子的参数是为「半无限样本的整体外观」设计的；Fig. 8 用的是 Tuchin 的组织光学参数，**不是** Jensen 2001 的参数（两者不可直接互换）。
- **未来工作**：把扩散理论推广到有内部结构的物体；探索多层模型能否用于分层半透明材料的次表面散射测量。

**我的冷水**：

1. **没有误差表 / 时间表**：精度只有「总反射 / 总透射百分比」对照（Table 1–2），没有剖面形状的空间误差指标（如 $L_2$）；性能只有「1–5 min」与「5 s → <1 s」，没有分辨率、采样数、方差。
2. **只有 8 页、8 图，全部是离线渲染**；2005 年无代码；2006 年的光谱扩展（$S$ 随波长）是另一篇（Donner & Jensen 2006）。
3. **平面假设对游戏几何是硬的**：角色耳朵、鼻翼、手指都不是平板；式 27 的法线混合是补丁，不能修正曲率导致的误差。
4. **每层均匀、常数参数**：真实皮肤在同一层内也有空间变化（2008 年 Donner et al. 才做异质）；本模型每层给一组常数。
5. **多层合成的 $R_1R_2<1$ 条件与「每层 ≥ 几个 mfp」的前提**在极薄层（角质层 0.03 mm 与 1/σ' 同量级）处其实是可疑的——本文用「多极子 + 1000 对」硬解单层，但把层当连续介质处理。
6. **结果图只有皮肤 / 叶片 / 羊皮纸 / 大理石 / 玉 + 漆**：五个样本全部是「演示」，没有与真实照片的定量比对（除羊皮纸透射率）。
7. **「粗糙度去饱和」是趋势正确的近似**：$\rho_{dt}=1-\int f_r\cos$ 把所有未反射光当漫射进入，真正的粗糙界面会有透射方向分布（微面透射 BRDF）。

## Game Development Relevance

**高（作为「皮肤 / 薄半透明材质为什么这样」的物理参照，而不是可直接跑的技术）。**

- **「脸像蜡」的结构原因**：UE `Subsurface Profile` 是**单层**（[[Jensen 2001 — A Practical Model for Subsurface Light Transport|Jensen 2001]] 偶极子系的四参数），而真实皮肤是 **0.03 mm 高散射表皮 + 0.05 mm 上真皮 + 半无限血真皮**（Table 3）。本文 Fig. 8 直接把两者的差别摆出来：偶极子高估散射 ⇒ 糊、蜡；多层更清晰、保留透光。**这不是滑杆没调好，是模型少了两层**（[[Subsurface Scattering]] 的 Learning Gap #3 至今在实时侧零覆盖）。
- **「粗糙度会吃掉半透明」**：Fig. 7 大理石 roughness 0.1→1.0：越粗糙，表面反射越多、次表面分量越少、颜色越**去饱和**。对角色皮肤的启示：**同一套 SSS 参数在不同 roughness 下视觉差异很大**；把「粗糙的高光 + 单层扩散」当皮肤，会得到「油亮但平」的假脸。
- **薄物体要分反射 / 透射两支**：叶片、纸、耳廓这类薄几何，$R(r)$ 与 $T(r)$ 必须分开（式 27 按法线混合）。游戏里的 `Two-sided Foliage` 就是这条的粗糙工程版，但引擎里往往只做「透光强度」，不做剖面形状。
- **厚度的作用**：Fig. 6 的叶脉用**厚度图当位移图**（增大扩散距离）做出来 —— 这是「厚度调制次表面」的最便宜近似，可搬到角色薄处（耳 / 唇 / 鼻翼）的贴图化。
- **「每层一个可读参数」作为设计语言**：本文结尾强调每层的属性（**血浓度、黑色素**）可以改 —— 这个「参数即物理」的思路二十年后长成了 [[2026-12-26-Liu — Controllable Biophysical Human Faces|Liu et al. 2025]] 的 9 维条件（黑色素 / 血红蛋白 / 含氧量 / 黑色素比 / 表皮厚度）。**2005 在渲染里加层，2025 在生成里加色素。**
- **不能直接搬的**：平面平板假设（耳朵 / 鼻翼 / 手指的曲率误差）、每层几个 mfp 的前提（角质层 0.03 mm 与 $\ell$ 同量级）、离线 1–5 min/帧。

## Unreal Engine Relevance

- **UE 的三个皮肤 shading model 在本文的坐标系里的位置**：
  - `Subsurface`：固定半径的简化透射 —— 连偶极子都不是（最便宜的一档）；
  - `Preintegrated Skin`：d'Eon 2007 的 $R_d$ 曲率预积分 LUT —— 本篇式 3 / 式 12 的「查表化」，**单层**；
  - `Subsurface Profile`：逐材质四参数（散射半径 / 透射色等）—— 最接近 Jensen 2001 偶极子的**单层**。
  - 三者都**没有**「层」这个维度：本文 Table 3 的三层参数在 UE 里没有对应位置。
- **能借的工程直觉**：① **粗糙度与次表面分量是耦合的**（式 24–26）：粗糙表面反射更多 ⇒ 进入介质更少 ⇒ 更不透明、更去饱和。UE 的 profile 不显式做这个耦合，做皮肤时别把 roughness 拉高再指望 SSS 还「亮」。② **薄处（耳朵 / 鼻翼）不是平板**：式 27 的法线混合在引擎里常表现为 `Two-sided` / translucency 的近似，误差就在曲率 ≈ 1/σ' 的地方。③ **厚度图当年当位移图用**（Fig. 6）：UE 里可用 thickness / curvature 贴图调制 SSS 强度，但这不是物理，只是近似。
- **不能照搬的**：多层扩散需要在线解频域卷积 + 多极子求值；用 Tuchin 实测参数（Table 3）直接套 UE profile 的参数是**量纲不对**（profile 的「scatter radius」不是 $\sigma'_t$ 的倒数）。
- **一句话**：UE 的皮肤是「2001 年的偶极子，单层」；本文是「2005 年的多层，离线」。**中间 20 年，实时侧没有把层补上。**

## Technology Evolution

```text
【线：次表面散射 —— 从半无限单层到多层、薄板、粗糙表面】
1977  Nicodemus            BSSRDF 的严格定义
1982  Blinn                单次散射（dusty surfaces）
1992  Farrell & Patterson  偶极子 + 外推距离（医学物理）
1992  Haase & Meyer        Kubelka-Munk 颜料散射
1993  Hanrahan & Krueger   分层表面的单次散射
1999  Dorsey et al.        光子图（风化石头）
1999  Jensen et al.        湿材质路径追踪
2000  Pharr & Hanrahan     散射方程的 MC 评估；Tuchin《Tissue Optics》
2001  Jensen et al.        偶极子进图形学（SIGGRAPH；单层半无限；250×）
2001  Stam                 粗糙表面边界平板的总反射 / 透射
2002  Jensen & Buhler      分级扩散渲染（实用加速）
2003  Mertens et al.       可形变物体交互渲染
2004  Chen et al.          shell texture functions（薄壳 + 厚基底；光子追踪预处理）
2004  Krishnaswamy & Baranoski  生物物理光谱皮肤模型
  ↓
2005  ★ Donner & Jensen    多极子（薄板）+ 折射率失配 + 频率空间 KM 卷积 + 粗糙表面 + 三层皮肤
        · 2 mfp：偶极子反射 90.2% vs MC 51.6%；透射 26.5% vs 49.8%
        · 羊皮纸 4 mfp：3.3% vs 22.6% vs MC 21.5%
        · 1000 对偶极子；预处理 5 s → <1 s；1–5 min/帧（Pentium IV 2.8 GHz）
  ↓
2006  Donner & Jensen      光谱 BSSRDF：两层皮肤（油 / 黑色素 / 血红蛋白）
2007  d'Eon & Luebke       预积分皮肤：Rd(r) 离线 LUT ⇒ 实时（仍单层）
2008  Donner et al.        分层异质皮肤反射模型（空间变化 σa / σs）
2010  Jimenez et al.       动态面部颜色（黑色素 / 血红蛋白随情绪、生理变化）
2015  Iglesias-Guitian et al.  皮肤老化的生物物理光学模型
2023  Aliaga et al.        高光谱肤色空间：从 albedo 反解生物物理属性
2026  Liu et al.           连续生物物理条件的人脸生成（黑色素 / 血红蛋白 / 含氧量 / 表皮厚度）
        · 渲染仍是均匀介质随机游走 SSS + 双 GGX（生成侧的「坐标」走在输运前面一步）
```

**没变的那一句**：**「光在皮肤里走多远，由吸收与散射决定；层决定了光先遇到谁」**；**变的是「层」在哪**：2005 在**输运**里分层（每层 $\sigma_a,\sigma_s,\eta,d$）→ 2006 在**色素**里分层（黑色素 / 血红蛋白）→ 2023 在**反解**里（从 albedo 反解色素）→ 2025 在**生成**里（9 个色素统计量当条件）。**输运侧的分层，在实时管线里至今没有落地。**

## Relationships

### Based On

- **[[Jensen 2001 — A Practical Model for Subsurface Light Transport|Jensen 2001]]**：偶极子公式（式 2–3）、边界条件（式 6）、$A$ 与 $F_{dr}$（式 7–8）、采样框架 —— **本文是它的直接推广，$n=0$ 即退回它**。
- **Farrell & Patterson 1992**：外推距离 $z_b=2AD$；**Patterson et al. 1989**：源深 $\ell=1/\sigma'_t$。
- **Contini et al. 1997 / Wang 1998**：平板多极子（匹配边界）；**Keijzer et al. 1988**：分层扩散的边界条件尝试。
- **Kubelka 1954**：多层 KM 理论（低频域；本文是频率空间版）；**Torrance & Sparrow 1967**：粗糙表面 BRDF；**Egan et al. 1973**：$F_{dr}$ 多项式。
- **Tuchin 2000**：三层皮肤的组织光学参数（Table 3）；**Hemenger 1997 / Fukshansky 1993**：叶片模型与吸收参数。

### Extends

- **Jensen 2001**：从半无限单层 → **薄板（多极子）+ 多层（频率空间 KM）+ 折射率失配 + 粗糙表面**；从「三参数有效偶极子」→「每层可读参数」。
- **Contini 1997 / Wang 1998**：从匹配边界 → 上下折射率失配；从「医学物理的剖面」→「渲染可用的剖面 + 制表」。
- **Kubelka-Munk**：从总反射 / 透射 → **空间剖面**（卷积 + 频域乘积）。

### Contrasts

- **Kubelka-Munk 原始形式**：只给总量，不给空间剖面；本文给 $R(r),T(r)$。
- **全 MC / 光子图**：同精度但慢 100–1000×；本文给解析 + 制表。
- **偶极子（Jensen 2001）**：半无限、单层、光滑；本文的 $n=0$ 退化情形，Table 1 / Fig. 4 是它的反例。
- **医学物理的层状扩散（Keijzer 1988）**：非解析、层数受限、无稳态剖面；本文用「每层多极子 + 频域合成」给出可渲染的剖面。
- **Jensen 2001 的「整体有效参数」vs 本文的「每层参数」**：本文明确说偶极子参数不能直接当多极子参数用（Fig. 8）。

### Related

- **[[2026-12-26-Liu — Controllable Biophysical Human Faces|Liu et al. 2025]]**：20 年后的「色素坐标」—— 用 Aliaga 2023 从 albedo 反解的 9 个统计量当生成条件；渲染是均匀介质随机游走（不是层模型）。**本文的「每层可改血浓度 / 黑色素」在生成侧找到了对应物。**
- **[[2026-11-12-Marquez-Balduque — A Lightweight Differentiable Method for Real-Time Skin Rendering and Digitization|皮肤反解 2026]]**：实时侧的单层反解（把 shader 的 $d$ 当未知量）；本文是离线侧的多层正演。
- **[[2026-12-02-Figueroa-Araneda — JADE Translucency Needs a Medium|JADE 2026]]**：介质型 SSS（内部是逐物体光学常数）——「多层」在 3D 重建里的另一种形态。
- **[[Subsurface Scattering]]**：概念页；本文补齐了 2001 → 2007 之间的缺口（此前误记为「2011 Donner」）。
- **[[2026-11-14]]**：SSS 概念页建页那天的 Daily（其时间线的「2011 Donner」误记已回改，指回本页）。

### Followed By

- **2006 Donner & Jensen**（光谱 BSSRDF，两层皮肤：油 / 黑色素 / 血红蛋白）→ **2007 d'Eon & Luebke**（预积分皮肤，实时化但单层）→ **2008 Donner et al.**（分层异质，空间变化 $\sigma_a,\sigma_s$）→ **2015 Iglesias-Guitian**（老化）→ **2023 Aliaga et al.**（高光谱肤色反解）→ **2025 Liu et al.**（9 维生物物理条件）。
- **待观察**：**多层实时化**（本文的 Future Work 与 2005 年的工程瓶颈；游戏里的单层 profile 至今没有干净替代）；**有内部结构的物体**（2005 的未来工作；2026 JADE 的介质型算另一条路）。

## Personal Knowledge State

**Normal。**

- **Easy**：扩散近似、偶极子、BSSRDF 的概念（来自 [[Jensen 2001 — A Practical Model for Subsurface Light Transport|Jensen 2001]] 与 [[Subsurface Scattering]]）；「层越多越不蜡」的直觉。
- **Normal（本篇要补的）**：
  1. **薄板为什么需要多极子**：下边界条件 ⇒ 镜像无穷列；$n=0$ 是偶极子；
  2. **折射率失配只改镜像间距**（式 16）：$z_b^{(0)}\ne z_b^{(d)}$ 时用两者之和；
  3. **多层在频域是几何级数**（式 21–22）：$T_{12}=\mathbf T_1\mathbf T_2/(1-\mathbf R_2\mathbf R_1)$；
  4. **粗糙度如何进入扩散**：$\rho_d$ 替 $F_{dr}$、$\rho_{dt}$ 替 Fresnel 透射 ⇒ 去饱和；
  5. **Table 1 的 90.2% 恒等式**：偶极子不知道板厚。
- **Hard（暂不读）**：从部分流边界条件（式 5）推出式 6 的详细步骤（Ishimaru 1978）；无穷镜像列的截断误差分析；$\mathbf R_1\mathbf R_2<1$ 在什么物理条件下成立；Torrance-Sparrow $\rho_d$ 的 MC 估计方差。
- **不需要**：旋转 / 采样细节（与 Jensen 2001 相同）、DFT 制表的实现细节。

## Learning Value

1. **「偶极子 = 多极子的 $n=0$」**：一个漂亮的「特例化」例子 —— 把一个近似变成另一个近似的一阶项，然后用镜像法补无穷阶。**遇到「模型只对半无限成立」时，先问边界条件怎么改。**
2. **「卷积在频域变乘法」**：多层界面往返是几何级数，求和闭式 ⇒ 任意层数。这是「换空间解问题」的标准样本（与 12-12 的 Fourier / convolution 线同族）。
3. **「边界条件决定一切」**：折射率失配只改 $z_b$、粗糙表面只改 $A$ 与 $F_t$，内部扩散公式完全不动。
4. **「90.2% 的恒等式」**：Table 1 里偶极子的反射率不随厚度变 —— **检查一个模型是否真的用了某个参数（厚度）**，是读近似模型的好习惯。
5. **「单层是结构问题，不是参数问题」**：Fig. 8 用同一头扫描对比偶极子 vs 多层 —— 「脸像蜡」不是滑杆没调好。
6. **「参数即物理」**：每层的 $\sigma_a,\sigma_s,g,d$ 比偶极子的三个有效参数更可读、更可编辑；这条直觉 20 年后在生成侧结出了 9 维条件。

## Visualization

![[Research/Files/Pictures/Donner 2005 — 图1 偶极子与多极子的镜像配置.png]]
**读图**：左 = 半无限偶极子（正源在 $\ell$、负源在 $-(2z_b+\ell)$，$z_b$ 为外推距离）；右 = 薄板多极子（上下两个边界各镜一次，得到无穷列 $z_{r,i},\ z_{v,i}$，间距 $2(d+2z_b)$）。**整篇论文的机制都在这一列镜像里：$n=0$ 是偶极子，$n\to\infty$ 是薄板。**（Fig. 1，Donner & Jensen 2005）

![[Research/Files/Pictures/Donner 2005 — 图2 薄板反射透射剖面与蒙特卡洛对比.png]]
**读图**：三块板（2 / 10 / 20 mfp，自由程均 1 mm）的反射与透射剖面：偶极子（蓝）、多极子（红）、MC（黑）。2 mfp 时偶极子反射高得离谱、透射的形状和强度全错；10 / 20 mfp 时反射才接近，但透射仍差一个量级。**对应 Table 1。**（Fig. 2，Donner & Jensen 2005）

![[Research/Files/Pictures/Donner 2005 — 图4 羊皮纸背面照明三种模型对比.png]]
**读图**：薄羊皮纸（~1 mm ≈ 4 mfp）从背后照明：左 = 偶极子（太暗，透射率 3.3%）；中 = 多极子（22.6%）；右 = MC 参考（21.5%）。**一张图说明「偶极子不会透光」在画面上是什么样。**（Fig. 4，Donner & Jensen 2005）

![[Research/Files/Pictures/Donner 2005 — 图6 分层叶片正反照明.png]]
**读图**：厚吸收层 + 薄高散射层的叶片，正反两面、正照 / 背照：**正反面反射显著不同、透射几乎相同**（双色性）；颜色全部来自多次散射，未用纹理；叶脉由厚度图当位移图做出。**式 27 的「按法线混合 R/T」在真实资产上的样子。**（Fig. 6，Donner & Jensen 2005）

![[Research/Files/Pictures/Donner 2005 — 图7 大理石粗糙度与次表面分量.png]]
**读图**： translucent 大理石，粗糙度 0.1（左）/ 0.5（中）/ 1.0（右）；小图单独给出次表面分量与粗糙度分量。**越粗糙 ⇒ 表面反射越多、次表面越少 ⇒ 颜色去饱和。**（Fig. 7，Donner & Jensen 2005）

![[Research/Files/Pictures/Donner 2005 — 图8 人体皮肤三层模型.png]]
**读图**：三层皮肤（Table 3 参数）在高分辨率头部扫描上的分解与合成：上排 = 表皮 / 上真皮 / 血真皮各自的反射与透射贡献、表面粗糙度、三层合成；下排 = 加纹理；右侧对比 = Jensen 2001 偶极子参数（蜡感、糊）vs 多层（清晰、保留背光耳朵的透光）。**全篇最重要的一张对照图。**（Fig. 8，Donner & Jensen 2005）

## Notes

- **入库日期 2026-12-26（周五）**，经典线；**SIGGRAPH 2005 / ACM TOG 24(3): 1032–1039，DOI 10.1145/1073204.1073308**；8 页 8 图（PDF-1.4；PDF 取自 `http://jbit.net/~sparky/layered.pdf`，6,622,874 B，已存 `Research/Files/PDF/Donner 2005 - Light Diffusion in Multi-Layered Translucent Materials.pdf`）。UCSD（Craig Donner、Henrik Wann Jensen）；致谢 XYZRGB 提供扫描、Sloan Fellowship + NSF 0305399、CalIT2。
- **为什么是这篇**：[[Subsurface Scattering]] 概念页的时间线只到 Jensen 2001 → d'Eon 2007，中间缺 2005；且库内三处把多层皮肤误记为「Donner et al. 2011」（SSS 概念页时间线与 Important Papers、Jensen 2001 的两处时间线、11-14 Daily）。**它是 Jensen 2001 的 Future Work 第一条的直接兑现**，又和今天前沿（Liu 2025 的 9 个生物物理条件）构成「层 → 色素」的二十年对照，所以今天做「经典 + 回填误记」。
- **库内修正**：今日把 SSS 概念页（时间线、四代表、Important Papers）与 Jensen 2001 笔记（时间线两处、Cold Water 二、Followed By）中的「2011 Donner et al.」改为 **Donner & Jensen 2005**；并在 [[2026-11-14]] 的时间线行加了一句后记。**2006 年 Donner & Jensen 的《A Spectral BSSRDF for Shading Human Skin》（两层皮肤：油 / 黑色素 / 血红蛋白）与 2008 年 Donner et al. 的分层异质模型是不同论文，不要混。**
- **图的取舍**：8 张原图中提取 6 张（Fig. 1, 2, 4, 6, 7, 8），PDF 矢量高分辨率裁剪（矩阵 3×；Fig. 2 / 8 等长图用 2× 保长边 ≤1600 px）；**未提取**：Fig. 3（卷积鲁棒性三组曲线，数字已在 Table 2）、Fig. 5（玉佛 + 白漆，四张照片）。裁剪框按图注 bbox 收紧并逐张确认。
- **表的口径**：Table 1 是三块板的「总反射 / 总透射」（MC vs 多极子 vs 偶极子）；偶极子的透射按「同表面直线距离」硬算（原文注）；Table 2 的 KM / no-KM 指「频率空间修正」开 / 关；Table 3 参数来自 Tuchin 2000（不是 Jensen 2001 的偶极子参数）。
- **术语**：multipole approximation（多极子近似）、extrapolation distance $z_b=2AD$（外推距离）、diffuse Fresnel reflectance $F_{dr}$、reduced albedo $\alpha'$、effective transport coefficient $\sigma_{tr}$、frequency-space Kubelka-Munk、diffuse transmission function $\rho_{dt}$、bicolor（双色性，叶片正反色差）。
- **入库序号**：今日新建两篇 —— [[2026-12-26-Liu — Controllable Biophysical Human Faces|Liu et al. 2025]]（前沿）与本页（经典）；[[Index]] 记 Papers 302 → **304**。
- **未建页的邻居（记名）**：Donner & Jensen 2006（两层皮肤光谱 BSSRDF）、Donner et al. 2008（分层异质）、Tuchin 2000（组织光学）、Farrell & Patterson 1992、Contini 1997 / Wang 1998（平板多极子）、Keijzer 1988（分层扩散）、Kubelka 1954、Egan 1973、Fukshansky 1993、Hemenger 1977、Aliaga 2023（高光谱肤色，**最高优先**）。
- **一条未追的线**：文中「多层在频域 = 几何级数 + 递推」与光学薄膜的特征矩阵、与辐射传输的倍增法（doubling method）同构 —— 都是「把层的响应写成可组合的算子」；下次遇到任意层数的传输问题可对照 [[Linear Transport Theory]]。
