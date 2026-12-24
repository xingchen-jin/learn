> 课程：《Sprite Mask · 精灵遮罩》· 主讲：唐老师（Unity 核心 · 2D Sprite 系列）
> 用途：复习提纲 | 定位：**给精灵开一个"窗口"**——遮罩图决定窗口形状，Sprite Renderer 的 `Mask Interaction` 决定"窗口内可见 / 窗口外可见" | 核查基准：**Unity 2022.3**
> 承接：[[13-SpriteRenderer精灵渲染器]]（`Mask Interaction` 三选项、`Sprite Sort Point`、Sorting Layer / Order in Layer）→ [[15-SpriteCreator精灵创造者]]（自带圆形 / 多边形可当遮罩图）→ 本课
> 版本说明：本课**无实质版本差异**，2019.4 与 2022.3 的 Sprite Mask 组件参数与行为一致（已对照 2022.3 编辑器源码）。唯一注意：2022.3 官方手册该页把字段写成 `Range Start / Range End`，与 2022.3 实际 Inspector（`Custom Range` + `Front / Back`，与课程演示一致）不符，**按实际界面记**。

---

## 一、本课速览

```
Sprite Mask（精灵遮罩）
├── 知识点一：是什么 → 用一张图的 alpha 轮廓当"窗口"，裁剪别的精灵
│   ├── 创建：Hierarchy 右键 → 2D Object → Sprite Mask（自带 Sprite Mask 组件）
│   ├── 遮罩图本身不显示，只在 Scene 里画出轮廓
│   ├── 默认不生效：目标 Sprite Renderer 的 Mask Interaction 默认 None
│   └── 改成 Visible Inside Mask / Visible Outside Mask 才产生裁剪
└── 知识点二：四个参数（Inspector 自上而下）
    ├── ① Sprite            遮罩图 → 决定"窗口"形状（alpha 不透明处生效）
    ├── ② Alpha Cutoff      半透明分界阈值（默认 0.2，范围 0–1）
    ├── ③ Custom Range      勾选后填 Front / Back → 只影响 [Back, Front) 区间内的精灵
    └── ④ Sprite Sort Point  Center / Pivot：排序时取遮罩图的哪个点
```

> 一句话记忆：**遮罩图不显示，它只是"模具"；要裁谁，就去谁的 Sprite Renderer 上把 `Mask Interaction` 从 None 改掉；范围太大，就用 Custom Range 的 `[Back, Front)` 圈定。**

---

## 二、知识点一：Sprite Mask 是什么

| 项目 | 内容 |
| :-- | :-- |
| 名字 | **Sprite Mask** = 精灵遮罩（文稿里的 `spread mask / spread musk`、AI 总结写的 `Spread Mask` 均为转写/拼写错误） |
| 官方定位 | 隐藏或显示一个精灵（或一组精灵）的一部分：*hide or reveal parts of a Sprite or group of Sprites* |
| 生效对象 | 手册：只影响挂了 **Sprite Renderer** 的对象（Scripting API 描述另写 "masking Sprites **and Particles**"） |
| 本质 | 组件 `SpriteMask`（继承 `Renderer`），**不是 MonoBehaviour 脚本**；新建的 `New Sprite Mask` 自带该组件（+ Transform） |
| 遮罩图可见吗 | **不可见**："the Sprite Mask GameObject itself will not be visible in scene, only the resulting interactions with Sprites"；Scene 视图菜单勾选 `Sprite Mask` 可显示遮罩轮廓辅助线 |
| 何时生效 | 遮罩"always in effect"，但目标必须在 Sprite Renderer 里把 `Mask Interaction` 设为非 None |
| 全局性 | 默认对场景中**所有排序层**的精灵生效；要隔离用 `Custom Range` 或 `SortingGroup` |

### 2.1 课堂演示复现（工程 `lesson12`）

1. 新建文件夹 / 脚本 / 场景 `lesson12`，摆好一张准备被裁的精灵图；
2. Hierarchy 右键 → `2D Object` → `Sprite Mask` → 生成 `New Sprite Mask`（带 Sprite Mask 组件）；
3. 给第一个参数 `Sprite` 拖一张**圆形 / 菱形**图 → 场景里只有轮廓，**看不到这张图本身**；
4. 再建一个 `2D Object → Sprite`，随便选一张图 → 它与遮罩区间重叠，但**毫无变化**（因为 `Mask Interaction` 还是默认的 `None`）；
5. 选这个精灵，在 Sprite Renderer 里改 `Mask Interaction` → `Visible Inside Mask` → 只有和遮罩重叠的部分显示，超出遮罩的部分消失；切到 2D 模式拖动它，进出菱形就"显出 / 被裁掉"；
6. 再改成 `Visible Outside Mask` → 菱形范围内不显示，**范围外**才显示。

```
遮罩图（圆 / 菱形）──决定"窗口形状"
        ＋ 目标精灵（Mask Interaction = Visible Inside Mask）
        ＝ 只保留窗口内的像素；窗口外被裁掉（图还在，只是不渲染）
```

| Mask Interaction | 效果 | 课堂演示现象 |
| :-- | :-- | :-- |
| **None**（默认） | 不与任何遮罩交互 | 与遮罩重叠也毫无变化 |
| **Visible Inside Mask** | 只在遮罩区域内可见 | 菱形内显示、菱形外消失；移动时进出遮罩可见性随之变化 |
| **Visible Outside Mask** | 只在遮罩区域外可见 | 菱形内挖空不显示，菱形外正常显示 |

### 2.2 游戏里怎么用（课堂应用例）

- **圆形头像**：美术给的是矩形原图（课堂用的小猪图还被放大到约 2 倍），只想要头部 → 放一张**圆形遮罩图**并调位置，矩形图立刻变圆形头像；
- **美术规范**：一张遮罩图可复用给任意图片，不必为每张图单独切圆 PNG；
- 其他常见：望远镜 / 窗户视差、聚光灯、进度条 / 血条、特殊美术表现效果。

---

## 三、知识点二：参数详解

| # | Inspector 参数 | 作用 | 默认 | 关键规则 |
| :--: | :-- | :-- | :-- | :-- |
| ① | **Sprite** | 遮罩图 | None | **alpha 不透明**的像素构成遮罩区 |
| ② | **Alpha Cutoff** | 透明度分界阈值 | **0.2**（0–1） | `alpha < 阈值` → 不算遮罩区 |
| ③ | **Custom Range** | 限定遮罩影响的排序范围 | 不勾选（全部排序层） | 勾选后生效区间 = **`[Back, Front)`** |
| ④ | **Sprite Sort Point** | 排序参考点 | Center | Center / Pivot |

### 3.1 Sprite（遮罩图）

- 决定遮罩的**形状 / 范围**：遮罩图轮廓是什么形状，窗口就是什么形状（圆图 → 圆形，菱形图 → 菱形）。
- ⚠️ 判定依据是 **alpha 通道**，不是"有没有颜色 / 亮不亮"：一块不透明的黑底同样算遮罩区。
- 来源：Unity 自带的 Sprite Creator（[[15-SpriteCreator精灵创造者]]：Square / Circle / Hexagon 等）或美术出图。
- 给美术（或自己切图）的规则：**要显示的地方做成不透明，要不显示的地方做成透明**；边缘避免落在阈值附近。

### 3.2 Alpha Cutoff（透明度分界点）

- 官方：当 alpha 在透明与不透明之间有过渡（半透明 / 羽化边）时，手动确定哪里算显示区的分界点，拖动滑块调节。
- 2022.3 编辑器源码为 **0–1 滑块**，界面默认值 **0.2**。
- 课堂演示：设 `0.2` → `alpha < 0.2` 的像素不显示；拉到 `1` → 连半透明都全部裁掉（只剩全不透明像素）。
- 用途：渐变 / 发光类遮罩图靠它"收边"，决定吃进多少半透明过渡；设 `0` 则只要有一丝 alpha 就算遮罩区。

> 判定式：**像素属于遮罩区 ⇔ `alpha ≥ Alpha Cutoff`**

### 3.3 Custom Range（自定义遮罩范围）★ 本课重点

Inspector：勾选 `Custom Range` → 展开 **`Front`**（Sorting Layer + Order in Layer）与 **`Back`**（Sorting Layer + Order in Layer）两组。

- **不勾选**：遮罩对所有排序层生效（手册称 Mask All），场景里所有符合条件的精灵都被它裁。
- **勾选**：只裁剪排序值落在 **`[Back, Front)`** 内的精灵——先比 Sorting Layer 的先后，同层内再比 Order in Layer。
- 2022.3 API 对应字段：`isCustomRangeActive`、`frontSortingLayerID / frontSortingOrder`（范围起点）、`backSortingLayerID / backSortingOrder`（范围终点），说明为 *"Mask sprites from front to back sorting values only."*

**课堂演示复现**

| 步骤 | 遮罩排序 | 目标精灵排序 | 结果 | 原因 |
| :-- | :-- | :-- | :-- | :-- |
| 勾选 Custom Range，`Front` 改为 `Default / 1`（`Back` 保持 `Default / 0`） | Default / 0 | Default / 0 | 精灵**可见**（被遮罩） | `0 ≥ Back(0)` 且 `0 < Front(1)` ✔ |
| 把目标精灵的 Order in Layer 改成 `1` | Default / 0 | Default / 1 | 精灵**看不到** | `1 < Front(1)` ✘ 超出范围 → 遮罩不再作用于它；而它自己的 `Mask Interaction` 是"仅在遮罩内可见" → 干脆不渲染 |

**跨排序层的例子（课堂 `New Layer`）**

- Sorting Layer 的先后是主序：**任何 Default 层的精灵都排在 New Layer 之前**；新建排序层排在已有层之后 → 层级更高。
- 设 `Back = Default / 0`、`Front = New Layer / 5`：
  - **Default 层**：所有 Order 都满足 `≥ Back` 且 `< Front` → 全部被遮罩；
  - **New Layer**：Order `0–4` 满足 `< 5` → 被遮罩；**Order 5 本身不满足 `< Front`，不在内**。
- ⚠️ 课程口头说"New Layer 0 到 5 都能被影响"，按老师自己的 `< Front` 规则应修正为 **0–4**（见核查表第 14 行）。
- 低于 Back 的值（如 `Default / -1`）不在范围内。
- 课堂原话：一般项目不做多层隔离就用不到它，**了解即可，保持不勾选**。

**补充（官方）**：若遮罩处在某个 **Sorting Group** 内，它只在该组内局部生效——这是官方给出的另一种"只影响某组精灵"的办法，衔接 [[19-SortingGroup排序分组]]。

### 3.4 Sprite Sort Point（精灵排序点）

- 取值 **Center / Pivot**，含义与 Sprite Renderer 的同名参数相同（[[13-SpriteRenderer精灵渲染器]] 4.7）：排序时用遮罩图的哪个点作为它的排序位置。
- 官方 API：*"Determines the position of the Sprite used for sorting the SpriteMask."* 一般选 **Center** 就够。
- ⚠️ 它只影响**遮罩自身的排序位置**，**不改变**遮罩的形状 / 区域。

---

## 四、易错点排查

| 现象 | 先查什么 |
| :-- | :-- |
| 遮罩图放上去了，但什么都没发生 | 目标 Sprite Renderer 的 `Mask Interaction` 是否还是默认 `None` |
| 找不到遮罩在哪（图看不见） | 选中遮罩对象看 Scene 轮廓；Scene 视图打开 `Sprite Mask` 叠加显示 |
| 精灵整个消失了 | 它的 `Mask Interaction` 是 Inside / Outside，但当前没有遮罩作用于它（没重叠，或被 Custom Range 排除） |
| 场景里别的精灵也被裁了 | 遮罩默认全局生效；用 `Custom Range` 或 `SortingGroup` 隔离 |
| 圆形遮罩边缘多出一圈毛边 | `Alpha Cutoff` 不合适，或遮罩图改成硬边 |

---

## 五、背诵版小结

1. **Sprite Mask = 精灵遮罩**：隐藏 / 显示精灵的一部分；遮罩图只是"模具"，自己不渲染。
2. 创建：`GameObject > 2D Object > Sprite Mask`（Hierarchy 右键同路径）；对象自带 `SpriteMask` 组件（继承 Renderer）。
3. 生效前提：目标挂 **Sprite Renderer** 且 `Mask Interaction` ≠ None；`None` 完全不交互。
4. 三种模式：`None` / `Visible Inside Mask`（窗口内可见）/ `Visible Outside Mask`（窗口外可见）。
5. 遮罩形状由遮罩图的 **alpha** 决定：不透明处 = 显示区，透明处 = 不显示区（与 RGB 颜色无关）。
6. `Alpha Cutoff`：0–1，默认 **0.2**；`alpha < 阈值` 不算遮罩区，`alpha ≥ 阈值` 算。用于半透明 / 渐变边。
7. `Custom Range`：不勾 = 全部排序层生效；勾选 = 只影响 **`Back ≤ 目标排序值 < Front`** 的精灵（先比 Sorting Layer，再比 Order in Layer）。
8. **Front 不含**：Front = New Layer / 5 时，新层 Order 0–4（不含 5）与 Default 全层都在范围内；低于 Back（如 -1）不在。
9. `Sprite Sort Point`：Center / Pivot，只决定排序时取遮罩图的哪个点，不改遮罩区域。
10. 典型用例：矩形原图 + 圆形遮罩 = 圆头像；遮罩默认全局生效，多遮罩隔离用 `Custom Range` / `SortingGroup`。

---

## 六、内容正确性核查（权威资料验证）

> **核查基准：Unity 2022.3（规则3：先核 2022.3，无误即停）。** 本课核心说法与 2022.3 一致，**未发现需要回查 2019.4 的实质差异**；仅就手册字段名与实测/源码的出入单独说明。结论分：**正确** / **正确（教学简化）** / **需修正或补充** / **未核实（实现细节）**。

| 序号 | 课程 / AI 总结中的说法 | 核查结论 | 依据与说明 |
| :--: | :-- | :--: | :-- |
| 1 | Sprite Mask 是精灵遮罩，用来隐藏 / 显示精灵的一部分 | 正确 | 2022.3 手册：*"Sprite Masks are used to either hide or reveal parts of a Sprite or group of Sprites."* |
| 2 | 只对精灵起作用，需配合 Sprite Renderer | 正确 | 手册：*"The Sprite Mask only affects objects using the Sprite Renderer Component."*；API 描述另写 *"masking Sprites and Particles"* |
| 3 | 遮罩对象上"挂载了一个脚本" | 正确（用词修正） | 是组件 `SpriteMask : Renderer`，非 MonoBehaviour；新建对象带 Transform + Sprite Mask |
| 4 | 创建：右键 → 2D Object → Sprite Mask | 正确 | 手册：*"select from the main menu GameObject > 2D Object > Sprite Mask."* |
| 5 | 遮罩图本身在场景里看不到，只见轮廓 | 正确 | 手册：遮罩对象 *"will not be visible in scene… only the resulting interactions"*；*"To view Sprite Masks in the scene, select the Sprite Mask option in the Scene Menu."* |
| 6 | 默认不产生遮罩，要去 Sprite Renderer 改交互选项 | 正确 | 手册：*"Sprite Masks are always in effect. Sprites to be affected… need to have their Mask Interaction set…"*；`SpriteMaskInteraction.None`：*"The sprite will not interact with the masking system."* |
| 7 | 两个选项：遮罩内部显示 / 遮罩外部显示 | 正确 | 2022.3 枚举 `None / VisibleInsideMask / VisibleOutsideMask`；手册正文仍用旧称 Visible Under Mask / Not Visible Under Mask，语义相同 |
| 8 | 遮罩范围由遮罩图决定；有颜色处生效、透明处不生效 | 正确（教学简化） | `SpriteMask.sprite`：*"The Sprite used to define the mask."*；实际由 **alpha 通道 + alphaCutoff** 决定，与 RGB 颜色无关 |
| 9 | 遮罩图可用 Unity 图像工具生成，也可由美术出图 | 正确（工程做法） | 官方只要求"指定一张 Sprite 作遮罩"，不限来源；与第 15 课 Sprite Creator 自洽 |
| 10 | Alpha Cutoff：设 0.2 则 alpha<0.2 不显示；设 1 则小于 1 不显示 | 正确 | API：`alphaCutoff` *"minimum alpha value used by the mask to select the area of influence"*；2022.3 源码为 0–1 滑块，手册界面图示默认 **0.2**；"≥ 阈值生效"的等号方向官方未逐字写明 |
| 11 | 勾选自定义范围后出现 Back / Front 两组排序层设置 | 正确（以实际界面为准） | 2022.3 源码 `SpriteMaskEditor.cs`：`Custom Range` 勾选后绘制 `Front`、`Back`（各含 Sorting Layer + Order in Layer）。⚠️ 2022.3 手册该页文字/截图却写 *"Range Start / Range End（Mask All / Custom）"*，与 2022.3 实际 Inspector 不符，按实际界面记 |
| 12 | 生效规则：目标排序 ≥ Back 且 < Front | 正确（课堂实测） | API：`frontSortingLayerID` = *"start of the custom range"*，`backSortingLayerID` = *"end of the custom range"*，`isCustomRangeActive` = *"Mask sprites from front to back sorting values only."*；官方未逐字给开闭区间，按课堂演示 `[Back, Front)` 记 |
| 13 | 新排序层层级始终高于默认层；Front 设为新层后 Default 层任意序号都在范围内 | 正确 | Sorting Layer 先后为主序，同层内才比 Order in Layer；新层排在 Default 之后 → 更高；课堂演示自洽 |
| 14 | 课程 / AI 总结：Front = New Layer 5 时 "New Layer 0 到 5 都能被影响" | **需修正（边界）** | 按 `[Back, Front)`，Front 本身不含 → New Layer **0–4** 在内，**5 不在内**；Default 全层仍全部在内 |
| 15 | 不设置 Custom Range 时遮罩对所有符合条件的精灵全局生效 | 正确 | API：*"By default it will mask all Sorting Layers."*；手册：*"By default the mask will affect all sorting layers behind it (lower sorting order)."* |
| 16 | 最后一个参数是 Sprite Sort Point，Center / Pivot，之前讲过不赘述 | 正确 | API `spriteSortPoint`：*"Determines the position of the Sprite used for sorting the SpriteMask."*；2022.3 源码 Inspector 最后一项 `Sprite Sort Point` |
| 17 | AI 总结："排序锚点影响遮罩区域与精灵相对位置的判定逻辑" | **需修正（表述偏差）** | 官方只定义它决定遮罩自身的排序位置，不改变遮罩区域；"排序锚点"非官方名，正名 **Sprite Sort Point** |
| 18 | AI 总结："本质是基于 Stencil Buffer 的可视化裁剪工具" | 未核实（实现细节） | 2022.3 手册未直述其模板缓冲实现；作理解性说法即可，不作考点 |
| 19 | AI 总结补充：SortingGroup 内遮罩局部生效 | 正确（超出本课） | API：*"If a SortingGroup is present, it will act local to the SortingGroup."*；手册也把 Sorting Group 列为隔离遮罩影响的方法 |
| 20 | 转写 / 拼写：Spread Mask、spread musk、Spread Short Point | 需修正（转写） | 正名 **Sprite Mask** / **Sprite Sort Point**；AI 总结全篇沿用 "Spread Mask"，复习以 Sprite Mask 为准 |

**核查小结**：本课**没有版本差异**，2019.4 与 2022.3 的 Sprite Mask 组件参数（`Sprite` / `Alpha Cutoff` / `Custom Range` 的 `Front`·`Back` / `Sprite Sort Point`）与 `Mask Interaction` 行为一致，可放心按课堂口径记。需要精修的只有 3 处：

1. 遮罩区由 **`alpha ≥ Alpha Cutoff`** 决定，不是"有颜色 / 亮"；
2. 范围是 **`[Back, Front)`**，Front 不含（`New Layer 5` 的例子实际是 0–4）；
3. 2022.3 手册的 `Range Start / Range End` 文案与实际 Inspector 不符，**按 `Custom Range` + `Front / Back` 记**。

> **核查参考来源**（检索于 2026-12-24）
> - Sprite Masks 手册 2022.3（定位、创建路径、遮罩不可见、Mask All/Custom、Sorting Group 隔离）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-SpriteMask.html
> - Scripting API SpriteMask 2022.3（`alphaCutoff`、`front/back`、`isCustomRangeActive`、`spriteSortPoint`、SortingGroup 局部生效）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SpriteMask.html
> - Scripting API SpriteMaskInteraction 2022.3（None / VisibleInsideMask / VisibleOutsideMask）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SpriteMaskInteraction.html
> - UnityCsReference 2022.3 `SpriteMaskEditor.cs`（实际 Inspector：Custom Range / Front / Back / Sprite Sort Point；Alpha Cutoff 为 0–1 滑块）：https://github.com/Unity-Technologies/UnityCsReference/blob/2022.3/Modules/SpriteMaskEditor/Editor/Managed/SpriteMaskEditor.cs
> - Tags & Layers 手册 2022.3（Sorting Layers 列表与新增）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-TagManager.html

---

**相关笔记**：[[13-SpriteRenderer精灵渲染器]]（Mask Interaction · Sprite Sort Point · 排序层）· [[15-SpriteCreator精灵创造者]]（用自带图形当遮罩图）· [[学习笔记规则]]
