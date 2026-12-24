> 课程：《Sprite Creator · 精灵创造者》 · 主讲：唐老师（Unity 核心 · 2D Sprite 系列）
> 用途：复习提纲 | 定位：**用 Unity 自带的现成多边形 Sprite 当占位资源，先写逻辑、后换美术图** | 核查基准：**Unity 2022.3**
> 承接：[[10-SpriteEditor单图编辑]]（Polygon 模式与渲染区域）→ [[13-SpriteRenderer精灵渲染器]]（替换占位图就是改 `SpriteRenderer.sprite`）→ 本课
> ⚠️ **本课是版本差异最大的一课**：老师工程为 2019.4，2022.3 的创建入口、预设形状、资源规格全变了，**实操必须按第五节的 2022.3 口径记**。

---

## 一、本课速览

```
Sprite Creator（精灵创造者）
├── 知识点一：是什么   → Unity 自带的现成 2D 多边形占位资源（类比 3D 的 Cube / Sphere）
│                       核心价值是「美术与程序并行开发」：不等美术，先拿占位图写逻辑
└── 知识点二：怎么用   → Project 窗口右键 Create → Sprites → 选形状 → 拖进场景
    ├── 课堂演示（2019.4）：Square / Triangle / Diamond / Hexagon / Circle / Polygon
    ├── 底层原理：4×4 白色点图 + Sprite Mode = Polygon + Sides 边数 → 决定渲染区域
    └── 替换：选中场景对象 → 改 SpriteRenderer 的 Sprite 槽为正式美术资源
```

> 一句话记忆：**Sprite Creator 不是让你精雕细琢画图的，是让你"不画图也能先把游戏逻辑写完"的占位工具；正式资源一到，改一次 Sprite 槽就完事。**
> 商业流程口诀：**需求同步下发 → 程序拿占位图写逻辑 ‖ 美术做正式图 → 图到替换资源。**

---

## 二、知识点一：概念与并行开发意义

| 项目 | 内容 |
| :-- | :-- |
| 名字 | **Sprite Creator** = 精灵创造者（文稿里的 `surprise crater / spread quitter` 均为语音转写噪声） |
| 官方定位 | 创建**临时占位符（temporary placeholder）2D 精灵图形**，开发期使用，之后替换成想要的正式图 |
| 类比 | 3D 开发里 Unity 自带的 Cube / Sphere / Capsule；2D 里对应的就是这些白色多边形 Sprite |
| 本质区别 | **占位 Sprite 是资源文件（asset），不是 3D 图元（GameObject）**：先创建资源，再拖进场景使用 |
| 用途 | 做 Demo、学习、原型验证；等美术出资源期间不阻塞程序开发 |

**老师强调的潜在知识点（商业开发流程）**

```
策划提需求 ──┬──→ 美术：制作正式图（耗时）
             └──→ 程序：用 Sprite Creator 生成占位图 → 立刻写游戏逻辑
                        ↓ 美术资源就绪
                   替换 SpriteRenderer 上的 Sprite → 逻辑零改动，直接跑通
```

> 关键前提（老师原话重申）：**绝不等美术把资源做好再开始做游戏**，一定"先写逻辑、后换资源"，否则效率低、周期长。

---

## 三、知识点二：课堂演示（2019.4 老师工程口径）

### 3.1 创建入口与操作步骤

1. 在 **Project 窗口**右键 → `Create` → `Sprites`（文稿说的"复数精灵图片"）→ 选一个形状；
2. 生成一张**白色形状资源**出现在当前打开的文件夹里，默认以形状命名，创建时可改名为中文/英文名（不改也行）；
3. 把该资源**拖到 Scene 视图或 Hierarchy** → 场景里出现对应形状的 2D 对象（自动带 SpriteRenderer）；
4. 正式资源到位后：选中场景对象 → 在 Inspector 的 **SpriteRenderer → Sprite** 槽里换成正式图（点小圆圈打开 Sprite Selector 选，或直接拖入）。

### 3.2 形状与边数对照（课堂逐一验证）

| 菜单项 | 场景效果 | Sprite Mode | Sides（边数） | 课堂用途举例 |
| :-- | :-- | :--: | :--: | :-- |
| **Square** | 正方形 / 方形 | Polygon | **4** | 占位人物、角色 |
| **Triangle** | 三角形 | Polygon | **3** | 箭头、提示三角 |
| **Diamond** | 菱形（diamond 本义"钻石"） | Polygon | **4** | 菱形道具、宝石 |
| **Hexagon** | 六边形 | Polygon | **6** | 格子、蜂窝 |
| **Circle** | 圆形 | Polygon | **128**（课堂读数，边数最多的预设） | 占位子弹、圆形物件 |
| **Polygon** | 自定义多边形 | Polygon | 创建时弹出窗口可自定（课堂改成 8 边、12 边） | 任意边数形状 |

### 3.3 底层原理（老师结合第 10 课 Polygon 模式的讲解）

```
生成一张极小的 4×4 白色 PNG 点图（几乎就是一个点）
        ↓ 把 Texture/Sprite Mode 设为 Polygon（多边形模式）
在 Sprite Editor 里设 Sides 边数 → Change 更新多边形
        ↓
多边形的边界就是渲染区域：只渲染多边形内部，外部透明不渲染
        ↓
虽然源图本质是一张小正方形图，场景里却呈现为三角形 / 六边形 / 圆
```

> 与第 10 课联动：Custom Outline / Polygon 模式的共同目的都是**让渲染区域贴合形状、减少无效透明区**；Sprite Creator 只是把"设边数"这一步自动化了。

### 3.4 应用场景（老师补充）

| 场景 | 做法 |
| :-- | :-- |
| 占位资源 | 方形当角色、圆形当子弹、六边形当地块，先把移动/碰撞/发射逻辑写完 |
| 遮罩（Mask） | 后续遮罩课可用这些多边形生成遮罩效果 |
| 直接当正式资源 | 简单圆形改个 Color 就能直接用（如纯色圆 UI 元素） |

---

## 四、版本差异速记：2022.3 该怎么做 ★

> **老师课堂是 2019.4.18f1c1；你用的是 2022.3，下面这套才是你打开 Unity 会看到的样子。**

| 对比项 | 2019.4（课程演示） | **2022.3（实际使用，以此为准）** |
| :-- | :-- | :-- |
| 前置条件 | 2D 工程自带 | **必须安装 2D Sprite 包**（选 2D 项目模板会自动装；3D 工程需 Package Manager 手动装） |
| 资源菜单路径 | `Assets > Create > Sprites` | **`Assets > Create > 2D > Sprite`** |
| 场景对象菜单 | — | **`GameObject > 2D Object > Sprites`**（直接建带组件的 2D 图元对象） |
| 预设形状 | Square / Triangle / Diamond / Hexagon / Circle / Polygon | **Square / Circle / Capsule / Isometric Diamond / Hexagon Flat-Top / Hexagon Point-Top / 9-Sliced**（共 7 种，无 Triangle、Diamond、任意边 Polygon 预项） |
| 默认尺寸 | 4×4 白色 PNG 点图（旧 Sprite Creator） | **256×256 像素，PPU = 256 → 场景中 1×1 Unity 单位**；Capsule 为 256×512（1×2 单位），Isometric Diamond 为 256×128（1×0.5 单位） |
| 自定义任意边数 | 选 `Polygon` → Sprite Editor 设 `Sides` | 预设列表里没有任意 Polygon；仍可**另建图并把 `Sprite Mode` 设为 `Polygon`**，在 Sprite Editor 用 **`Change Shape` → `Sides` 填数 → `Change`** 改边数 |
| 碰撞搭配 | 占位图需自行加碰撞 | 官方按形状给了建议：Square→Box Collider 2D、Circle→Circle Collider 2D、Triangle→Polygon Collider 2D、Capsule→Capsule Collider 2D |

> 2022.3 的 Sprite Creator 手册 Details 里仍残留 "4x4 white PNG outline textures" 与 "perfect primitive polygons" 的旧描述，但**形状列表与菜单路径已是最新的 2D 图元体系**；复习与实操按 `2DPrimitiveObjects` 页的具体规格为准。

---

## 五、背诵版小结（合上笔记能答出来）

1. **Sprite Creator = 2D 占位资源生成器**，官方定位是"临时占位符 Sprite，开发期用、之后替换"，类比 3D 里的 Cube / Sphere。
2. **本质是资源（asset）不是 GameObject**：先创建 Sprite 资源，再拖进场景；替换时改 `SpriteRenderer.sprite`。
3. **并行开发是它真正的价值**：需求同步给美术和程序，程序用占位图先写逻辑，美术出图后替换资源、逻辑不动；**绝不等美术**。
4. 课堂（2019.4）入口：`Project 右键 > Create > Sprites`；形状 Square(4) / Triangle(3) / Diamond(4) / Hexagon(6) / Circle(128) / Polygon(自定义)。
5. 课堂底层原理：极小的 **4×4 白色 PNG 点图** + **`Sprite Mode = Polygon`** + **`Sides` 边数**决定多边形渲染区域。
6. 用途：占位写逻辑（人物用方、子弹用圆）、生成遮罩、简单图形改色后直接当正式资源。
7. **2022.3 必改记**：需 **2D Sprite 包**；路径 `Assets > Create > 2D > Sprite`（或 `GameObject > 2D Object > Sprites`）；形状为 Square / Circle / Capsule / Isometric Diamond / Hexagon Flat-Top / Hexagon Point-Top / 9-Sliced；默认 **256×256、PPU 256＝1 Unity 单位**；想自定义边数用 `Sprite Mode = Polygon` + `Change Shape` / `Sides` / `Change`。

---

## 六、内容正确性核查（权威资料验证）

> **核查基准：Unity 2022.3 英文手册（规则3：先核 2022.3，无误即停；发现差异才针对差异回查 2019.4 并总结版本差异）。**
> 本课在 2022.3 发现**实质版本差异**（入口、形状列表、资源规格），故按要求回查 2019.4 定位差异来源。结论分：**正确** / **正确（教学简化）** / **需修正或补充** / **未核实（实测读数）**。

| 序号 | 课程 / AI 总结中的说法 | 核查结论 | 依据与说明 |
| :--: | :-- | :--: | :-- |
| 1 | Sprite Creator 是"精灵创造者"，用于生成现成多边形占位 Sprite | 正确 | 2022.3 `SpriteCreator`：create **temporary placeholder sprite (2D) graphics**… then **replace** them with the graphics you want to use |
| 2 | 类比 3D 自带几何体，作为 2D 游戏替代资源、Demo/学习必备 | 正确（教学类比） | 2019.4 `SpriteCreator` 的 NOTE 逐字："Placeholder sprites are **not like 3D primitives**: A sprite is an asset…"（2022.3 页删掉了这句 NOTE，但"占位后替换"的定位两版一致） |
| 3 | 商业流程：美术与程序并行，先写逻辑后换资源，不等美术 | 正确（工程流程，官方未逐字写协作流程） | 与官方"开发期用占位图、之后替换"的设计目的一致；属课程延伸的实践经验，方向无误 |
| 4 | 入口：Project 窗口右键 `Create > Sprites`（2019.4） | **2019.4 正确，2022.3 需修正** | 2019.4：`Assets>Create>Sprites`；**2022.3：`Assets > Create > 2D > Sprite`**；另 `GameObject > 2D Object > Sprites` 可直接建 2D 图元对象 |
| 5 | 创建时需要 **2D Sprite 包**（3D 工程需手动装） | **补充（课程未提，2022.3 必需）** | 2022.3 `SpriteCreator` Prerequisites："You **must have the 2D Sprite package** to have the different Sprite options in the Assets menu… automatically installed if you select the **2D** project template"；与第 10 课"3D 工程装 2D Sprite 包"一致 |
| 6 | 预设形状：Square / Triangle / Diamond / Hexagon / Circle / Polygon | **2019.4 基本正确，2022.3 需重记** | 2019.4 手册正文列 `(square, triangle, diamond, hexagon, or polygon)`（界面截图另有 Circle）；**2022.3 改为 7 种**：square, circle, capsule, isometric diamond, hexagon flat-top, hexagon pointed-top, 9-sliced（无 Triangle / Diamond / 任意边 Polygon 预项） |
| 7 | 生成的是 4×4 白色小图（点图） | **仅 2019.4 成立，2022.3 需修正** | 两版 `SpriteCreator` 的 Details 都还写着 "makes **4x4 white PNG outline textures**"，但 2022.3 `2DPrimitiveObjects` 明确给出新规格：**默认 256×256、PPU 256（场景中 1 单位）**，Capsule 256×512、Isometric Diamond 256×128 → 2022.3 按 256 规格记 |
| 8 | 占位 Sprite 是"算法生成的完美基础多边形" | 正确 | 两版 Details："The placeholder sprites are **perfect primitive polygons (e.g. triangle, hexagon, n-sided polygon), generated by algorithm**"（2022.3 该句为旧文残留，但机制描述本身无误） |
| 9 | 生成后可拖拽到 Scene View / Hierarchy 使用，默认以形状命名、可改名 | 正确 | 2022.3 `SpriteCreator`："appears as a **white shape** in the asset folder… name defaults to its shape name… option to **rename**… drag and drop into the **Scene View or Hierarchy**" |
| 10 | 替换方式：选中场景对象 → 改 SpriteRenderer 的 Sprite 槽（可点小圆圈开 Sprite Selector） | 正确 | 2022.3 `SpriteCreator`："edit via the **Sprite Renderer Component** in the Inspector" → "Edit the **Sprite** field… click on the small circle… to bring up the **Sprite Selector**"；与 [[13-SpriteRenderer精灵渲染器]] 一致 |
| 11 | 生成的图 `Sprite Mode = Polygon`，边数 4 / 3 / 4 / 6 / 128 | **部分正确 + 边数未核实** | `Sprite Mode = Polygon` 确有官方定义："clip the sprite texture according to the mesh defined in the Sprite Editor's **Sprite Custom Outline**"（2022.3 `texture-type-sprite`）；但 **4 / 3 / 4 / 6 / 128 这组边数官方手册未逐字记载**，是课堂在 Sprite Editor 里读到的实测值（圆形 128 边尤属实测读数，复习时标"课堂实测"） |
| 12 | 自定义多边形：选 `Polygon` 后可在 Sprite Editor 设边数（如 8 / 12 边） | 机制正确（**2022.3 入口需调整**） | 2022.3 `sprite-polygon-resizing`："Enter the number of sides you want the polygon to have in the **Sides** field and click **Change**"；默认面板按钮为 **`Change Shape`**，且**仅当 Sprite Mode = Polygon 时可用**。2022.3 预设里没有 `Polygon` 项，需自己建图设 Polygon 模式 |
| 13 | 多边形边界改变渲染区域，只渲染多边形内部 | 正确（原理自洽） | 与 `Sprite Mode = Polygon`（按 Custom Outline 定义的网格裁剪纹理）及第 10 课 Custom Outline"Unity only renders the areas enclosed within the Mesh outlines"一致；官方未在 Sprite Creator 页逐字复述该句 |
| 14 | 方形象人、圆形当子弹、用于遮罩、改色后可直接当正式资源 | 正确（教学用例） | 官方 2022.3 `2DPrimitiveObjects` 亦给出同类占位建议：Square 作 obstacles/platforms、Circle 作 obstacles/props、Capsule 作角色替身，并可按形状加 `Box/Circle/Capsule/Polygon Collider 2D`；遮罩与改色用法属课程延伸，与 SpriteRenderer 的 Color / Mask Interaction 功能自洽 |
| 15 | AI 总结把入口写成 "Project 窗口右键 → Create → Sprite（复数形式，实指 Sprite 资源）" | 需修正 | **2019.4 实际是 `Create > Sprites`（复数菜单）**；2022.3 是 `Create > 2D > Sprite`（单数），AI 总结把两版混成一团，按本节第五、六节对照记 |
| 16 | 语音转写噪声 | 需修正（转写） | `surprise crater / spread quitter / spread creator / spreads 4`→**Sprite Creator**；`surprise editor / spread的editor`→**Sprite Editor**；`spread mode`→**Sprite Mode**；`surprise render al`→**SpriteRenderer**；`二力资源`→**2D 资源**；`加鞭 / 加了鞭`→**加边**；`造出`→**创建出**。AI 总结已更正核心术语 |
| 17 | 版本差异结论 | **有实质差异，已回查 2019.4** | 按规则3先核 2022.3 → 发现创建入口、预设形状、资源规格三处与课程不符 → 针对差异回查 2019.4 → 确认**课程口径属 2019.4**，2022.3 已改为依赖 2D Sprite 包的 2D 图元体系；详见第四节对照表 |

**核查小结**：课程与 AI 总结的**核心思想（占位资源 + 并行开发 + 替换 Sprite）完全正确**，但**操作细节是 2019.4 的老界面**，与用户使用的 2022.3 差异显著，是本系列迄今版本差异最大的一课。复习时务必分清三层：

1. **不过期的**：占位定位、并行开发流程、拖入场景、改 `SpriteRenderer.sprite` 替换、`Sprite Mode = Polygon` + `Sides`/`Change` 改边数的机制；
2. **必须按 2022.3 重记的**：先装 **2D Sprite 包**；路径 `Assets > Create > 2D > Sprite` 或 `GameObject > 2D Object > Sprites`；7 种新形状（Square / Circle / Capsule / Isometric Diamond / Hexagon Flat-Top / Hexagon Point-Top / 9-Sliced）；默认 **256×256、PPU 256 = 1 单位**（不再是 4×4 点图）；没有 Triangle / Diamond / 任意边 Polygon 的现成预项；
3. **只作课堂实测、官方未逐字记载的**：旧版各形状边数 **4 / 3 / 4 / 6 / 128**（尤其圆形 128 边），别当官方规格背。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 官方手册英文版）
> - Sprite Creator 2022.3（定位、2D Sprite 包前置、创建路径与新形状列表、4×4 旧文）：https://docs.unity3d.com/2022.3/Documentation/Manual/SpriteCreator.html
> - Sprite Creator 2019.4（旧路径、旧形状列表、4×4 白色 PNG、非 3D 图元 NOTE）：https://docs.unity3d.com/2019.4/Documentation/Manual/SpriteCreator.html
> - Types of 2D primitive GameObjects 2022.3（7 种图元、256×256/PPU 256/1 单位、Capsule 与 Isometric Diamond 尺寸、对应 Collider 2D 建议）：https://docs.unity3d.com/2022.3/Documentation/Manual/2DPrimitiveObjects.html
> - Resize polygons 2022.3（Sides 字段 + Change 改边数、Border 与 Pivot）：https://docs.unity3d.com/2022.3/Documentation/Manual/sprite-polygon-resizing.html
> - Sprite Type 导入设置 2022.3（Sprite Mode = Polygon 定义）：https://docs.unity3d.com/2022.3/Documentation/Manual/texture-type-sprite.html
> - Use the Sprite Editor 2022.3（Custom Outline 仅渲染轮廓内区域，第 10 课已核）：https://docs.unity3d.com/2022.3/Documentation/Manual/sprite-editor-use.html

---

**相关笔记**：[[10-SpriteEditor单图编辑]]（Polygon 模式 / 渲染区域）· [[13-SpriteRenderer精灵渲染器]]（Sprite 槽替换占位图）· [[学习笔记规则]]
