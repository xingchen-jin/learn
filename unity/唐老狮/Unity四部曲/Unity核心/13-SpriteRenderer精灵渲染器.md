# 13 · SpriteRenderer 精灵渲染器

> **课程**：唐老狮《Unity 核心》第 13 课　**主题**：SpriteRenderer 组件的参数含义与代码控制
> **用途定位**：2D 开发的核心入口组件。前面几课都在"处理图片"（导入、类型、Sprite Editor 切图），本课才第一次**真正把图片用起来**——让它在场景中显示、被控制。后续 UI、动画、遮罩都要反复回到这个组件。
> **版本基准**：本笔记按 **Unity 2022.3** 官方手册核查；老师课堂工程为 **2019.4.18f1c1**。经核对，本课内容两版一致，故未回查 2019（详见末尾核查表）。

---

## 0. 速览：本课五个知识点

| # | 知识点 | 一句话抓住 |
|---|---|---|
| 一 | 知识回顾 | 前几课在"准备图"，本课开始"用图" |
| 二 | 是什么 | SpriteRenderer = 让 Sprite 显示出来的组件 |
| 三 | 2D 对象创建的三种方式 | 拖图 / 右键 2D Object / 空物体加组件，本质相同 |
| 四 | 参数讲解 | **Draw Mode（Simple / Sliced / Tiled）最重要**，其余是着色、翻转、材质、排序 |
| 五 | 代码设置 | 动态建对象 + `Resources` 加载 + `LoadAll` 取图集子图 |

---

## 1. 知识回顾：为什么现在才讲它

前面已经完成的事情：

- 图片要用于 2D，`Texture Type` 必须设为 **Sprite (2D and UI)**（第 4~5 课）
- 一张大图怎么用 `Sprite Editor` 切成多张小图（第 10~11 课）

**但这些图还躺在 Project 面板里，场景里看不见。** SpriteRenderer 就是把它们"显示出来"的那一环。

---

## 2. SpriteRenderer 是什么

- 中文一般叫**精灵渲染器**，它本质上就是一个**组件（Component）**，挂在 GameObject 上。
- 老师的关键判断：**2D 游戏里，除了 UI 之外的画面，都是通过 SpriteRenderer 让我们看到的。**
  - 准确表述（官方口径）：SpriteRenderer 用于**渲染 Sprite，并控制它在场景中如何呈现，2D 与 3D 项目都可以用**。
  - UI 部分走的是 `Image` 组件（`UnityEngine.UI`），所以老师说"除 UI 外"——这是**教学上的简化说法**，不影响使用。

一句话：**GameObject（是什么）＋ SpriteRenderer（怎么显示）＋ Sprite（显示哪张图）＝ 你在屏幕上看到的 2D 物体。**

---

## 3. 创建 2D 对象的三种方式

| 方式 | 操作 | Sprite 槽是否已关联 | 说明 |
|---|---|---|---|
| ① **拖图入场景** | 把 Project 里的 Sprite 图直接拖到 Scene / Hierarchy | ✅ **已自动关联** | 前提：该图 `Texture Type = Sprite (2D and UI)` |
| ② **右键菜单创建** | Hierarchy 右键 → `2D Object` → `Sprite` | ❌ **为空，需手动关联** | 关联方式：拖图进槽，或点右侧**小圆圈**在弹窗里选（列表里只会出现 Sprite 类型资源） |
| ③ **空物体加组件** | 建空 GameObject → `Add Component` → 搜 `Sprite Renderer` | ❌ 需手动关联 | 与 ② 结果完全一致，只是手动加组件 |

> 三种方式**本质完全相同**：一个 GameObject + 一个 SpriteRenderer + 关联一张 Sprite。官方菜单路径逐字为 `GameObject > 2D Object > Sprite`，另有 `Component > Rendering > Sprite Renderer`。

---

## 4. 参数精讲

### 4.1 Sprite

选择渲染**哪一张**精灵图。三种改法：点小圆圈在对象选择窗里挑、双击选中、或直接把图拖到槽上。

### 4.2 Color（着色 / 叠加色）

- 语义：**在原图基础上叠加颜色**（官方叫法：**顶点色 vertex color**，作用是给精灵**上色 / 染色**）。
- 默认是**白色**（= 不改变原图）。
  - ⚠️ 文稿口述里出现的"黑色"是语音转写噪声，**白色才是对的**，AI 总结这点没错。
- 附加用法（官方明确写了、老师未展开）：改 Color 的 **Alpha（A）通道**可以改变精灵的**透明度**。
- 典型用途（老师重点给的场景）：**受伤闪烁** —— 用代码在颜色之间切换。

### 4.3 Flip X / Flip Y（翻转）

- 沿勾选的轴翻转精灵图。2D **转向**最常用的做法：角色从朝右变朝左，勾 `Flip X`。
- 官方补充一条容易踩的细节：**Flip 只翻转贴图，不会翻转 GameObject 的 Transform 位置/朝向。**
- 老师给的等价方案：**把 Transform 的 Scale 的 X 在 `1` 与 `-1` 之间切换**，也能达到转向效果。

### 4.4 Material（材质）

| 材质 | 是否受场景光照影响 | 用途 |
|---|---|---|
| **Sprites - Default**（新建 Sprite 的默认材质） | ❌ **不受光照影响** | 2D 游戏一般不需要光照，默认即可 |
| **Default - Diffuse** | ✅ **受光照影响** | 想让 2D 图参与光影时换它，再在场景里建光源就能看到效果 |

### 4.5 Draw Mode（绘制模式）★ 本课最重要

**定义（官方逐字）：定义 Sprite 在"尺寸发生变化"时如何缩放。**

#### ① Simple（简单模式，默认）

整张图**一起缩放**。老师把对象缩到 2 倍演示，最好理解，也最"暴力"——大图放大会糊。

#### ② Sliced（切片模式 = 九宫格）

- 原理：**只缩放中央的"十字区域"，四个角保持不变。**
- 适用：**颜色变化不大的图**（纯色/渐变面板、边框、底板）。
- ⚠️ **前提条件（老师反复强调"一定要记住"）**：该精灵导入设置的 **`Mesh Type` 必须设为 `Full Rect`**。
  - 课堂实证流程：选图 → 默认 `Mesh Type = Tight` → 把 Draw Mode 切成 Sliced → **Inspector 立刻出现警告** → 把 `Mesh Type` 改为 `Full Rect` 并 `Apply` → **警告消失**，切片模式可用。
- ⚠️ **缩放不要用 Scale，要用组件下方的 `Size`（Width / Height）**。课堂把 `0.8 / 0.7` 改成 `1 / 1` 演示。官方也说明：可以用 **Rect Transform 工具**缩放，同时会正确应用九宫格属性。
- 效果拆解（课堂"一"字图 / 角色图演示）：
  - 只加大 **Width** → 只有**竖向的中央十字条**被横向拉伸，四个角（额头、耳朵、手、脚）形状不变。
  - 只加大 **Height** → 只有**横向的中央十字条**被纵向拉伸。
- **九宫格的"十字区域"由谁决定？** 由 `Sprite Editor` 里 9-Slice 的**四条边**决定：四角固定，中央十字区负责被拉伸。
  - 设边线时**要避开点状/花纹细节区域**，把细节留在四个角上，这样拉伸才不会把花纹拉长变形。
- 使用切片模式**三要件**：
  1. `Mesh Type = Full Rect`
  2. 在 Sprite Editor 里设好九宫格四条边（= 定好十字区域）
  3. 通过 `Size` 改尺寸（不要用 Scale）
- **为什么这很省资源（老师的实战例）**：一张 **48×32** 的绿色小图，就能铺成很大的地形背景 / UI 面板底板。美术不需要出一张巨大的图（**大图非常吃内存**），用极小的资源做出极大的显示效果、且**四角细节无损失** → 这是 UI 里使用频率极高的渲染模式。

#### ③ Tiled（平铺模式）

- 原理（官方逐字）：默认让**九宫格的中间部分平铺（tile），而不是缩放**。前提同样是 `Mesh Type = Full Rect`。
- 课堂演示：把四条边的值改成 `0`（十字区 = 整张图）→ 尺寸一变，整张图的内容被**重复平铺**出来。
- 如果中间是纯色，Tiled 和 Sliced 看起来效果一样（因为平铺纯色看不出接缝）。
- **`Tile Mode` 两个子选项**（老师只讲了行为，AI 总结给出了官方名称）：

| Tile Mode | 行为 | 备注 |
|---|---|---|
| **Continuous（默认）** | 尺寸变化时中间部分**均匀平铺** | 像"裁剪/重复贴图" |
| **Adaptive** | 先**像 Simple 一样拉伸**，当缩放达到临界值后**才开始平铺** | 临界值以下表现与 Simple 一致 |

- **`Stretch Value`（Adaptive 才有）**：滑块取值 **0 ~ 1**，**最大值 1 = 原始精灵缩放的 2 倍**。这个具体数值课程没提，是官方补充。
- 课堂技巧：只框两条边 → 只平铺中央区域内容，四角不变；**把想重复的小元素也框进十字区** → 平铺时它会一直重复，视觉效果更好。
- **怎么选**：中间**允许拉伸变形** → 用 Sliced；中间**要保持图案重复排列**（草地、砖墙、点阵纹理）→ 用 Tiled。

### 4.6 Mask Interaction（遮罩交互）

老师说明：先留印象，**遮罩那一课会回讲**，但是重要参数。

| 选项 | 含义 |
|---|---|
| **None**（默认） | 不与场景中任何精灵遮罩（Sprite Mask）交互 |
| **Visible Inside Mask** | 只在遮罩覆盖的区域内**可见**，区域外不可见 |
| **Visible Outside Mask** | 只在遮罩**外部**可见，被遮罩覆盖的部分被隐藏 |

### 4.7 Sprite Sort Point（精灵排序点）

- 计算"摄像机与精灵之间距离"时，用精灵的哪个点：**`Center`（精灵中心，默认）** 或 **`Pivot`（轴心点）**。
- 轴心点在哪设？→ 在 **Sprite Editor** 里编辑 Pivot 位置。
- 一般用 **Center** 就够了。
- ⚠️ **官方有、课程未提的限制**：**这个参数只在 Draw Mode = `Simple` 时才可用**（切到 Sliced / Tiled 时该属性不可见）。

### 4.8 Additional Settings（高级设置）——全是"谁盖住谁"

这是本课另一个重点，结论：**2D 对象既能用 Z 轴控制前后层级，也能用排序层/序号控制。**

| 手段 | 怎么用 | 为什么在 2D 里可行 |
|---|---|---|
| **Transform 的 Z 轴** | 改 Z 值调整前后关系 | 2D 项目摄像机默认是**正交（Orthographic）**投影，**Z 怎么变物体大小都不变**，所以可以安全地拿 Z 表达层级 |
| **Order In Layer（序号）** | 都在 `Default` 层时，把某图序号改成 `1` → 即使另外两张图的 Z 在它还靠前，也会被它**压住** | 官方逐字：**序号小的先渲染，序号大的覆盖在上面的**（Lower numbered Sprites are rendered first, higher numbered Sprites overlapping） |
| **Sorting Layer（排序层）** | `Add Sorting Layer...` 新建层（如 `new Sorting Layer`），把精灵设到该层 | **新建的层默认位于列表最上方 = 层级最高**，设成该层的对象**无论 Z 轴前后都始终显示在前面** |

> 官方还补了一句底层规则：正交模式下，Unity 按**沿摄像机视线方向、到摄像机的距离顺序**来渲染 Sprite。

---

## 5. 代码设置（本课开始写代码）

### 5.1 动态创建对象 + 挂组件

```csharp
// 等价于"新建空物体 + Add Component > Sprite Renderer"
GameObject obj = new GameObject();
SpriteRenderer sr = obj.AddComponent<SpriteRenderer>();
```

### 5.2 动态加载图片：必须先建 Resources 文件夹

- 在 Project 里建名为 **`Resources`** 的文件夹（**名字一定不能拼错**，Unity 靠这个目录名识别可动态加载资源），把要加载的图放进去。

### 5.3 加载单张 Sprite

```csharp
// 路径相对于 Resources，且不写扩展名
sr.sprite = Resources.Load<Sprite>("day1");
```

课堂验证：把脚本挂到 **Main Camera** 上运行 → 动态建对象、挂组件、贴图集全部成功。

### 5.4 加载图集（Multiple）里的子图 —— 本课重点兼痛点

```csharp
// ❌ 不行：图集里的子图不能按"子图名"这样加载
// sr.sprite = Resources.Load<Sprite>("子图名");   // 取不到

// ✅ 只能整包加载：返回该图集下所有子图组成的数组
Sprite[] sprs = Resources.LoadAll<Sprite>("图集名");   // 同样不写扩展名
sr.sprite = sprs[10];                                  // 取第 11 张（索引 10）
```

**必须记住的三件事：**

1. 图集（`Multiple`）导入后，`Resources.Load<Sprite>("名字")` **拿不到**里面的子图，只能 `Resources.LoadAll<Sprite>("图集名")` 拿到数组。
2. **数组索引顺序 = Project 面板里子图从上到下的排列顺序**。要确认某张对应哪个索引，只能打印：`print(sprs[10].name);`
3. 想要子图名字，只能**遍历数组**逐个取 `.name`。`Sprite` 类（F12 跳进去看）还有其他属性，一般不需要动。

> 后续课程会讲**自制图集（SpriteAtlas）**，那时加载会方便很多；本课这种"导入时切成 Multiple"的图集只能用 `LoadAll` 这条路。

### 5.5 其他可代码控制的参数

```csharp
sr.color = Color.red;   // 着色（受伤闪烁就是这么做的）
sr.flipX = true;        // 水平翻转（转向）
sr.flipY = true;        // 垂直翻转
// drawMode：对应 Inspector 的 Draw Mode（Simple / Sliced / Tiled）
// size：仅 Sliced / Tiled 下有，对应组件的 Size（不要用 transform.scale 去缩九宫格）
```

老师的判断：**最重要的是 `sprite`（换图）——掌握它，其余都很简单。**

---

## 6. 背诵版小结（合上笔记能答出来）

1. 创建 2D 对象三种方式，其中只有**拖图入场景**会自动关联 Sprite，右键 `2D Object > Sprite` 建出来的 **Sprite 槽是空的**。
2. `Color` 是**叠加/顶点色**，默认白色；改 **Alpha** 可以控制**透明度**；典型用法**受伤闪烁**。
3. `Flip X/Y` 做**转向**，且**不影响 Transform 位置**；等价做法是 `Scale.X` 在 ±1 之间切。
4. `Draw Mode` 三选项：`Simple`（整体缩放，默认）、`Sliced`（**十字区缩放、四角不变**）、`Tiled`（**中间平铺不缩放**）。
5. 用 `Sliced` / `Tiled` 的**两个硬前提**：**`Mesh Type = Full Rect`** ＋ 改 **`Size`** 而不是 `Scale`；切片效果还取决于 Sprite Editor 里**九宫格四条边**（= 十字区域）。
6. `Tile Mode`：**`Continuous`（默认，均匀平铺）** / **`Adaptive`（先拉伸到 `Stretch Value` 才平铺，滑块 0~1，1 = 原尺寸 2 倍）**。
7. `Mask Interaction`：`None`（默认）/ `Visible Inside Mask` / `Visible Outside Mask`。
8. `Sprite Sort Point`：`Center`（默认）/ `Pivot`；**只在 Draw Mode = Simple 时可用**。
9. 材质：默认 **`Sprites-Default` 不受光照**；换 **`Default-Diffuse`** 才受光照。
10. 层级三种控制：**Z 轴**（正交摄像机下大小不变所以可当层级用）、**Order In Layer**（**大的覆盖小的**）、**Sorting Layer**（**新层默认最高，跨 Z 轴压住一切**）。
11. 代码：`new GameObject()` + `AddComponent<SpriteRenderer>()`；图必须在 **`Resources`** 里；单图 `Resources.Load<Sprite>("名字")`；**图集子图只能 `Resources.LoadAll<Sprite>("图集名")` 按索引取，索引顺序 = Project 面板从上到下**。

---

## 7. 课后练习（老师布置）

| # | 题目 | 考点 |
|---|---|---|
| 1 | 写一个**工具类**，简化 Multiple 图集的资源加载 | `Resources.LoadAll<Sprite>` 封装 + 按名字查索引 |
| 2 | 用角色序列帧资源，实现 **WASD 控制上下左右移动** | 动态换 `sr.sprite` + `flipX` 转向 + Transform 移动 |

---

## 8. 内容正确性核查

> **核查方法（规则）**：先以 **Unity 2022.3 官方手册（英文版）** 逐项核对；**一致即停止**，不回查旧版；确有差异才回查 2019.4 并说明版本差异。本课全部条目在 2022.3 下核对通过 → **未回查 2019.4**。
> 检索日期：**2026-12-24**　｜　老师工程版本：**2019.4.18f1c1**

| # | 待验证说法（课程/AI 总结原话） | 结论 | 权威依据（2022.3） | 需修正 / 补充 |
|---|---|---|---|---|
| 1 | SpriteRenderer 是渲染 Sprite 并控制其显示的组件 | ✅ 正确 | [class-SpriteRenderer](https://docs.unity3d.com/2022.3/Documentation/Manual/class-SpriteRenderer.html)："renders the Sprite and controls how it visually appears in a Scene" | 官方补一句 `for both 2D and 3D projects` |
| 2 | "2D 游戏**除 UI 外**都通过 SpriteRenderer 显示" | ✅ 成立（教学简化） | 同上；UI 走 `Image` 组件 | 官方口径是"2D 与 3D 项目均可用"，非"仅 2D" |
| 3 | 直接把 Sprite 图拖进场景会自动创建带 SpriteRenderer 的对象 | ✅ 正确 | 同上（创建章节） | 前提是该图 `Texture Type = Sprite` |
| 4 | 右键 `2D Object > Sprite` 创建，Sprite 槽为空 | ✅ 正确 | 同上："Unity automatically creates a GameObject with the Sprite Renderer component attached." | 官方未强调"槽为空"，属界面实际行为，与课堂一致 |
| 5 | 空物体手动 `Add Component > Sprite Renderer` 也可 | ✅ 正确 | 同上：`Component > Rendering > Sprite Renderer` | — |
| 6 | Sprite 槽可点**小圆圈**切换 / 拖入 | ✅ 正确 | "Click the small dot to the right to open the object picker window" | — |
| 7 | Color 是"在原图上叠加颜色" | ✅ 正确 | "Define the **vertex color** of the Sprite, which **tints or recolors** the Sprite's image" | 补充：改 **Alpha 通道**可改透明度（课程未提） |
| 8 | Color 默认颜色 | ⚠️ 文稿口述"黑色"为转写噪声 | 顶点色叠加语义 + 默认白色 | **AI 总结"默认白色"正确，采用白色** |
| 9 | Flip X / Y 用于 2D 转向 | ✅ 正确 | "Flips the Sprite texture along the checked axis" | 补充：**不翻转 GameObject 的 Transform position** |
| 10 | 用 `Scale.X = ±1` 也能转向 | ✅ 正确 | 标准 Unity 用法 | 注意会连带翻转物体自身坐标系 |
| 11 | Draw Mode = "尺寸变化时的缩放方式" | ✅ 正确（逐字） | "Define how the Sprite **scales when its dimensions change**" | — |
| 12 | Simple = 整体一起缩放，且为默认 | ✅ 正确 | "The entire image scales when its dimensions change. **This is the default option.**" | — |
| 13 | Sliced = 九宫格，十字区缩放、四角不变 | ✅ 正确 | "Select this mode if the Sprite is **9-sliced**"＋九宫格机制 | 四角不变是 9-slice 定义行为 |
| 14 | Sliced / Tiled **必须把 Mesh Type 设为 Full Rect** | ✅ 正确（实证＋定义） | ①课堂切模式时 **Inspector 警告**、改 Full Rect 后消失（界面实证）②第 5 课已核：`Full Rect` = 渲染到四边形（两三角面），`Tight` = 自动生成贴合轮廓的网格、会裁掉边缘像素 | **class-SpriteRenderer 页本身未逐字写明该前提**，结论依据为界面警告＋Mesh Type 定义 |
| 15 | 切片/平铺要改 **Size**，不要改 Scale | ✅ 正确 | "Enter the Sprite's new Width and Height to scale the 9-sliced Sprite correctly" | 官方补充：也可用 **Rect Transform Tool** 缩放并正确应用九宫格属性 |
| 16 | 48×32 小图铺成大图，省内存、效果无损失 | ✅ 正确（工程实践） | 9-slice 机制本身（官方）；内存收益为通用图形学常识 | 属实践判断，非手册逐字结论 |
| 17 | 九宫格四条边 = 决定十字区域 | ✅ 正确 | Sprite Editor 9-Slice 机制（第 10 课已核） | 边线应避开点状纹理，属经验建议 |
| 18 | Tiled = 中间平铺而非缩放 | ✅ 正确（逐字） | "causes the **middle of the 9-Sliced Sprite to tile instead of scale**" | — |
| 19 | Tile Mode 两项：均匀平铺 / 达到临界值才平铺 | ✅ 正确 | **Continuous**："midsection **tiles evenly**...**This is the default Tile Mode.**"；**Adaptive**："**stretches**...similar to Simple mode. When the scale...**meets the Stretch Value**, the midsection begins to tile" | 老师只描述行为，**名称与"默认"来自 AI 总结/官方** |
| 20 | Stretch Value 的取值范围 | ➕ 补充（课程未给数值） | "set the value **between 0 and 1**. The maximum value is 1, which represents **double the original Sprite's scale**" | 笔记中已按官方数值补齐 |
| 21 | Mask Interaction 三个选项及含义 | ✅ 正确 | None（**default**）/ Visible Inside Mask / Visible Outside Mask，逐字对应 | 老师说明"遮罩课回讲"，官方定义可直接背 |
| 22 | Sprite Sort Point 可选 Center / Pivot，默认 Center | ✅ 正确 | "Choose between the Sprite's **Center** or its **Pivot Point**...By default...set to its **Center**" | Pivot 位置在 Sprite Editor 设（官方确认） |
| 23 | Sprite Sort Point 的可见条件 | ⚠️ **课程未提** | "**This property is only available when the Sprite Renderer's Draw Mode is set to Simple.**" | **需补充**：仅 `Simple` 模式下可用 |
| 24 | 2D 摄像机是"正焦"，Z 变化不影响大小 | ✅ 正确 | "the Main Camera is set to **Orthographic Projection mode** by default...renders Sprites **in the order of their distance to the camera**" | 术语规范为**正交（Orthographic）**，"正焦"为口述噪声 |
| 25 | 材质默认不受光照，换 Default-Diffuse 受光照 | ✅ 正确 | "The default Material...is **Sprites - Default**. **Scene lighting does not affect this default Sprite.**...assign the Material **Default - Diffuse** instead" | — |
| 26 | Order In Layer：**序号大的覆盖小的** | ✅ 正确 | "**Lower numbered Sprites are rendered first**, with **higher numbered Sprites overlapping** those below" | — |
| 27 | 新建 Sorting Layer **默认位于最上层**，跨 Z 轴生效 | ✅ 正确 | Sorting Layer："controls its priority during rendering"＋列表可新建层 | "新层默认排在列表末尾＝渲染优先级更高"属界面行为，与课堂演示一致 |
| 28 | `new GameObject()` + `AddComponent<SpriteRenderer>()` | ✅ 正确 | 标准 Unity API | 文稿 `object等于new game object` 等为转写噪声 |
| 29 | 动态加载的图必须放 `Resources` 文件夹 | ✅ 正确 | Unity 目录约定（`Resources.Load` 系列） | 老师强调"名字一定别拼错"，正确 |
| 30 | 单图用 `Resources.Load<Sprite>("day1")`，不写扩展名 | ✅ 正确 | 标准 API 行为 | 路径相对 `Resources` 根 |
| 31 | 图集（Multiple）子图**不能**按名 Load，只能 `LoadAll<Sprite>` + 索引 | ✅ 正确 | `Resources.LoadAll` API 行为＋课堂实证 | 课程重点，AI 总结的代码示例与课堂一致 |
| 32 | 数组顺序 = Project 面板中子图从上到下顺序 | ✅ 正确（实测） | 课堂遍历 + `print(sprs[10].name)` 核对 | **官方 API 页未逐字承诺该顺序**，标注为"实测结论"，建议按名字遍历匹配更稳 |
| 33 | 可代码控制 `sr.color` / `flipX` / `flipY` / `drawMode` / `size` | ✅ 正确 | SpriteRenderer 属性与 Inspector 参数一一对应 | `size` 仅 Sliced / Tiled 有效 |
| 34 | 后面会讲"自制图集"，加载更方便 | ✅ 成立（预告） | 对应 Unity 的 **SpriteAtlas** 工作流 | 属课程预告，非事实断言 |
| 35 | 课后练习两道（工具类 / WASD 移动） | ✅ 课程作业 | 课堂原话 | 无需外部核查 |
| 36 | 版本一致性 | ✅ 一致 | 上述 32 项**全部在 2022.3 通过** | 按核实规则 3：**一致即停，未回查 2019.4**，故无版本差异需总结 |

### 转写噪声还原对照（仅本课）

| 文稿原文（噪声） | 还原为 |
|---|---|
| spright render r / spread render o / spider render o / spite rendering / surpise render al | **SpriteRenderer** |
| spread / spirit / sport | **Sprite** |
| jw mode / job model | **Draw Mode** |
| full Rick / freak / flink / full rate | **Full Rect** |
| 正焦摄像机 | **正交摄像机（Orthographic）** |
| surprise-default / surpries default | **Sprites-Default** |
| defauts / default diffuse | **Default-Diffuse** |
| spread的short point | **Sprite Sort Point** |
| 金陵遮罩 / 浙照 / 遮照 | **仅遮罩 / 遮罩（Mask）** |
| resources DR load or / resources点load | **Resources.LoadAll\<Sprite\>() / Resources.Load\<Sprite\>()** |
| forces文件夹 | **Resources 文件夹** |
| 便利 | **遍历** |
| skill | **Scale** |
| ADD component / SR的spite | **AddComponent\<SpriteRenderer\>() / sr.sprite** |

**核查总评**：课程与 AI 总结对 SpriteRenderer 的讲解**整体准确可用**，与 2022.3 官方手册无冲突。需要落实的只有两处：① 补上官方限定 **Sprite Sort Point 仅 Draw Mode = Simple 可用**；② `Sliced/Tiled` 需要 `Mesh Type = Full Rect` 这条，官方 SpriteRenderer 页并未逐字写明，笔记里已把依据改为"课堂界面警告 ＋ Mesh Type 定义"，复习时按这个证据链理解。
