> 课程：《Sprite Atlas · 精灵图集》· 主讲：唐老师（Unity 核心 · 2D Sprite 系列）
> 用途：复习提纲 | 定位：**把一堆零散小图拼成一张大图 → 合并 DrawCall、提性能**；并掌握"用代码从图集里取单张 Sprite" | 核查基准：**Unity 2022.3**
> 承接：[[11-SpriteEditor多图编辑]]（外部整图切成小图，"使用图集"）↔ 本课（零散小图合成大图，"打图集"，方向相反）· [[13-SpriteRenderer精灵渲染器]]（SpriteRenderer.sprite / DrawCall）· [[15-SpriteCreator精灵创造者]]
> ⚠️ **本课版本差异很大**：2019.4 的 Sprite Packer 模式名与默认值、Padding Power、图集创建入口、编辑模式用哪张贴图，在 2022.3 全部改了（默认 V2）——实操按第七节 2022.3 口径记。

---

## 一、本课速览

```
Sprite Atlas（精灵图集）
├── ① 为什么打图集 → 减少 DrawCall，提高性能（2D 游戏 & UI 开发高频）
├── ② 打开自带打图集功能 → Project Settings > Editor > Sprite Packer（Sprite Atlas）> Mode
│     先分清：使用图集（整图→Multiple→切小图） ≠ 打图集（零散小图→合成大图）
├── ③ 图集面板参数与打包
│   ├── 建资源（建议放 Resources）→ Type：Master（默认）/ Variant
│   ├── Master：Include in Build + Packing（Allow Rotation / Tight Packing / Padding）
│   │           + Texture（Read/Write、Mip Maps、sRGB、Filter Mode、平台压缩/最大尺寸）
│   ├── Variant：Master Atlas + Scale（0.1–1）
│   ├── Objects for Packing：+ 号 / 拖单图 / 拖文件夹 → Pack Preview
│   └── 打包后直接拖图进场景用，Unity 自动从图集取贴图
├── ④ 代码控制 → using UnityEngine.U2D; Resources.Load<SpriteAtlas>(名).GetSprite(小图名)
└── ⑤ 观察 DrawCall → Game 窗口 Stats → Batches（同图集 3 张：3 → 1）
```

> 一句话记忆：**打图集 = 小图合大图，同图集同材质合成一次 DrawCall；面板只记 Master 三件套（Allow Rotation / Tight Packing / Padding），代码只记 `UnityEngine.U2D` 里的 `SpriteAtlas.GetSprite`。**

---

## 二、知识点一：为什么要打图集

| 项目 | 内容 |
| :-- | :-- |
| 目的 | **减少 DrawCall，提高性能** |
| 场景 | 2D 游戏开发、UI 开发中频繁使用 |
| 不打的后果 | DrawCall 多 → 渲染开销大 → 游戏可能卡顿 |
| 前置知识 | DrawCall 概念在 NGUI 课程里详讲（免费课）；建议先了解 DrawCall 再学本课 |
| 官方定义 | Sprite Atlas = 把若干小纹理合并成一张组合纹理的资源；*"Unity can call this single texture to issue a **single draw call** instead of multiple draw calls."* |
| 本质 | 多张散图 = 多张纹理 = 多次 DrawCall；合成一张图集 = 共用一张纹理 → 可合并成一次批次 |

---

## 三、知识点二：先分清两种流程 + 打开自带打图集功能

### 3.1 使用图集（拆） ≠ 打图集（合）

| 对比 | 使用图集（拆） | 打图集 / 制作图集（合）· 本课 |
| :-- | :-- | :-- |
| 素材 | 外部**已经拼好**的一张整图 | 项目里**大量零散小图** |
| 操作 | 导入设 `Sprite Mode = Multiple` → Sprite Editor 切成小图 | 用 Sprite Atlas 把零散小图合成一张大图 |
| 方向 | 大 → 小 | 小 → 大 |
| 备注 | [[11-SpriteEditor多图编辑]] 的内容 | 两种做法**工作原理完全不一样** |

### 3.2 开启：Edit > Project Settings > Editor → Sprite Packer > Mode

| 项目 | 说明 |
| :-- | :-- |
| 位置 | `Edit > Project Settings > Editor` → 找到 **Sprite Packer**（部分 2022.3 文档页写作 **Sprite Atlas**）→ **Mode** |
| 默认状态 | **非 2D 模板项目默认 `Disabled`**（要手开）；**2D 模板项目默认开启** |
| 课堂建议 | 保持开启即可：课堂 2019.4 直接选最后一个 `Always Enabled` |

**2019.4 课堂看到的模式（旧口径）**

| 模式 | 含义 |
| :-- | :-- |
| Disabled | 不打包图集 |
| Enabled For Builds (Legacy Sprite Packer) | 传统打包器：**仅构建时**打包，编辑模式不打包 |
| Always Enabled (Legacy Sprite Packer) | 传统打包器：构建时 + **编辑模式运行前**都会打包 |
| Enabled For Builds | 打包器模式：仅构建时打包，编辑模式运行不打包 |
| **Always Enabled** | 构建 + 编辑模式运行前都打包（**课堂推荐一直用它**） |

- **Padding Power**（只有带 `(Legacy Sprite Packer)` 的传统模式才多出这个参数）：选 `1/2/3` → 间隔 = `2¹ / 2² / 2³` = **2 / 4 / 8 像素**，控制精灵之间、精灵与图集边缘的距离。
- ⚠️ 2022.3 已没有这套旧名字与 Legacy 打包器，改为 V1 / V2 两种体系，默认 V2 → 见第七节。

---

## 四、知识点三：图集面板参数与打包操作

### 4.1 创建图集资源

1. **Project 窗口右键 → `Create` → `Sprite Atlas`**（2022.3 菜单为 `Assets > Create > 2D > Sprite Atlas`，需 2D Sprite 包）；
2. 命名如 `MyAtlas`，建议放在 **`Resources` 文件夹**下（后面 `Resources.Load` 按名加载要用）；
3. 新建的是**空图集**（里面还没有小图）；选中它，Inspector 显示参数；带平台/纹理设置的部分与图片导入设置同源。

### 4.2 Master（主图集）参数——本课核心

| 分组 | 参数 | 2022.3 取值 / 默认 | 作用与注意 |
| :-- | :-- | :-- | :-- |
| — | **Type** | `Master`（默认）/ `Variant` | 主图集；日常打图集都是 Master |
| — | **Include in Build** | 勾选（默认） | 当前构建是否包含此图集；一般保持勾选 |
| **Packing** | **Allow Rotation** | 勾选（默认） | 打包时允许**旋转小图**，提高图集密度、省空间（长条图转横放）；⚠️ **含 Canvas UI 贴图的图集必须取消勾选**，否则打包旋转会连带旋转 UI 元素在场景中的朝向 |
| **Packing** | **Tight Packing** | 勾选（默认） | 按 **Sprite 轮廓（mesh outline）** 而不是矩形外框来紧密排布，异形图可贴更紧，减小图集尺寸 |
| **Packing** | **Padding** | **4**（下拉 `2 / 4 / 8` 像素） | 图集内各小图之间的间隔像素；防止相邻小图边缘互相渗色 |
| **Texture** | **Read/Write** | 不勾（默认） | 允许脚本读写纹理像素；勾选会复制一份纹理 → **内存翻倍**；不用代码读像素就别勾 |
| **Texture** | **Generate Mip Maps** | 不勾（2D 建议不勾） | 生成多级渐远纹理（按距离换低分辨率）；2D 游戏一般不需要 |
| **Texture** | **sRGB** | 勾选 | 纹理按伽马空间存储；无特殊数据需求保持勾选 |
| **Texture** | **Filter Mode** | Bilinear 等 | 缩放时像素过渡方式（Point / Bilinear / Trilinear，见 [[7-纹理高级设置]]） |
| **Texture** | **Default / 平台覆盖** | — | 分辨率、压缩格式、**Max Texture Size** 等（见 [[9-纹理平台打包相关设置]]） |
| 打包 | **Objects for Packing** | 空列表 | 决定这个图集**打包哪些小图**（支持 Folder / Sprite Sheet(Texture) / Sprite） |

> 记忆：**前两项（Read/Write、Mip Maps）一般不勾；sRGB 没特殊需求就勾；Packing 三件套按需（UI 关旋转）。**

### 4.3 Variant（变体图集）——了解即可，用得很少

| 参数 | 说明 |
| :-- | :-- |
| **Master Atlas** | 关联的主图集，**类型必须是 Master**（不能是 Variant）；变体自身没有 Objects for Packing，内容复制自主图集 |
| **Include in Build** | 默认勾选 |
| **Scale** | **0.1–1**（默认/最大 1）；变体尺寸 = 主图集 × Scale，即同一图集内容的低分辨率副本 |

- **使用变体**：勾选**变体**的 `Include in Build`，**取消主图集**的 `Include in Build` → 运行时自动加载变体而不是主图集。
- 若主图集与变体都勾选，精灵用的贴图可能来自任意一个（不可控）。
- 课堂结论：一般打的都是**主图集**；变体图集极少用，了解即可。

### 4.4 Objects for Packing：把图加进来

| 操作 | 做法 |
| :-- | :-- |
| 点 `+` 号 | 逐张从 Project 选小图加入列表 |
| 拖单图 | 直接从 Project 把图片拖到列表区域 |
| **拖文件夹** | 把一个文件夹整个拖进去（列表里只显示文件夹一项）→ **文件夹里所有图片都会参与打包**；美术资源按目录规范放时最省事 |
| 移除 / 替换 | 列表右下 `-` 号移除；把新资源拖到某一行上替换 |

### 4.5 打包：Pack Preview

- 列表有内容后，点 Inspector 下方的 **`Pack Preview`**（课堂称"图集打包按钮"）→ 生成合并预览图并显示尺寸；2022.3 的预览窗在 Inspector 底部（点开折叠栏/双横线可见）。
- **按钮不出现 / 不可用**：`Sprite Packer` 的 Mode 是 `Disabled` 时打包预览也被禁用，界面会提示去 Editor 设置里开启 —— 这也是检查"打图集功能开没开"的地方。
- **图集尺寸与透明空白**：生成的图集边长取 **2 的幂**（如 512×1024、1024×1024、2048…），内容超出某个 2ⁿ 就用下一档，所以常看到大片透明区域，**属正常现象**（满足显卡纹理尺寸/压缩要求）。
- 想减少空白：调 `Padding` / `Tight Packing` / `Allow Rotation`，或在平台覆盖里调低 **`Max Texture Size`** 让 Unity 重排并裁掉多余空白。
- 说明：主图集尺寸为 2 的幂属**课堂实测/经验**（官方手册未明文规定，只在变体 Scale 产生 NPOT 时警告可能出现渲染瑕疵，侧证主图集为 POT）。

### 4.6 打包后怎么用

- **不需要**从图集资源里"选图"再拖：**原始小图照常拖进场景**，运行时 Unity 自动识别它属于哪个图集并改用图集中的贴图。
- 推荐工作流（课堂总结）：**平时正常用 2D 资源搭场景 → 项目后期把零散小图收进图集打包 → 重新运行，DrawCall 自然降低。**

---

## 五、知识点五：观察 DrawCall 数量（Batches）

1. 打开 **Game 窗口 → `Stats` 按钮** → 看 **`Batches`**（批处理）；教学上直接把它当 DrawCall 数量；
2. 官方定义：每帧处理的 **draw call 批次总数**（含 static / dynamic / instance batches）。

**课堂演示复现**

| 场景内容 | 状态 | Batches | 说明 |
| :-- | :-- | :--: | :-- |
| 3 张同图集图（1 / 2 / 3）全部隐藏 | 编辑 | 0 | 没有渲染 |
| 显示这 3 张同图集图 | 编辑（未运行） | **3** | 3 张图各占一次批次 |
| 同上 | **运行 Play** | **1** | Unity 识别到它们在同一图集 → 合为 1 批 |
| 换 3 张不在图集的散图（dead2 / dead3 / dead4） | 编辑 | 3 | 互不相关 |
| 同上 | 运行 Play | **3** | 不在同一图集 → 每张各占一次 |
| 把 dead2/3/4 拖进同一图集重新打包 | 运行（场景没改） | **1** | 进同图集后合为 1 批 |

> 结论：打图集最大的作用就是**降低 DrawCall、提升性能**。2022.3 默认 V2 模式在编辑模式也用图集贴图，"未运行 3 → 运行 1"的对比可能提前变成 1，见第七节。

---

## 六、知识点四：代码控制——加载图集里的指定小图

> 需求：代码动态创建一个 2D 对象，并显示图集里名字为 `dead1` 的那张图。

```csharp
using UnityEngine;
using UnityEngine.U2D;      // SpriteAtlas 所在命名空间（老师口述"UnityEngine.U2D"）

public class SpriteAtlasDemo : MonoBehaviour
{
    void Start()
    {
        // 动态创建 2D 对象并加渲染器
        GameObject obj = new GameObject("SpriteFromAtlas");
        SpriteRenderer sr = obj.AddComponent<SpriteRenderer>();

        // ① 加载图集资源（图集必须放在 Resources 文件夹下）
        SpriteAtlas atlas = Resources.Load<SpriteAtlas>("MyAtlas");
        // ② 从图集里取指定名字的小图
        sr.sprite = atlas.GetSprite("dead1");
    }
}
```

| 要点 | 内容 |
| :-- | :-- |
| 关键类 | **`SpriteAtlas`**，命名空间 **`UnityEngine.U2D`**（`using UnityEngine.U2D;`） |
| 加载图集 | `Resources.Load<SpriteAtlas>("图集名")`（不带后缀；图集要在 `Resources` 下） |
| 取单张小图 | `atlas.GetSprite("小图名")` → 返回 `Sprite`（同名返回第一个；官方说返回的是用图集贴图的克隆） |
| 对比旧法 | 不用 `LoadAll` 再逐个比对，图集支持按名直接取 |
| 运行效果 | 场景里新建一个对象并显示该图 |
| 为什么放 Resources | 只有 `Resources` 目录的资源能这样按名 `Resources.Load` |

---

## 七、2022.3 版本差异速记 ★

| 对比项 | 2019.4（课堂） | **2022.3（实际使用，以此为准）** |
| :-- | :-- | :-- |
| 创建入口 | `Assets > Create > Sprite Atlas` | **`Assets > Create > 2D > Sprite Atlas`**；需 **2D Sprite 包**（2D 模板自带，可 Package Manager 手装）；文件后缀 `.spriteatlas` |
| Editor 设置里的 Mode 选项 | Disabled / Enabled For Builds (Legacy Sprite Packer) / Always Enabled (Legacy Sprite Packer) / Enabled For Builds / Always Enabled | **Disabled / Sprite Atlas V1 - Enabled For Builds / Sprite Atlas V1 - Always Enabled / Sprite Atlas V2 - Enabled / Sprite Atlas V2 - Enabled For Builds** |
| 默认模式 | `Always Enabled` | **2022.2 起默认 `Sprite Atlas V2 - Enabled`** |
| Padding Power（Legacy 1/2/3 = 2/4/8 px） | Legacy 模式下有 | **传统打包器已废弃/移除**；间隔改到**每张图集资源** `Packing > Padding`（下拉 `2/4/8` px，默认 4） |
| 编辑模式用哪张贴图 | V1 / 旧 Always Enabled：编辑模式引用原图，运行才引用图集贴图 | **V2 - Enabled：Edit 与 Play 模式都用图集贴图**；V2 - Enabled For Builds：编辑/运行用原图，仅构建时打包 |
| 图集资源面板参数 | Type / Include in Build / Allow Rotation / Tight Packing / Padding / 纹理参数 / Objects for Packing | **基本一致**（面板分组为 Packing / Texture；另有新增的 Alpha Dilation 等细节项） |
| Variant | Master Atlas、Scale 0.1–1 | 相同（Scale 0.1–1，默认 1，NPOT 会警告） |

> 实操建议：**2022.3 新建工程无需改 Mode（默认 V2 - Enabled）**，直接建图集 → 加图 → Pack Preview 即可；要"仅构建时生效"再选 V2 - Enabled For Builds。

---

## 八、易错点排查 & 课后练习

| 现象 | 排查方向 |
| :-- | :-- |
| Inspector 里没有 `Pack Preview` / 不能预览 | Editor → Sprite Packer Mode 是 `Disabled` → 改启用（2022.3 选 `Sprite Atlas V2 - Enabled`） |
| 预览图大片透明 | 图集边长取 2 的幂，正常；调 Padding / Max Texture Size / Tight Packing 收紧 |
| UI 图集元素被旋转/错位 | **Allow Rotation 没关**（UI 图集必须禁用） |
| 打图集后内存反而涨 | `Read/Write` 或 `Generate Mip Maps` 被勾（Read/Write 会复制一份纹理） |
| 代码 `Resources.Load<SpriteAtlas>` 返回 null | 图集没放 `Resources` 下 / 名字写错（别带后缀）/ 没 `using UnityEngine.U2D` |
| 打了图集 DrawCall 没降 | 图没真进图集（重看 Batches / Frame Debugger）；或材质/排序不同无法合批（非图集问题） |
| 变体图集没生效 | 变体 `Include in Build` 勾了但**忘了取消主图集**的 `Include in Build` |

**课后练习（课堂布置）**

1. 把提供的资源做成图集，并用代码加载图集中的一张图片来使用（套用第六节模板）。
2. 场景里 3 张图叠放：**最底层与最上面那张在同一图集，中间那张不在** → 当前 DrawCall 数量是多少？
   - 参考：**2**（上下两张同图集合成 1 批 + 中间散图 1 批；以实测 Batches 为准）。

---

## 九、背诵版小结

1. **打图集 = 把零散小图合成一张大图**，目的是**减少 DrawCall、提高性能**（2D 游戏与 UI 常用）。
2. 使用图集（整图 → Multiple → 切小图）与打图集（小图 → 合成大图）是**方向相反、原理不同**的两套流程。
3. 开启位置：`Edit > Project Settings > Editor` → `Sprite Packer（Sprite Atlas）> Mode`；非 2D 项目默认 `Disabled`，2D 项目默认开。
4. **2022.3 模式（重记）**：Disabled / Sprite Atlas V1 - Enabled For Builds / V1 - Always Enabled / **V2 - Enabled（默认）** / V2 - Enabled For Builds；旧 Legacy 打包器与 Padding Power 已没有。
5. 创建图集：2019.4 是 `Assets > Create > Sprite Atlas`；**2022.3 是 `Assets > Create > 2D > Sprite Atlas`**（需 2D Sprite 包）；建议放 `Resources` 方便代码加载。
6. 图集参数：Type（`Master` 默认 / `Variant`）、Include in Build（默认勾）。
7. **Packing 三件套**：`Allow Rotation`（允许旋转提高密度，**UI 图集必须取消**）、`Tight Packing`（按 Sprite 轮廓排布）、`Padding`（小图间隔，2022.3 下拉 2/4/8、默认 4）。
8. Texture 参数：`Read/Write` 不勾（勾了内存翻倍）、`Mip Maps` 2D 不勾、`sRGB` 保持勾、Filter Mode 与平台压缩/Max Texture Size 复用导入设置。
9. **Variant 变体**：依附 Master（不能是 Variant）、Scale 0.1–1；使用时勾变体 Include in Build + 取消主图集。
10. **Objects for Packing**：`+` 选图 / 拖单图 / **拖文件夹（整夹打包）**；`Pack Preview` 打包，Mode 关闭时不可用；图集边长 2 的幂 → 有大片透明区正常。
11. 图集用法：**照常把小图拖进场景**，Unity 自动用图集贴图；流程是"正常搭场景 → 后期打包 → 重跑 DrawCall 降"。
12. **代码**：`using UnityEngine.U2D;` → `Resources.Load<SpriteAtlas>("MyAtlas")` → `atlas.GetSprite("dead1")` 赋给 `SpriteRenderer.sprite`。
13. 观察：Game → Stats → `Batches`（每帧 draw call 批次总数）；同图集 3 张：散图态 3 → 运行 1；非图集 3 张始终 3。

---

## 十、内容正确性核查（权威资料验证）

> **核查基准：Unity 2022.3（规则3：先核 2022.3；本课发现多处差异，已针对差异回查 2019.4 并汇总版本差异）。** 结论分：**正确** / **正确（教学简化）** / **需修正或补充** / **版本差异** / **未核实（实测经验）**。

| 序号 | 课程 / AI 总结中的说法 | 核查结论 | 依据与说明 |
| :--: | :-- | :--: | :-- |
| 1 | 打图集目的：减少 DrawCall、提高性能；2D 游戏与 UI 常用 | 正确 | 2022.3 `sprite-atlas`：每张纹理通常一次 draw call，图集把多纹理合成一张；*"issue a single draw call instead of multiple draw calls"* |
| 2 | 使用图集（整图→Multiple→切小图）与打图集（小图→合大图）是两种不同流程 | 正确 | 与第 10/11 课一致；官方 Sprite Atlas = 把小纹理合并成组合纹理的资源（a texture composed of several smaller textures） |
| 3 | 开启路径：Edit > Project Settings > Editor → Sprite Packer > Mode | 正确 | 2022.3 `SpritePackerModes`：*"open the Editor settings (menu: Edit > Project Settings > Editor) and navigate to Sprite Packer > Mode"*；`SpriteAtlasV2` 页写 Sprite Atlas > Mode（同一处） |
| 4 | 非 2D 项目默认 Disabled，2D 项目默认开启 | 正确 | `SpritePackerModes`：Disabled = 不打包、Pack Preview 也禁用；`SpriteAtlasV2`：2022.2 起默认 `Sprite Atlas V2 - Enabled` |
| 5 | 2019.4 五种模式名称与含义（Legacy 仅构建 / Legacy 构建+运行 / 非 Legacy 仅构建 / 非 Legacy 构建+运行 Always Enabled） | 正确（2019.4 口径） | 2019.4 `SpritePackerModes` 逐项对应；**2022.3 已改名 V1/V2**，见第 15 行 |
| 6 | Padding Power：Legacy 模式多出的间隔设置，1/2/3 = 2/4/8 像素 | 正确（2019.4 / Legacy） | 课堂与 AI 总结一致；2022.3 传统打包器已废弃（`SpritePacker` 页 Warning），改为图集资源 `Padding`，见第 16 行 |
| 7 | 创建图集：Project 右键 Create > Sprite Atlas，放 Resources，命名 MyAtlas | **2019.4 正确，2022.3 需修正** | 2019.4 手册：`Assets > Create > Sprite Atlas`；**2022.3 手册：`Assets > Create > 2D > Sprite Atlas`**，且需 **2D Sprite 包**（2D 模板自动装，可手装） |
| 8 | 打图集资源需放 Resources 才能 `Resources.Load` | 正确 | Unity `Resources` 机制；官方 API 用 `SpriteAtlas` 可直接 `Resources.Load` 加载（`Resources` 目录资源） |
| 9 | Type：Master 默认；Variant 需关联 Master，且 Master 必须是 Master 类型 | 正确 | 2022.3 `MasterVariantAtlases`：*"Sprite Atlases are created as Master types by default"*；Variant *"requires a Master type Sprite Atlas"*、*"The Master Atlas cannot be a Variant Atlas itself."* |
| 10 | Include in Build 默认勾选，一般保持 | 正确 | 2022.3 `class-SpriteAtlas`：Include in Build *"enabled by default"* |
| 11 | Allow Rotation：允许旋转提高密度；含 UI 的图集必须禁用 | 正确 | 手册逐字：*"Disable this option if the Sprite Atlas contains Canvas UI element Textures, as… it rotates their orientation in the Scene as well."* |
| 12 | Tight Packing：按轮廓排、忽略透明区域，减小尺寸 | 正确（通俗解释） | 手册：*"pack Sprites based on their Sprite outlines instead of the default rectangle outline"*；2022.3 源码 tooltip：*"Use the mesh outline to fit instead of the whole texture rect"* → 轮廓 = Sprite 网格轮廓；"忽略透明区域"是效果层通俗讲法 |
| 13 | Padding：图集内小图间隔，默认 4；课堂按 1/2/3（=2/4/8）讲 | **2022.3 需按界面记** | 2022.3 手册：Padding *"default value is 4 pixels"*；源码 `paddingValues = { 2, 4, 8 }` 直接显示像素值 → 2022.3 选 2/4/8 px，默认 4（与 2/4/8 等价） |
| 14 | Variant：Scale 控制缩放，AI 写"取值范围 0~1" | **需修正** | 2022.3 `MasterVariantAtlases` / `VariantSpriteAtlas`：Scale *"can range from **0.1 to 1**"*，default & max 1；AI 的 0~1 下界不准 |
| 15 | 变体使用：勾选变体 Include in Build，禁用主图集 Include in Build | 正确 | 2022.3 `VariantSpriteAtlas`：*"enable Include in Build for the Variant Atlas only and disable it for the Master Atlas"*；两者都勾则贴图可能来自任意一个 |
| 16 | Objects for Packing：`+` 选图、拖单图、拖文件夹（夹内图片统一打包） | 正确 | 2022.3 `SpriteAtlasWorkflow`：支持 Folder / Sprite Sheet(Texture) / Sprite；*"Drag and drop a folder directly onto the list to automatically add all valid content within the folder (only the folder appears on the list)."* |
| 17 | `Pack Preview` 打包；Mode 关闭时按钮没有/不可用 | 正确 | 手册 Disabled：*"Pack Preview is also disabled."*；2022.3 源码 `packButton = "Pack Preview"`，禁用时提示 *"Sprite Atlas packing is disabled. Enable it in Edit > Project Settings > Editor."* |
| 18 | 图集尺寸取 2 的幂，因此常有透明空白 | 未核实（实测经验） | 2022.3 手册未明文规定主图集必为 POT；源码仅对 **Variant 缩放成 NPOT** 警告 *"may cause visual artifacts"*（侧证主图集为 POT）；"2ⁿ → 透明区"按课堂实测记，不作官方条款 |
| 19 | 打包后直接拖原图进场景使用，Unity 自动用图集贴图 | 正确 | 2022.3 API `SpriteAtlas`：*"By default, Sprite Atlas will be referenced by the sprite and be available at runtime."* |
| 20 | 2022.3 编辑器默认 2019.4 的 `Always Enabled` 即可（AI："选择最后一个 Always Enabled"） | **版本差异（需重记）** | 2019.4 默认 `Always Enabled`；2022.3 模式改为 V1/V2 五种（见第七节表），默认 **`Sprite Atlas V2 - Enabled`**（`SpriteAtlasV2`）；V2 = 编辑与运行都用图集贴图 |
| 21 | 代码：`using UnityEngine.U2D;` + `Resources.Load<SpriteAtlas>("MyAtlas")` + `GetSprite("dead1")` | 正确 | 2022.3 API：`SpriteAtlas` *"class in UnityEngine.U2D"*；`public Sprite GetSprite(string name)`，*"Clone the first Sprite in this atlas that matches the name packed in this atlas"* |
| 22 | `Batches` 就是当前 DrawCall（批处理）数量 | 正确（教学口径） | 2022.3 `RenderingStatistics`：Batches = *"The total number of draw call batches Unity processes during a frame. This number includes static, dynamic, and instance batches."* |
| 23 | 同图集 3 张：编辑 3 → 运行 1；非图集 3 张仍为 3；加入图集后变 1 | 正确（课堂实测，机制成立） | 与官方"单次 draw call"机制一致；⚠️ "未运行 3 → 运行 1"属 2019.4/V1 行为，2022.3 默认 V2 在 Edit 与 Play 都用图集贴图，编辑态可能已为 1 |
| 24 | 正常用资源搭场景 → 后期打图集 → 重跑 DrawCall 自然降低 | 正确（工程流程） | 与官方工作流及 *"atlas referenced by sprite at runtime"* 一致；属实践经验 |
| 25 | 转写 / 拼写：`spread atlas`、`spread ATS`、`surprise Parker`、`spread ut lu s`、`tape`、`parking`、`skill`、`mid maps / map maps`、`read right enabled` | 需修正（转写） | 正名 **Sprite Atlas**、**Sprite Packer**、**Type**、**Packing**、**Scale**、**Mip Maps**、**Read/Write Enabled**；AI 思维导图标题也写成 "Spread Atlas"，以 **Sprite Atlas** 为准 |

**核查小结**：

- **版本差异集中 4 点（2022.3 必须按新口径记）**：
  1. **创建入口**：`Assets > Create > 2D > Sprite Atlas`，且依赖 **2D Sprite 包**（2019.4 无 2D 子菜单）；
  2. **模式体系**：2022.3 为 Disabled / V1 - Enabled For Builds / V1 - Always Enabled / **V2 - Enabled（默认）** / V2 - Enabled For Builds，**旧 Legacy 打包器与 Padding Power 已没有**；
  3. **Padding 位置**：从全局 Legacy `Padding Power`（1/2/3）→ 每张图集资源 `Packing > Padding`（2/4/8 px，默认 4）；
  4. **V2 默认行为**：Edit 与 Play 都引用图集贴图，课堂"编辑模式 3 个批次、运行才 1 个"的对比在 2022.3 默认下可能不再成立（实测为准）。
- **两版一致的（放心记）**：图集资源面板参数（Type、Include in Build、Allow Rotation、Tight Packing、Padding、纹理设置）、UI 图集禁 Allow Rotation、Variant 依附 Master 且 Scale 0.1–1、Objects for Packing 拖文件夹、Pack Preview、`UnityEngine.U2D` + `Resources.Load<SpriteAtlas>` + `GetSprite`、Batches 验证思路。
- **AI 总结需改 2 处**：Variant `Scale` 是 **0.1–1** 不是 0~1；"Tight Packing 去掉透明区域"官方口径是**按 Sprite 轮廓（mesh outline）**打包。
- **仅作实测经验、不作官方条款**：图集边长 2 的幂导致透明空白、编辑态/运行态 Batches 具体数值。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 官方资料）
> - Sprite Atlas 手册 2022.3（作用、draw call 说明、页面索引）：https://docs.unity3d.com/2022.3/Documentation/Manual/sprite-atlas.html
> - Sprite Atlas properties reference 2022.3（Type / Include in Build / Allow Rotation / Tight Packing / Padding 默认 4 / Read-Write / Mip Maps / sRGB / Filter Mode / Objects For Packing）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-SpriteAtlas.html
> - Master and Variant Sprite Atlases 2022.3（Master 默认、Variant 需 Master、Scale 0.1–1）：https://docs.unity3d.com/2022.3/Documentation/Manual/MasterVariantAtlases.html
> - Variant Sprite Atlas 2022.3（变体使用：勾变体、关主图集 Include in Build）：https://docs.unity3d.com/2022.3/Documentation/Manual/VariantSpriteAtlas.html
> - Sprite Atlas Workflow 2022.3（创建路径、2D Sprite 包、Objects for Packing 拖文件夹、Pack Preview、Max Texture Size 优化）：https://docs.unity3d.com/2022.3/Documentation/Manual/SpriteAtlasWorkflow.html
> - Sprite Packer Modes 2022.3（Disabled / V1 / V2 五种模式及含义）：https://docs.unity3d.com/2022.3/Documentation/Manual/SpritePackerModes.html
> - Sprite Atlas V2 2022.3（2022.2 起默认 V2 - Enabled；Edit 与 Play 都用图集贴图）：https://docs.unity3d.com/2022.3/Documentation/Manual/SpriteAtlasV2.html
> - Sprite Packer 2022.3（Legacy 打包器已废弃）：https://docs.unity3d.com/2022.3/Documentation/Manual/SpritePacker.html
> - Rendering Statistics 2022.3（Batches = draw call batches per frame）：https://docs.unity3d.com/2022.3/Documentation/Manual/RenderingStatistics.html
> - Scripting API `SpriteAtlas` / `GetSprite` 2022.3（UnityEngine.U2D、`GetSprite(string name)`）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/U2D.SpriteAtlas.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/U2D.SpriteAtlas.GetSprite.html
> - 2019.4 对照（旧模式名/默认 Always Enabled）：https://docs.unity3d.com/2019.4/Documentation/Manual/SpritePackerModes.html · 旧创建路径：https://docs.unity3d.com/2019.4/Documentation/Manual/class-SpriteAtlas.html
> - UnityCsReference 2022.3 `SpriteAtlasInspector.cs`（Padding 下拉 2/4/8、Pack Preview 按钮与禁用提示、NPOT 变体警告）：https://github.com/Unity-Technologies/UnityCsReference/blob/2022.3/Editor/Mono/2D/SpriteAtlas/SpriteAtlasInspector.cs

---

**相关笔记**：[[11-SpriteEditor多图编辑]]（使用图集：整图切小图）· [[13-SpriteRenderer精灵渲染器]]（Sprite / DrawCall）· [[15-SpriteCreator精灵创造者]] · [[学习笔记规则]]
