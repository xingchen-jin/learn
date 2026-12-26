> 课程：《Sprite Shape Renderer 和 Controller》· 主讲：唐老师（Unity 核心 · SpriteShape 专题 · 第 2 讲）
> 用途：复习提纲 | 定位：**把 Profile 的规则真正变成地形**——Renderer 管"显示成什么样"，Controller 管"轮廓怎么画、怎么改"，最后给地形补碰撞器 | 核查基准：**Unity 2022.3**（2D SpriteShape 包 9.0.5）
> 承接：[[32-SpriteShapeProfile精灵形状概述文件]]（上一课）→ 本课完结 SpriteShape 专题
> ⚠️ 按**规则3**：2022.3 核对通过，**未回查 2019.4**，不列差异项。⚠️ 需纠正/精确 5 处：① 切线三模式官方名是 **`Linear` / `Continuous Mirrored` / `Broken Mirrored`**（课堂"顶点模式 / 切线模式 / 左右切线模式"只是俗称，AI 的 Vertex / Left-Right Tangent 非官方名）；② `Corner Threshold` 判的是**相邻两条边之间的夹角**（夹角 ≤ 阈值算拐角），不是"与 X 轴辅助线的夹角"；且 `Corner = Automatic` 还要求**该点与相邻点都是 `Linear` 模式**；③ **`Polygon Collider 2D` 不会自动加 `Rigidbody 2D`**——自动附加刚体的是 `Composite Collider 2D`（源码 `[RequireComponent(typeof(Rigidbody2D))]`）；④ `Used By Composite` 勾在 **`Polygon Collider 2D`** 上，不在 Composite 上（AI 总结写错位置）；⑤ 2022.3 官方另有课堂未展开的项：`Fill Tessellation (C# Job)`、`Custom Geometry Creator / Modifier`、`Corner = Stretched`、Controller 的 `Collider` 设置区（`Update Collider` / `Offset` / `Detail`）。

---

## 一、本课速览

```
Unity 核心 · SpriteShape 专题 · 第 2 讲：Sprite Shape Renderer 与 Controller
├── ① 回顾（知识点一）
│     拖 Profile 进 Scene → 自动生成对象：Renderer（画）+ Controller（改形）
│     Profile 定规则｜Renderer 负责显示（材质/颜色/遮罩/排序）｜Controller 负责轮廓
├── ② Sprite Shape Renderer（知识点二 · 只管显示）
│     Color（顶点色叠加）· Mask Interaction（None / Inside / Outside）
│     Fill Material · Edge Material（默认 Sprites - Default，一般不改）
│     Sorting Layer · Order in Layer（规则同 Sprite Renderer）
├── ③ Sprite Shape Controller（知识点三 · 管形状与编辑）
│     默认面板：Profile · Edit Spline · Detail（高/中/低）· Open Ended
│              Adaptive UV（默认开）· Enable Tangents · Corner Threshold（默认 30°）
│              Cache Geometry（9.0 手册未列）· Fill：
│                Fill Tessellation (C# Job) · Stretch UV
│                Pixels Per Unit（默认 100，仅 Stretch UV 关时）· World Space UV
│     选中控制点：Tangent Mode（Linear / Continuous Mirrored / Broken Mirrored）
│                Position · Height（0.1~4 倍）· Corner（Automatic / Disabled / Stretched）
│                Sprite Variant（按 N 循环）· 全局捕捉 Global Snap
├── ④ 生成碰撞器（知识点四）
│     方案 A：Edge Collider 2D —— 自动贴合样条、改形自动更新
│     方案 B：Polygon Collider 2D + Composite Collider 2D —— Outlines 像边缘 / Polygons 实心
│     Controller 的 Collider 区：Update Collider（默认勾）· Offset（-0.5~0.5）· Detail
└── 验证：Box + Rigidbody 2D 落在地形 → 碰撞/滑落/物理材质摩擦；地形 Order in Layer=10 → 挡在角色前
```

> 一句话记忆：**Renderer 只有 6 项（颜色、遮罩、两材质、排序层、层内序号）；Controller 的默认面板管"质量/开关/自适应/切线/角阈值/Fill 平铺"，点开 Edit Spline 后逐点管"切线模式 + 位置 + 高度 + 角图开关 + Variant + 捕捉"；碰撞器首选 Edge Collider 2D（自动贴合），要复合就 Polygon 勾 `Used By Composite` 交给 Composite（Outlines）。**

---

## 二、知识点一：回顾 Profile 与"拖进场景就能用"

| 项目 | 内容 | 依据 |
| :-- | :-- | :-- |
| Profile 是什么（32 课） | 规则文件：`Fill` 填充纹理、`Angle Ranges`（Start/End/Order/Sprites）、`Corners`（外 4 + 内 4 共 8 槽）；分 Open Shape / Closed Shape | 包手册 `SSProfile` |
| 创建入口（2022.3） | `Assets > Create > 2D > Sprite Shape Profile` → Open / Closed Shape | 包手册 `index` |
| 本课回顾操作 | 建一个 Close 形状（Closed）Profile → 设 1 张 Fill 纹理 → 上下左右 4 个方向配边图 → 4 个外角 + 4 个内角配角图 | 课堂演示 |
| 怎么用 | 把 Profile **直接拖进 Scene** → 自动生成对象，自带 `Sprite Shape Renderer` + `Sprite Shape Controller` | `SSController` 首段 |
| 另一种用法 | 官方工作流：`GameObject > 2D Object > Sprite Shape > Open/Closed Shape`，再在 Controller 的 `Profile` 里指定 Profile | 包手册 `index` |
| 三件套分工 | Profile 定规则；Controller 编辑轮廓；Renderer 渲染沿样条生成的几何体（输入来自 Profile） | 2022.3 Manual `class-SpriteShapeRenderer` + 包 `index` |

---

## 三、知识点二：Sprite Shape Renderer（只管显示）

> 官方定义：渲染 Unity 沿 **Spline** 生成的几何体，并控制它在场景中的外观；其输入来自 **Sprite Shape Profile**。

| 参数 | 2022.3 官方说明 | 复习要点 / 课堂演示 |
| :-- | :-- | :-- |
| `Color` | 定义几何体的**顶点色**，给整个 Sprite Shape 着色/重新着色；Alpha 控透明 | 在贴图原色上**叠加色调**，不是只改填充部分 |
| `Mask Interaction` | 与 `Sprite Mask` 的交互：`None`（默认，不受任何遮罩）/ `Visible Inside Mask`（仅遮罩内可见）/ `Visible Outside Mask`（仅遮罩外可见） | 与 `Sprite Renderer` 的遮罩设置**完全同逻辑**（[[17-SpriteMask精灵遮罩]]） |
| `Fill Material` | 填充几何体的材质；新建 Sprite Shape 默认 `Sprites - Default`，**不受场景光照影响**；要让其受光照可换 `Default - Diffuse` | 一般 2D 项目保持默认即可 |
| `Edge Material` | 边缘几何体的材质，默认同上 | 一般不改；除非有特殊光照/效果需求 |
| `Sorting Layer` | 排序层，决定渲染优先级 | 同 Sprite Renderer（[[13-SpriteRenderer精灵渲染器]]） |
| `Order In Layer` | 同层内优先级：**数值越大越后画、盖在数值小者上面** | 演示：地形设 `Order in Layer = 10` → 地形挡在角色前面 |

---

## 四、知识点三：Sprite Shape Controller（管形状与编辑）

### 4.1 默认面板参数（未开 Edit Spline 时）

| 参数 | 2022.3 官方说明 | 复习要点 / 课堂演示 |
| :-- | :-- | :-- |
| `Profile` | 指定本 Sprite Shape 使用的 Profile | 拖入创建时已自动关联；手动切换后轮廓按新 Profile 重建 |
| `Edit Spline` | 启用后让 Control Points **可见可编辑** | 点击后 Scene 出现控制点；选中点后面板追加控制点属性（见 4.2） |
| `Detail` | 渲染网格的**细分质量**：`High` / `Medium` / `Low` | 没性能瓶颈选 High 即可 |
| `Open Ended` | **Disable** = 首尾相连成封闭形；**Enable** = 首尾不连（开放） | 课堂口播/AI 写 `Is Open Ended`，2022.3 手册名为 **`Open Ended`**；封闭形不勾、平台/地形勾 |
| `Adaptive UV` | **默认开启**。开启：Unity 尝试通过**变形（deform）两点间 Sprite** 沿路径无缝平铺；关闭：不变形、按 Sprite 原始宽度平铺，**两点间距不足时会裁剪（cutoff）** | 演示：开着拉长 → 中间图先拉伸，够宽才多显示一张；关掉再拉 → 只平铺不拉伸，不够就被裁 |
| `Enable Tangents` | 勾选后生成**切线通道**，供需要切线计算的着色器使用（如 2D URP 着色器） | 一般 2D 不用，保持不勾 |
| `Cache Geometry` | 缓存几何体数据 | **9.0 手册未单列该属性**；但 9.0 Changelog 多处仍有 "Cache Geometry" 修复记录（说明 2022.3 仍存在）。"增加内存占用、一般不勾"按课堂实测/机制记 |
| `Corner Threshold` | 判定"点算不算拐角"的阈值：值为**相邻两条边之间的夹角**；夹角 **≤ 阈值** 视为拐角（"at the threshold value and lower"），**默认 30°** | 课堂"大于 30 不显示角图、小于 30 显示"方向正确；**边界：等于阈值也算拐角**；夹角不是"与 X 轴辅助线的夹角" |
| **Fill** — `Fill Tessellation (C# Job)` | 用 C# Job 生成填充几何体（9.0 起为默认三角化器，Changelog） | 课堂未讲；2022.3 官方补充 |
| **Fill** — `Stretch UV` | 启用：把 Fill 纹理 UV **拉伸铺满** Sprite Shape 的 Full Rect；关闭：按 `Pixels Per Unit` 平铺 | 课堂：不勾就平铺、勾上就拉伸；仅封闭形有意义 |
| **Fill** — `Custom Geometry Creator` / `Custom Geometry Modifier` | 自定义几何体生成器 / 修改器（Scriptable Object，可多个） | 课堂未讲；默认内置生成器，高级用法 |
| **Fill** — `Pixels Per Unit` | **仅 `Stretch UV` 关闭时可用**；影响 Fill 纹理缩放，**值越高纹理显示越小越密**；**默认 100** | 课堂"1 单位 = 100 像素"对应默认 100；改成 1000 纹理更密 |
| **Fill** — `World Space UV` | **仅 `Stretch UV` 关闭时可用**；按**世界空间 UV**（而非每 GameObject 本地 UV）填充纹理 | 勾选看不出变化是因为对象在原点/未旋转未偏移，与世界空间一致；不是"没有父对象" |

> ⚠️ 两个 "仅当 `Stretch UV` 关闭时可用"：`Pixels Per Unit` 与 `World Space UV`。`Stretch UV` 一旦勾选，这两项消失。  
> ⚠️ 官方名是 **`Pixels Per Unit`**（AI 写作 Pixel Per Unit）。

### 4.2 选中控制点后的属性（Edit Spline 启用 + 选中一个点）

| 属性 | 2022.3 官方说明 | 课堂对应 / 纠偏 |
| :-- | :-- | :-- |
| `Tangent Mode` | 三种点模式：`Linear` / `Continuous Mirrored` / `Broken Mirrored`（同页下方"Point Modes"段仍沿用旧称 `Linear` / `Mirrored` / `Non-Mirrored`） | 课堂"顶点模式（左）"= **`Linear`**；"切线模式（中）"= **`Continuous Mirrored`**；"左右切线模式（右）"= **`Broken Mirrored`** |
| ↳ `Linear` | 无切线，与相邻点之间**不形成曲线**；Sprite 相交时按 Profile 的 `Order` 决定谁盖谁 | 做折线/直角/平台 |
| ↳ `Continuous Mirrored` | 两侧出现切线、与邻点间形成曲线；**两条切线夹角始终 180°**（长度可不同） | 课堂"像一条直线手柄"即两条共线反向手柄；做拱桥/平滑坡道 |
| ↳ `Broken Mirrored` | 两侧切线长度与角度**都可独立调整** | 课堂"两条切线分别控制左右弧度"；做心形尖角/非对称坡 |
| `Position` | 选中控制点的**局部 x、y 坐标** | 一般拖动改，不手填数值 |
| `Height` | 把该控制点处 Sprite 的高度按 **0.1 ~ 4 倍**缩放 | 改一个点 → 与相邻点（各持自己的 Height）之间过渡，形成坡度/锥形突起；课堂"另一侧端点不变"即邻点 Height 未改 |
| `Corner` | 控制该点是否渲染角图，默认 `Automatic`。**`Automatic`**：该点**与相邻点均为 `Linear` 模式**时显示分配的 Corner Sprite；**`Disabled`**：该点不渲染角图；**`Stretched`**：角图与邻点相连并拉伸（需所选点与邻点 Height 相同、角点与邻点 Sprite 的 pivot 相同） | 课堂只讲了"自动 / 关闭"；**漏了 `Stretched` 与"Automatic 需 Linear 模式"**；逐点设置、非全局 |
| `Sprite Variant` | 从可视化 Variant 选择器为**所选控制点**选 Sprite Variant；按 **N** 循环切换该点可用 Variant | AI 说"为特定段选素材"不够准：作用对象是控制点；Variant 编号 = Profile `Sprites` 列表顺序（32 课） |
| 全局捕捉 `Global Snap` | Edit Spline 启用后，面板上 **Global Snap** 切换图标（截图标注 A）开/关 **Grid Snapping** | 课堂称 `Snapping`、"看不出效果、一般不用勾"；官方名 **Global Snap**，是图标切换、非属性字段 |

### 4.3 编辑操作与快捷键（2022.3 官方）

| 操作 | 方式 |
| :-- | :-- |
| 加点 | 在两点之间的样条线上单击 |
| 删点 | 选中控制点按 `Del` / `Delete` |
| 切点模式 | 选中点按 `M` 循环（批量切模式：先确保所选点模式相同） |
| 切 Sprite Variant | 选中点按 `N` 循环该点所有 Variant |
| 镜像切线长度 | 按 `B`（Broken Mirrored 下还会把对侧切线角度变为与刚编辑切线成 180°） |
| 改快捷键 | `Edit > Shortcuts... > SpriteShape Editing` |

### 4.4 课堂演示现象对照（速记）

| 操作 | 现象 | 原理 |
| :-- | :-- | :-- |
| 勾 `Open Ended` | 闭合形 → 首尾不连的开放形 | 平台/可行走地形用开放 |
| `Adaptive UV` 开启拉长控制点 | 中间贴图被拉伸，宽到一定程度才多铺一张 | 开启时靠 deform Sprite 无缝平铺 |
| 取消 `Adaptive UV` 再拉 | 贴图不变形、按原宽平铺，间距不足处被裁掉 | 官方明文 cutoff |
| 打开 `Edit Spline` | 出现控制点与切线手柄 | 选中点才显示点属性 |
| 点模式切到 Linear | 两侧不弯曲；两侧贴图角度硬转折 | 无切线 |
| 点模式切到 Continuous Mirrored | 拖一个手柄成弧线，对侧反向同步 | 两切线恒 180° |
| 点模式切到 Broken Mirrored | 左右两侧各自成弧，可做尖角/心形 | 两侧独立 |
| 拖 `Height` | 该点处变厚/变薄，向邻点过渡 | 0.1~4 倍，逐点各自设置 |
| `Corner = Disabled` | 该点不出角图 | 逐点禁用 |
| 调 `Corner Threshold`（30 → 45） | 阈值越小越容易显示角图；越大要更尖才显示 | 夹角 ≤ 阈值算拐角 |
| 关 `Stretch UV` | 出现 `Pixels Per Unit`（默认 100）；100→1000 填充更密 | 值越大纹理越小 |
| 勾 `World Space UV` | 对象在原点时几乎无差别 | 按世界坐标对齐填图 |

---

## 五、知识点四：给地形生成碰撞器

### 5.1 两种方案对比（2022.3 官方）

> 官方规则：Sprite Shape 只能搭配 **`Edge Collider 2D`** 或 **`Polygon Collider 2D`**；挂上后 Controller 才出现 `Collider` 设置区；碰撞体网格**默认自动更新**（`Update Collider` 默认勾选）；官方会清理共线多余控制点来优化碰撞体。

| 方案 | 做法 | 优点 | 注意点 / 易错 |
| :-- | :-- | :-- | :-- |
| **A. 边界碰撞器** `Edge Collider 2D` | 选中地形对象 → Add `Edge Collider 2D` | 自动按样条生成边界；改轮廓后自动跟随；**不需要刚体**（无 Rigidbody 的 Collider 即静态碰撞体） | 曲线用许多控制点连成折线近似（并非真圆弧）；手动改碰撞体需先关 `Update Collider` |
| **B. 多边形 + 复合** `Polygon Collider 2D` + `Composite Collider 2D` | 加 `Polygon Collider 2D`（自动成形）→ 加 `Composite Collider 2D` → 在 **Polygon** 上勾 `Used By Composite` | Composite 把多个碰撞体（仅 Box / Polygon）合并优化；`Geometry Type = Outlines` 得到与 Edge Collider 2D 相同的**空心轮廓**（默认 Outlines），`Polygons` 为实心多边形 | ⚠️ `Used By Composite` 勾在 **Polygon** 上；⚠️ 参与合并的碰撞体与 Composite 必须在**同一个 Rigidbody 2D** 上；⚠️ **自动加刚体的是 Composite**（`[RequireComponent(typeof(Rigidbody2D))]`），不是 Polygon；加完刚体按需设 `Static` 或移除 |

**Controller 的 `Collider` 设置区**（挂上 Edge/Polygon 后才出现）：

| 参数 | 官方说明 |
| :-- | :-- |
| `Update Collider` | **默认启用**；随 Sprite Shape 编辑自动更新碰撞体网格；手动编辑碰撞体时取消勾选 |
| `Offset` | 把碰撞体网格向 Sprite Shape 边缘挤出的量，**-0.5 ~ 0.5，默认 0** |
| `Detail` | 碰撞体渲染的细分质量：High / Medium / Low |

### 5.2 课堂案例复现

1. 用 Profile 拼好地形（Fill + 4 向边图 + 8 角图）→ 拖入 Scene。
2. 方案 A：加 `Edge Collider 2D` → Inspector 可见边界自动贴合；把控制点拉成弧形 → 碰撞体用多点折线拼出弧；改形停笔后碰撞体自动跟随。
3. 方案 B：移除 Edge → 加 `Polygon Collider 2D` → 加 `Composite Collider 2D` → 在 Polygon 勾 `Used By Composite` → 面片简化为空心轮廓；按需把自动加上的 Rigidbody 2D 设为 `Static`。
4. 碰撞验证：建方形 Sprite → 加 `Rigidbody 2D` + `Box Collider 2D` → 放地形上方 → Play：受重力下落、落在地形上、碰撞并沿坡滑落。
5. 摩擦控制：给角色/地形设 `Physics Material 2D`（`Friction` 控制滑不滑，见 [[25-PhysicsMaterial2D物理材质]]）。
6. 遮挡演示：把地形 `Order In Layer` 改为 `10` → 地形显示在角色前面，形成类似砖块挡住角色的前景遮挡。

---

## 六、易错点排查表

| # | 易错点 | 正确认识 |
| :-- | :-- | :-- |
| 1 | 把"顶点模式"当官方名 | 官方是 `Linear`（无切线、不弯曲）；另两种是 `Continuous Mirrored`、`Broken Mirrored` |
| 2 | 以为 Continuous Mirrored 只有一条手柄 | 有两条切线手柄，但**夹角恒 180°**（共线反向），改一侧对侧同步；两切线长度可不同 |
| 3 | `Corner Threshold` 拿"边与 X 轴夹角"判 | 官方是**相邻两条边的夹角**；夹角 ≤ 阈值算拐角（等于也算） |
| 4 | 改了 `Corner Threshold` 角图仍不出现 | 检查该点与相邻点的 `Tangent Mode` 是否都为 **`Linear`**（`Automatic` 的前提）；再查 Profile 是否分配了 Corner Sprite |
| 5 | 把 `Stretched` 忘了 | 2022.3 `Corner` 有第三态 `Stretched`：角图连接邻点并拉伸；要求所选点与邻点同 `Height`、同 Sprite pivot |
| 6 | 给开放形设 Fill 纹理/Stretch UV | 开放形没有内部填充（`Open Ended` 开启时 Fill 无效） |
| 7 | 关了 `Adaptive UV` 后贴图被裁，以为是 Bug | 官方明确：关闭后不变形按原始宽度平铺，间距小于一张图会 cutoff；要无缝就开 `Adaptive UV` |
| 8 | 找不到 `Pixels Per Unit` / `World Space UV` | 它们只在 `Stretch UV` **关闭**时出现 |
| 9 | 以为拖 `World Space UV` 看不出效果是"没父对象" | 是对象处于世界原点、未旋转/未偏移时两种 UV 恰好重合；它管"世界坐标 UV vs 本地 UV" |
| 10 | 说"加 Polygon Collider 2D 会自动加刚体" | ❌ 错：Polygon 无 `RequireComponent(Rigidbody2D)`；**Composite Collider 2D** 才会自动附加 Rigidbody 2D |
| 11 | 在 Composite Collider 2D 上找 `Used By Composite` | 勾在 **`Polygon Collider 2D`（或 Box Collider 2D）** 上；Composite 负责合并；两者须同一 Rigidbody 2D |
| 12 | 手动改碰撞体后一编辑地形就被覆盖 | Controller 的 `Update Collider` 默认开启；要手改先取消勾选 |
| 13 | 改地形形状后碰撞体没更新 | 检查 `Update Collider` 是否被关闭；或看是否误加的是不支持的碰撞器类型（只支持 Edge / Polygon） |
| 14 | 转写噪声：`spread ship / spread shape / spriteshape` = **Sprite Shape**、`rendel / render al` = **Renderer**、`feel / fill` = **Fill**、`test / texture` = **Texture**、`play in` = **Polygon**、`box canio` = **Box Collider**、`unit` = **Unity**、`sense` = **Scene**、`缸体` = **刚体（Rigidbody 2D）**、`连接/复合碰撞器` = **Composite Collider 2D** | 一律以 Inspector / 官方英文名为准 |

---

## 七、版本差异

按**规则3**：2022.3（2D SpriteShape 包 9.0.5 + 2022.3 Manual）核对通过，**未回查 2019.4**，不列差异项。

> 仅记 2022.3 口径提示（非版本差异结论）：
> - 属性标签：`Open Ended`（课堂/AI 写 `Is Open Ended`）、`Pixels Per Unit`（AI 写 `Pixel Per Unit`）、`Global Snap`（课堂称 `Snapping`）。
> - 2022.3 手册另列、课堂未展开的项：`Fill Tessellation (C# Job)`、`Custom Geometry Creator` / `Custom Geometry Modifier`、`Corner = Stretched`、Controller 的 `Collider` 设置区（`Update Collider` / `Offset` / `Detail`）、快捷键 `M` / `N` / `B`。
> - `Cache Geometry` 在 9.0 手册属性表未列，但 9.0 Changelog 仍有其修复项，按"2022.3 存在但未文档化"记。

---

## 八、背诵版小结

1. 三件套：**Profile 定规则**、**Controller 改轮廓**、**Renderer 画几何体**；拖 Profile 进 Scene 自动生成带两组件的对象。
2. Renderer 六项：`Color`（顶点色叠加）、`Mask Interaction`（None / Inside / Outside）、`Fill Material`、`Edge Material`（默认 `Sprites - Default`，不受光照；受光照换 `Default - Diffuse`）、`Sorting Layer`、`Order In Layer`（大者在前）。
3. Controller 默认面板：`Profile`、`Edit Spline`、`Detail`（高/中/低细分）、`Open Ended`（Disable 闭合 / Enable 开放）、`Adaptive UV`（默认开）、`Enable Tangents`、`Corner Threshold`（默认 30°）、Fill 区。
4. `Adaptive UV` 开：变形 Sprite 无缝平铺；关：不变形按原宽平铺，间距不足会裁剪。
5. `Corner Threshold` = **相邻两边夹角 ≤ 阈值算拐角**（默认 30°，等于也算）。
6. Fill：`Stretch UV` 拉伸铺满 Full Rect；关闭后用 `Pixels Per Unit`（默认 100，越大越密）与 `World Space UV`；两项仅在 `Stretch UV` 关闭时可用。
7. `Edit Spline`：样条上单击加点、`Del` 删点；`M` 切点模式、`N` 切 Sprite Variant、`B` 镜像切线；Global Snap 图标切网格捕捉。
8. 切线三模式：`Linear`（无切线，折线）、`Continuous Mirrored`（双切线恒 180°，拱桥）、`Broken Mirrored`（双切线独立，心形/非对称）。
9. 点属性：`Position`（局部坐标）、`Height`（0.1~4 倍，逐点）、`Corner`（`Automatic` 需该点及邻点均为 Linear / `Disabled` 不出角图 / `Stretched` 连邻点拉伸）、`Sprite Variant`（按控制点）。
10. 碰撞器只支持 `Edge Collider 2D` 与 `Polygon Collider 2D`；挂上后 Controller 出现 `Collider` 区：`Update Collider` 默认开、`Offset` -0.5~0.5、`Detail` 三档；碰撞体默认随地形自动更新。
11. 地形首选 `Edge Collider 2D`：自动贴合、无需刚体；弧线由多控制点折线近似。
12. 复合方案：`Polygon Collider 2D` 自动成形 → 加 `Composite Collider 2D` → 在 **Polygon** 勾 `Used By Composite`；同一 Rigidbody 2D；Composite 自动附加 Rigidbody 2D（Polygon 不会）。
13. Composite `Geometry Type`：`Outlines`（默认）= 与 Edge Collider 2D 相同的空心轮廓；`Polygons` = 实心多边形。
14. 验证：方形 + Rigidbody 2D + Box Collider 2D 落在地形上碰撞/滑落；物理材质调摩擦；地形 `Order in Layer = 10` 挡在角色前。

---

## 九、内容正确性核查（权威资料验证 · Unity 2022.3）

| # | 说法（课堂文稿 / AI 总结） | 结论 | 官方依据 |
| :-- | :-- | :-- | :-- |
| 1 | 本课四个知识点：回顾 Profile、Renderer、Controller、生成碰撞器 | ✅ 正确（官方组件体系即 Profile + Controller + Renderer） | 包 `index` + 2022.3 Manual `class-SpriteShapeRenderer` |
| 2 | 拖 Profile 进场景即自动生成对象并带两组件 | ✅ 正确（"automatically attached to the GameObject created when a Sprite Shape Profile is dragged into the Scene"） | `SSController` 首段 |
| 3 | Renderer：Color 在贴图原色上叠加 | ✅ 正确（官方：定义几何体顶点色，tints or recolors） | `class-SpriteShapeRenderer` |
| 4 | Mask Interaction 与 Sprite Renderer 一致（内部/外部/不受遮罩） | ✅ 正确（None 默认 / Visible Inside Mask / Visible Outside Mask） | 同上 |
| 5 | Fill / Edge 材质默认不改，2D 一般不受光照 | ✅ 正确；官方：默认 `Sprites - Default`、不受光照，要受光照换 `Default - Diffuse`（AI 写 `Sprites-Default` 同指该默认材质） | 同上 |
| 6 | Sorting Layer / Order in Layer 排序规则同 Sprite Renderer | ✅ 正确（层内数值高者盖在上面） | 同上 |
| 7 | Controller `Profile` 切换会改变形状/规则 | ✅ 正确（Select the Sprite Shape Profile used by this Sprite Shape） | `SSController` |
| 8 | `Detail` 高/中/低质量，默认高质量 | ✅ 功能正确（tessellation quality of rendered mesh）；"默认 High"手册未列，按 Inspector | `SSController` |
| 9 | `Is Open Ended`：未勾=封闭、勾=开放 | ✅ 功能正确；2022.3 官方属性名 **`Open Ended`**（Disable 连接两端 / Enable 不连接） | `SSController` |
| 10 | `Adaptive UV` 开启自动判断平铺/拉伸；关闭始终平铺但会裁剪 | ✅ 基本正确；官方：默认开启；开启通过 deform Sprite 沿路径无缝平铺；关闭按原始宽度不变形平铺，间距不足会 cutoff | `SSController` |
| 11 | `Enable Tangents` 仅着色器需切线时勾 | ✅ 正确（如 2D URP 着色器） | `SSController` |
| 12 | `Cache Geometry` 缓存几何体、增内存、一般不开 | ⚠️ 手册未明文：9.0 `SSController` 未列；9.0 Changelog 仍有 Cache Geometry 修复项；"占内存/默认不勾"按课堂实测/机制 | Changelog 9.0 |
| 13 | `Corner Threshold`：与 X 轴/垂直辅助线夹角 >30 不显示角图、<30 显示 | ⚠️ 现象与方向正确，**判据需纠正**：官方为**相邻两边夹角**，≤ 阈值算拐角（等于也算），默认 30° | `SSController` `Corner Threshold` |
| 14 | 阈值 30 合适、45 偏大 | ✅ 经验建议（默认值即 30°） | `SSController` |
| 15 | 填充仅封闭形有效 | ✅ 正确（`Open Ended` 开启时 Fill 无效） | `SSProfile` `Fill` + `SSController` |
| 16 | `Stretch UV` 勾=拉伸、不勾=平铺 | ✅ 正确（stretch UV across Full Rect of the Sprite Shape） | `SSController` Fill |
| 17 | `Pixels Per Unit` 仅关 `Stretch UV` 时出现；1 单位 100 像素；越大越密 | ✅ 正确；官方名 `Pixels Per Unit`，默认 100，值越大纹理越小 | `SSController` Fill |
| 18 | `World Space UV` 按世界空间填充；"看不出效果因为没有相对父对象空间" | ⚠️ 前半正确（按 World Space UV 而非每 GameObject 本地 UV）；后半解释不准确：取决于对象相对世界原点是否偏移/旋转，与有无父对象无关 | `SSController` Fill |
| 19 | `Edit Spline` 可编辑控制点；单击样条加点、Del 删点 | ✅ 正确；官方补充快捷键 M / N / B 与 Shortcuts 可改键 | `SSController` Editing the Spline |
| 20 | 切线三模式：左"顶点模式"不弯曲 / 中成曲线 / 右两侧独立 | ⚠️ 现象正确、**名称需正**：官方 `Linear` / `Continuous Mirrored` / `Broken Mirrored`；AI 的 Vertex / Tangent / Left-Right Tangent 非官方名；Continuous 两切线恒 180°、长度可变 | `SSController` Tangent Mode / Point Modes |
| 21 | `Position` 是选中点局部坐标，一般不手改 | ✅ 正确（local x/y of selected Control Point） | `SSController` |
| 22 | `Height` 改该点两侧精灵高度、邻点不变形成锥形 | ✅ 基本正确；官方：所选点 Sprite 高度按 **0.1~4 倍**缩放；变倍范围课堂未讲 | `SSController` `Height` |
| 23 | `Corner` 默认 Automatic、关闭后该点不用角图、逐点设置 | ✅ 基本正确；官方另有 `Stretched` 态；`Automatic` 还要求该点与相邻点均为 `Linear` 模式（课堂/AI 漏） | `SSController` `Corner` + `Stretched Corners` |
| 24 | `Snapping` 勾选控制点捕捉、看不出效果、一般不用 | ⚠️ 功能正确、名称需精确：2022.3 手册为 Edit Spline 下的 **Global Snap** 切换图标（开/关 Grid Snapping），非默认属性表字段 | `SSController` Global snapping |
| 25 | AI：`Sprite Variant` 允许为特定段选择不同精灵素材 | ✅ 方向正确、对象需精确：为**所选控制点**选择 Variant，按 N 循环；编号对应 Profile `Sprites` 列表顺序 | `SSController` `Sprite Variant` + `SSProfile` |
| 26 | 方案 A：加 `Edge Collider 2D` 自动贴合边界，改形自动更新 | ✅ 正确（挂上自动更新；`Update Collider` 默认勾；`Offset` -0.5~0.5 默认 0；`Detail` 高/中/低） | `SSCollision` + `SSController` Collider |
| 27 | Sprite Shape 只用 Edge / Polygon 两种碰撞器 | ✅ 官方补充："only Edge and Polygon Collider 2D can be used with Sprite Shapes" | `SSCollision` |
| 28 | 方案 B：`Polygon Collider 2D` 自动生成、面多性能低 | ✅ 方向正确（官方提供 `Collider Detail` 调 LOD、自动清理共线点优化；"多边形比边缘重"为课堂经验） | `SSController` Collider + `SSCollision` |
| 29 | 课堂/AI："多边形碰撞器会自动添加刚体，可设 Static" | ❌ **需纠正**：2022.3 `PolygonCollider2D` 无自动附加 Rigidbody 属性；自动附加的是 `CompositeCollider2D`（`[RequireComponent(typeof(Rigidbody2D))]`）；地形可不挂刚体（静态），或挂了设 Static | UnityCsReference 2022.3 `Physics2D.bindings.cs` |
| 30 | 加 `Composite Collider 2D`，在 Polygon 勾 `Used By Composite` 后面片简化成像 Edge 的轮廓 | ✅ 正确；官方：`Used By Composite` 在 Box/Polygon 上，合并入 Composite；`Geometry Type = Outlines` 生成与 Edge Collider 2D 相同空心轮廓（默认值 Outlines），`Polygons` 为实心；需同一 Rigidbody 2D | 2022.3 Manual `class-CompositeCollider2D` + `class-PolygonCollider2D` |
| 31 | AI："在 Composite Collider 2D 设置中勾选 `Used By Composite`" | ❌ 错误（位置错）：该选项在 **Polygon Collider 2D** 组件上，不在 Composite 上 | 2022.3 Manual `class-PolygonCollider2D` "Used by Composite" |
| 32 | AI / 课堂：Composite 将多个碰撞体合并为一个几何体以优化性能 | ✅ 正确（merges shapes of Box / Polygon Collider 2D） | `class-CompositeCollider2D` |
| 33 | 课堂：地形首选 Edge 更简单（不用刚体）；有刚体设 Static | ✅ 合理（无 Rigidbody 的 Collider 即静态碰撞体；官方无"必须 Static"硬规定） | `SSCollision` + 2D 物理机制（[[22-Rigidbody2D刚体]]） |
| 34 | 案例：方形 + Rigidbody 2D + Box Collider 2D 落地碰撞/滑落；物理材质改摩擦 | ✅ 正确 | 课堂 + [[25-PhysicsMaterial2D物理材质]] |
| 35 | 案例：地形 `Order in Layer = 10` 显示在角色前面形成遮挡 | ✅ 正确（同层数值高者在上） | `class-SpriteShapeRenderer` Order In Layer |
| 36 | 2022.3 官方另有：`Fill Tessellation (C# Job)`、`Custom Geometry Creator / Modifier`、`Corner = Stretched`、Collider `Update Collider / Offset / Detail` | ✅ 官方补充（课程未展开） | `SSController` |

**核查小结**

- **按规则3**：2022.3 核对通过（2D SpriteShape 包 9.0.5 手册 `SSController` / `SSCollision` / `SSProfile` / `index` / API / Changelog + 2022.3 Manual `class-SpriteShapeRenderer` / `class-CompositeCollider2D` / `class-PolygonCollider2D` + UnityCsReference 2022.3），**未回查 2019.4**，不形成版本差异结论。
- **必须纠正 3 处**：① 切线模式官方名为 `Linear` / `Continuous Mirrored` / `Broken Mirrored`（课堂"顶点/切线/左右切线"是俗称，AI 英文名非官方）；② `Corner Threshold` 判的是**相邻两边夹角**（≤ 阈值算拐角，含等于），不是与 X 轴辅助线夹角；`Corner = Automatic` 还要求该点与相邻点均为 `Linear`；③ **Polygon Collider 2D 不会自动加刚体**，自动加刚体的是 **Composite Collider 2D**；且 AI 把 `Used By Composite` 写到 Composite 组件上是错的（应在 Polygon 上）。
- **命名/口径需精确 4 处**：`Open Ended`（非 Is Open Ended）、`Pixels Per Unit`（非 Pixel Per Unit）、`Global Snap`（非 Snapping 字段）、`World Space UV` 看不出效果的原因（世界原点时本地=世界 UV，不是"没有父对象"）。
- **手册未明文 1 处**：`Cache Geometry` 在 9.0 手册属性表未列（Changelog 仍有修复记录，说明存在）；"增内存、默认不勾"按课堂实测/机制。
- **官方补充 5 项**：`Adaptive UV` 默认开启；`Height` 为 0.1~4 倍；`Corner` 第三态 `Stretched`；Controller 的 `Collider` 设置区（`Update Collider` / `Offset` / `Detail`）；`Fill Tessellation (C# Job)` 与 `Custom Geometry Creator / Modifier`。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 2022.3 对应官方资料）
> - Unity 2022.3 Manual：Sprite Shape Renderer：https://docs.unity3d.com/2022.3/Documentation/Manual/class-SpriteShapeRenderer.html
> - Unity 2022.3 Manual：Composite Collider 2D：https://docs.unity3d.com/2022.3/Documentation/Manual/class-CompositeCollider2D.html
> - Unity 2022.3 Manual：Polygon Collider 2D：https://docs.unity3d.com/2022.3/Documentation/Manual/class-PolygonCollider2D.html
> - 2D SpriteShape 包手册 9.0（9.0.5）：Sprite Shape Controller：https://docs.unity3d.com/Packages/com.unity.2d.spriteshape@9.0/manual/SSController.html
> - 2D SpriteShape 包手册 9.0：Enabling Collision：https://docs.unity3d.com/Packages/com.unity.2d.spriteshape@9.0/manual/SSCollision.html
> - 2D SpriteShape 包手册 9.0：总览 / Sprite Shape Profile：https://docs.unity3d.com/Packages/com.unity.2d.spriteshape@9.0/manual/index.html
> - 2D SpriteShape 包 API 9.0：SpriteShapeController：https://docs.unity3d.com/Packages/com.unity.2d.spriteshape@9.0/api/UnityEngine.U2D.SpriteShapeController.html
> - 2D SpriteShape 包 Changelog 9.0（9.0.5 / Cache Geometry 记录）：https://docs.unity3d.com/Packages/com.unity.2d.spriteshape@9.0/changelog/CHANGELOG.html
> - UnityCsReference 2022.3：Physics2D.bindings.cs（`CompositeCollider2D` 的 `[RequireComponent(typeof(Rigidbody2D))]`、`GeometryType` 枚举）：https://github.com/Unity-Technologies/UnityCsReference/blob/2022.3/Modules/Physics2D/ScriptBindings/Physics2D.bindings.cs

---

**相关笔记**：[[32-SpriteShapeProfile精灵形状概述文件]]（上一课）· [[22-Rigidbody2D刚体]] · [[23-Collider2D碰撞器]] · [[25-PhysicsMaterial2D物理材质]] · [[17-SpriteMask精灵遮罩]] · [[13-SpriteRenderer精灵渲染器]] · [[学习笔记规则]]
