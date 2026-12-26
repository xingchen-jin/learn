> 课程：《Sprite Shape Profile · 精灵形状概述文件》· 主讲：唐老师（Unity 核心 · SpriteShape 专题 · 第 1 讲）
> 用途：复习提纲 | 定位：**给"地形规则"建档**——先定义"每个角度用哪张图、内部填什么、八个角用哪张图"，下一课再用 Renderer / Controller 把地形真正拼出来 | 核查基准：**Unity 2022.3**
> 承接：[[31-SurfaceEffector2D表面效应器]]（2D 物理 · 效应器专题收官）→ 本课开启 **SpriteShape 专题**（核心思想：**用少量小图拼出连续不规则地形**）→ 下一课：Sprite Shape Renderer / Sprite Shape Controller
> ⚠️ 按**规则3**：2022.3 核对通过，**未回查 2019.4**，不列版本差异项。⚠️ 需纠正/精确 4 处：① 2022.3 创建入口为 `Assets > Create > 2D > Sprite Shape Profile`（包手册 index 口径；同版 SSProfile 页漏写 `2D` 一级；课堂录制版在 `Create` 根级）；② `Fill > Offset` 官方定义是**填充纹理边缘的边界偏移（border offset）**，不是"纹理 UV 平移"；③ `Sprites` 列表**顺序**决定 Sprite Variant 编号（从 0 起，第一张为默认显示），不是随便选；④ 官方导入要求：用于 Sprite Shape 的 Sprite **`Mesh Type` 必须 `Full Rect`**、`Texture Type` 为 `Sprite (2D and UI)`，在图集中须关 `Allow Rotation` 与 `Tight Packing`。

---

## 一、本课速览

```
Unity 核心 · SpriteShape 专题 · 第 1 讲：Sprite Shape Profile 精灵形状概述文件
├── ① 是什么（知识点一）
│     官方：沿轮廓平铺 Sprite、随轮廓角度自动变形/换图的"世界搭建"资源；可加 Fill 纹理做填充背景
│     课堂：以节约美术资源为前提，用一张张小图拼出 2D 场景的不规则地形 / 背景
│     组成：Sprite Shapes = Profile 资源（定规则） + Sprite Shape Controller 组件（画轮廓）
│                            + Sprite Shape Renderer（按 Profile 渲染生成的几何体）
├── ② 导入工具（知识点二）
│     Window > Package Manager → 搜 2D → 安装 `2D Sprite Shape`（装完按钮变 Remove）
│     Samples：`Sprite Shape Samples` / `Sprite Shape Extras` → Import into Project
│     Project 出现 `Packages/com.unity.2d.spriteshape` 与 `Assets/Samples/2D SpriteShape`；示例场景看拼接效果
├── ③ 准备 Profile 资源（知识点三）
│     路径：`Assets > Create > 2D > Sprite Shape Profile` → `Open Shape`（开放）/ `Closed Shape`（封闭）
│     参数：Use Sprite Borders（勾：九宫格边框拉伸，默认勾）
│           Fill：Texture（只对封闭生效；Wrap Mode 须 Repeat）、Offset（填充边缘边界偏移）
│           Angle Ranges：Start / End / Order（相交优先级，大在前）/ Sprites（角度区间可用图列表）
│           Corners：8 槽 = Outer ×4（TL/TR/BL/BR）+ Inner ×4（TL/TR/BL/BR）
│     预备知识：Sprite 导入须 Sprite(2D and UI) + Single + Full Rect；图集内关 Allow Rotation / Tight Packing
├── ④ 用 Profile 创建地形（知识点四）
│     把 Profile 拖进 Scene → 自动生成对象，带 Sprite Shape Renderer + Sprite Shape Controller
│     Controller 点 `Edit Spline` → 拖控制点改角度/长度、加点做坡度；角度落入某区间就自动换图/补角
│     开放形：不填内部；封闭形：自动用 Fill 纹理平铺内部，4 个默认角度范围自动换边图
└── 预告：下一课详解 `Sprite Shape Renderer` 与 `Sprite Shape Controller`
```

> 一句话记忆：**Profile 是"规则表"：`Use Sprite Borders` 管控制点九宫格拉伸；`Fill` 只管封闭形内部（Texture 要 Repeat，Offset 是边缘边界偏移）；`Angle Ranges` 用"起始角~结束角 + 优先级 Order + Sprites 列表"决定某角度用哪张边图；`Corners` 的 8 个槽管内外拐角换图。拖进场景后由 Controller 动轮廓、Renderer 出画面，Profile 本身不动手。**

---

## 二、知识点一：Sprite Shape 是用来做什么的

| 项目 | 内容 | 官方依据 |
| :-- | :-- | :-- |
| 官方定义 | **Sprite Shape** 是一种灵活的世界搭建资源：沿轮廓**平铺 Sprite**，并**随轮廓角度自动变形、换图**；还可指定 **Fill 纹理**生成带平铺贴图的填充形状（背景/大块地形） | 包手册 `index` |
| 课堂定位 | 以**节约美术资源**为前提，制作 2D 游戏的**不规则地形 / 背景**：用少量小图连续拼接，而不是画一张大图 | 课堂文稿 |
| 三件套分工 | **Profile 资源**：角度设置与所用 Sprites；**Controller 组件**：编辑轮廓；**Renderer 组件**：渲染沿样条生成的几何体（输入来自 Profile） | 包手册 `index` + 2022.3 Manual `class-SpriteShapeRenderer` |
| 为什么省资源 | 一张边角小图反复平铺 + 按角度切换 → 用极少图片拼出任意长度/坡度的地形 | 课堂 + 官方机制 |

> 本课只讲"规则文件"**Profile**；真正画轮廓、渲染是下一课的 `Sprite Shape Controller` / `Sprite Shape Renderer`。

---

## 三、知识点二：导入 2D SpriteShape 工具

| 步骤 | 操作 | 说明 |
| :-- | :-- | :-- |
| 1 | `Window > Package Manager` | 首次打开需加载，搜 `2D` 后左侧会列出 2D 相关包 |
| 2 | 选 **`2D Sprite Shape`** → 点 **`Install`** | 2022.3 对应包 **9.0.x**（`com.unity.2d.spriteshape`，文档 9.0.5）；装完按钮变 `Remove` |
| 3 | Project 查看 `Packages/com.unity.2d.spriteshape` | 这是包本体内容 |
| 4 | 导入示例资源（可选） | 在包详情页下方 `Samples`：**`Sprite Shape Samples`** 与 **`Sprite Shape Extras`** → `Import into Project`（课堂两个都导了） |
| 5 | 查看示例 | Project 多出 `Assets/Samples/2D SpriteShape/...`，打开自带场景（如 `1 Basics` 等） |

**示例场景看到了什么**：示例里的地形、中央补全区域都不是整张大图，而是由**一张张小图**经 SpriteShape 自动拼接、自动换图拼出来的——这就是本专题的核心能力。

---

## 四、知识点三：准备精灵形状配置资源

### 4.0 创建路径与两种 Profile

| 项目 | 内容 |
| :-- | :-- |
| 创建路径（2022.3） | Project 窗口右键 → **`Assets > Create > 2D > Sprite Shape Profile`** → 选 **`Open Shape`** 或 **`Closed Shape`** |
| 命名 | 课堂分别命名 `Open`、`Close`（文件名即对象名） |
| **Open Shape** | 单条边轮廓，沿边平铺 Sprite；理想用途：**平台等地形元素**；拖入场景自动生成 `Open Ended = 开启` 的 Sprite Shape |
| **Closed Shape** | 围出**封闭区域**；可在内部显示并平铺 Fill 纹理；适合背景/大块实心平台；拖入场景自动生成 `Open Ended = 关闭`；**预设角度范围默认直接生成方形** |

### 4.1 导入 Sprite 资源的官方要求（课前准备，易忽略）

| 设置 | 要求 | 出处 |
| :-- | :-- | :-- |
| `Texture Type` | **`Sprite (2D and UI)`**，其它类型不支持 | 包手册 `index` |
| `Sprite Mode` | 单张图用 `Single` | 包手册 `index` |
| `Mesh Type` | **必须 `Full Rect`** 才能用于 Sprite Shape | 包手册 `index` |
| 在 Sprite Atlas 中 | 关闭 **`Allow Rotation`** 与 **`Tight Packing`** | 包手册 `index`（关联 [[20-SpriteAtlas精灵图集]]） |

### 4.2 Profile 参数总表（2022.3 Inspector 顺序）

| # | 参数 | 作用 | 关键点 | 官方依据 |
| :-- | :-- | :-- | :-- | :-- |
| 1 | `Use Sprite Borders` | 是否按 **Sprite Borders（九宫格边距）** 绘制控制点处的 Sprite | 默认勾（课堂/Inspector）；Border 在 **Sprite Editor** 中定义；没设 Border 时勾了通常无影响 | SSProfile："Enable to draw the Sprite Borders of a Sprite at the Control Point. Define the Sprite Borders in the Sprite Editor." |
| 2 | `Fill > Texture` | 封闭图形的**内部填充纹理** | 仅 `Open Ended` 关闭（封闭）时生效；`Open Ended` 开启则**无效果** | SSProfile："Has no effect if the Open Ended property in the Sprite Shape Controller settings is enabled." |
| 3 | `Fill > Offset` | **填充纹理边缘的边界偏移**（border offset） | 改大/改小会出现内部填充外溢或向内挖空；一般保持 0，仅边线很细需对齐时调 | SSProfile："Determines the border offset at the edges of the Fill texture." |
| 4 | `Angle Ranges`：`Start` / `End` | 该角度范围的**起始角 / 结束角**（度） | 拖圆弧端点或直接输数值；**不能侵入相邻已有范围**；选中按 Del 删除 | SSProfile 工具说明 |
| 5 | `Angle Ranges`：`Order` | 多个角度范围**相交**时的显示优先级 | **数值大者渲染在上（前面）** | SSProfile："Sprites with higher values are rendered above lower ones." |
| 6 | `Angle Ranges`：`Sprites` | 该角度范围内可用的 Sprite **列表** | `+` 加行、点圆圈选图，或直接拖图进列表；**列表顺序 = Sprite Variant 编号（顶部为 0），顶部第一张为默认显示** | SSProfile `Sprites` 段 |
| 7 | `Corners`（8 槽） | 指定拐角处显示的 Sprite：**Outer**（Top Left / Top Right / Bottom Left / Bottom Right）+ **Inner**（Top Left / Top Right / Bottom Left / Bottom Right） | 主要用于**封闭图形**的 4 个外角 + 4 个内角；是否真正显示由 Controller 的 `Corner` / `Corner Threshold` 决定（下一课） | SSProfile `Corners` + `SSController`（`Corner`/`Corner Threshold`） |

> ⚠️ **`Fill > Texture` 的 Wrap Mode 必须是 `Repeat`**：这是课堂 / 经验要求（真实平铺需重复采样），2022.3 包手册文字未明写，笔记按"课堂实测 + 采样机制"记（见 [[8-纹理平铺拉伸设置]]）。

### 4.3 Open Shape 与 Closed Shape 默认角度范围

| 类型 | 默认 Angle Ranges | 说明 |
| :-- | :-- | :-- |
| Open Shape | 通常**只有 1 个覆盖 360° 的范围** | 所有方向同一套规则，一般不需要改角度 |
| Closed Shape | **4 个默认范围**（各 90°）：**45°→-45°**、**-45°→-135°**、**-135°→-225°**、**135°→45°** | 四个方向分别配边图/角度图；官方仅述"Closed 预设角度范围默认生成**方形**"，具体数值为课堂/Inspector 观察 |

### 4.4 参数怎么用：先看效果再回头理解

| 演示动作 | 现象 | 说明 |
| :-- | :-- | :-- |
| 给某范围 `+` 加一张图 | 圆形预览里出现该图，可继续加第二张 | `Sprites` 列表可放多张，后续在控制点处可选 |
| 给 `Use Sprite Borders` 勾选但图没设 Border | 无明显影响 | 没定义 Border 时九宫格边距为 0 |
| Closed 里设 Fill Texture | 中央自动被该纹理填充 | 只有封闭形才会自动填充（Open Ended 关闭） |
| Closed 给 4 个角度范围各配不同边图 | 改变轮廓角度时自动换用对应角度区间的边图 | Profile 的**核心作用**：决定"不同角度用哪张图"的规则 |
| 设 8 个 `Corners` 槽 | 拐角处自动出现对应角图 | 角图是否出现还受 Controller 的 `Corner Threshold`（默认 30°）影响 |
| 改 `Fill Offset` | 内部填充**溢出**边缘或向内**挖空** | 即填充边缘的边界偏移；一般不改 |

---

## 五、知识点四：使用 Profile 创建地形（课堂演示复现）

### 5.1 开放形地形

1. 打开空场景（`Lesson20`）→ 把 `Open` Profile **拖进 Scene**。
2. 对象上自动出现两个关键组件：**`Sprite Shape Renderer`**（渲染）+ **`Sprite Shape Controller`**（控制形状）——下节课详解。
3. 选中对象 → Inspector 的 `Sprite Shape Controller` 点 **`Edit Spline`** → Scene 出现控制点。
4. 拖控制点改**长度 / 角度**：拉长时按 Profile 配置的边图**自动平铺**；加点后移动其 Y 可做出**坡度**地形。
5. 选中起点控制点 → Inspector 出现该段可用图的下拉/列表 → 在 Profile 的 `Sprites` 多张图之间**切换这一段用哪张**（课堂：两张图来回换）。
6. 给 Profile 设 `Fill > Texture`（Repeat）→ 回到开放地形：**内部不变**，因为没有封闭区域（`Open Ended = 开启` 时 Fill 无效）。
7. 把 8 个 `Corners` 槽都安排上图片 → 画折线造出夹角（小于 `Corner Threshold`）时，拐角处**自动出现角图**。

### 5.2 封闭形地形

1. 新建 Closed 类型 Profile，命名 `Close`。
2. 参数与 Open 几乎一致，区别：多出 **4 个默认角度范围**（45°→-45° 等），可分别给 4 个方向配不同边图。
3. 设 `Fill > Texture`（如 `Dark Grey Fill`）→ 有填充；再给每个角度范围的 `Sprites` 各加一张边图（如顶部草地、底部泥土、左右侧墙）。
4. 把 `Close` 拖进场景 → 自动生成**矩形封闭图形**（4 条线段首尾相接）；`Open Ended` 自动为关闭。
5. 点 `Edit Spline` 拖动控制点改变形状 → 角度落入哪个预设区间，就**自动切换成该区间的边图**，角图也随之变化。
6. 加/拖点：明确 `Corner Threshold` 让拐角判定生效，8 个角槽（外 4 + 内 4）按内外角分别取图。

### 5.3 一句话总结 Profile 的作用

> Profile = **"角度 → 图片"的规则表 + 内部填充 + 拐角图片** 三合一的配置文件；同一份 Profile 可被多个 Sprite Shape 复用（官方明文："You can use the same Profile for multiple Sprite Shapes in a Scene."）。

---

## 六、易错点排查表

| # | 易错点 | 正确认识 |
| :-- | :-- | :-- |
| 1 | 只建了 Profile 就以为地形出来了 | Profile 只是**规则文件**；要拖进场景生成对象，或配 `Sprite Shape Controller` 用 `Edit Spline` 编辑 |
| 2 | Open 图形设了 Fill Texture 却看不到填充 | 正常：`Open Ended` 开启时 Fill **无效**；填充只对封闭图形 |
| 3 | Fill Texture 选了图却显示异常/不重复 | 该纹理导入设置的 **Wrap Mode 要设为 `Repeat`**（课堂/机制） |
| 4 | 图片放进 Sprite Shape 变形/报错 | 检查 Sprite 导入：`Texture Type = Sprite (2D and UI)`、`Mesh Type = Full Rect`；在 Sprite Atlas 里的要关 `Allow Rotation` 与 `Tight Packing` |
| 5 | 把 `Fill > Offset` 当"纹理 UV 平移" | 官方是**填充纹理边缘的边界偏移**（border offset）；改了会溢出/挖空，一般保持 0 |
| 6 | 多个角度范围重叠时不知道用哪张 | 看 `Order`：数值大者渲染在上（前面） |
| 7 | 更新了 `Sprites` 列表顺序以为没区别 | 列表顺序 = **Sprite Variant 编号**（顶部从 0 开始），第一张为默认显示 |
| 8 | 改了角度范围把别的范围顶掉/报错 | 角度范围**不能延伸到相邻已有范围**；删范围：选中按 Del |
| 9 | 角图配了却一直不出现 | Profile 的 `Corners` 只指定"用哪张"；是否显示由 Controller 的 `Corner`（默认 Automatic，需相邻点为 Linear 模式）与 `Corner Threshold` 决定 |
| 10 | 以为 Control Point 显示的小图就是普通图片 | `Use Sprite Borders` 勾选后按 Sprite Editor 里设置的 **Border** 做九宫格式拉伸绘制 |
| 11 | 转写噪声：`spread ship`/`spread shape`/`SpriteShip` = **Sprite Shape**、`open/close` = Open/Closed Shape、`feel` = Fill、`test` = Texture、`star/end` = Start/End、`older` = Order、`surprise`/`spreads` = Sprites、`render al` = Renderer、`controller` 口播清楚 | 一律以 Inspector / 官方英文名为准 |

---

## 七、版本差异

按**规则3**：2022.3 官方包手册（2D SpriteShape 9.0.5）与 2022.3 Manual 核对通过，**未回查 2019.4**，不列差异项。

> 仅记 2022.3 内部口径提示：包手册 `index` 写创建路径为 `Assets > Create > 2D > Sprite Shape Profile`（8.0 起菜单重组），而同版 `SSProfile` 页写作 `Assets > Create > Sprite Shape Profile`（漏 `2D` 一级）——按带 `2D` 的 index 路径记；课堂录制版（2019.4 工程）在 `Create` 根级。

---

## 八、背诵版小结

1. Sprite Shape：沿轮廓平铺 Sprite、随角度自动变形换图的资源，做 2D 不规则地形/背景，**省美术资源**。
2. 三件套：**Profile**（规则）+ **Controller**（轮廓）+ **Renderer**（渲染）。
3. 导入包：Package Manager → `2D Sprite Shape` → Install；Samples 可导 `Sprite Shape Samples` / `Sprite Shape Extras`。
4. 2022.3 创建：`Assets > Create > 2D > Sprite Shape Profile` → `Open Shape` / `Closed Shape`。
5. 同一 Profile 可被多个 Sprite Shape 共用；Profile 是独立资源文件，不是组件。
6. Sprite 导入硬要求：`Sprite (2D and UI)`、`Mesh Type = Full Rect`；图集内关 `Allow Rotation` / `Tight Packing`。
7. `Use Sprite Borders`：按 Sprite Editor 里定义的 Border（九宫格边距）绘制控制点图；默认勾。
8. `Fill > Texture`：封闭形内部填充；`Open Ended` 开启则无效；纹理 Wrap Mode 须 `Repeat`（课堂/机制）。
9. `Fill > Offset`：填充纹理边缘的**边界偏移**，改了会外溢或挖空，一般不调。
10. `Angle Ranges`：`Start`/`End` 定角度区间（不可侵入相邻区间），`Order` 大者在前，`Sprites` 是该区间可用图列表。
11. `Sprites` 列表顺序决定 **Sprite Variant 编号（从 0 起）**，顶部第一张默认显示。
12. `Corners` 8 槽：外 4（TL/TR/BL/BR）+ 内 4（TL/TR/BL/BR），主要服务封闭形的拐角。
13. Open 默认 1 个 360° 范围；Closed 默认 4 个 90° 范围（45→-45、-45→-135、-135→-225、135→45），默认生成方形。
14. 拖 Profile 进场景自动生成对象（Renderer + Controller）；`Edit Spline` 拖点改形、加点做坡；角度变 → 自动按 Profile 规则换图/补角。

---

## 九、内容正确性核查（权威资料验证 · Unity 2022.3）

| # | 说法（课堂文稿 / AI 总结） | 结论 | 官方依据 |
| :-- | :-- | :-- | :-- |
| 1 | Sprite Shape 用来以节约美术资源为前提制作 2D 地形/背景 | ✅ 正确（官方定位为灵活的世界搭建资源，平铺轮廓 + 可填 Fill 纹理） | 包手册 `index` |
| 2 | 官方：沿轮廓平铺 Sprite，随轮廓角度自动变形与换图 | ✅ 正确 | 包手册 `index` 首段 |
| 3 | 通过 Package Manager 安装 `2D Sprite Shape` 并导入 Samples | ✅ 操作正确；2022.3 包版本为 **9.0.x**（`com.unity.2d.spriteshape`，文档 9.0.5） | 包手册 9.0.5 + 课堂 |
| 4 | 创建路径：右键 `Create > Sprite Shape Profile`（课堂/AI） | ⚠️ 2022.3 按包手册 index 为 **`Assets > Create > 2D > Sprite Shape Profile`**（同版 SSProfile 页漏写 `2D`；8.0 起菜单重组） | 包手册 `index` + `SSProfile` + Changelog 8.0.0-pre.1 |
| 5 | 两种 Profile：Open（开放不封闭）/ Closed（封闭） | ✅ 正确（官方名 Open Shape / Closed Shape） | `SSProfile` |
| 6 | 把 Profile 拖进场景即可用，自动出现 Renderer 与 Controller 两个组件 | ✅ 正确（官方："automatically attached ... when a Sprite Shape Profile is dragged into the Scene"；Renderer 渲染沿样条生成的几何体） | `SSController` + Manual `class-SpriteShapeRenderer` |
| 7 | Open 图形没有内部，Fill 对 Open 无效 | ✅ 正确；官方：Fill Texture "Has no effect if the Open Ended property ... is enabled" | `SSProfile` `Fill > Texture` |
| 8 | Closed 默认有 4 个角度范围（45→-45 等） | ✅ 课堂/Inspector 现象正确；官方只写"Closed 预设 Angle Ranges 默认生成方形"，**未列 4 个具体数值** | `SSProfile`（Closed Shape 段）+ 课堂 |
| 9 | Open 只有一个覆盖 360° 的角度范围 | ✅ 合理（课堂/Inspector 观察；官方：Open 为单边轮廓，预设角度不细分） | `SSProfile` + 课堂 |
| 10 | `Use Sprite Borders` 用于九宫格拉伸，默认勾选 | ✅ 方向正确；官方原文："Enable to draw the Sprite Borders of a Sprite at the Control Point. Define the Sprite Borders in the Sprite Editor."（Border 在 Sprite Editor 定义，本质即九宫格边距）；默认勾为 Inspector 实况 | `SSProfile` + 课堂 |
| 11 | `Fill > Texture` 用于填充实心部分；纹理 Wrap Mode 必须 Repeat | ✅ 功能正确（官方："Set the Texture to be used as a Fill"）；**Repeat 要求 2022.3 包手册未明文**，按课堂实测/平铺采样机制记 | `SSProfile` `Fill` + 课堂 |
| 12 | `Fill > Offset`："纹理偏移量"，影响填充位置（会溢出/挖空） | ⚠️ 现象正确、命名不精确：官方定义 **"Determines the border offset at the edges of the Fill texture"**（填充边缘的**边界偏移**，不是 UV 平移）；AI"相对于边缘线的位置"更接近 | `SSProfile` `Offset` |
| 13 | `Angle Ranges`：Start 起始角 / End 结束角，可拖圆弧手柄调整 | ✅ 正确；官方补充：不能延伸进相邻已有范围，Del 可删范围 | `SSProfile` 工具说明 |
| 14 | `Order`：Sprites 相交时优先级高者显示在前面 | ✅ 正确（"Sprites with higher values are rendered above lower ones"） | `SSProfile` `Order` |
| 15 | `Sprites`：指定角度范围内可用的精灵列表，点 `+` 添加，可切换该段用哪张 | ✅ 正确；官方补充：列表顺序 = **Sprite Variant 编号（顶部 0 起）**，第一张默认显示，可拖动行重排 | `SSProfile` `Sprites` |
| 16 | `Corners`：8 个槽（外部 4 角 + 内部 4 角），主要用于封闭图形 | ✅ 现象/结构正确（Inspector 8 槽：Outer/Inner × TL/TR/BL/BR）；官方页面统述"在对应角上显示指定 Sprites"；是否显示由 Controller `Corner`（默认 Automatic）+ `Corner Threshold`（默认 30°）决定 | `SSProfile` `Corners` + `SSController` |
| 17 | 地图拖动控制点后角度变化会自动按区间换边图；角图也在角度够尖时出现 | ✅ 正确（Profile 定义"特定角度范围显示哪些 Sprites"；Controller 按角度/拐角阈值判定） | 包手册 `index` + `SSController` |
| 18 | 加点并移动 Y 可做坡度地形；`Edit Spline` 可改形状 | ✅ 正确（`Edit Spline` 让 Control Points 可见可编辑） | `SSController` `Edit Spline` |
| 19 | AI："Angle Range 的 Sprites 列表可指定角度范围内的精灵" | ✅ 正确 | `SSProfile` |
| 20 | （课堂/AI 未提）Sprite 导入设置要求 | ✅ 官方补充：`Texture Type = Sprite (2D and UI)`、`Sprite Mode = Single`（单图）、**`Mesh Type = Full Rect`**；在 Sprite Atlas 中须关 `Allow Rotation` 与 `Tight Packing` | 包手册 `index`「Importing Sprites for Sprite Shapes」 |
| 21 | 同一 Profile 可服务多个 Sprite Shape | ✅ 官方明文 | `SSProfile` 首段 |
| 22 | AI 把 Open 地形说成"没有任何角度规则的差别" | ✅ 可接受（Open 单边轮廓、单 360° 范围；"封闭形才有 4 区间"是课堂口径） | `SSProfile` + 课堂 |
| 23 | 转写噪声：`Spread Ship`/`SpriteShip`/`Spread Shape` = **Sprite Shape**、`feel` = **Fill**、`test` = **Texture**、`star/end` = **Start/End**、`older` = **Order**、`surprise` = **Sprites**、`render al` = **Renderer** | ⚠️ 需正名 | Inspector / 官方英文名 |

**核查小结**

- **按规则3**：2022.3 核对通过（包手册 2D SpriteShape 9.0.5：`index` / `SSProfile` / `SSController` + 2022.3 Manual `class-SpriteShapeRenderer`），**未回查 2019.4**，不形成版本差异结论。
- **须纠正/精确 3 处**：① 2022.3 创建路径为 `Assets > Create > 2D > Sprite Shape Profile`（同版 SSProfile 页漏写 `2D`，以 index 为准）；② `Fill > Offset` 是**填充边缘的边界偏移（border offset）**，不是 UV 平移（老师"纹理偏移量"易误解，AI"相对边缘线的位置"接近）；③ `Sprites` 列表顺序 = **Sprite Variant 编号（0 起）**，第一张默认显示。
- **手册未明文 1 处**：Fill 纹理 `Wrap Mode = Repeat` 为课堂实测/采样机制要求，2022.3 包手册未写；`Use Sprite Borders` 默认勾选、Closed 4 个角度范围的具体数值（45/-45/-135/-225）为课堂/Inspector 观察（官方仅述"预设角度范围默认生成方形"）。
- **官方补充 2 项**：Sprite 导入硬要求（`Sprite (2D and UI)` + `Mesh Type = Full Rect`，图集内关 `Allow Rotation` / `Tight Packing`）；角度范围不可侵入相邻区间、Del 删除；同一 Profile 可复用给多个 Sprite Shape。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 官方 2022.3 对应资料）
> - 2D SpriteShape 包手册 9.0（2022.3 对应版）总览（定义、三件套、导入要求、创建路径、Samples）：https://docs.unity3d.com/Packages/com.unity.2d.spriteshape@9.0/manual/index.html
> - Sprite Shape Profile 页（创建菜单、全部属性定义、Open/Closed preset、Angle Ranges 工具、Sprites 顺序/Variant）：https://docs.unity3d.com/Packages/com.unity.2d.spriteshape@9.0/manual/SSProfile.html
> - Sprite Shape Controller 页（自动挂载、Edit Spline、Open Ended、Corner Threshold、Corner 模式）：https://docs.unity3d.com/Packages/com.unity.2d.spriteshape@9.0/manual/SSController.html
> - Changelog 9.0（版本 9.0.5、8.0.0-pre.1 菜单重组说明）：https://docs.unity3d.com/Packages/com.unity.2d.spriteshape@9.0/changelog/CHANGELOG.html
> - Sprite Shape Renderer 手册 2022.3（渲染沿样条生成几何体、输入来自 Profile）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-SpriteShapeRenderer.html

---

**相关笔记**：[[31-SurfaceEffector2D表面效应器]]（上一课）· [[20-SpriteAtlas精灵图集]] · [[8-纹理平铺拉伸设置]] · [[5-纹理类型设置]] · [[学习笔记规则]]
