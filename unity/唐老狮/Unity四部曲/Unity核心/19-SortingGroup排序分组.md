> 课程：《Sorting Group · 排序分组》· 主讲：唐老师（Unity 核心 · 2D Sprite 系列）
> 用途：复习提纲 | 定位：**给一整层 / 一整个角色套一块"父级排序牌"**——组内各凭本事（子物体自己的 Sorting Layer / Order in Layer），组外只认招牌（Sorting Group 自己的排序值） | 核查基准：**Unity 2022.3**
> 承接：[[13-SpriteRenderer精灵渲染器]]（Sorting Layer / Order in Layer / Z 轴）→ [[17-SpriteMask精灵遮罩]]（SortingGroup 内的遮罩只在本组内生效）→ 本课
> 版本差异：2022.3 的 Sorting Group **新增 `Sort At Root` 选项**（2019.4 没有），其余参数与规则两版一致；本课知识点偏理论，**无练习题**。

---

## 一、本课速览

```
Sorting Group（排序分组）
├── 知识点一：是什么 → 把多个精灵打成一个组，整组当成"单个游戏对象"参与排序
├── 知识点二：怎么用（课堂演示）
│   ├── 空物体 top / meet / bot 当上 / 中 / 下三层，各挂 Sorting Group
│   ├── Order in Layer 设 2 / 1 / 0 → 三组先后立现
│   ├── 子精灵自己的 Sorting Layer 再高（如 new layer）也压不过父组
│   ├── 往组里继续塞图 → 全部自动归该层（前景 / 角色 / 背景 / 远景）
│   └── 可嵌套：组里还能套组 → 口诀"每层管自己"
└── 知识点三：注意事项
    ├── ① 先排子、再排父；同层才互相比
    ├── ② 挂 Sorting Group 的预制体多实例：不改 Order in Layer 前后不确定
    └── ③ 排序优先级高于 Z 轴；同一组内子物体各自的 Z 不参与排序
```

> 一句话记忆：**组与组之间只比 Sorting Group 自己的排序值；组内才轮到子物体自己的 Sorting Layer / Order in Layer 说话；嵌套时"每层管自己，父级优先"。**

---

## 二、知识点一：Sorting Group 是什么

| 项目 | 内容 |
| :-- | :-- |
| 名字 | **Sorting Group** = 排序分组（文稿转写为 `shooting group / shorting group`，AI 总结沿用 `Shooting Group`，正名 Sorting Group） |
| 定义 | 把多个带渲染器的对象归成一组，**整组一起排序**；主要服务于需要分层的 2D 游戏做整体层级控制 |
| 官方原话 | 手册：*"Unity renders Sprite Renderers in the same Sorting Group together, **as if they are a single GameObject**."*；API：*"ensure that all Renderers within the GameObject's **descendants** will be sorted and rendered together."* |
| 生效方式 | 把组件挂在**父对象**上 → 它自身及**所有后代**的 Renderer 都归入这个排序组（不必给每个子物体挂） |
| 组内怎么排 | 按每个子渲染器**各自的 Sorting Layer → Order in Layer** 排；这些子级排序值**只在组内比较**，不与组外任何渲染器比较 |
| 组间怎么排 | 拿这个 Sorting Group 自己的 **Sorting Layer → Order in Layer**，和其他组 / 普通渲染器比较 |
| 官方典型用例 | 一个角色由多个 SpriteRenderer 拼成（头、手、身体…）；多个克隆重叠时部件会交错（A 的手跑到 B 的身体前）→ 给角色根对象挂 Sorting Group，整条分支一起排，部件永不与别的角色交错 |
| 官方补充 | 排序组可嵌套；**排序组与渲染器合计上限 4096**（2022.3 API 描述）；组内子 Particle System 也作为组内渲染器一起排 |

```
不加 Sorting Group：           加 Sorting Group：
 A 的手 ── 可能插到 B 身前     A 角色（Sorting Group, Order 1）  ← 整块压住
 B 的手 ── 可能插到 A 身后     B 角色（Sorting Group, Order 0）
 身体/手 交错，画面穿帮          组内部件仍按各自 Order 排，但两组之间绝不穿插
```

---

## 三、知识点二：Sorting Group 的使用（课堂演示复现）

### 3.1 搭三个"层"父对象

1. 新建空物体，`Reset` 位置，命名 **`top`**；`Ctrl+D` 复制改 **`meet`**（中）；再 `Ctrl+D` 改 **`bot`**（下）→ 相当于上 / 中 / 下三层；
2. 三个对象都加 **Sorting Group** 组件（`Add Component → Sorting Group`；2022.3 手册路径：`Component > Rendering > Sorting Group`）；
3. 设排序值：**`bot` = 0、`meet` = 1、`top` = 2**。

| 参数（2022.3） | 作用 | 课堂设置 |
| :-- | :-- | :-- |
| **Sorting Layer** | 整组所在排序层，决定组与组 / 组与普通渲染器的大顺序 | 保持 `Default` |
| **Order in Layer** | 同排序层内的先后；数值**小的先渲染（靠后）**，大的后渲染（靠前） | `bot 0 / meet 1 / top 2` |
| **Sort At Root** ⚠️ | 2022.3 新增：嵌套组勾选后**忽略所有父排序组**，直接参与根级排序 | 课程（2019.4）无此项，见第四节 |

### 3.2 子精灵归组：父组决定跨组前后

把图拖进三个空物体下当子物体（课堂：底层 `bot` 放 `pig`、中层 `meet` 放 `day`、上层 `top` 放 `dang`，名称据 AI 整理）→ 画面上 **dang 最前、day 居中、pig 最后**。

| 课堂操作 | 现象 | 原因 |
| :-- | :-- | :-- |
| 三组 Order = 2 / 1 / 0 | 上、中、下三张图按组分开 | 组间只比 Sorting Group 自身的 Sorting Layer / Order in Layer |
| 把最底层 `pig` 的 **Sorting Layer 改成 `new layer`**（比 Default 高） | 仍被 `top`、`meet` 的图压住 | 子物体的排序层只在**组内**有效，跨组比较只看父组 |
| 在 `bot` 下继续拖地形等更多图 | 全部显示在最底层 | 同一父组的所有后代都归这一组，整层统一控制 |

### 3.3 为什么要它：2D 场景固定分层

```
屏幕
┌────────────────────────────────────────┐  top / 前景组（Order 2）—— 永远最前
│  前景：植物、箱子、前景图                  │  玩家怎么走都会被它挡住
├────────────────────────────────────────┤  meet / 角色组（Order 1）
│  角色：玩家                               │  永远被前景挡、永远在背景前
├────────────────────────────────────────┤  bot / 背景组（Order 0）—— 永远最后
│  背景：阳光天空 → 树林（可再分小组）        │
└────────────────────────────────────────┘
```

- **没有 Sorting Group**：得逐个设每个游戏对象的 Z 轴或 Sorting Layer / Order in Layer，对象一多非常麻烦；
- **有 Sorting Group**：把场景拆成前景 / 角色 / 背景（甚至更细的远景）几个父对象，各自挂组；新内容挂到对应父对象下就"自动归层"——前景永远最前，玩家永远压在背景之上、被前景挡住。

### 3.4 嵌套排序组：每层管自己

子对象自己也能挂 Sorting Group（组里套组）。只需记两句话：

1. **每层管自己**：同一级的组 / 同一组的子物体之间自行比较，不管别人家的子对象；
2. **父级优先于子级**：先把子组内部排完 → 子组再以"一个整体"的身份，和它所在父组里的其他渲染器 / 子组比较；父组再和父组自己的同级比。

```
meet（Sorting Group, Order 1）
├── 玩家        （SpriteRenderer, Order 0）  ┐ 在 meet 组内比较：
└── 武器组       （Sorting Group, Order 1）  ┘ 武器组 Order 1 > 玩家 0 → 武器在前
                                        ↑ 先排武器组内部，再拿它和玩家比；top / bot 不参与
```

**课堂验证（`bot` 组内）**

| 操作 | 现象 | 原因 |
| :-- | :-- | :-- |
| `pig` 改 `new layer`，`bot` 下新加一张 `Default` 图，把新图 Order 改多大 | 新图**始终在 `pig` 后面** | 同组内比各自的 Sorting Layer / Order：层优先级高于层内 Order |
| 把两者改到同一排序层，调 Order：`pig` 改 1 | `pig` 跑到前面 | 同层内 Order 数值大者靠前 |
| 再把另一张图 Order 改成 2 | 另一张又跑到最前 | 同上 |

---

## 四、知识点三：注意事项

### 4.1 先子后父，同层互比

- 排序顺序：**先排子排序组自己的子对象 → 再以父组整体身份和同级比较**；同层和同层比，父级优先于子级。
- 记忆：**先内后外、每层管自己**。

### 4.2 预制体（Prefab）多实例：必须手动给不同 Order in Layer

- 把挂了 Sorting Group 的对象做成预制体，场景里放 N 个实例 → 每个实例都带相同的 Sorting Layer + Order in Layer → **渲染优先级相同**，谁在前不确定，容易交错穿帮；
- 解决：**给每个实例（或每个预制体变体）的 Sorting Group 设不同的 Order in Layer**，显式决定前后。
- 官方原话：同层同 Order 的多个 Prefab *"render in inconsistent ways, because they have the same priority in the Render Queue"* → *"give each Prefab's Sorting Group component a **unique Order in Layer value**."*

### 4.3 排序优先级高于 Z 轴

| 比较对象 | 排序依据（优先级从高到低） |
| :-- | :-- |
| 普通（未成组）2D 渲染器 | Sorting Layer → Order in Layer → …→ **Distance to Camera（Z / 离摄像机远近）** |
| 不同 Sorting Group 之间 | 各自组的 Sorting Layer → 各自组的 Order in Layer →（与普通渲染器同样参与全局排序） |
| **同一个 Sorting Group 内部** | 各子渲染器自己的 Sorting Layer → Order in Layer；⚠️ **各自的 Z / 距离不参与**——整组共用按**根对象位置**算出的一个 Distance to Camera |

- 课堂原话：即使 Z 轴在别人前面，只要层级比对方低，始终显示在对方后面；一切以排序层 / 排序组为主。
- 补充：组内想调前后，**调 Sorting Layer 或 Order in Layer**，别去挪子物体的 Z（不生效）。

### 4.4 2022.3 新增：Sort At Root（版本差异）

- 2019.4 的 Sorting Group 只有 `Sorting Layer`、`Order in Layer` 两项；**2022.3 多了 `Sort At Root` 勾选项**（API：`sortAtRoot`）。
- 作用：嵌套组原本只能在自己的父组范围内排；勾选后**忽略所有父排序组**，直接拿去和根级别（全局）的其他渲染器 / 排序组比较——不用改 Hierarchy 的父子关系。未勾选的子孙仍归它管。
- 课堂（2019.4 工程）未讲此功能；在自己 2022.3 里做嵌套组需要"跳出父组"时再用。

---

## 五、易错点排查

| 现象 | 排查方向 |
| :-- | :-- |
| 把子精灵的 Sorting Layer 调到最高，还是被别组压住 | 它在 Sorting Group 里：跨组只比父组的排序值，改子物体的排序层无效 |
| 组内两个子精灵调 Z 没用 | 同一组内各自 Z 不参与排序；改用 Sorting Layer / Order in Layer |
| 同一个 Prefab 放了好几个，前后偶尔乱 | 各实例 Sorting Group 的 Order in Layer 没设不同值 |
| 嵌套组把子组排到父组外面去了 | 组内排序只在本组范围生效；真要跳级用 2022.3 的 `Sort At Root` |
| 场景层级一改就乱（桌椅、角色、前景互相压） | 用空父物体 + Sorting Group 做固定分层（前景 / 角色 / 背景） |

---

## 六、背诵版小结

1. **Sorting Group = 排序分组组件**，挂在父对象上，让**自身及所有后代 Renderer** 一起排序，整组视作"单个 GameObject"。
2. 添加：`Add Component → Sorting Group`（2022.3 手册：`Component > Rendering > Sorting Group`）；核心参数 **Sorting Layer + Order in Layer**，2022.3 另有 **Sort At Root**。
3. **组间**：只比 Sorting Group 自己的 Sorting Layer（主序）→ Order in Layer（同层，数值小先渲染靠后、大靠前）。
4. **组内**：按每个子渲染器各自的 Sorting Layer → Order in Layer 排；子级排序只在组内有效，跨组不算数。
5. 课堂：`top / meet / bot` 的 Order = 2 / 1 / 0；`bot` 里的 `pig` 改 `new layer` 仍被压；同组同层时 Order 大者在前。
6. **用途**：2D 场景固定分层（前景 / 角色 / 背景 / 远景）和多部件角色整体排序；新图挂对应父对象即自动归层，不用逐个设 Z / 排序层。
7. **嵌套**：每层管自己；先子后父；父级优先于子级。2022.3 勾 `Sort At Root` 可让嵌套组忽略父组、直接参与根级排序（2019.4 无）。
8. **注意事项①**：先排子对象，再以父组身份和同级（同层）比较。
9. **注意事项②**：挂 Sorting Group 的预制体在场景有多个实例时，必须给每个实例设不同 Order in Layer，否则优先级相同、前后不确定。
10. **注意事项③**：排序优先级高于 Z 轴；普通渲染器才在同层同 Order 时比 Z；**同一排序组内子物体各自 Z 不参与排序**（整组共用根对象位置算出的距离）。

---

## 七、内容正确性核查（权威资料验证）

> **核查基准：Unity 2022.3（规则3：先核 2022.3）。** 本课核心说法与 2022.3 一致；发现 1 处字段差异（2022.3 新增 `Sort At Root`）与 1 处需补充的口径（组内 Z 轴），已针对差异回查 2019.4。结论分：**正确** / **正确（教学简化）** / **需修正或补充** / **版本差异**。

| 序号 | 课程 / AI 总结中的说法 | 核查结论 | 依据与说明 |
| :--: | :-- | :--: | :-- |
| 1 | Sorting Group 是排序分组，对多个精灵图片分组、整体排序 | 正确 | 2022.3 手册：*"Sorting Groups allow you to group GameObjects with Sprite Renderers together, and control the order in which they render their Sprites."* |
| 2 | Unity 将同一排序组中的精灵一起排序，就像单个游戏对象 | 正确 | 手册：*"as if they are a single GameObject"*；2D Sorting 页："All Renderers within the same Sorting Group share the same Sorting Layer, Order in Layer, and Distance to Camera" |
| 3 | 组件挂在父对象上即可，子对象的图都归它管 | 正确 | 手册：*"Unity applies the same Sorting Group to all child GameObjects"*；API：*"all Renderers within the GameObject's descendants"* |
| 4 | 子精灵自己的 Sorting Layer / Order in Layer 在组与组之间不影响，跨组只看父组 | 正确 | API：后代 *"are only sorted against other descendants of the SortingGroup and not with any renderers outside of it. The SortingGroups, together with other renderers, are sorted using the SortingLayer and Renderer.sortingOrder."* |
| 5 | 创建 top / meet / bot 三个空物体，各挂 Sorting Group，Order 设 2 / 1 / 0 | 正确 | 手册组件加挂路径 `Component > Rendering > Sorting Group`；Order in Layer *"queues Renderers with lower values first… appear before Renderers with higher values"*（大的靠前）；课堂演示自洽 |
| 6 | 把三张图拖入三个组，呈现上中下三层；把 `bot` 里的 `pig` 改 `new layer` 仍被压住 | 正确 | 与第 4 行官方口径一致；属课堂实测，逻辑自洽 |
| 7 | 支持嵌套，组里还能有组；"每层管自己"、先子后父 | 正确 | 手册 Nested Sorting Groups：*"Unity sorts Renderers within a nested Sorting Group first, before their parent… the innermost child Groups first, before their respective parents."* |
| 8 | 同组内同层时，靠子物体 Order in Layer 调前后（数值大在前） | 正确 | 手册：*"Unity sorts all Renderers within the same Sorting Group by their individual Sorting Layer and Order in Layer Renderer properties."* |
| 9 | 一个组可无限制继续加图；2D 场景按前景 / 角色 / 背景 / 远景分层管理 | 正确（教学用法） | 官方用例同向（多 Sprite 角色整组排序）；"4096"上限见第 14 行 |
| 10 | AI 总结把"UI"列入前景层 | 补充（非课程原话） | 课程只提植物 / 箱子 / 前景图；UI 一般由 Canvas 自身排序管理，属 AI 自行增补，复习以课程为准 |
| 11 | 挂 Sorting Group 的预制体多实例间，必须改 Order in Layer 决定前后 | 正确 | 手册 Using Sorting Groups：相同 Sorting Layer / Order 的多个 Prefab *"render in inconsistent ways, because they have the same priority in the Render Queue"* → *"give each Prefab's Sorting Group component a unique Order in Layer value."* |
| 12 | 排序层级优先于 Z 轴；Z 再靠前、层级低也显示在后 | 正确 | 2D Sorting 页优先级：Sorting Layer and Order in Layer 排在 Distance to Camera 之前 |
| 13 | AI 总结："仅当它们属于**同一 Sorting Group 且 Order in Layer 相同**时，Z 轴才作为最终排序依据"；课程："同层时 Z 轴可影响" | **需修正 / 补充** | 对普通非成组渲染器：同 Sorting Layer 且同 Order 才比 Distance to Camera（Z）→ 课程一般说法成立；但**同一 Sorting Group 内**手册明确：*"Unity does not consider each Renderer's individual Distance to Camera property during this sorting process"*，整组按根对象位置共用同一距离 → 组内子物体各自 Z 不参与排序，AI 该句不成立 |
| 14 | 组件参数与上限 | **版本差异（2022.3 vs 2019.4）** | 2022.3 新增 **`Sort At Root` / API `sortAtRoot`**：*"Ignores any parent SortingGroup and sorts this and its descendant Renderers against other Renderers at the root level."*；2019.4 属性表仅有 Sorting Layer、Order in Layer，无此项。另 2022.3 API 注明"排序组与渲染器合计上限 4096"，2019.4 API 文本未见该句 |
| 15 | 转写 / 拼写：Shooting Group、shorting group、副对象、`control+D`、预设体 | 需修正（转写） | 正名 **Sorting Group**、父对象、`Ctrl+D`、预制体（Prefab）；AI 总结正文仍写 "Shooting Group"，复习以 **Sorting Group** 为准 |

**核查小结**：

- 本课**只有一处版本差异**：2022.3 的 Sorting Group 多了 **`Sort At Root`**（2019.4 无，课程未讲）；其余参数（Sorting Layer / Order in Layer）、嵌套规则、预制体建议两版一致，放心按课堂记。
- 需要补一句官方口径：**同一 Sorting Group 内，子物体各自的 Z / 距离不参与排序**（整组共用根对象位置算出的距离）；老师"同层时 Z 才影响"是对普通渲染器成立，AI 总结把它套到"同一组内"不准确。
- 其余核心结论（组间比父组、组内比子级排序、每层管自己、预制体必须区分 Order in Layer）均与官方手册逐条吻合。

> **核查参考来源**（检索于 2026-12-24）
> - Sorting Groups 手册 2022.3（定义、组件路径、Sorting Layer / Order in Layer / Sort At Root、组内排序、嵌套、Sort At Root 说明、Prefab 多实例建议）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-SortingGroup.html
> - Scripting API SortingGroup 2022.3（后代渲染器整体排序、仅与组内比较、嵌套、`sortAtRoot`、4096 上限）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rendering.SortingGroup.html
> - 2D Sorting 手册 2022.3（排序优先级：Sorting Layer / Order in Layer 先于 Distance to Camera；组内共享 Distance to Camera）：https://docs.unity3d.com/2022.3/Documentation/Manual/2DSorting.html
> - Sorting Groups 手册 2019.4（属性表仅 Sorting Layer、Order in Layer；组内不考虑各自距离）：https://docs.unity3d.com/2019.4/Documentation/Manual/class-SortingGroup.html
> - Scripting API SortingGroup 2019.4（无 `sortAtRoot` 属性）：https://docs.unity3d.com/2019.4/Documentation/ScriptReference/Rendering.SortingGroup.html

---

**相关笔记**：[[13-SpriteRenderer精灵渲染器]]（Sorting Layer / Order in Layer / Z 轴）· [[17-SpriteMask精灵遮罩]]（SortingGroup 内遮罩局部生效）· [[学习笔记规则]]
