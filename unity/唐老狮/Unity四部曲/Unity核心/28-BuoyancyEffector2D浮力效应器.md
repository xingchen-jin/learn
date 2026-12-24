> 课程：《Buoyancy Effector 2D · 浮力效应器》· 主讲：唐老师（Unity 核心 · 2D 物理系统 · 效应器专题）
> 用途：复习提纲 | 定位：**在区域里模拟流体**——往上托（浮力）、泡着有阻力、还能像水一样整体流动 | 核查基准：**Unity 2022.3**
> 承接：[[27-AreaEffector2D区域效应器]]（上一课：区域里按角度/大小施力）→ 本课：同一套区域做法 + **默认向上的浮力与阻力** | 下节：点效应器（本课结尾只开题）
> ⚠️ 按**规则3**：2022.3 核对通过，**未回查 2019.4**，故本课不列版本差异项。⚠️ 需注意 3 处：① 面板参数名是 **`Linear Drag`**（不是 `Drag`）；② `Density` 是**液体**密度，沉浮取决于"碰撞体密度 vs 液体密度"，且未开 `Use Auto Mass` 时碰撞体密度固定为 **1**（官方明文）；③ `Angular Drag` 是**阻尼**，不会"让角色翻转"，翻转来自浮力/流力作用于浸没区中心产生的**扭矩**。

---

## 一、本课速览

```
2D 物理系统 · 效应器（Effectors 2D）· 第 5 讲
├── ① 浮力效应器是什么
│     官方定义：定义简单的流体行为——漂浮、流体阻力、流体流动（可控制流体表面，行为发生在表面之下）
│     与区域效应器关系：区域效应器只有"按角度持续施力"；浮力效应器 = 默认向上的浮力 + 阻力 + 流动推力
├── ② 怎么搭（三件套，与区域效应器一致）
│     区域对象（Sprite 显示水 + 半透明蓝 + 排在前面）
│       └── Box Collider 2D：勾 Is Trigger + Used By Effector
│             └── Buoyancy Effector 2D：流体参数
└── ③ 参数（2022.3 Inspector 顺序）
      Use Collider Mask / Collider Mask      ← 与区域效应器一致（继承自 Effector2D）
      Surface Level                          ← 流体表面线（世界 Y 偏移，受 Transform 缩放）
      Density                                ← 流体密度（默认沉浮判据）
      Linear Drag / Angular Drag             ← 液体中的移动/旋转阻力（Rigidbody 没有、只有效应器有）
      Flow Angle / Flow Magnitude / Flow Variation   ← 流体流向（不是浮力大小）
```

> 一句话记忆：**浮力效应器 = 把区域变成"水"：`Surface Level` 画水面线，`Density` 定水有多"托"（比碰撞体密度大就浮），`Linear Drag`/`Angular Drag` 定水里多难动/多难转，`Flow Angle`+`Flow Magnitude`（±`Flow Variation`）定水往哪流；水面线之上不受浮力，相交或之下才受力。**

---

## 二、知识点一：浮力效应器是什么

| 项目 | 内容 | 官方依据 |
| :-- | :-- | :-- |
| 官方定义 | `Buoyancy Effector 2D`：定义简单的流体行为，例如**漂浮**、流体的**阻力**与**流动**；可控制流体表面，流体行为发生在**表面之下** | 2022.3 Manual `class-BuoyancyEffector2D` |
| API 一句话 | "Applies forces to simulate buoyancy, fluid-flow and fluid drag."（施力来模拟浮力、流体流动、流体阻力） | 2022.3 `BuoyancyEffector2D` API |
| 触发方式 | 任何 `Collider2D` **重叠**该效应器区域时，判断是否在 `surfaceLevel` 之下；不在之下不施任何力，在之下则施加浮力把碰撞体**往 `surfaceLevel` 推（即让它浮起来）** | 2022.3 `BuoyancyEffector2D` API |
| Trigger 要求 | 官方："主要设计为与设为 Trigger 的 Collider2D 配合"，以便碰撞体**重叠**该区域并接受浮力 | 2022.3 `BuoyancyEffector2D` API |
| 课堂定位 | 与区域效应器相比，**多了一个默认向上的力**（浮力），下面的 `Flow Angle/Magnitude` 只决定"水流往哪流" | 课堂文稿 |
| 与区域效应器核心区别 | 区域效应器：按 `Force Angle` 给恒力；浮力效应器：**先判断浸没状态**（浸没面积），再算浮力 + 阻力 + 流向力 | 官方 API 释义 |

---

## 三、知识点二：课堂搭建流程复现

复用 `lesson 10` 练习场景（悬崖位置再加一片水域）：

| 步骤 | 操作 | 要点 |
| :-- | :-- | :-- |
| 1 | 创建 2D 对象 → 加方形（四边形）Sprite，放在**悬崖位置** | 当作水体可视化 |
| 2 | 调整大小、颜色改为**蓝色 + 半透明**、提高排序让角色在其上方显示 | 与区域效应器一样是"看得见的区域" |
| 3 | 添加 `Box Collider 2D`，勾 **`Is Trigger`** + **`Used By Effector`** | 前者允许角色重叠，后者声明"这是效应器区域" |
| 4 | 添加 `Buoyancy Effector 2D` | 面板中出现一条**水平横线** = `Surface Level` 的可视化 |
| 5 | 运行，把角色移入水中 | 初始直接**穿透**（角色 `Gravity Scale` 之前调得很大，重力 > 浮力） |
| 6 | 选中效应器，把 `Density` 改为 **5** | 角色（碰撞体密度 1）比水轻 → 浮起来，**与水面线相交**时达到浮力/重力平衡 |
| 7 | 跳跃 / 水中移动 | 始终受向上浮力，呈现"漂着"的手感 |
| 8 | 把 `Flow Magnitude` 改 **20** | 水流向前推（+X）；同时浮力照旧 → 既上浮又被推着走 |
| 9 | 把 `Flow Angle` 改 **45** | 流向斜向；仍会到达某平衡位置停下 |
| 10 | 取消角色 `Rigidbody 2D` 的 `Freeze Rotation Z` 约束 | 角色开始翻转/被推倒（原因见下"扭矩"） |
| 11 | 拖动/修改 `Surface Level` | 临界区域上下移动：水面线越低头越早浸没 |

---

## 四、参数总览（2022.3 Inspector 顺序）

| # | 参数 | 作用（2022.3 官方口径） | 课堂备注 |
| :-- | :-- | :-- | :-- |
| 1 | `Use Collider Mask` | 不勾 → 用**全局碰撞矩阵**作默认 | 与区域效应器一致 |
| 2 | `Collider Mask` | 勾选后显示：指定哪些层的 Collider 可与效应器交互 | 同上 |
| 3 | `Surface Level` | 流体表面位置：物体在其**上方不受浮力**；**相交或完全在其下**受浮力。世界空间 **Y 轴偏移**，且被**对象 Transform 缩放** | 面板里那条横线 |
| 4 | `Density` | **流体密度**。密度比流体大的碰撞体下沉、比流体小的上浮、相同的悬浮 | 默认值 1 附近直接穿透，改 5 浮起 |
| 5 | `Linear Drag` | **线性阻力**：影响位置移动的阻力，**仅在流体内部生效**；按**浸没面积**计算，且施力点在**浸没区中心**，因此**可能产生扭矩（让物体转动）** | AI/文稿里的 "Drag" |
| 6 | `Angular Drag` | **旋转阻力**：影响旋转的阻力，仅在流体内部生效；同样按浸没面积；数值越大模拟越黏的流体，越难旋转 | 解锁 Z 轴后看效果 |
| 7 | `Flow Angle` | 流体流动的**世界角度**（度）：流向 | 默认 0 → +X |
| 8 | `Flow Magnitude` | 流体流动的"力道"；与 `Flow Angle` 合成流向推力；**可为负 → 反向 180°** | 改 20 → 明显向前推 |
| 9 | `Flow Variation` | 流体力的**随机变化**：可填正或负，从 Magnitude **随机加或减** | 课堂未展开 |

> **命名提示**：2022.3 手册与 Inspector 写 **`Linear Drag`**，脚本属性是 `linearDrag`；API 里没有 `BuoyancyEffector2D.drag`。`Angular Drag` → `angularDrag`。

---

### 4.1 `Density`：流体密度（本课最易误读）

| 要点 | 说明 | 官方依据 |
| :-- | :-- | :-- |
| 它指谁 | **效应器（液体）的密度**，不是角色的 | API："The density of the fluid" |
| 怎么判定沉浮 | 官方：浮力通过比较**效应器密度**与 **`Collider2D.density`** 算出；碰撞体更稀 → 浮；更密 → 沉；**相等 → 不受浮力，既不浮也不沉** | `BuoyancyEffector2D.density` |
| 碰撞体密度哪来 | `Collider2D.density` 只在 `Rigidbody2D.useAutoMass = true` 时可设；`useAutoMass = false`（默认）时**密度固定为 1** | 同上 + `Rigidbody2D.useAutoMass` |
| 直接推论 | 未开 `Use Auto Mass` 时：`Density > 1` 就浮，`< 1` 就沉，`= 1` 悬浮 | 官方原文明文 |
| 课堂现象解释 | 角色初始穿透是重力过大（`Gravity Scale` 调高了）；把 `Density` 改 5（>1）后净浮力向上，角色浮起，**部分浸没**时浮力≈重力而漂在水面线附近 | 课堂 + `surfaceLevel` 释义 |
| 老师口播 | "密度越大会下沉、越小会上浮"——说的是**物体（碰撞体）密度**相对于液体；老师随后补了"这个密度指的是液体的密度"，笔记以此为准 | 官方同义 |

### 4.2 `Surface Level`：流体表面线

| 要点 | 说明 | 官方依据 |
| :-- | :-- | :-- |
| 定义 | 一条沿 **X 轴无限延伸**的水平线，可在 **Y 轴**任意位置；即流体的"水面" | `BuoyancyEffector2D.surfaceLevel` |
| 三种状态 | 线以下 = submerged（浸没）；线以上 = not submerged（不浸没）；**与线重叠 = partially submerged（部分浸没）** | 同上 |
| 区域 vs 水面 | 效应器上碰撞体只定义**区域范围**，不代表水面；重叠区域内的碰撞体再与 `Surface Level` 比较 | 同上 |
| 偏移性质 | 手册：世界空间 Y 偏移，但会**受对象 Transform 缩放影响** | Manual 表 |
| 玩法用途 | 抬高/降低水面可做"注水/放水"效果；常用单个 `Box Collider 2D` + 一个效应器 | API 释义 |
| 课堂观察 | 改水面线后，角色达到平衡的"临界区域"随之改变 | 课堂文稿 |

### 4.3 `Linear Drag` / `Angular Drag`：流体阻力

| 要点 | 说明 | 官方依据 |
| :-- | :-- | :-- |
| 与 Rigidbody2D 阻力的区别 | 相似（`Rigidbody2D.drag` / `angularDrag`），但**更复杂**：不仅与速度有关，还**考虑碰撞体的浸没面积**；只在水里生效 | `linearDrag` / `angularDrag` API |
| `Linear Drag` 额外点 | 阻力施加在**浸没区域中心**，因此**能产生扭矩**（可使物体旋转） | `linearDrag` API |
| `Angular Drag` 额外点 | 越大越像黏稠液体，越难旋转 | `angularDrag` API |
| 课堂现象 | 角色原本锁了 Z 轴旋转；解锁后，角色在流体中被推倒/翻转——**起因是浮力/流力在部分浸没时作用于浸没区中心产生扭矩**；`Angular Drag` 只负责把这种旋转"拖慢" | 课堂 + API 综合 |

### 4.4 `Flow Angle` / `Flow Magnitude` / `Flow Variation`：流体流向力

| 要点 | 说明 | 官方依据 |
| :-- | :-- | :-- |
| 作用对象 | 三者只决定**流体的流向与推力**，与浮力大小无关（浮力看 `Density`） | 课堂 + API |
| 施力点 | 流力施加在**浸没区域中心**：完全浸没时**不产生扭矩**；**部分浸没（与水面线相交）时会产生扭矩** | `flowAngle`/`flowMagnitude`/`flowVariation` API |
| 方向 | `Flow Angle` = 世界空间角度（度）；`Flow Magnitude` 与它合成推力；**负 Magnitude = 反方向 180°** | Manual 属性表 |
| 随机 | `Flow Variation` 在 Magnitude 基础上随机 ±变化（正负随填） | API |
| 课堂演示 | Magnitude 20 → 角色被持续向前推；Angle 45 → 斜向推，最后仍达平衡 | 课堂文稿 |
| 默认值 | 课堂口述默认 `0, 0, 0`（手册未列默认值，标为课堂/Inspector 实测） | — |

---

## 五、课堂演示复现表（现象 → 原因）

| 观察到的现象 | 对应机制 | 结论 |
| :-- | :-- | :-- |
| 角色进入水域直接穿透、没浮起 | 角色 `Gravity Scale` 大，重力 > 浮力 | 浮力不是"必浮"，要与重力比较 |
| `Density` 改 5 后，角色浮在水面线处不沉降 | 碰撞体密度（1）< 液体密度（5）→ 有净向上浮力；部分浸没时浮力与重力平衡 | 官方："比较密度决定浮沉" |
| 水中跳跃后仍持续受向上力 | `surfaceLevel` 之下/相交持续施加浮力 | 与水位线相关，随时判断 |
| `Flow Magnitude = 20` 后角色被向前推着走 | `Flow Angle = 0` + `Magnitude = 20` 产生 +X 持续推力，与浮力叠加 | 流向力独立于浮力 |
| `Flow Angle = 45` 后角色斜向移动、最终停下 | 流向改变，仍会到某平衡点 | 流向≠浮力 |
| 解锁 Z 轴旋转约束后角色翻转/被推倒 | 部分浸没时，浮力/流力（及 Linear Drag）作用在浸没区中心，与质心不重合 → **扭矩**；`Angular Drag` 只减小旋转 | 角色一般仍应锁 Z 轴旋转 |
| 拖动 `Surface Level`，平衡位置改变 | 判定浸没的基准线变了 | 用它可以调"临界区域" |

---

## 六、与区域效应器对照（复习用）

| 对比项 | Area Effector 2D | Buoyancy Effector 2D |
| :-- | :-- | :-- |
| 是否判断浸没状态 | 不判断（在区域内即受力） | **判断**（与 `Surface Level` 比较，分全浸、不浸、部分浸） |
| 默认施力 | 无（需设 `Force Angle`/`Magnitude`） | **有：向上浮力**（趋向水面线） |
| 方向力参数 | `Use Global Angle` + `Force Angle`、`Force Magnitude`、`Force Variation` | `Flow Angle`、`Flow Magnitude`、`Flow Variation`（无 `Use Global Angle`） |
| 阻力参数 | `Drag`、`Angular Drag` | **`Linear Drag`**、`Angular Drag` |
| 作用点参数 | `Force Target`（Rigidbody/Collider） | 固定作用于**浸没区域中心**（API 明文） |
| 公共参数 | `Use Collider Mask`、`Collider Mask` | 同（继承自 `Effector2D`） |
| 区域碰撞器 | `Box Collider 2D`，勾 `Used By Effector` + `Is Trigger` | 同 |

---

## 七、应用场景（课堂归纳 + 官方）

- **2D 水流**：平台间连接处用序列帧/动画做"水在流"的视觉，再用浮力效应器做**真正的物理推进与漂浮**。
- **漂浮玩法**：角色、箱子在水面上下浮动；水密度、`Surface Level` 决定漂浮手感（浅水只浸脚 vs 深水全身浸没）。
- **流体阻力区**：用 `Linear Drag` / `Angular Drag` 模拟水中移动变慢、旋转困难。
- **官方定位**：定义简单流体行为（漂浮、阻力、流动），常用于水面增减（注水/放水）。

---

## 八、易错点排查

| 现象 | 可能原因 | 处理 |
| :-- | :-- | :-- |
| 完全不浮、直接穿过 | `Density` ≤ 碰撞体密度（未开 Use Auto Mass 时为 1）；或角色重力过大；或碰撞器没勾 Trigger/Used By Effector | 提高 `Density`（>1），或降 `Gravity Scale`，检查两个勾选 |
| 浮得太高/太低 | `Density` 相对过大；`Surface Level` 位置不对 | 调 `Density` 与水面线；观察部分浸没的平衡 |
| 物体在水里乱转、被推倒 | 部分浸没时浮力/流力/线性阻力作用于浸没区中心产生扭矩；或 Z 轴旋转未锁 | 锁 `Freeze Rotation Z`；或调小 `Angular Drag`/流向力 |
| 角色在水里滑不停 | `Linear Drag` 太小 | 增大 `Linear Drag` 模拟黏稠水 |
| 水流方向反了 | `Flow Angle` 不对，或 `Flow Magnitude` 为负 | 正向角度或把 Magnitude 取正值 |
| 设了 Drag 却没阻力感 | 对象只在水面之上（未浸没），阻力**仅在流体内部生效** | 确认对象与区域/水面线关系 |
| 改了水面线高度没按预期生效 | `Surface Level` 是**世界 Y 偏移且随对象缩放**，注意父级缩放 | 复核对象 `Scale` 与位置 |

---

## 九、版本差异表

> 按**规则3**：本课以 2022.3 官方手册核对通过，**未再回查 2019.4**，故不列版本差异项。

---

## 十、背诵版小结

1. `Buoyancy Effector 2D`：在区域里模拟流体——**浮力、流体阻力、流体流动**。
2. 搭建三件套：Sprite 区域 + `Box Collider 2D`（`Is Trigger` + `Used By Effector`）+ `Buoyancy Effector 2D`。
3. `Density` 是**流体密度**；判定沉浮靠**碰撞体密度 vs 流体密度**：小则浮、大则沉、相等悬浮。
4. 默认 `useAutoMass = false` → 碰撞体密度固定 **1** ⇒ `Density > 1` 浮、`< 1` 沉、`= 1` 悬浮。
5. 浮力把碰撞体往 `Surface Level` 推；平衡时以**部分浸没**停在水面线附近。
6. `Surface Level`：线之上不受浮力，相交/之下才受力；世界 Y 偏移、受 Transform 缩放、可调水面高度。
7. 面板叫 **`Linear Drag`**（API `linearDrag`），和 `Rigidbody2D.drag` 不同：**按浸没面积**计算，且只在水中生效。
8. `Angular Drag` 是旋转阻尼，越大越黏；它是"变慢"，不是"让角色翻转"。
9. 翻转/旋转来自扭矩：浮力、流力、线性阻力都作用在**浸没区域中心**，部分浸没时偏离质心。
10. `Flow Angle` / `Flow Magnitude` / `Flow Variation` 只决定**流向力**，不改变浮力大小。
11. `Flow Magnitude` 可为负（反向 180°）；`Flow Variation` 在 Magnitude 上随机 ±。
12. 完全浸没时流力不产生扭矩；部分浸没时会产生。
13. `Use Collider Mask` / `Collider Mask` 与区域效应器完全一致，不勾用全局碰撞矩阵。
14. 应用：2D 水流（美术序列帧 + 物理浮力）、漂浮区、流体阻力区。

---

## 十一、内容正确性核查（Unity 2022.3 官方资料）

| # | 说法（课堂文稿 / AI 总结） | 结论 | 官方依据 |
| :-- | :-- | :-- | :-- |
| 1 | 浮力效应器模拟流体的浮动和阻力相关设置，让玩家在区域内感觉在水里移动 | ✅ 正确 | Manual：defines simple fluid behaviour such as floating and the drag and flow of fluid |
| 2 | 官方定义涵盖浮力、流体流动、流体阻力 | ✅ 正确 | API：Applies forces to simulate buoyancy, fluid-flow and fluid drag |
| 3 | 需要区域碰撞器并勾 `Is Trigger` 与 `Used By Effector` | ✅ 正确（官方称"主要设计为与 Trigger Collider 配合"） | `BuoyancyEffector2D` API 描述 |
| 4 | 老师：密度越大碰撞体下沉，越小上浮，相同悬浮 | ✅ 原理对，但需限定为"**碰撞体密度**相对**流体密度**"；参数 `Density` 本身是流体密度 | `BuoyancyEffector2D.density` API |
| 5 | 参数 `Density` 指液体（流体）的密度 | ✅ 正确 | API：The density of the fluid |
| 6 | AI：对象进入触发器若密度小于该值上浮，大于下沉 | ✅ 正确 | 同第 4 行 |
| 7 | 未提及 `Use Auto Mass` 的影响（AI 与文稿均未提） | ⚠️ 官方重要补充：`useAutoMass = false` 时 `Collider2D.density` 固定为 1 → 效应器密度 >1 浮、<1 沉 | `BuoyancyEffector2D.density`、`Rigidbody2D.useAutoMass`、`Collider2D.density` |
| 8 | 老师改 `Density = 5` 后角色浮起（原角色重力大） | ✅ 与官方一致（5 > 碰撞体密度 1） | 同上 |
| 9 | `Surface Level`：高于此线不施浮力，以下或相交施加 | ✅ 正确 | Manual 表：above → no buoyancy；intersecting or completely below → applied |
| 10 | 官方更细：与线重叠 = partially submerged（部分浸没），线以下 = submerged | ✅ 补充 | `surfaceLevel` API |
| 11 | AI：场景中表现为横线标识 | ✅ 编辑器可视化（手册正文未写 gizmo，属界面实况） | Manual Inspector 截图 / 课堂实测 |
| 12 | `Surface Level` 是沿世界 Y 轴偏移 | ✅ 正确，另需注意它**受 GameObject Transform 缩放影响** | Manual 属性表 |
| 13 | AI/文稿：阻力系数 `Drag` 与 `Angular Drag` 同区域效应器 | ⚠️ 名称需补正：2022.3 手册/Inspector 为 **`Linear Drag`**（API `linearDrag`，无 `drag` 页） | `linearDrag` API、Manual 属性表 |
| 14 | `Linear Drag` / `Angular Drag` 只在水里生效 | ✅ 正确 | Manual 表：only applies when inside the fluid |
| 15 | 阻力与之前区域效应器一样 | ⚠️ 机制更深：浮力效应器阻力按**浸没面积**算，且线性阻力作用于浸没区中心可产生扭矩 | `linearDrag` / `angularDrag` API |
| 16 | AI：解除 Z 轴旋转约束后，`Angular Drag` 生效，角色在推力作用下翻转，"印证阻尼控制" | ⚠️ 因果不严谨：`Angular Drag` 是**阻尼**（让旋转变慢），不会产生翻转；翻转来自浮力/流力/线性阻力作用于浸没区中心产生的**扭矩** | `angularDrag` API（slows angular movement）+ `flowAngle`/`linearDrag` API（可产生 torque） |
| 17 | AI：流向力三者决定流体宏观流向与强度，不影响浮力大小 | ✅ 正确 | 参数释义：Fluid flow applies forces in specified direction |
| 18 | AI：三者默认值均为 `0, 0, 0` | ⚠️ 手册未列默认值，按课堂/Inspector 实测记录 | Manual 未列 |
| 19 | `Flow Magnitude` 设 20 产生向前推力 | ✅ 正确（`Flow Angle = 0` → +X 方向；Magnitude 为负则反向 180°） | Manual 表、`flowMagnitude` API |
| 20 | `Flow Variation` 可正可负，随机加/减 | ✅ 正确 | Manual 表、`flowVariation` API |
| 21 | 浮力与流力部分浸没时产生扭矩；全浸没流力不产生扭矩 | ✅ 正确（官方明文） | `flowMagnitude` / `flowAngle` / `flowVariation` API |
| 22 | 老师：浮力效应器相对区域效应器多了个默认向上的力 | ✅ 正确概括 | API：buoyancy forces 尝试把碰撞体推向 surfaceLevel |
| 23 | AI："密度越大，等效浮力越强，被推升高度越高" | ⚠️ 方向对但不绝对：严格是**比较密度决定净浮力方向**，平衡位置由浸没比例决定；未开 Use Auto Mass 时 >1 即浮 | `density` API |
| 24 | AI：遮罩参数与区域效应器完全一致 | ✅ 正确（继承自 `Effector2D`：`useColliderMask` / `colliderMask`） | `BuoyancyEffector2D` API 继承成员 |
| 25 | AI 导图：`阻力系数（Drag & Angular Drag）`；`浮力表面线` 等中文别名 | ⚠️ 名词对照：`Surface Level`（表面线）、`Density`、`Linear Drag`、`Angular Drag`、`Flow Angle/Magnitude/Variation` | Manual 属性表 |
| 26 | 转写：`福利效应器`、`浮力效应期`、`BUOYANCY effect or 2D`、`box connect ed 2D`、`use by effector` | ⚠️ 需正名 | **Buoyancy Effector 2D**、**Box Collider 2D**、**Used By Effector** |

**核查小结**

- **按规则3**：本课以 2022.3 手册/API 核对通过，**未回查 2019.4**，不形成版本差异结论。
- **须纠正或补正 4 处**：
  1. 面板字段名为 **`Linear Drag`**（脚本 `linearDrag`），不是 `Drag`；`Angular Drag` 保留；
  2. `Angular Drag` 是**阻尼**，"解除 Z 轴后翻转"的成因是**浸没区中心施力产生的扭矩**（浮力/流力/线性阻力均可），不是 Angular Drag 让角色翻；
  3. `Density` 沉浮机制的官方硬口径：比较 `Collider2D.density`，且 `useAutoMass = false` 时碰撞体密度固定为 **1**（>1 浮 / <1 沉 / =1 悬浮）——文稿和 AI 都只说"密度大小"，缺这层关键；
  4. 浮力效应器阻力**按浸没面积**计算，比 `Rigidbody2D` 阻力复杂，不可简单等同"和区域效应器一样"。
- **手册未列默认值**（`Flow*` 默认 0、`Density` 默认值等）按课堂/Inspector 实测记；水面线可视化横线为编辑器显示（手册无文字），均已在笔记标注。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 官方资料）
> - Buoyancy Effector 2D 手册 2022.3（定义、全部属性表、`Surface Level`/`Density`/`Linear Drag`/`Angular Drag`/`Flow*` 释义）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-BuoyancyEffector2D.html
> - `BuoyancyEffector2D` API 2022.3（定义、属性清单、继承 `Effector2D` 成员）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/BuoyancyEffector2D.html
> - `BuoyancyEffector2D.density`（比较 `Collider2D.density`；未开 `useAutoMass` 时密度固定 1）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/BuoyancyEffector2D-density.html
> - `BuoyancyEffector2D.surfaceLevel`（线沿 X 无限延伸、全浸/不浸/部分浸）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/BuoyancyEffector2D-surfaceLevel.html
> - `BuoyancyEffector2D.linearDrag` / `angularDrag`（按浸没面积、施于浸没区中心可生扭矩）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/BuoyancyEffector2D-linearDrag.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/BuoyancyEffector2D-angularDrag.html
> - `BuoyancyEffector2D.flowAngle` / `flowMagnitude` / `flowVariation`（扭矩条件、负值反向）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/BuoyancyEffector2D-flowAngle.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/BuoyancyEffector2D-flowMagnitude.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/BuoyancyEffector2D-flowVariation.html
> - `Collider2D.density` / `Rigidbody2D.useAutoMass`：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Collider2D-density.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rigidbody2D-useAutoMass.html
> - Effectors 2D 总览手册 2022.3：https://docs.unity3d.com/2022.3/Documentation/Manual/Effectors2D.html

---

**相关笔记**：[[27-AreaEffector2D区域效应器]]（上一课）· [[26-ConstantForce2D恒定力]] · [[22-Rigidbody2D刚体]] · [[学习笔记规则]]
