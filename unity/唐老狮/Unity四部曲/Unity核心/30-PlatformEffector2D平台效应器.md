> 课程：《Platform Effector 2D · 平台效应器》· 主讲：唐老师（Unity 核心 · 2D 物理系统 · 效应器专题）
> 用途：复习提纲 | 定位：**让碰撞器"分方向"**——从下面能穿上去、从上面踩得住；还能关掉两侧摩擦/弹力 | 核查基准：**Unity 2022.3**
> 承接：[[29-PointEffector2D点效应器]]（上一课：按距离吸/斥）→ 本课：**单向平台**（2D 平台跳跃游戏最常用）→ 下节：表面效应器（本课结尾开题）
> ⚠️ 按**规则3**：2022.3 核对通过，**未回查 2019.4**，不列版本差异项。⚠️ 需纠正/注意 4 处：① 平台效应器**不用勾 `Is Trigger`**（官方：通常不设 Trigger，碰撞器照常碰撞），只勾碰撞器的 `Used By Effector`；② **`Use One Way Grouping` 是给"穿过平台的那个物体"的多个碰撞器分组**，不是"平台由多个碰撞器组成"（老师与 AI 都讲反了）；③ `Surface Arc` / `Side Arc` 判定的是**碰撞法线**落在弧内与否，不是"平台几何区域"；④ `Use One Way` 的官方机制是"**进入局部空间后线性速度 < 0 才允许碰撞**"。

---

## 一、本课速览

```
2D 物理系统 · 效应器（Effectors 2D）· 第 7 讲：Platform Effector 2D 平台效应器
├── ① 是什么
│     官方：施加各种"平台"行为——单向碰撞、移除侧面摩擦/弹性 等
│     课堂：做 2D 游戏里的"平台 / 可往上跳的墙壁"——从下能跳穿，从上能站住
│     与其它效应器的最大区别：碰撞器**不做 Trigger**（要真碰撞），只勾 Used By Effector
├── ② 怎么搭（两个平台对比）
│     方形平台：Sprite + Box Collider 2D（勾 Used By Effector，不勾 Is Trigger）+ Platform Effector 2D
│     圆形平台：Sprite + Circle Collider 2D（同上）——专门演示 Surface Arc
├── ③ 参数（2022.3 Inspector 顺序）
│      Use Collider Mask / Collider Mask
│      Rotational Offset            ← 局部"上"的旋转偏移（斜平台让它对上）
│      Use One Way                  ← 是否启用单向碰撞（默认勾）
│      Use One Way Grouping         ← 把"穿过平台的物体"的多个碰撞器成组
│      Surface Arc                  ← 以局部 up 为中心的弧（弧内=实体面，弧外=可单向）
│      Use Side Friction / Use Side Bounce  ← 侧面是否用摩擦/弹性（默认不勾）
│      Side Arc                     ← 以局部 left/right 为中心的弧（弧内=侧面行为）
└── ④ 应用：单向平台、可穿跳平台、斜平台、悬崖防止贴墙卡住、墙面弹跳
```

> 一句话记忆：**平台效应器 = "筛方向"：`Rotational Offset` 把"顶"转正，`Use One Way` 决定下穿/上站（只让向下速度的接触生效），`Surface Arc` 说"多大一片算实体面"（弧内不能穿，弧外可单向），`Side Arc` + `Use Side Friction/Bounce` 说"哪些法线算侧面、侧面有没有磨/弹"；碰撞器不勾 Trigger、只勾 `Used By Effector`。**

---

## 二、知识点一：平台效应器是什么

| 项目 | 内容 | 官方依据 |
| :-- | :-- | :-- |
| 官方定义 | `Platform Effector 2D`：施加平台行为，如**单向碰撞**、**移除侧面摩擦/弹性**等 | 2022.3 Manual `class-PlatformEffector2D` |
| API 一句话 | "Applies 'platform' behaviour such as one-way collisions etc." | `PlatformEffector2D` API |
| **Trigger 用法** | 官方："与效应器配合的碰撞器**通常不设为 Trigger**，以便其它碰撞器能与它**碰撞**"；API：源为 Trigger → 重叠即施效；源非 Trigger → 仅接触时施效 | Manual 顶部 + API |
| 课堂定位 | 做"**2D 游戏中的平台，或可往上跳的墙壁**"：从下跳得上去，从上面可以站/不能穿下 | 课堂文稿 |
| 为什么不用 Trigger | 平台本来就需要"踩得住"，不能像水/风那样直接穿过；老师称"唯一不做触发器"，但**2022.3 官方下表面效应器同样 typically non-triggers**——不用 Trigger 的是"平台+表面"这类接触型效应器 | 课堂 + 官方 `class-PlatformEffector2D` / `class-SurfaceEffector2D` |
| 构造 | 平台对象（方形/圆形 Sprite）+ 对应 `Collider 2D`（`Used By Effector` 勾选）+ `Platform Effector 2D` | 课堂演示 |

---

## 三、知识点二：课堂搭建流程复现

| 步骤 | 操作 | 要点 |
| :-- | :-- | :-- |
| 1 | 新建两个平台对象：一个**方形** Sprite（`Box Collider 2D`），一个**圆形** Sprite（`Circle Collider 2D`） | 圆形专门看 `Surface Arc` |
| 2 | 只勾碰撞器的 **`Used By Effector`**，**不勾 `Is Trigger`** | 需要实体碰撞 |
| 3 | 各加一个 `Platform Effector 2D` | 参数面板一通 |
| 4 | 复制作对照平台：删掉 `Platform Effector 2D` 并取消 `Used By Effector` | 普通碰撞器（对照组） |
| 5 | 运行，从下方跳 | 对照平台**跳不上去**（被挡住）；带平台效应器的**可以钻上去，再落到上面站住** |
| 6 | 站在平台上方 | 被挡住，不会掉下去（从上面能站） |
| 7 | 圆形平台·也同理：下方能上、上方能站 | 与方形一样 |
| 8 | 取消 `Use One Way` 再跳 | 从下面又跳不上去了（单向失效 → 回到普通碰撞） |
| 9 | 改 `Rotational Offset` | 观察半圆/顶面朝向变化 → 对上斜平台 |
| 10 | 圆形平台把 `Surface Arc` 从默认 180 改为 **300** | 只有**没被弧覆盖的 60°** 能从下穿，其它方向都当实体墙 |
| 11 | 把平台拉长，`Side Arc` 调、`Use Side Friction` 开/关 | 关：贴着竖边按住移动键也会**滑落**；开：能**贴墙**（两者间有相互作用力才摩擦） |
| 12 | `Use Side Bounce` 开关 | 开：按材质弹性在侧边**弹来弹去**；关：侧边不反弹 |

---

## 四、参数总览（2022.3 Inspector 顺序）

| # | 参数 | 官方作用（2022.3） | 课堂/实测备注 |
| :-- | :-- | :-- | :-- |
| 1 | `Use Collider Mask` | 勾 → 使用 `Collider Mask`；不勾 → 用**全局碰撞矩阵**作默认 | 与前几课一致 |
| 2 | `Collider Mask` | 选择哪些层可与效应器交互的遮罩 | 同上 |
| 3 | `Rotational Offset` | **相对局部 up 的旋转偏移角**；旋转局部 up 会把**面与侧两者**一起转 | 做斜平台时调它（Manual 表漏列，API 有） |
| 4 | `Use One Way` | 是否启用单向碰撞；启用后"仅当线性速度（转进目标局部空间）**< 0** 时允许碰撞" | 默认勾（课堂实测）；取消 = 单向失效 |
| 5 | `Use One Way Grouping` | 让**所有受单向行为控制的接触表现一致**：用于**穿过平台的对象**带多个碰撞器时，把它们当成一组 | **纠偏**：不是"平台由多个碰撞器组成" |
| 6 | `Surface Arc` | 以**局部 up 为中心**的弧角：**法线在弧内 = 实体面（不许穿）**，弧外才按单向处理 | 默认 180（课堂/与官方描述一致） |
| 7 | `Use Side Friction` | 平台**侧面**是否使用摩擦（false = 侧面接触无摩擦） | 默认不勾（课堂实测） |
| 8 | `Use Side Bounce` | 平台**侧面**是否使用弹性（false = 侧面接触不反弹） | 默认不勾 |
| 9 | `Side Arc` | 以**局部 left / right 为中心**的弧角：**法线落弧内 = 按"侧面行为"处理**，弧外永不按侧面 | 默认 1（课堂实测；官方："含局部垂直边"） |

### 4.1 `Rotational Offset`

| 要点 | 说明 | 依据 |
| :-- | :-- | :-- |
| 含义 | 局部 `up` 的旋转偏移角度；把 up 转过去，**顶面和侧面都跟着旋转** | `rotationalOffset` API |
| 用途 | 斜平台：调偏移让"顶面法线"与斜平台贴合 | 课堂 |
| 注意 | Manual 属性表未列此项（仅 API 与 Inspector 有）——笔记按 API 记 | 2022.3 手册 vs API |

### 4.2 `Use One Way`：单向碰撞到底怎么判

| 要点 | 说明 | 依据 |
| :-- | :-- | :-- |
| 官方条件 | 为 true 时，只有**碰撞体的线性速度转换到局部空间后 < 0** 才允许碰撞；没转 Z 的碰撞体等价于"**竖直速度 < 0**（向下）" | `useOneWay` API |
| 直观结果 | 从下方往上（速度向上）→ 不碰 → **穿过去**；从上方下落（向下速度）→ 碰 → **站住** | 课堂验证 + API |
| 默认 | 默认勾选（课堂界面）；取消 → 单向失效，恢复普通碰撞 | 课堂实测 |

### 4.3 `Use One Way Grouping`：官方是给**目标对象**分组

| 要点 | 说明 | 依据 |
| :-- | :-- | :-- |
| 官方 | 单向行为会**逐个**检查与 `PlatformEffector2D` 接触的每个 collider（按碰撞法线对 `surfaceArc` 判断是否禁用接触）；对象由**多个碰撞器**组成时会出问题：一个碰撞器能穿、别的却被挡 | `useOneWayGrouping` API / Manual |
| 解决 | 把 `useOneWayGrouping` 设为 true → **同一对象上的所有碰撞器视为一组**、行为一致；适合**穿过平台的对象**（Manual："multiple colliders **on the object passing through the platform**"） | 同上 |
| 何时用 | 角色/载具等**自身带多个碰撞器**要整体穿过平台 | Manual 原文 |
| 纠偏 | 老师/AI："当**平台**由多个碰撞器组成时，把平台所有碰撞器设为单向" → 对象说反了 | 官方原文对照 |

### 4.4 `Surface Arc`：多大范围算"实体面"

| 要点 | 说明 | 依据 |
| :-- | :-- | :-- |
| 判定对象 | **碰撞法线**的角度（相对局部 up 的弧） | `surfaceArc` API |
| 弧内 | 法线在弧内 → 永远**不**按单向处理（当作实体表面，不能穿） | 同上 |
| 弧外 | 法线在弧外 → 才可走单向 | 同上 |
| 极值 | **360°** → 所有法线都算面 → 完全不能单向；**0°** → 所有法线都在弧外 → 全部可单向 | 官方明文 |
| 默认 | 180°：覆盖"从局部水平到局部垂直"（含 ±90° 的竖直侧） | 官方描述 + 课堂/Inspector=180 |
| 课堂演示 | 圆形平台 300° → 被弧包住的 300° 都当实体墙，只有未包的 60° 能从下穿过 | 课堂 + 机制一致 |
| 方形平台 | 法线只有少数方向（±X、±Y），改弧难看到变化 → 用**圆形**演示 | 课堂经验 |

### 4.5 `Side Arc` + `Use Side Friction` / `Use Side Bounce`

| 要点 | 说明 | 依据 |
| :-- | :-- | :-- |
| 侧面怎么定 | 以局部 **left / right** 为中心的弧；**法线角度落在弧内 → 算侧面**，弧外永不按侧面 | `sideArc` API |
| 极值 | 最大 **180°**（全部法线都算侧面）、最小 **0°**（都不算侧面） | 官方明文 |
| 默认 | 1°（课堂界面）：刚好包含"局部垂直边"（法线水平朝向左右） | 官方描述 + 课堂 |
| 侧面几何 | "sides" = 局部空间里**垂直于顶面**的那些边 | `useSideFriction` API |
| `Use Side Friction = false` | 侧面接触**无摩擦**；作用：对竖直墙面施力贴住时，不被摩擦拖慢 → 会滑下去 | API + Manual |
| `Use Side Friction = true` | 侧面照常用已有摩擦：有相互作用力就贴住（可按方向键贴墙） | API + 课堂 |
| `Use Side Bounce = false/true` | 侧面不使用/使用弹性（材质有 bounciness 就在侧边弹） | API + Manual |
| 默认 | 两个都不勾（课堂界面）；所以默认"贴墙会滑落" | 课堂实测 |

---

## 五、课堂演示复现表（现象 → 原因）

| 观察到的现象 | 对应机制 | 结论 |
| :-- | :-- | :-- |
| 对照平台（无效应器）：从下往上跳，跳不上去 | 普通碰撞器双向都挡 | 对照正确 |
| 带效应器的平台：从下可穿、落在上面能站住 | `Use One Way`：速度向下才碰撞；向上不碰 | 单向平台核心 |
| 站在平台上不掉下去 | 重力给向下速度 → 满足 `< 0` → 碰撞生效 | 同上 |
| 取消 `Use One Way` 后从下又跳不过去 | 单向行为关闭 → 普通碰撞 | 默认必须勾 |
| 圆形平台从任意下方都跳得上去（默认 180°） | 弧只覆盖顶部 180°，下方法线在弧外 → 单向 | 默认行为 |
| `Surface Arc = 300`：多数方向被挡，只剩 60° 缺口能上 | 弧内法线 = 实体面；弧外才单向 | 数值含义：不是"通过角度"而是"**禁通过**角度" |
| 调 `Rotational Offset`，半圆顶面转向 | 局部 up 转过，面/侧一起转 | 斜平台对齐 |
| 平台拉长、`Side Arc` 调大，`Use Side Friction` 关：贴竖边按方向键也滑落 | 侧面接触无摩擦 | 防"贴墙卡住" |
| 勾 `Use Side Friction`：贴竖边按方向键能停住 | 侧面有摩擦、有相互作用力 | 可贴墙上跳 |
| 勾 `Use Side Bounce` + 有弹性材质：侧边弹来弹去 | 侧面使用弹性 | 弹墙玩法 |

---

## 六、对照与常见组合

| 对比项 | Platform Effector 2D | 其它效应器（Area/Buoyancy/Point） |
| :-- | :-- | :-- |
| 源碰撞器 Trigger | **通常不设 Trigger**（要实体碰撞） | 通常设为 Trigger（要重叠） |
| 作用 | 改碰撞行为（单/双向、侧面摩擦/弹性） | 施力（推、浮、吸/斥） |
| 方向 | 用局部 up（`Rotational Offset`）与弧定义 | 用角度或源点 |
| 阻力相关 | 只有侧面 `Use Side Friction/Bounce`（开/关） | 可调 `Drag` 等数值 |

> 2D 平台跳跃常用组合：单向平台（`Use One Way`）+ 悬崖/竖直墙关侧摩擦（防贴墙卡）+ 斜平台（`Rotational Offset`）+ 圆台用 `Surface Arc` 控可穿缺口。

---

## 七、应用场景

- **单向平台**：从下跳上、从上站住（2D 平台跳跃基础）。
- **可往上跳的墙壁 / 可穿过的薄墙**：单向通行区域。
- **斜平台**：`Rotational Offset` 匹配坡度。
- **悬崖边 / 竖直墙面**：`Use Side Friction` 关掉 → 不让玩家贴墙卡住；需要爬墙的平台则打开。
- **弹跳侧壁**：`Use Side Bounce` 开 + 材质弹性。
- 组合使用即可覆盖大多数 2D 跳跃平台的物理需求（课堂总结）。

---

## 八、易错点排查

| 现象 | 可能原因 | 处理 |
| :-- | :-- | :-- |
| 从下方根本穿不过去 | 碰撞器勾了 `Is Trigger`？不对——应为**不勾** Trigger；或 `Use One Way` 未勾；或 `Used By Effector` 未勾 | 碰撞器勾 `Used By Effector`、不勾 `Is Trigger`，效应器勾 `Use One Way` |
| 平台完全没作用 | `Used By Effector` 没开；或 `Use Collider Mask`/层遮罩把角色层排除了 | 检查勾选与层 |
| 角色能站在平台下表面（粘住） | `Surface Arc` 太大或 `Rotational Offset` 不对；角色朝向速度不满足条件 | 调弧/偏移，看碰撞法线方向 |
| 圆台有些方向穿不过去 | `Surface Arc` 不是 180 或太大；弧内=实体 | 按需缩小弧或用默认 180 |
| 调 `Side Arc` 没效果 | 侧摩擦/侧弹开关本来就是关的；或 `Side Arc` 太小不含侧面法线 | 先勾开关，再调 `Side Arc` |
| 角色由多个碰撞器组成，穿平台时"卡半截" | 关闭了 `Use One Way Grouping` → 各碰撞器判断不一致 | **勾 `Use One Way Grouping`**（目标对象自身多碰撞器） |
| 贴墙按住方向键掉得快/贴不住 | `Use Side Friction` 未勾（默认不勾，侧面无摩擦） | 需要贴墙就勾上 |
| 斜平台单向方向歪了 | 没调 `Rotational Offset` | 调偏移对齐坡面 |

---

## 九、版本差异表

> 按**规则3**：本课以 2022.3 手册/API 核对通过，**未回查 2019.4**，不列版本差异项。

---

## 十、背诵版小结

1. `Platform Effector 2D`：单向碰撞、移除侧面摩擦/弹性的平台行为。
2. **通常不用 Trigger** 的效应器（平台 + 表面；并非唯一，第 31 课官方亦是 typically non-trigger）：碰撞器只勾 `Used By Effector`，**不勾** `Is Trigger`；触发源在 API 上仍可重叠施效。
3. 参数（2022.3 顺序）：`Use Collider Mask`、`Collider Mask`、`Rotational Offset`、`Use One Way`、`Use One Way Grouping`、`Surface Arc`、`Use Side Friction`、`Use Side Bounce`、`Side Arc`。
4. `Rotational Offset`：局部 up 的旋转偏移，面与侧一起转 → 做斜平台（Manual 表未列，API 有）。
5. `Use One Way`：只有局部速度 < 0（向下）才碰撞 → 下穿、上站；默认勾选。
6. `Use One Way Grouping`：把**穿过平台的物体**上的多个碰撞器当一组（老师/AI 说成"平台多碰撞器"是错的）。
7. `Surface Arc`：以局部 up 为中心的弧；**法线在弧内=实体面**，弧外才单向；默认 180，360 全实体，0 全单向。
8. 演示弧用**圆形平台**；方形平台法线方向少、看不出弧变化。
9. `Side Arc`：以局部 left/right 为中心的弧；弧内法线才算侧面；范围 0–180，默认 1（含垂直边）。
10. `Use Side Friction` 默认不勾 → 侧面无摩擦，贴墙会滑落；勾上才能贴墙（需有相互作用力）。
11. `Use Side Bounce` 默认不勾；勾上按材质弹性在侧面弹跳。
12. 弧判定对象是**碰撞法线角度**，不是平台几何形状。
13. 应用：单向平台、可跳墙、斜平台、防悬崖贴墙卡 BUG、侧面弹跳。

---

## 十一、内容正确性核查（Unity 2022.3 官方资料）

| # | 说法（课堂文稿 / AI 总结） | 结论 | 官方依据 |
| :-- | :-- | :-- | :-- |
| 1 | 平台效应器用于制作 2D 游戏中的平台或可往上跳的墙壁 | ✅ 正确（官方：applies various platform behavior such as one-way collisions…） | Manual 顶部 |
| 2 | 官方作用还包括"移除侧面摩擦/弹性" | ✅ 正确（课堂未提全，官方 "removal of side-friction/bounce and more"） | Manual 顶部 |
| 3 | 碰撞器加 `Platform Effector 2D`，且**不勾 `Is Trigger`**（保持非触发） | ✅ 正确（官方：typically not set as triggers；API：非 Trigger 需接触，Trigger 则重叠即施效） | Manual + `PlatformEffector2D` API |
| 4 | 需勾碰撞器 `Used By Effector` | ✅ 正确（效应器识别标志，前几课同） | 课堂/组件机制（Manual 未单列） |
| 5 | 方形平台用 `Box Collider 2D`、圆形用 `Circle Collider 2D` | ✅ 正确 | 课堂 |
| 6 | AI：2D 效应器快捷实现传送带、互斥、吸引、漂浮、单向碰撞 | ✅ 正确（对应五种效应器） | Manual `Effectors2D` |
| 7 | `Rotational Offset` 控制平台角度偏移、用于斜平台 | ✅ 正确（相对局部 up 的旋转偏移，面与侧一起转） | `rotationalOffset` API |
| 8 | 官方 Manual 属性表未列 `Rotational Offset` | ⚠️ 属实：2022.3 Manual 表只有 8 项，属性在 API/Inspector 有 | 手册 vs API 对照 |
| 9 | `Use One Way` 默认勾选；取消则无法从下方跳上 | ✅ 现象正确（默认值为课堂/Inspector 实况，手册未写默认） | `useOneWay` API |
| 10 | `Use One Way` 机制 = 从下能穿、从上能站 | ✅ 正确；官方明文条件：局部空间线性速度 **< 0** 才允许碰撞 | `useOneWay` API |
| 11 | `Use One Way Grouping`：**当平台有多个碰撞器组合时**，把所有碰撞器设为单向（老师/AI） | ❌ **说反对象** → 官方用于**穿过平台的对象**（目标）带多个碰撞器时成组；Manual："multiple colliders on the object passing through the platform" | Manual + `useOneWayGrouping` API |
| 12 | AI：勾选后"无需对单个碰撞器分别设置"即将平台下所有碰撞器统一 | ❌ 同第 11 行：是为目标对象的一批碰撞器统一判定 | 同上 |
| 13 | `Surface Arc`：以局部 up 为中心，填角度定义不允许通过的表面，角度外视为单向 | ✅ 正确 | Manual / `surfaceArc` API |
| 14 | AI：默认 180 度 | ✅ 数值与课堂/Inspector 一致；官方描述"默认覆盖局部水平到局部垂直"（即 180°） | `surfaceArc` API + 课堂 |
| 15 | `Surface Arc = 300` 时只有未覆盖的 60° 可从下穿 | ✅ 正确（弧内=实体面，弧外可单向） | `surfaceArc` API |
| 16 | AI：圆形平台才能看出效果；方形平台有直角边界看不出 | ✅ 现象合理（方形碰撞器法线仅 ±X/±Y，弧角难体现） | 课堂实测/机制 |
| 17 | 官方补充：`Surface Arc` 最大 360°（全为面、无法单向）、最小 0°（全可单向） | ✅ 官方明文（课堂未讲边界） | `surfaceArc` API |
| 18 | `Side Arc` 定义左右两侧响应弧度，默认 1；AI："决定哪一部分被视为侧面" | ✅ 方向正确；更精确：以局部 left/right 为中心，**碰撞法线**落弧内才算侧面；范围 0–180 | `sideArc` API |
| 19 | AI："系统根据 Side Arc 自动识别平台的左右边界区域" | ⚠️ 表述偏"几何分区"；官方判据是**碰撞法线角度** | `sideArc` API |
| 20 | `Use Side Friction` 默认不勾；关闭时贴侧边按住移动键也滑落 | ✅ 现象正确（手册未写默认，课堂/Inspector 实况） | `useSideFriction` API |
| 21 | 开启后两接触面有相互作用力就产生摩擦、可贴墙 | ✅ 正确（"any existing friction is used"；需有相互作用力） | `useSideFriction` API |
| 22 | `Use Side Bounce` 开启按材质弹性在侧边弹；关闭不弹 | ✅ 正确 | `useSideBounce` API |
| 23 | 打掉摩擦防悬崖/墙壁卡 BUG；需贴墙上跳就打开 | ✅ 经验合理（官方：防止贴竖面时摩擦拖慢） | `useSideFriction` API + 课堂 |
| 24 | 老师：平台效应器是"唯一不做触发器"的效应器 | ⚠️ **"唯一"不成立**：2022.3 `Platform` 与 `Surface` 手册均写 typically non-triggers（第 31 课核对时发现），区域/浮力/点才通常设 Trigger | `class-PlatformEffector2D` + `class-SurfaceEffector2D` Manual |
| 25 | AI 重复段落（"平台对象与碰撞器配置"等多处反复定义） | ⚠️ 结构冗余，内容无误，可删 | — |
| 26 | 转写：`消音器`（=效应器）、`PLAT`、`box connect er 2D`、`connect 2D`、`平台效应期`、`弹簧/弹力`、`布/部` | ⚠️ 需正名 | **Platform Effector 2D**、**Box Collider 2D**、**Circle Collider 2D**、**Platform Effector 2D**、**弹力** |

**核查小结**

- **按规则3**：2022.3 手册/API 核对通过，**未回查 2019.4**，不形成版本差异结论。
- **须纠正 1 处（重要）**：`Use One Way Grouping` 的官方对象是**穿过平台的目标对象（其自身有多个碰撞器）**，把它的一批碰撞器统一按单向处理；老师/AI 说成"当**平台**有多个碰撞器时统一平台碰撞器"**说反了**（Manual 明写 "multiple colliders on the object passing through the platform"）。
- **须精确 2 处**：`Surface Arc` / `Side Arc` 的判定对象是**碰撞法线角度**而非几何区域；`Surface Arc` 官方 0–360、`Side Arc` 0–180 的边界与含义（弧内=实体面 / 弧内=侧面）。
- **官方补充 4 项**：`Use One Way` 的真正判据是"局部空间线性速度 < 0"；`Rotational Offset` 同时旋转面与侧（Manual 表未列，仅 API 有）；关闭 `Use Collider Mask` 用全局碰撞矩阵；碰撞器**不勾 Trigger**、仅勾 `Used By Effector`。
- **手册未写、按课堂/Inspector 实测记录的默认值**：`Use One Way` 默认 true、`Use Side Friction`/`Use Side Bounce` 默认 false、`Surface Arc = 180`、`Side Arc = 1`（其中后两者与官方文字描述"含水平到垂直 / 含垂直边"一致）。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 官方 2022.3 资料）
> - Platform Effector 2D 手册 2022.3（定义、Trigger 说明、属性表、`Use One Way Grouping`/`Surface Arc`/`Side Arc` 原文）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-PlatformEffector2D.html
> - `PlatformEffector2D` API（属性清单、Trigger/contact 行为）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PlatformEffector2D.html
> - `PlatformEffector2D.rotationalOffset`（相对局部 up、面/侧同转）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PlatformEffector2D-rotationalOffset.html
> - `useOneWay`（局部速度 <0 条件）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PlatformEffector2D-useOneWay.html
> - `useOneWayGrouping`（目标对象多碰撞器成组）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PlatformEffector2D-useOneWayGrouping.html
> - `surfaceArc`（弧内=面、360/0 极值、默认含水平到垂直）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PlatformEffector2D-surfaceArc.html
> - `sideArc`（弧内=侧面、0–180 极值、默认含垂直边）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PlatformEffector2D-sideArc.html
> - `useSideFriction` / `useSideBounce`（侧面接触不使用/使用摩擦、弹性）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PlatformEffector2D-useSideFriction.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PlatformEffector2D-useSideBounce.html
> - Effectors 2D 手册 2022.3（五种效应器定位）：https://docs.unity3d.com/2022.3/Documentation/Manual/Effectors2D.html

---

**相关笔记**：[[29-PointEffector2D点效应器]]（上一课）· [[28-BuoyancyEffector2D浮力效应器]] · [[27-AreaEffector2D区域效应器]] · [[23-Collider2D碰撞器]] · [[学习笔记规则]]
