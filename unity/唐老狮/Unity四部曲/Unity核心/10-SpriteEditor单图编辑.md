> 课程：《Sprite Editor · Single 图片编辑》 · 主讲：唐老师（Unity 核心 · 2D Sprite 系列第 1 课，图片导入六部分已结课）
> 用途：复习提纲 | 定位：**图片导入设置之后，真正动手编辑精灵** —— Sprite Editor 的四大模块（基础信息 / 渲染区域 / 碰撞区域 / 特殊效果）| 核查基准：**Unity 2022.3**

---

## 一、本课速览

```
Sprite Editor（精灵编辑器）
├── 知识点一：是什么   → 编辑 2D 精灵图片：图集提取元素、精灵边框(九宫格)、轴心(中心点)等
├── 知识点二：装包     → 建的是 3D 工程时，需在 Package Manager 手动安装 2D Sprite 包
└── 知识点三：Single 图片编辑（左上角下拉的四个模块）
    ├── ① Sprite Edit        → 右下角面板 = 单图基础属性（Name/Position/Border/Pivot）★必掌握
    ├── ② Custom Outline     → 自定义边缘线 = 决定【渲染区域】，提高渲染性能 ★必掌握
    ├── ③ Custom Physics Shape → 自定义物理形状 = 决定【碰撞判断区域】 ★必掌握
    ├── ④ Skin Editor        → 2D 骨骼动画（未装相关包则不出现，后续讲）
    └── ⑤ Secondary Textures → 关联次要纹理，供 Shader 采样做特殊效果（待着色器课）
```

> 一句话记忆：**基础信息管"长什么样、绕哪个点转"，边缘线管"渲染哪一块"，物理形状管"撞到哪算撞"。**

---

## 二、Sprite Editor 是什么 & 怎么打开

- **定位（官方包描述逐字）**：用 Unity **Sprite Editor 窗口**来创建和编辑 Sprite 资源的属性，例如 **pivot（轴心）、borders（边框）、Physics shape（物理形状）**。
- **官方手册列出的模块**：Use the Sprite Editor、Automatic slicing（自动切片）、Resize polygons（改多边形的形状/尺寸/轴心）、Custom Outline、Custom Physics Shape、Secondary Textures、Sprite Creator。

### 打开的前置条件（⚠️ 高频踩坑）

| 条件 | 官方说明 |
| :-- | :-- |
| Texture Type 必须是 **Sprite (2D and UI)** | "**You can only see the Sprite Editor button if the Texture Type … is set to Sprite (2D and UI)**" |
| 切换类型后**必须点 Apply** | 改了 Texture Type 不点应用不会真正生效 |
| 在 **Project 窗口**选中图片 | ⚠️ "**You can't edit a sprite by selecting it in the Scene View**" |
| 图里有多个元素时 | 需把 **Sprite Mode 设为 Multiple** |

**操作路径**：Project 窗口选图 → Inspector（Texture Import Inspector）点 **Sprite Editor** 按钮 → 自动弹出窗口。

---

## 三、知识点二：3D 工程要装 2D Sprite 包

- **老师的判断依据**：如果建的是 **3D 工程**（非 2D 工程），点 Sprite Editor **不会弹出窗口**，会提示需要引入 2D Sprite 包；**2D 工程在新建时已预装**，无需处理。
- **安装路径**：`Window > Package Manager` → 搜索 **2D** → 左侧选 **2D Sprite** → 点 **Install**。
- **官方口径**：`com.unity.2d.sprite` 属于 **Core packages（核心包）**，"Core packages are fixed to a single version matching the Editor version"（版本随编辑器版本固定，不走在线更新）→ 这也解释了为什么它能直接 Install。

---

## 四、模块①：单图基础属性（右下角面板）★

> 触发：左上角下拉选 **Sprite Edit** 模式 → 窗口右下角出现该面板，用于设置**单张图片的基础属性**。

| 参数 | 含义 | 可否改 |
| :-- | :-- | :-- |
| **Name** | 图片名字 | **只预览**，要改去 Project 窗口改 |
| **Position** | 在图片中的偏移位置与宽高 | 单张图**不需编辑**；默认左下角为 (0,0)，宽 80 高 70 即其尺寸 |
| **Border**（L / T / R / B） | **九宫格的四条边** | 可改 |
| **Pivot** | 轴心点（中心点） | 可改 |
| **Pivot 单位模式** | Normalized / Pixel | 可改 |

### 4.1 Border：九宫格的四条边

- **L**eft / **T**op / **R**ight / **B**ottom 四个输入框，**直接拖图上绿色的点**也能调，二者联动。
- 四条线把图切成**九个格子**= 九宫格；做 UI 时用**切片（Sliced）模式**拉伸就会用到。
- **官方限定（重要）**："**Borders are only supported for the UI system, not for the 2D Sprite Renderer**" —— 边框**只对 UI 系统生效**，对 Sprite Renderer 无效。
- 老师建议：这张图**不用切片拉伸就改成 0,0,0,0**，没必要设。
- 官方补充：这些边框"**useful when 9-Slicing Sprites**"，并且**单位为像素（in pixels）**。

### 4.2 Pivot：轴心点

- **默认 Center**；下拉里的点**对应九宫格的九个位置**（左上/上/右上/左/中/右/左下/下/右下）。
- 选中后图上出现**蓝色小圆圈**标识当前轴心，改下拉值它会跟着移动。
- **自定义**：可直接**拖动蓝色圈**，下方出现自定义 X/Y 值并实时变化；此时即为"自定义轴心"。
- **还原**：点一下 Center（或选任一九宫格预设点）即可设回。
- **⚠️ 只有 Custom 状态下 X/Y 才可编辑**，非自定义时是灰的。
- 官方定位（逐字）：轴心是 Unity 用作该图形的**坐标原点与主"锚点"**（"coordinate origin and main 'anchor point'"）。
- **为什么重要（老师强调）**：轴心**决定这张图在场景中基于哪个点做旋转与缩放**。

### 4.3 Pivot 单位模式

| 模式 | 表现 | 老师建议 |
| :-- | :-- | :-- |
| **Normalized（标准化，默认）** | 取值 **0~1**；`0,0`=左下角、`1,1`=右上角，相当于**百分比位置** | ✅ **推荐用这个**：不用关心图多大，只看位置百分比 |
| **Pixel（像素）** | X/Y **就是图上的像素坐标**；如 80×70 的图取 `40,35` 即中心点 | 需要精确像素时用 |

---

## 五、模块②：Custom Outline 自定义边缘线 = 决定渲染区域 ★

### 5.1 为什么要用（官方逐字）

> "默认情况下 Unity 把**每个精灵渲染在一个矩形 Mesh** 上。这个 Mesh **可能包含贴图边框之外的透明区域**，而**渲染这些透明区域会负面影响性能**。当你用 Custom Outline 定义一个贴合精灵贴图轮廓的 Mesh 轮廓时，就**减小了透明区域的尺寸，从而提升性能**。"

老师图示同义：不设边缘线 → 图渲染在**由两个三角形组成的四边形面片**上，大片透明区域**仍然参与渲染计算**，而这些区域根本没有颜色，属于浪费。

### 5.2 右侧参数（⚠️ 官方名称以左列为准）

| **官方参数名** | 作用（官方逐字要点） |
| :-- | :-- |
| **Snap** | 把控制点**吸附到最近的像素**（默认勾选即可，生成更准确） |
| **Outline Tolerance** | 滑条，控制**生成的轮廓有多贴合、多准确**：**最小 0** = 生成基础（basic）轮廓；**最大 1** = 尽可能贴合贴图轮廓 |
| **Generate** | 点击后 Unity **按 Outline Tolerance 的值自动生成**轮廓 |
| **Copy / Paste / Paste All** | 复制轮廓 / 粘贴到当前精灵 / 粘贴到窗口内**所有**精灵（Multiple 模式下批量套用）。⚠️ 离开该模块或关闭 Sprite Editor，复制的内容即从内存移除 |
| **Revert** | 撤销**未保存**的改动（要先 Apply 才能保存） |
| **Apply** | **保存**窗口内所有改动 |

> 老师口述的"轮廓点复杂性与准确性、值越大点越多越准"方向正确，但**参数名是 Outline Tolerance**，官方口径是"**贴合程度/准确度**"。（AI 总结写的 `Snap to Pixel`、`Detail`、`Generate Outline` 三个名字都不准确。）

### 5.3 手动编辑（三种手法）

1. **拖动控制点**：悬停变蓝即可拖动；可**框选多个点**一起移动或删除。
2. **加/减点**：生成后可**在线段中间加点**；选中点后按键盘 **Del** 删除（官方表述为 adding / removing control points）。
3. **徒手画矩形**：在图上**按住拖出一块区域**，即生成**四个控制点的矩形轮廓**，可重复多次 → **同一贴图可创建多个轮廓**；官方明确"**Unity 只渲染 Mesh 轮廓所包围的区域**"。

> **老师反复强调**：改了边缘线**一定要点 Apply**，否则切换模式后信息**全部丢失**（官方 Revert/Apply 语义一致）。

---

## 六、模块③：Custom Physics Shape 自定义物理形状 = 决定碰撞区域 ★

- **与模块②操作完全一致**（同样的 Snap / Outline Tolerance / Generate / Copy·Paste / Revert·Apply），差别只在**作用对象**。
- **官方定义（逐字）**：编辑精灵的 **Physics Shape**，它**定义该精灵 Collider 2D 的初始形状**（"defines the **initial shape** of the Sprite's **Collider 2D** Mesh"）。
- **用途**：给**需要物理碰撞判断的 2D 图形**设定碰撞区域 → 决定之后**碰撞检测**的区域。
- **可继续细化**：官方指出还能在 **Collider 组件的设置里**进一步调整 Physics Shape；要让已引用该形状的 **Collider 2D 组件**同步更新，**右键该组件标题 → Reset**，或右键菜单里选 **Refresh**。
- **支持多个独立轮廓**："A Sprite's physics shape can contain multiple separate outlines"，适用于只需**特定区域**参与碰撞的情况。
- 补充：**Copy / Paste 功能是 2020.1 才加入**的，2022.3 可用。

---

## 七、模块④⑤：本课不展开的两个

| 模块 | 说明 | 出现条件 / 限制 |
| :-- | :-- | :-- |
| **Skin Editor** | 2D 骨骼动画的蒙皮编辑 | 老师：只装了 2D Sprite、**没有 2D 骨骼动画相关内容时不会出现该选项**；后续专门讲 |
| **Secondary Textures**（次要纹理） | 官方：**把额外纹理与所编辑的精灵关联**，**Shader 可采样这些次要纹理**给精灵附加额外效果，例如 **normal mapping（法线贴图）** | ⚠️ 官方限定："**目前仅被 Sprite Renderer 支持**"。需等着色器课才能看出效果 |

> 老师用法：在右下角**添加图片并命名**，之后由 Shader 按名字取用，对主图做特殊处理。**现阶段了解即可。**

---

## 八、复习小结（背诵版）

1. **Sprite Editor** 用于编辑精灵的 **pivot / borders / Physics shape**；打开前提是 **Texture Type = Sprite (2D and UI)**，且必须在 **Project 窗口**选中（Scene 里选中的不能编辑）。
2. **3D 工程**要用它 → `Window > Package Manager` 搜 2D → 选 **2D Sprite** → **Install**（`com.unity.2d.sprite`，属**核心包**，版本随编辑器固定）。
3. **右下角基础属性面板**：Name 只读、Position 单图不改、**Border(L/T/R/B)=九宫格四边（单位像素，只对 UI 系统有效）**、**Pivot=轴心**（九个预设点 + Custom，**只有 Custom 时 X/Y 可编辑**，决定旋转缩放基准点）。
4. **Pivot 单位**：默认 **Normalized（0~1，0,0 左下 / 1,1 右上）** 推荐用；**Pixel** 则填图上像素坐标。
5. **Custom Outline**：默认渲染在**矩形 Mesh**上，透明区也参与渲染 → **浪费性能**；用轮廓**贴合形状可缩小透明区、提升性能**。参数 = **Snap / Outline Tolerance（0 基础→1 最贴合）/ Generate**，可拖点、加删点、徒手画多个矩形；**Unity 只渲染轮廓包围的区域**。
6. **Custom Physics Shape**：与 Outline 同套操作，但它定义的是 **Collider 2D 的初始形状** → 决定**碰撞检测区域**；后续可用 Collider 组件的 **Reset / Refresh** 同步。
7. **必掌握前三项**：基础信息、渲染区域、碰撞区域。**改完必须点 Apply**，否则切换即丢失。

---

## 九、内容正确性核查（权威资料验证）

**核查基准：Unity 2022.3 英文手册（本次按新规则：先核 2022.3，与课程一致即不再回查 2019.4）。** 结论分：**正确** / **正确（教学简化）** / **需修正或补充**。

| 序号 | 课程 / AI 总结中的说法 | 核查结论 | 依据与说明（2022.3） |
| :--: | :-- | :--: | :-- |
| 1 | Sprite Editor 是精灵图片编辑器，用于编辑 2D 精灵图片 | 正确 | 官方 2D Sprite 包描述逐字："Use Unity Sprite Editor Window to create and edit Sprite asset properties like **pivot, borders and Physics shape**" |
| 2 | 它能做图集提取元素、设置精灵边框、设置九宫格、设置轴心等 | 正确 | 官方模块含 Automatic slicing（切片取元素）、borders（官方："The borders are useful when **9-Slicing** Sprites"）、pivot；与老师四项对应 |
| 3 | 用之前要把 Texture Type 设成 Sprite(2D and UI)，且改完要点 Apply 才生效 | 正确（官方有明确限制） | 官方 Note："**You can only see the Sprite Editor button if the Texture Type … is set to Sprite (2D and UI)**" |
| 4 | 必须**在 Project 窗口选中**图片才能编辑 | 正确（**课程未强调，属补充**） | 官方 Note 逐字："**You can't edit a sprite by selecting it in the Scene View.**" |
| 5 | 一张图含多个元素时要设 Sprite Mode = Multiple | **补充（课程未提）** | 官方：多元素贴图"need the **Sprite Mode** to be set to **Multiple**" |
| 6 | 若建的是 3D 工程，点它不会弹窗，需手动安装 2D Sprite 包才能用 | 合理经验判断（与官方口径不冲突） | 官方把 `com.unity.2d.sprite` 列为 **Core packages**（"fixed to a single version matching the Editor version"），**未逐字说明"3D 模板不含该包"**；"3D 工程需手动装"为课堂实测现象，与 Package Manager 的模板裁剪行为一致。安装路径 Window > Package Manager → 搜 2D → Install 无误 |
| 7 | 右下角面板用于设置单张图片的基础属性 | 正确 | 官方：选中 SpriteRect 后"a panel appears in the **bottom right** of the window"，控件用于命名、按坐标设位置与尺寸、边框、轴心 |
| 8 | Name 在此不能改，只能预览，名字要去 Project 窗口改 | 正确（合理） | 官方称该面板"let you **choose a name** for the Sprite graphic"（指命名切出的精灵），但整图资源名仍以工程资源为准；老师针对"单图资源名"的说法成立 |
| 9 | Position 是偏移位置与宽高，单张图不需编辑，默认左下 (0,0)、宽 80 高 70 | 正确 | 官方："set the **position and size** of the SpriteRect by its coordinates"；数值为课堂图读数 |
| 10 | Border 的 L/T/R/B 决定九宫格四条边，可输入数值或直接拖图上的绿色点 | 正确 | 官方："A border width, for **left, top, right and bottom** can be specified **in pixels**"；绿色边框线可拖（见 polygon size 一节） |
| 11 | 四条线把图分成九格 = 九宫格，做 UI 用切片模式拉伸时会用到 | 正确（**需补一条官方限定**） | 官方明确边框用于 **9-Slicing**；同时 Note："**Borders are only supported for the UI system, not for the 2D Sprite Renderer**" → 老师把用途落在"做 UI 时"方向正确，且这句官方限定正好印证 |
| 12 | 不用切片拉伸就改成 0,0,0,0 | 正确（合理做法） | 无对应官方条文，属与"边框只对 UI 有意义"自洽的工程实践 |
| 13 | Pivot 默认 Center，对应九宫格九个点，图上蓝色小圈标识轴心位置 | 正确 | 官方："choose from a number of default SpriteRect-relative positions (for example, **Center**, Top Right, etc) or use custom coordinates"；轴心点为"**blue pivot circle**" |
| 14 | 轴心是 Unity 用作坐标原点与主锚点 | **补充（官方定位，老师未明说）** | 官方逐字：pivot 是"the **coordinate origin and main 'anchor point'** of the graphic" |
| 15 | 可直接拖蓝圈自定义轴心，下方出现自定义 X/Y 且实时变化；点 Center 或任一预设点即可还原 | 正确 | 官方："If you want to change it further, select **Custom Pivot** and click and drag on the blue pivot circle to position it" |
| 16 | 非自定义状态下 X/Y 是灰的不可改 | 正确（界面行为） | 与官方"默认预设位置 or custom coordinates"的二选一语义一致；属实测观察 |
| 17 | Pivot 有 Normalized（0~1，左下 0,0 / 右上 1,1）与 Pixel 两种单位模式，推荐 Normalized | 正确（**官方页面未记载该选项**） | 官方这四页**未出现 Normalized/Pixel 字样**，也未给取值范围；属 Inspector 实测行为，作为操作经验记录，不宜标注为"官方规定"。建议用 Normalized 的理由（不依赖图片尺寸）成立 |
| 18 | 轴心决定图片在场景中基于哪个点做旋转、缩放 | 正确 | 与官方"pivot = 坐标原点/主锚点、the axis point the polygon **moves around**"一致 |
| 19 | Custom Outline 决定渲染区域；默认在矩形网格上渲染，透明区域也参与渲染，浪费性能 | 正确（逐字对应） | 官方："By default, Unity renders each Sprite on a **rectangle Mesh**… might include **transparent areas**… rendering these transparent areas can **negatively affect performance**… you **reduce the size of the transparent areas**, which **improves performance**" |
| 20 | 不设置时图片渲染在"两个三角形组成的四边形面片"上 | 正确（原理性说明） | 与矩形 Mesh 由两个三角形构成一致（前课模型制作流程已讲），非官方逐字表述但无误 |
| 21 | 参数一：将控制点贴近最近像素，默认勾选（AI 总结称 `Snap to Pixel`） | 正确（**名称需修正**） | 官方参数名是 **`Snap`**（"Snap control points to the nearest **pixel**"）。`Snap to Pixel` 是把功能描述当成了参数名 |
| 22 | 参数二：轮廓的复杂性与准确性，0~1，值越大轮廓点越多越准确（AI 总结称 `Detail`） | 正确（**名称需修正 + 口径更精确**） | 官方参数名是 **`Outline Tolerance`**（不是 Detail）。官方口径：滑条控制"生成的轮廓**有多贴合、多准确**"，"**最小值 0 → 基础轮廓；最大值 1 → 尽可能贴合**"。"点越多"是可见现象，官方未如此表述 |
| 23 | 参数三：生成网格轮廓的按钮（AI 总结称 `Generate Outline`） | 正确（**名称需修正**） | 官方参数名就是 **`Generate`**："When you click this button, Unity automatically creates an outline based on the **Outline Tolerance** value you set" |
| 24 | 生成后可拖动点、在线段上加一个点、选中点按 **DEL** 键删除 | 正确（**DEL 快捷键未逐字核**） | 官方："moving the control points… **adding and removing** them"、框选后可整体移动或**移除**；**"按 Del 删除"这一按键说明本次未在该页逐字核到**，属编辑器实操，作为经验记录 |
| 25 | 只在轮廓区域内的内容参与渲染，区域外不渲染 | 正确（逐字） | 官方："**Unity only renders the areas enclosed within the Mesh outlines.**" |
| 26 | 同一贴图可以有多个轮廓 | **补充（官方更精确）** | 官方："**You can create multiple outlines in the same texture**"，还可**在图上拖出一块区域直接生成四个控制点的矩形轮廓**；另有 **Copy / Paste / Paste All** 可把一个轮廓批量套到同贴图所有精灵（该功能 **2020.1 新增**，2022.3 可用） |
| 27 | 改了边缘线不点 Apply，切换回去信息就丢失 | 正确 | 官方：**Apply** = 保存窗口内所有改动；**Revert** = 撤销未保存的改动（"To save changes, click Apply first"） |
| 28 | 自定义物理形状"决定碰撞判断的区域"，与上一个功能操作一致 | 正确（逐字） | 官方：Physics Shape "**defines the initial shape of the Sprite's Collider 2D** Mesh"；该页参数集与 Custom Outline 页**完全相同** |
| 29 | 之后生成的物理碰撞网格信息和这个形状一模一样（AI 总结称"作为 PolygonCollider2D 的实际碰撞轮廓"） | 正确（**需补两处精度**） | 官方措辞是**初始形状（initial shape）**，且"**可通过 Collider 组件设置进一步细化**"；要同步更新已引用的 Collider 2D，可**右键组件标题 → Reset** 或右键菜单 **Refresh**。AI 总结具体点名 `PolygonCollider2D`，官方此处只泛称 **Collider 2D** |
| 30 | Skin Editor：没装 2D 骨骼动画相关内容就不会出现该选项，后续专门讲 | 合理经验判断（**本次未核**） | 本次未抓取 2022.3 Skin Editor 页面逐字核实；该模块确实依赖 2D Animation 相关包，作为课程预告记录 |
| 31 | Secondary Textures：关联其他纹理，Shader 可采样这些辅助纹理做特殊效果（如正常映射） | 正确（**需补一条官方限制**） | 官方逐字："can **associate additional Textures** with edited Sprites. A **Shader can then sample** these secondary Textures to apply additional effects… such as **normal mapping**"；限制："**Secondary Textures are currently only supported by Sprite Renderers**" |
| 32 | 添加的图片可命名，之后由着色器取得这些信息附加到主图做处理 | 正确 | 与官方"关联 + Shader 采样"机制一致；老师说"现在看不出效果、需着色器课"合理 |
| 33 | 语音转写噪声 | 需修正（转写） | `sprit / spirit / spread / supreme`→**Sprite / Sprite Editor**；`picture tape`→**Texture Type**；`智慧的`→**是灰的（置灰）**；`text ship`→Texture Shape（前课）；`pick当中`→Pig 图片；`RD项目`→**2D 项目**；`package manager / packet manager`→**Package Manager**；`2d spread / 2d sport`→**2D Sprite**；`拖动条`→**滑条**；`挟着`→**着色器**；`隔得不够`→口语；`80×70`、`40 35`、`0到1` 为课堂读数。AI 总结术语基本已更正（但其 `Snap to Pixel`、`Detail`、`Generate Outline`、`Separate/Split` 类命名不准确，见第 21~23 项） |
| 34 | 版本差异结论 | **本课无需回查 2019.4** | 按新规则先核 2022.3：本课涉及的官方模块名（Sprite Edit / Custom Outline / Custom Physics Shape / Secondary Textures）、参数名（Snap、Outline Tolerance、Generate、Apply、Revert、Copy/Paste/Paste All）、边界与限制（Borders 仅 UI、Secondary Textures 仅 Sprite Renderer、Project 选中、Multiple 模式）**在 2022.3 全部成立**，未发现与课程冲突的版本性差异；唯一的"名称不符"来自 **AI 总结自拟的参数名**，与 Unity 版本无关 |

**核查小结**：本课内容在 **Unity 2022.3 下与官方文档一致**，没有需要按版本修正的实质差异（这与第 9 课三处大改动形成对比）——Custom Outline"默认矩形 Mesh、透明区拖累性能、缩小透明区提升性能"、Custom Physics Shape"定义 Collider 2D 初始形状"、轴心的九个预设点与 Custom Pivot、Apply/Revert 的保存语义、Secondary Textures 由 Shader 采样，全部逐字对得上。需要留意四点：

1. **AI 总结自拟了三个参数名**（`Snap to Pixel`、`Detail`、`Generate Outline`），官方实为 **`Snap`、`Outline Tolerance`、`Generate`** —— 这是 AI 转写问题，不是版本差异，别照它记；
2. **Borders（九宫格边框）官方限定只对 UI 系统生效**，对 2D Sprite Renderer 无效 —— 老师说"做 UI 时才用"方向正确，但这条限制建议明确记住；
3. **Pivot 的 Normalized / Pixel 单位模式**在官方这四页里**没有记载**，属实测行为，作经验记录、不当官方结论；
4. 两处**课程没讲但很有用**：**只能在 Project 窗口选中编辑**（Scene 里选的不行）+ **多元素图需 Sprite Mode = Multiple**；另外物理形状只是**初始形状**，可在 Collider 组件用 **Reset / Refresh** 同步更新。

> **核查参考来源**（检索于 2026-12-22，均为 Unity 2022.3 英文手册）
> - Use the Sprite Editor（打开前提、右下角面板、Borders 仅 UI、Apply/Revert）：https://docs.unity3d.com/2022.3/Documentation/Manual/sprite-editor-use.html
> - Sprite Editor: Custom Outline（矩形 Mesh 与性能、Snap / Outline Tolerance / Generate / Copy·Paste / Revert / Apply）：https://docs.unity3d.com/2022.3/Documentation/Manual/SpriteOutlineEditor.html
> - Sprite Editor: Custom Physics Shape（定义 Collider 2D 初始形状、Reset / Refresh、2020.1 新增 Copy/Paste）：https://docs.unity3d.com/2022.3/Documentation/Manual/CustomPhysicsShape.html
> - Sprite Editor: Secondary Textures（Shader 采样、仅 Sprite Renderer 支持）：https://docs.unity3d.com/2022.3/Documentation/Manual/SpriteEditor-SecondaryTextures.html
> - Sprite Editor: Polygon resizing - size and pivot（蓝圈与 Custom Pivot）：https://docs.unity3d.com/2022.3/Documentation/Manual/sprite-polygon-resizing.html
> - 2D Sprite 核心包（com.unity.2d.sprite 的定位与描述）：https://docs.unity3d.com/2022.3/Documentation/Manual/com.unity.2d.sprite.html
