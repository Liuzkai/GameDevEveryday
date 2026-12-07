---
type: concept
user_level: Normal
aliases: [Contact Caching, 接触缓存, Persistent Contact Manifold, 持久接触流形, Witness, 见证者, Warm Starting]
prerequisites: ["[[Contact Dynamics]]", "[[Sequential Impulses]]"]
first_introduced: "1988（Cundall 的分离平面跨步更新，数值式）→ 1990（Baraff 的见证者，缓存式）"
---

# Contact Caching

## Definition

**把上一帧求得的接触信息留到这一帧用**，而不是每帧从零搜、从零解。

"接触信息"不是一件事，是三层完全不同的东西，而且它们的**风险差一个量级**：

| 层 | 缓存的是什么 | 在哪一层 | 典型形态 |
|---|---|---|---|
| **几何层** | 空间关系本身 | 窄相（求解器之前） | 分离平面所嵌的面/边；极值点及其速度；接触点坐标与法线 |
| **拓扑层** | 接触点的**身份** | 窄相 → 求解器入口 | 接触流形（manifold）、feature id、入射边编号 |
| **对偶层** | 求解器的**解** | 求解器内部 | 上一帧的冲量 $\lambda$（warm start）、上一帧的位置增量 |

**本页与 [[Sequential Impulses]] 的分工**：那页讲解算器**怎么迭代**，本页讲**什么东西跨过了帧边界**。三层都叫 "caching"，但只有第一层能被廉价验证。

## Core Principle

**缓存的经济学只有一条式子：**

$$\text{值得缓存}\iff \frac{\text{重算的代价}}{\text{验证的代价}}>1$$

而三层的分母是递减的：

- **几何层**：验证 = 拿缓存的平面/边去判一次分离性，$O(n)$，甚至次线性（连最近顶点一起缓存时）。**分母小，所以这一层的缓存几乎永远划算，而且错了当场暴露。**
- **拓扑层**：验证 = 看这个 id 上一帧是否存在、位置是否还在附近。**便宜，但错了不会报错——它会让 $\lambda$ 张冠李戴。**
- **对偶层**：验证 = 再解一遍。**分母等于分子，这一层严格来说不是缓存，是"有根据的猜测"**——它靠的不是正确性，是"问题在帧间变化不大"这个物理假设。

> **判据：跨帧复用的东西，如果验证它比重新算它还贵，那它就不是缓存，是赌博。** 工程上敢赌，是因为下两层已经把失效率压到了 0.x%。

## Prerequisites

- [[Contact Dynamics]]：接触 = 互补问题（$0\le f\perp\ddot\chi\ge0$），"解"在这个语言里是什么。
- [[Sequential Impulses]]：迭代解算器的结构，$\lambda$ 从哪来、往哪去。
- 增量算法的一般直觉：上一帧的答案是一个**免费的先验**。

## Historical Evolution

```text
1988  Cundall (DEM)        分离平面跨步"数值更新"——继续算，不是缓存
1990  Baraff               ★ 见证者（witness）：缓存可验证的证书，miss 率 0.4–0.8%
2000s PhysX/Bullet/ODE    ★ 持久接触流形：id 成为一等公民，warm start 的键
2005  Catto               ★ 对偶缓存：λ 跨帧传递，收敛成本摊到几帧
2019  Macklin (Small Steps) 每个子步 λ 从零起 —— 主动放弃对偶缓存，用子步数买条件数
2026  ?                   三层之外还有第四层吗（跨帧的几何近似、跨帧的 LOD？）
```

**读法**：这条线不是单调前进的。**2019 年那次是往回走了一步**——[[Macklin 2019 — Small Steps in Physics Simulation|Small Steps]] 把一个大步拆成 $n$ 个子步，每个子步的 $\lambda$ 从零开始，等于**主动扔掉对偶缓存**。它换到的是条件数（子步把 $G$ 的条件数压下去，于是少迭代也能收敛）。

> **判据：缓存与条件数是两种可以互换的预算。** 缓存用"记得上一帧"换迭代次数；子步用"多算几次"换同一个东西。**同一份预算，两条路都能走，选哪条看你的帧时间花在哪。**

## Important Papers

| 论文 | 贡献的层 | 一句话 |
|---|---|---|
| [[Baraff 1990 — Curved Surfaces and Coherence for Non-penetrating Rigid Body Simulation\|Baraff 1990]] | 几何层 | 见证者范式：验证上一帧的证书，验不过才重算。**顺带给出"有摩擦 LCP 是 NP-hard"的最早书面授权** |
| [[Catto 2005 — Iterative Dynamics with Temporal Coherence\|Catto 2005]] | 拓扑层 + 对偶层 | 接触 id = 入射边编号；上一帧 $\lambda$ 当本轮初值。**同样 10 次迭代：无缓存 3 箱倒 / 有缓存 10 箱稳** |
| [[Macklin 2019 — Small Steps in Physics Simulation\|Macklin 2019]] | 拆掉对偶层 | 每子步 $\lambda$ 归零，用步数买条件数 |

## Related Concepts

- [[Sequential Impulses]]：对偶层的载体。**"有状态的求解器"就是从这一层开始的。**
- [[Substepping]]：**缓存的反面**——用更多次、更小的步，换更好的条件数。
- [[Contact Dynamics]]：几何层的输出（接触点、法线、穿透深度）就是它的输入。
- [[Constraint Solving]]：三层缓存在这里的落点是"第五条路线（增量/缓存）"。
- [[Level of Detail]] / 遮挡剔除（Occlusion Culling）：**增量算法家族的非物理成员**——同样靠"上一帧的答案"，同样要问"这个答案能不能被廉价验证"。

## Technologies

| 技术 | 几何层 | 拓扑层 | 对偶层 |
|---|---|---|---|
| PhysX / Chaos | persistent manifold | manifold point id | warm start（可关） |
| Bullet | manifold 缓存 | `m_contactPointId` | warm starting |
| ODE | 每帧重建 | 靠 `dContactGeom` 顺序 | 无（默认） |
| MuJoCo | 每帧重建 | — | `warmstart` 选项 |
| Havok | persistent manifold | 内部 id | 有 |

**一个可观测的推论**：关掉 warm start 后如果抖动没变差，说明**瓶颈不在对偶层**（多半在拓扑层的 id 稳定性，或几何层的流形重建顺序）。

## Game Applications

- **堆叠抖动**：先查三层里哪一层失效。**id 不稳定 ⇒ 抖动有周期性（每帧换 id）**；**warm start 关掉后抖动加剧 ⇒ 对偶层的账**；**缓存全开仍抖 ⇒ 条件数问题，该上子步**。
- **角色卡在几何缝隙里**：几何层每帧重建接触点，法线方向在两个面之间跳变 ⇒ 冲量方向跳变 ⇒ 角色弹飞。**这不是参数问题，是拓扑层没有 id。**
- **高速小物体**：连贯性假设的边界是"一帧内位移不能跨越整个物体"。越界了只能用 CCD，**缓存救不了**。
- **网络同步**：对偶缓存让同一输入在不同机器上得到不同结果（历史不同）⇒ **确定性回放必须关掉它，或者同步它**。

## Personal Knowledge

`Normal`。已经建立的连接：

- **"证书 vs 猜测"**：与 [[Profiling and Measurement]] 里"能验证的指标 vs 只能相信的指标"是同一条判据的不同领域。
- **"预算可以互换"**：缓存 ↔ 迭代 ↔ 子步，三者买的是同一件东西（条件数），价钱不同。这条接进 [[Budget Units]] 的"汇率"语言。
- **未建立**：没有亲手量过"id 抖动导致抖动"这条因果链，只有机制推理。

## Learning Gap

1. **id 稳定性怎么度量**：引擎里有没有现成的计数器（每帧 manifold point 的 churn rate）？没有的话要自己插桩。
2. **三层失效的分离实验**：同一场景分别关掉对偶层、扰动拓扑层、禁掉几何层，看抖动频谱的差异——**这是能把三层判据变成手感的最小实验**（约 1 小时，UE 或 Bullet 均可）。
3. **"第四层"是否存在**：跨帧缓存几何近似（LOD 切换时复用碰撞体）算不算？目前没有论文承载。

## Next Step

- 先做 Learning Gap #2 的分离实验，因为它是唯一能把本页表格变成"看一眼就知道查哪层"的路径。
- 读的顺序：[[Baraff 1990 — Curved Surfaces and Coherence for Non-penetrating Rigid Body Simulation|Baraff 1990]] §7（见证者）→ [[Catto 2005 — Iterative Dynamics with Temporal Coherence|Catto 2005]] §4（缓存与稀疏存储）→ [[Macklin 2019 — Small Steps in Physics Simulation|Small Steps]] §3（为什么敢把 $\lambda$ 归零）。

## Notes

- **建立于 2026-12-07**。建页依据：`grep -ril "contact caching"` 与 `grep -ril "persistent manifold"` 全库 **均 0 命中**，而 `warm start` 已在 **14 个文件**里出现——**概念在用，页没有**。这与 [[Sequential Impulses]] 建页时的情形同型（当时 `sequential impulse` 也是 0 命中）。
- **不与 [[Sequential Impulses]] 合并的理由**：那页的实体是"一种解算器"，本页的实体是"跨帧传递的信息"。**前者可以没有缓存（把 warm start 关掉它仍然存在），后者可以脱离任何一个具体解算器（几何层与解算器无关）。**
- **一处需要小心的措辞**：本页说"对偶层不是缓存"，这是判据意义上的说法，不是说它无效。**它在 99% 的帧里都有效，只是它错的方式是静默的。**
