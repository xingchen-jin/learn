> 课程：《Sprite Editor · Multiple 图集元素分割》 · 主讲：唐老师（Unity 核心 · 2D Sprite 系列第 2 课）
> 用途：复习提纲 | 定位：**一张大图切成多张小图** —— Slice 工具的三种切割方式 + Trim 修剪 | 核查基准：**Unity 2022.3**
> 承接：[[10-SpriteEditor单图编辑]]（Single 模式：整图属性）→ 本课（Multiple 模式：逐张小图）

---

## 一、本课速览

```
Multiple 图集元素分割
├── 知识点一：是什么 → 图片资源是图集（多张小图拼一张大图）时，把 Sprite Mode 设为 Multiple，
│                       再用 Sprite Editor 自带的 Slice 功能把图集切成一张张 SpriteRect
└── 知识点二：参数   → Slice 工具的 Type 三种切割方式
    ├── Automatic            自动：按四周透明信息自动生成边界（★最常用）
    ├── Grid by Cell Size    按单元格大小：Pixel Size / Offset / Spacing(Padding) / Keep Empty Rects
    └── Grid by Cell Count   按行列数：Column & Row 直接等分（用得最少）
    + Pivot（切出的小图默认轴心）+ Method（怎么处理已存在的框）
    + Trim（修剪选中小图的透明边缘）
```

> 一句话记忆：**Type 决定"怎么切"，Pivot 决定"切出来的小图绕哪个点"，Method 决定"老的框怎么办"，Trim 负责"把空白削掉"。**
> 常见图集用途：机器人序列帧动画 —— 切成一张张后连起来播，就是一个动作。

---

## 二、前置设置与界面差异

**导入设置两步**：`Texture Type = Sprite (2D and UI)` → `Sprite Mode = Multiple` → **Apply** → 打开 Sprite Editor。
（官方：含多个元素的贴图"need the **Sprite Mode** to be set to **Multiple**"）

**Multiple 与 Single 打开后的三处不同**

| 变化 | 说明 |
| :-- | :-- |
| 图上已有一圈矩形 | 官方导入时可能已带默认 SpriteRect；**演示前先删掉**：点选方框 → 按 **Delete** 键（可框选批量删） |
| 右下角小窗口**不显示** | Single 模式下一进来就有；Multiple 下**要选中某个框才出现** |
| Slice 按钮旁多了 **Type 下拉** | 官方："Select the **Slice** tool and set its **Type** to **Automatic**"（文稿"sine"= **Slice + Type**，AI 总结的"Sine 下拉菜单"为转写错误） |

---

## 三、Automatic（自动分割）★最常用

### 3.1 原理

官方逐字：设成 Automatic 后，Unity **根据每个潜在精灵四周的透明度（surrounding transparency）自动生成边界**，把纹理切成一张张独立精灵。也适合切**规则排布的 Tile 图集**。

**老师补的关键一句**：切得准不准，取决于**你这张图出得散不散** —— 图本身把手脚拆成零散小块，Unity 就会把每个小块当成一张图，"不能怪它"。

| 图集情况 | 自动切割结果 |
| :-- | :-- |
| 元素**分散**（手脚与身体分离） | ❌ 切得过碎、不准确 → 删掉错误框，手动重框 |
| 元素**成块**（待机动作每帧是一整块） | ✅ 切得比较准确 |

### 3.2 Pivot（切出的小图默认轴心）

官方逐字："you can set the **default pivot** for each sliced sprite with the Pivot and Custom Pivot options"。

- 课堂验证：选 **Top Left** → 切割后**每一张小图的轴心都在左上角**。
- 所以这个设置**只影响切出来的所有小图的轴心**，九个预设点 + Custom，操作与 Single 模式一致。

### 3.3 Method（如何处理已存在的框）⚠️ 名称以左列为准

| **官方选项** | 官方行为（逐字要点） | 课程表述 |
| :-- | :-- | :-- |
| **Delete Existing** | **删除**纹理中**所有** SpriteRect，再加入新切出的 | "替换掉已选的矩形，把之前的抹掉重新生成" ✓ |
| **Smart** | 新框与已有框**重叠**时，**最匹配的那个旧框被更新**位置与尺寸，**新框被丢弃** | "尝试创建新矩形，同时保留或调整现有矩形" ✓ |
| **Safe** | **完整保留**所有原有 SpriteRect；新框若与已有框重叠则**丢弃新框** | "安全：现有的完全不改，在此基础上添加新的" ✓ |

> ⚠️ **AI 总结把选项名写错了**：写成 `Replace / Delete and Create / Safe`。官方实为 **`Delete Existing` / `Smart` / `Safe`**（顺序也以前三列为准），别照 AI 总结记。
> 课堂补充：若画布上**本来没有自定义框**，Method 选哪个都无所谓。

---

## 四、Grid by Cell Size（按单元格大小）

### 4.1 三个参数决定矩形怎么排（老师画图原理）

```
Offset  →  第一个矩形距大图左上角偏移多少像素
Pixel Size →  矩形的宽高（如 256×256）
Spacing →  相邻矩形之间的间隔（如 5×5）
       ↓
   按这三条一路排下去，把整图切成一个个同样大小的矩形
```

| 参数 | 含义（官方 + 课堂） | 建议 |
| :-- | :-- | :-- |
| **Pixel Size** | 单元格的宽高（像素） | 按图的实际小图尺寸填 |
| **Offset** | 把网格从图片**左上角**平移一段距离 | 课堂填 10×10 → 切割结果确实离边缘 10 像素 |
| **Spacing** | 相邻矩形之间的间隔距离（课堂填 5×5 → 中间缝确实 5 像素） | ⚠️ 官方该页对此的描述是 **`Padding`**："inset the SpriteRects slightly from the grid"（从网格**内缩**）；**Inspector 实际标签为 Spacing**，属手册措辞与界面标签不一致，以界面为准 |
| **Keep Empty Rects** | 官方：保留**内部没有任何像素**的 SpriteRect，用途是"**按位置来组织精灵**" | 老师：**一般不勾选** —— 勾了会把没图的空范围也抠出来（两种说法不冲突，官方只是给了它存在的理由） |

### 4.2 限制（老师的结论）

**这张图必须严格按矩形规范出图**，才能用这种模式。课堂用机器人图实测：**后半部分的小图根本没被框进来** → 所以实际项目中用得少。

---

## 五、Grid by Cell Count（按行列数）

- 不设尺寸，只填 **Column & Row**（官方："determines the number of columns and rows used for slicing"）。
- 课堂实测（5 列 7 行）：**宽度按列数五等分平分**；**高度只对有颜色的区域做等分，透明部分不再平分**。
  > ⚠️ "宽度等分、高度跳过透明区"是**课堂观察**，官方该页**未逐字描述这一行为**，作实测经验记录。
- 老师评价：**用得比 Grid by Cell Size 更少**（太依赖均匀分布）。

> 官方还有一项课程未提：**Isometric Grid**（切等距菱形排布的图集，切出的 SpriteRect 会自动带上对应半高菱形的 **custom outlines 与 physics shapes**）+ **Is Alternate**（菱形是否隔行错开）。

---

## 六、Trim：修剪透明边缘

官方逐字（[[10-SpriteEditor单图编辑]] 同页）："The **Trim** button next to the Slice menu item will **resize the SpriteRect so that it fits tightly around the edge of the graphic based on transparency**."

- **用法**：选中某一个小图 → 点 **Trim** → 框自动收紧，**无用透明区域被削掉**。
- **为什么修剪**：透明区抠出来没有作用，白白占资源与渲染 → 与第 10 课 Custom Outline"缩小透明区提升性能"是同一思路。

**老师给的完整打法（本课实操结论）**

```
自动切割（Automatic）打底 → 不对的地方删掉/手动微调 → Trim 修剪 → Apply
```

---

## 七、切完后：单张小图能改什么 & 资源形态

### 7.1 小图级属性（Multiple 下反而比 Single 更自由）

| 项目 | Single（整图） | Multiple（选中小图） |
| :-- | :-- | :-- |
| **Name** | 不能改（去 Project 改资源名） | ✅ **可以自己改** |
| **Position（X/Y/W/H）** | 不能改 | ✅ **可以改** —— 决定该小图在大图上的起始位置与宽高，使用时据此把小图**抠出来** |
| **Border（九宫格四边）** | 可设 | ✅ 每张小图**各自可设** |
| **Pivot / 自定义轴心** | 可设 | ✅ 每张小图**各自可设**（也能快捷设为居中） |
| **Custom Outline / Custom Physics Shape** | 整图生成 | ✅ **逐张小图**生成渲染区域与物理形状 |
| 手动画框 | — | ✅ 图上按住拖出矩形即定义一张小图（官方：拖出新 SpriteRect，可拖角点/边微调） |

### 7.2 资源形态（切割结果长什么样）

- 切割并 Apply 后，Project 里**展开这张图**，下面是**一张张子资源小图**，可以**单独取用**（做序列帧动画的一帧）。
- 反向验证：把所有矩形删掉再 Apply → **展开箭头消失、无法展开**，退回成一张普通图。
- 官方定位（第 5 课已核的 Sprite 类型页）：Multiple = 一张纹理内含多个精灵，切出的 Sprite 作为**子资源**使用。

> **必做**：切完 **一定要点 Apply**，否则切分信息不保存（与第 10 课 Apply/Revert 语义一致）。

---

## 八、复习小结（背诵版）

1. **图集要先设**：`Texture Type = Sprite (2D and UI)` + `Sprite Mode = Multiple` → Apply → 开 Sprite Editor；演示前用 **Delete 键**删掉已有框。
2. **Multiple 与 Single 三处不同**：图上已有框、右下角面板**选中框才出现**、Slice 旁多了 **Type 下拉**（Automatic / Grid by Cell Size / Grid by Cell Count）。
3. **Automatic 原理**：按**每个潜在精灵四周的透明度**自动生成边界；**图出得散 → 切得碎**，此时删掉手动画。
4. **Pivot**：设的是**切出的所有小图的默认轴心**（选 Top Left → 每张都左上角）。
5. **Method 三选项（官方名）**：**Delete Existing** 全删重建 / **Smart** 重叠时更新最匹配的旧框并丢弃新框 / **Safe** 旧框全保留、重叠的新框丢弃。
6. **Grid by Cell Size**：**Offset**（离左上角偏移）+ **Pixel Size**（宽高）+ **Spacing**（间隔，官方措辞为 Padding）+ **Keep Empty Rects**（一般不勾）；**必须图本身按矩形规范出图**，否则后面会漏框。
7. **Grid by Cell Count**：只填 **Column & Row**；宽度等分、高度跳过透明区（课堂实测）；**用得最少**。
8. **Trim**：按透明度假设把选中小图的框**收紧贴合**，削掉无用透明区。
9. **实操公式**：自动切割 → 手动微调 → Trim → **Apply**。
10. **切完的形态**：Project 中可展开为**子资源小图**逐张使用（序列帧动画）；Multiple 下小图的 **Name/Position 可改**（Single 下不可），且每张小图都能单独设 Border、Pivot、边缘线、物理形状。

---

## 九、内容正确性核查（权威资料验证）

**核查基准：Unity 2022.3 英文手册（按规则3：先核 2022.3，一致即停；发现差异才回查旧版）。** 结论分：**正确** / **正确（教学简化）** / **需修正或补充**。

| 序号 | 课程 / AI 总结中的说法 | 核查结论 | 依据与说明（2022.3） |
| :--: | :-- | :--: | :-- |
| 1 | 图片资源是图集时，需把模式设为 Multiple，才能用 Sprite Editor 自带功能分割图集元素 | 正确 | 官方 Note：多元素贴图"need the **Sprite Mode** to be set to **Multiple**"；切割功能即 Slice 工具 |
| 2 | 打开 Sprite Editor 前先把 Texture Type 设为 Sprite (2D and UI) | 正确 | 官方 Note：只有该类型才能看到 **Sprite Editor** 按钮 |
| 3 | 已有分割框可用鼠标点选后按 **Delete** 键删除（可批量） | 正确（按键为界面实操） | 官方 Automatic slicing 页："you can **manually edit** any SpriteRect generated by any of these Automatic Slicing methods"；删除按键未逐字列出，属编辑器实操，与界面行为一致 |
| 4 | Type 里的"自动分割"是 Unity 根据图片信息自动分割 | 正确（可更精确） | 官方逐字：按"**the surrounding transparency of each potential sprite**"**generating boundaries** —— 依据是**四周透明度**，比"图片信息"更具体 |
| 5 | 自动切割时"轴心点"影响的是切出来的每一张小图的轴心位置 | 正确（逐字对应） | 官方："set the **default pivot for each sliced sprite** with the Pivot and Custom Pivot options"；课堂"选 Top Left → 每张都在左上角"即为该行为的验证 |
| 6 | 轴心点可自定义九宫格任意点或自定义坐标，与 Single 一致 | 正确 | 官方："Pivot can be set with one of **nine preset locations** or a **Custom Pivot** location can be set" |
| 7 | "如何处理现有对象"三选项：第一种替换/抹掉已选矩形重新生成 | 正确（**名称需修正**） | 官方选项名为 **`Delete Existing`**："**Deletes all SpriteRects in the Texture** and adds the newly sliced SpriteRects"。AI 总结写的 `Replace` 不是官方名 |
| 8 | 第二种"尝试创建新矩形，同时保留或调整现有矩形" | 正确（**名称需修正 + 机制更精确**） | 官方选项名为 **`Smart`**：新框与旧框重叠时，"**the best overlapping original SpriteRect will have its position and size updated** to the newly sliced SpriteRect. This newly sliced SpriteRect will then be **discarded**" —— 老师"保留并调整现有矩形"方向正确；AI 总结写的 `Delete and Create` 不是官方名，且**该选项不会删除任何东西** |
| 9 | 第三种 Safe：完全保留现有矩形不改变，再添加新矩形 | 正确（名称与含义均对） | 官方 `Safe`："**Maintains all original SpriteRects**. If a newly sliced SpriteRect overlaps with an existing SpriteRect, it will be **discarded**"（老师未提"重叠的新框会被丢弃"这半句，其余一致） |
| 10 | 自动分割对结构松散的图会切错，对成块的图能切准；不准时删掉手动修正 | 正确（机制自洽 + 官方背书） | 官方"根据四周透明度生成边界"正好解释了散图被切碎的原因（各块四周都透明 → 各算一张）；官方另确认任何自动切出的 SpriteRect **都可手动再编辑** → 老师"先自动再手动微调"的流程成立 |
| 11 | 按单元格分割：Pixel Size = 单元格宽高 | 正确 | 官方："The **Pixel Size** values determine the height and width of the tiles in pixels" |
| 12 | Offset 是第一个矩形相对大图左上角的偏移位置 | 正确 | 官方："use the **Offset** values to **shift the grid position from the upper left** of the image"；课堂"填 10×10 → 结果离边 10 像素"为验证 |
| 13 | "矩形之间的间隔位置"这一参数（课堂填 5×5，缝即 5 像素） | 正确（**参数名需注意**） | ⚠️ 官方该页**没有 `Spacing` 一词**，其描述为 **`Padding`**："the **Padding** values to **inset the SpriteRects slightly from the grid**"（从网格**向内缩进**）；**Unity Inspector 中该字段实际显示为 Spacing (X/Y)** → 属手册措辞与界面标签不一致，课堂观察（缝=5 像素）成立，复习时两个名字都要认，以界面标签为准 |
| 14 | Keep Empty Rects：发现某范围没有图就可能忽略它；一般不勾选，否则空范围也会被抠出来 | 正确（官方另给了用途） | 官方："**Keep Empty Rects** lets you keep SpriteRects that **don't have any pixels** within them. This is useful for **organising sprites** … based on their position in the texture." → 不勾选即不保留空框，老师建议成立；官方只是说明"想按位置排布精灵时"才需要勾 |
| 15 | 这种模式的限制：图必须按矩形规范出图，所以实际用得少 | 正确（官方语境一致） | 官方："This is very useful when the sprites have **already been laid out in a regular pattern** during creation" —— 即要求规则排布，与老师的限制说明吻合；课堂实测"后半部分小图没被框进来"为验证 |
| 16 | 按行列数模式：不需设矩形大小，只给行列数即可等分 | 正确 | 官方："If you chose grid by cell count, **Column & Row** determines the number of columns and rows used for slicing" |
| 17 | 宽度按列数平分；高度会检测后面透明处不再平分，只平分有颜色的部分 | ⚠️ 未核实（实测观察） | 官方该页**未逐字描述该等分行为**（只说由 Column & Row 决定行列数）；此项作为**课堂实测记录**保留，不宜标注为官方结论 |
| 18 | 按行列数模式"用的就更少了" | 合理经验判断 | 官方未做频率评价；方向与其限制条件（需均匀分布）自洽 |
| 19 | Trim：选中格子点它会自动调整格子大小，把无用透明区域筛掉 | 正确（逐字对应） | 官方："The **Trim** button next to the Slice menu item will **resize the SpriteRect so that it fits tightly around the edge of the graphic based on transparency**" |
| 20 | 修剪的意义：避免太多透明区域被抠出来（抠出来没作用） | 正确（思路与官方一致） | 与第 10 课 Custom Outline"减小透明区以提升性能"同源逻辑；Trim 页未直接给性能结论，属合理推论 |
| 21 | 其他选项（边缘线、物理形状等）与 Single 一致，只是现在按单张小图生成 | 正确 | 官方：Custom Outline / Custom Physics Shape 均以 **Sprite**（切出的 SpriteRect）为对象；课堂演示一致 |
| 22 | Multiple 下 Name 可以改、Position 可以改（Single 下不行），Position 决定矩形在大图上的起始 XY 与宽高 | 正确 | 官方：选中 SpriteRect 后右下角面板"let you **choose a name** … and set the **position and size** of the SpriteRect by its coordinates"；课堂改 X/W/H 即移动与变尺寸 |
| 23 | 使用时会按 Position 的信息把这张小图抠出来 | 正确（原理性描述） | 与 SpriteRect 定义（大图上的子矩形区域）一致 |
| 24 | 每张小图可单独设九宫格四条边、轴心点与自定义轴心 | 正确 | 官方面板含 Border 与 Pivot/Custom Pivot；注意 Border 的官方限定"**only supported for the UI system**"（见第 10 课核查） |
| 25 | 切割并应用后，Project 中这张图可展开为很多张小图；删掉所有框再 Apply 则箭头消失、变回一张图 | 正确 | 与官方"Multiple = 一张纹理内含多个 Sprite（子资源）"及 Sprite Mode 说明一致 |
| 26 | 切出的小图连起来播放就构成一个动作，是后续讲动画要用的 2D 资源 | 正确（课程预告） | 属序列帧动画的常规用法，与本课内容自洽 |
| 27 | 编辑成功后一定要应用 | 正确 | 官方：**Apply** 保存、**Revert** 撤销未保存改动 |
| 28 | AI 总结把 Slice 旁的下拉写成 `Sine` | 需修正（转写） | 文稿"sine"与 AI 总结的 `Sine 下拉菜单`均指 **Slice 工具的 Type 下拉**（官方："Select the **Slice** tool and set its **Type** to Automatic"） |
| 29 | 官方还有课程未提的项 | **补充** | ① **Isometric Grid**：切等距（交替半高菱形排布）图集，切出的 SpriteRect 会自动带上对应的 **custom outlines 与 physics shapes**；② **Is Alternate**：菱形是否隔行错开（勾选则最上行第一个菱形从左端起算半个像素）；③ 网格切割时**图上会显示 SpriteRect 预览**辅助对齐，且"预览框在正式切割后不一定都会生成"（取决于 Method 与框内是否有像素） |
| 30 | 语音转写噪声 | 需修正（转写） | `spread / spirit editor`→**Sprite Editor**；`spread mode`→**Sprite Mode**；`sine`→**Slice / Type**；`nice`→**Slice（点击切割）**；`tap / tape`→**Tab / Type**；`声大`→**Smart**；`spread窗口的内容`→Sprite 面板；`n针`→**N 帧**；`实时`→**十（10）**；`245行/2467列`为口误读数；`unit / 米切尔`（前课）；`修剪按钮`→**Trim**。AI 总结术语大体已更正，但**Method 三选项名（Replace / Delete and Create / Safe）与 Slice 工具名（Sine）不准确**，见第 7、8、28 项 |
| 31 | 版本差异结论 | **无需回查 2019.4** | 按规则3先核 2022.3：本课核心（Slice 工具与 Type 三种切割、Offset / Pixel Size / Column & Row / Keep Empty Rects、default pivot for each sliced sprite、Method 三选项行为、Trim 语义、Multiple 子资源形态）**在 2022.3 全部成立且与课程一致**，未发现需按版本修正的实质差异；因 `sprite-automatic-slicing` 页在 2019.4 路径不存在（404），且无差异需追溯，**本次不继续回查旧版**。唯一名称问题是 **Spacing（界面）↔ Padding（手册）** 的用词不一致，与 Unity 版本无关 |

**核查小结**：本课内容在 **Unity 2022.3 下与官方文档一致**，没有需要按版本修正的实质差异 —— Automatic 按四周透明度生成边界、Pivot 作用于切出的每张精灵、Method 三种处理方式、Offset/Pixel Size/Keep Empty Rects 的作用、Trim 按透明度收紧 SpriteRect、Multiple 下小图 Name/Position 可改并作为子资源使用，全部对得上。需要留意四点：

1. **AI 总结把 Method 三选项名编错了**：写成 `Replace / Delete and Create / Safe`，官方实为 **`Delete Existing` / `Smart` / `Safe`**；尤其 `Delete and Create` 完全错 —— **Smart 不删除任何框**，而是更新最匹配的旧框并丢弃新框；
2. **"矩形之间的间隔"这个参数，官方手册写的是 `Padding`（从网格内缩），Inspector 界面标签是 `Spacing`** —— 两个名字都要认，实际以界面为准；
3. **两处只是课堂实测、官方未逐字记载**，别当官方结论背：按行列数模式"高度跳过透明区只等分有颜色部分"（第 17 项）、以及各模式的"常用程度"评价；
4. 官方另有课程未讲的 **Isometric Grid / Is Alternate**（等距菱形图集切割，会自动生成对应的 custom outlines 与 physics shapes）和**网格预览框**，若日后做等距（isometric）2D 项目会用到。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 2022.3 英文手册）
> - Automatic slicing（Type 三种切割、surrounding transparency、default pivot、Method 三选项、Pixel Size / Offset / Padding / Keep Empty Rects、Column & Row、Isometric Grid）：https://docs.unity3d.com/2022.3/Documentation/Manual/sprite-automatic-slicing.html
> - Use the Sprite Editor（Multiple 前提、手动拖出新 SpriteRect、右下角面板 Name 与 Position/size、**Trim** 按钮、Borders 仅 UI）：https://docs.unity3d.com/2022.3/Documentation/Manual/sprite-editor-use.html
> - Custom Outline / Custom Physics Shape（本课按小图逐张生成，定义见第 10 课核查）：https://docs.unity3d.com/2022.3/Documentation/Manual/SpriteOutlineEditor.html 、https://docs.unity3d.com/2022.3/Documentation/Manual/CustomPhysicsShape.html

---

**相关笔记**：[[10-SpriteEditor单图编辑]]（Single 模式与 Outline/Physics Shape 详解）· [[9-纹理平台打包相关设置]]（切割结果如何影响包体与压缩）· [[学习笔记规则]]
