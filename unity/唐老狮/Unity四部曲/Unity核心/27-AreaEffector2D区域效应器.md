> 课程：《Area Effector 2D · 区域效应器》· 主讲：唐老师（Unity 核心 · 2D 物理系统 · 效应器专题）
> 用途：复习提纲 | 定位：**在指定区域内持续给目标施力**——方向（`Force Angle`）、大小（`Force Magnitude`）、随机（`Force Variation`）、作用点（`Force Target`）+ 阻力 | 核查基准：**Unity 2022.3**
> 承接：[[26-ConstantForce2D恒定力]]（上一课：整体持续给刚体加力）→ 本课：**划定一块区域**，对象进区域才受力 | 下节：浮力效应器（本课只开题）
> ✅ 本课**无版本差异**（2022.3 与 2019.4 面板、释义一致）。⚠️ 纠偏 3 处：① `Force Variation = 5` 是 **10~15**（官方：0~Variation 的随机值**加到** Magnitude 上，AI 的 `[5,15]` 错）；② 关闭 `Use Collider Mask` 不是"所有层必受影响"，而是改用**全局碰撞矩阵**；③ 非 Trigger 区域**仍生效**，只是仅在"接触"时施力（Inspector 仍会警告）。

---

## 一、本课速览

```
2D 物理系统 · 效应器（Effectors 2D）
├── ① 2D 效应器是什么 → 配合 Collider 2D，让 GameObject 在接触/重叠时产生特殊物理作用力
│     可快捷实现：传送带、互斥、吸引、漂浮、单向碰撞……
│     本质：一类"产生特殊物理效果"的组件（调节参数即可）
├── ② 五种 2D 效应器（2022.3）
│   ├── Area Effector 2D   区域效应器 ← 本课详解：区域内按角度/大小施力
│   ├── Buoyancy Effector 2D 浮力效应器   （模拟浮力/流体流动/流体阻力；本课末尾开题）
│   ├── Point Effector 2D  点效应器       （以某点吸引/排斥）
│   ├── Platform Effector 2D 平台效应器   （单向平台等）
│   └── Surface Effector 2D 表面效应器    （传送带）
└── ③ 区域效应器三件套：区域对象（Sprite 可视化 + Collider 2D 勾 Used By Effector / Is Trigger）+ Area Effector 2D 组件
      参数：Use Collider Mask / Collider Mask · Use Global Angle / Force Angle · Force Magnitude / Force Variation
            · Force Target · Drag / Angular Drag
```

> 一句话记忆：**区域效应器 = "风洞"——进了区域才受力；`Force Angle` 管方向（0→+X、90→+Y、180→−X）、`Force Magnitude` 管大小（默认 10）、`Force Variation` 是 0~值 的加值、`Force Target` 管"推质心（不转）还是推碰撞器（可能转）"、`Use Global Angle` 管"看世界还是看自己"、`Use Collider Mask` 管"对哪些层吹"；区域碰撞器记得勾 `Used By Effector` + `Is Trigger`。**

---

## 二、知识点一：2D 效应器是什么

| 项目 | 内容 |
| :-- | :-- |
| 官方定义 | *"Use Effector 2D components with Collider 2D components to direct the forces of physics when GameObjects colliders come into contact with each other."*（配合 `Collider 2D` 来引导物理力） |
| 课堂通俗说法 | 配合 2D 碰撞器一起使用，让游戏对象在相互接触/进入时产生**特殊物理作用力**；本质是一类"产生特殊物理效果"的组件/脚本 |
| 典型效果 | **传送带、互斥、吸引、漂浮（浮力）、单向碰撞** 等 |
| 实现方式 | 添加对应效应器组件 → 调参数即可（不必自己写受力逻辑） |
| 五种 2D 效应器 | ① 区域效应器 `Area Effector 2D` ② 浮力效应器 `Buoyancy Effector 2D` ③ 点效应器 `Point Effector 2D` ④ 平台效应器 `Platform Effector 2D` ⑤ 表面效应器 `Surface Effector 2D` |
| 本课范围 | 本课重点讲**区域效应器**；文稿末尾刚引入浮力效应器即结束（其它效应器后续课再讲） |

**五种效应器一览（官方 Effectors 2D 页 + 课堂）**

| 效应器 | 官方用途（Manual） | 本课 |
| :-- | :-- | :-- |
| `Area Effector 2D` 区域效应器 | 在区域内任意变化力与角度大小（*"arbitrarily vary force and angle magnitude"*） | ✅ 详解 |
| `Buoyancy Effector 2D` 浮力效应器 | 模拟浮力、流体流动、流体阻力（*"simulate buoyancy, fluid flow and fluid drag"*） | 仅开题 |
| `Point Effector 2D` 点效应器 | 以某点为源吸引或排斥（*"attract or repulse against a given source point"*） | 后续 |
| `Platform Effector 2D` 平台效应器 | 平台行为，如单向碰撞（*"one-way collisions"*） | 后续 |
| `Surface Effector 2D` 表面效应器 | 做传送带（*"create conveyor belts"*） | 后续 |

---

## 三、知识点二：区域效应器（Area Effector 2D）

### 3.1 官方定位

| 项目 | 内容 |
| :-- | :-- |
| 作用 | 在**自身挂载的 Collider 2D 定义的区域内**，当其他（目标）Collider 2D 进入/接触时**施加力** |
| 可配置 | 力的**角度**、**大小**、**大小的随机变化**；还可以施加**线阻力（Drag）**和**角阻力（Angular Drag）**让刚体减速 |
| 区域形状 | 由所挂 `Collider 2D` 决定（课堂用 `Box Collider 2D` 做方形区域） |

### 3.2 课堂实操流程（复用 `lesson 10` 练习题场景）

> 课堂直接在 `lesson 10/exercises` 场景上做（该场景已有角色左右移动 + 跳跃），省得重写角色控制代码。

| 步骤 | 操作 | 说明 / 现象 |
| :--: | :-- | :-- |
| 1 | 打开 `lesson 10` 文件夹下练习场景 | 已有角色（Player + Rigidbody 2D + 碰撞器 + 移动脚本） |
| 2 | 新建 2D 对象（Sprite）表示"区域"，选**白色方形**图，拉大成方形 | 用来可视化区域范围 |
| 3 | 改颜色/透明度为**半透明**，把排序层级调大（如 10） | 让区域显示在最上层、角色透出来但能看见范围 |
| 4 | 给区域加 `Box Collider 2D` | 不调参数，盒状碰撞器定义方形区域 |
| 5 | 勾选碰撞器的 **`Used By Effector`** | 勾选后出现**警告**：还没有效应器组件 |
| 6 | `Add Component` 搜 **`Area Effector 2D`** 添加（别加 3D 的） | 警告内容变化：要求把该碰撞器设为 **触发器** |
| 7 | 勾选碰撞器的 **`Is Trigger`** | 警告消失；角色能**进入**区域（不勾会挡住/只在接触时受力） |
| 8 | 运行，控制角色进入区域观察；再逐项改参数 | 见 3.4 ~ 3.8 |

- **为什么必须勾 `Is Trigger`**：课堂解释——对象带刚体，区域不是触发器就会直接**碰撞阻挡**，角色进不去区域；官方：区域碰撞器"通常"设为触发器让其他碰撞器**重叠**进来（不设也仍生效，但只在**接触**时施力）。
- **区域对象不需要**按角色那样配移动脚本/重力；它只是"带碰撞器的区域 + 效应器组件"。

### 3.3 参数总览（2022.3 Inspector，顺序按手册）

| # | Inspector 参数 | API | 默认值 | 含义 | 备注 |
| :--: | :-- | :-- | :--: | :-- | :-- |
| 1 | `Use Collider Mask` | `useColliderMask` | ☑ 勾选 | 是否用下面的 `Collider Mask` 来筛选层；**不勾则改用 Global Collision Matrix**（全局碰撞矩阵） | 不是"无条件所有层" |
| 2 | `Collider Mask` | `colliderMask` | `Everything` | 选择哪些 Layer 的 Collider2D 会被这个效应器作用（取消某层=该层不受影响） | 官方：此 GameObject 自己的层不参与该判断 |
| 3 | `Use Global Angle` | `useGlobalAngle` | ☐ 不勾 | 勾选：`Force Angle` 按**世界（全局）角度**；不勾：按**效应器自身局部角度** | 区域被旋转后区别明显 |
| 4 | `Force Angle` | `forceAngle` | `0` | 施加力的方向角度（度）；课堂实测 **0°→+X（前）、90°→+Y（上）、180°→−X（后）、270°→−Y（下）**，逆时针为正 | 实际方向受上一项影响 |
| 5 | `Force Magnitude` | `forceMagnitude` | `10` | 施加力的大小 | 小于重力时推不动向上 |
| 6 | `Force Variation` | `forceVariation` | `0` | 在 **0 ~ Force Variation** 之间随机取一个值**加到** `Force Magnitude` 上；**可为负**表示随机减小 | 填 5 → **10~15**（不是 5~15） |
| 7 | `Force Target` | `forceTarget` | `Rigidbody` | 力的作用点：`Rigidbody`=刚体**质心**；`Collider`=碰撞器**当前位置** | 选 `Collider` 且碰撞器不在质心 → 产生**扭矩（旋转）** |
| 8 | `Drag` | `drag` | `0` | 施加给区域内刚体的**线阻力**（叠加在刚体自身 Drag 之上） | 官方：额外附加 |
| 9 | `Angular Drag` | `angularDrag` | `0` | 施加给区域内刚体的**角阻力**（叠加在刚体自身 Angular Drag 之上） | 同上 |

> 说明：默认值取自 2022.3 官方手册 Inspector 截图（`AreaEffector2DInspector.png`）与 API；`Force Target` 两个选项来自枚举 `EffectorSelection2D`（`Rigidbody` / `Collider`）。

### 3.4 课堂演示复现 A：方向与大小（Angle / Magnitude）

| 设置 | 运行现象（角色进入区域） | 解释 |
| :-- | :-- | :-- |
| `Angle = 0`，`Magnitude = 10` | 角色在区域内被**持续往前（+X）推** | 力的方向 0° = +X；类似**传送带** |
| `Angle = 90`，`Magnitude = 10` | 角色进入后**看不出动**（因为下方有地面/碰撞器） | 90° = 向上（+Y），但 **10 的力小于重力**，推不起来 |
| `Angle = 90`，`Magnitude = 20` | 角色**向上移动** | 加大到超过重力 → 能顶起来；也验证了 90° 是向上（逆时针） |
| `Angle = 180` | 角色被**向后（−X）推** | 180° = −X 方向 |
| `Angle = 45`，`Magnitude = 10` | 角色只往前、没有明显向上 | 向上的分力不足以抵抗重力 |
| `Angle = 45`，`Magnitude = 30` | 角色**斜向前上方移动**；离开区域后受重力**落回** | 有向前+向上分力；**离开区域就不再受力** → 有类似"浮力"的感觉 |

- 记忆：**角度是从 +X 轴逆时针量的**；0 前、90 上、180 后、270 下。
- `Force Variation` 课堂未单独录现象（可自行试）：`Magnitude = 10` + `Variation = 5` → 每次取 10~15 之间的随机值施加（不是 ± 5 的 5~15）。

### 3.5 课堂演示复现 B：`Use Global Angle`（世界角度 vs 局部角度）

| 场景 | `Use Global Angle` | 现象 |
| :-- | :--: | :-- |
| 区域未旋转，`Angle = 90` | 不勾/勾都一样 | 力都向上（因为此时对象坐标与世界坐标重合） |
| 把**区域对象 Z 轴旋转 90°**，`Angle = 90` | ☐ 不勾（默认） | `Angle` 按**区域自身**的坐标系算：90° 指"自己的 Y 轴"，实际施力方向**跟着区域一起转了**，不再沿世界向上 |
| 同上 | ☑ 勾选 | `Angle` 按**世界坐标系**算：力仍然指向世界 +Y（向上），不受区域旋转影响 |

- 用途：要"风"固定吹向世界某方向 → 勾 `Use Global Angle`；要"风扇/斜传送带"随区域摆放角度一起转 → 不勾。

### 3.6 课堂演示复现 C：`Force Target` 与扭矩（旋转）

| 选项 | 作用点 | 是否产生扭矩 | 说明 |
| :-- | :-- | :--: | :-- |
| `Rigidbody`（默认） | 刚体质心 | **不产生**（官方：*"Applying force here will never generate torque"*） | 只推动、不转 |
| `Collider` | 碰撞器当前位置 | 若碰撞器位置**不在质心** → **产生扭矩**（官方：*"Applying force here can generate torque if the Collider 2D isn't positioned at the center of mass"*） | 可让目标旋转 |

**课堂演示步骤（角色旋转验证）**

| 步骤 | 操作 | 现象 / 说明 |
| :--: | :-- | :-- |
| 1 | 角色原本在 `Rigidbody 2D → Constraints` 勾了 **`Freeze Rotation Z`**，并挂 `Capsule Collider 2D` | 角色不会旋转（做横版角色移动通常要勾，避免打滚） |
| 2 | 为观察扭矩：**取消 `Freeze Rotation Z`**；把 `Capsule Collider 2D` 换成一个 **`Box Collider 2D`** | 胶囊站不稳，盒状更便于演示；换完 Z 轴旋转约束已解除 |
| 3 | 缓慢把角色移入区域（力别太大） | 角色一进入区域就被力**推倒/带转** → 说明刚体解除 Z 约束后会受旋转影响 |
| 4 | 演示完把 `Freeze Rotation Z` 勾回去 | 否则角色东倒西歪、难以用脚本控制移动 |

> **口径补正**：课堂用"角色进区域倒了/转了"说明扭矩；按官方，默认 `Force Target = Rigidbody` 是**在质心施力、效应器本身不会产生扭矩**。要严格复现"效应器扭矩"，应把 `Force Target` 设为 `Collider` 且碰撞器中心偏离质心；课堂现象还叠加了"解除 Z 旋转约束 + 地面推倒"的因素。日常做角色移动建议恢复 `Freeze Rotation Z`，扭矩效果多用于桶/箱子等道具。

### 3.7 课堂演示复现 D：`Use Collider Mask` / `Collider Mask`

| 操作 | 现象 | 结论 |
| :-- | :-- | :-- |
| 默认：`Use Collider Mask` ☑、`Collider Mask = Everything` | 角色（`Default` 层）进入区域受力 | 默认全部层可受作用 |
| 点开 `Collider Mask`，把 `Default` 层**取消勾选** | 角色进入区域**不再受力**；其它被勾选层的对象仍受力 | 遮罩用于"区别对待不同层" |
| 把 `Default` **重新勾上** | 角色恢复受力 | 课堂实测 |
| 取消勾选 `Use Collider Mask` | 不再使用 `Collider Mask`，而是按**全局碰撞矩阵**（Layer Collision Matrix）决定 | ⚠️ 官方口径：*"the Global Collision Matrix will be used as the default for all Collider 2Ds"*；课堂说"所有层都会受影响"只是 Default 场景下的表现，不精确 |

### 3.8 `Drag` / `Angular Drag`

- 二者是**区域内额外附加**的阻力：`Drag` 线阻力、`Angular Drag` 角阻力；官方 API 注明会**叠加在 Rigidbody 2D 自身的 Drag / Angular Drag 之上**，只对区域内的目标生效。
- 课堂："和之前讲刚体的阻力一模一样，就不赘述了。"

### 3.9 应用场景（课堂归纳）

| 用法 | 做法 | 官方对应组件（补充） |
| :-- | :-- | :-- |
| 传送带 | `Angle = 0`，持续沿 +X 推力，角色进入即被推走 | 官方另有 `Surface Effector 2D` 专做传送带；区域效应器属"可模拟" |
| 浮力/上升气流 | `Angle = 90`，`Magnitude > 重力`，向上推；离开区域受重力落回 | 官方另有 `Buoyancy Effector 2D` 模拟浮力/流体；区域效应器可近似 |
| 互斥/吸引 | 用力的方向朝外/朝内推 | 官方 `Point Effector 2D` 以点吸引/排斥；区域效应器可近似 |
| 单向碰撞/平台 | — | 官方 `Platform Effector 2D`（非本课内容） |

---

## 四、易错点排查表

| 现象 | 原因 / 排查 |
| :-- | :-- |
| 加了 Area Effector 2D 完全没效果 | 碰撞器没勾 **`Used By Effector`**；或目标层被 `Collider Mask` 排除；或 `Use Collider Mask` 勾着但遮罩里没勾目标层 |
| 角色走不进区域、被挡住 | 区域碰撞器没勾 **`Is Trigger`**（不勾时只在**接触**瞬间/接触状态施力，不重叠进入）；按提示勾上 |
| 90° 向上却不升 | `Force Magnitude`（默认 10）小于重力；改大到 20/30 再试 |
| 旋转区域后施力方向变了 | `Use Global Angle` 没勾（按局部角度）；想固定世界方向请勾选 |
| `Force Variation` 填 5 以为范围 5~15 | 错：官方是 **0~5 的随机加值**，范围 10~15；要减小请填**负数** |
| 想验证扭矩但物体不转 | `Force Target` 是默认 `Rigidbody`（质心，永不产生扭矩）；需改 `Collider` 且碰撞器中心偏离质心；同时检查 `Constraints → Freeze Rotation Z` 是否勾选 |
| 角色老倒地/打滚不听控制 | 解除 `Freeze Rotation Z` 后角色会被推倒；演示完勾回 |
| 改 `Collider Mask` 没变化 | `Use Collider Mask` 未勾选（走全局碰撞矩阵）；或改错层 |
| 想减速但不知道选哪个阻力 | 区域内额外减速用 `Drag`（平移）/ `Angular Drag`（旋转）；是叠加在刚体自身 Drag 上 |
| 区域对象加不加刚体？ | 区域只需 `Collider 2D` + 效应器组件（课堂未给区域加刚体）；受力对象才需要 `Rigidbody 2D` |
| 找不到 Area Effector 2D | `Add Component` 搜 `Area Effector 2D`（不是 3D 的）；2D 效应器在 `Physics 2D` 分类下 |

---

## 五、版本差异表（2022.3 与 2019.4）

| 项目 | 2019.4 | 2022.3 | 处理 |
| :-- | :-- | :-- | :-- |
| 参数列表与名称 | `Use Collider Mask` / `Collider Mask` / `Use Global Angle` / `Force Angle` / `Force Magnitude` / `Force Variation` / `Drag` / `Angular Drag` / `Force Target` | 同左 | 一致 |
| 参数释义 | 官方手册表述一致（Trigger 建议、Global Collision Matrix 兜底、Force Target 产生扭矩条件） | 同左 | 一致 |
| `Force Variation` | API：0~Variation 的随机值加到 Magnitude；可为负 | 同左 | 一致 |
| 五种 2D 效应器 | 5 种（Area / Buoyancy / Point / Platform / Surface） | 同左 | 一致 |

> 结论：**无版本差异**，按 2022.3 正常记。

---

## 六、背诵版小结

1. 2D 效应器 = 配合 `Collider 2D`、在接触/重叠时产生特殊物理力的组件；能快捷做传送带、互斥、吸引、漂浮、单向碰撞等。
2. 五种：区域（Area）、浮力（Buoyancy）、点（Point）、平台（Platform）、表面（Surface）；本课详讲**区域效应器**。
3. 区域效应器三件套：**区域对象**（Sprite 方形 + 半透明 + 排序调高）＋ `Box Collider 2D` 勾 **`Used By Effector`** ＋ **`Area Effector 2D`**；碰撞器还要勾 **`Is Trigger`**。
4. 官方：区域"通常"设为触发器让对象重叠进入；**非触发器也能生效，但只在接触时施力**。
5. `Use Collider Mask`：勾选后由 `Collider Mask` 选层；不勾则改用**全局碰撞矩阵**（不是一定影响所有层）。
6. `Use Global Angle`：勾 = `Force Angle` 在**世界坐标**；不勾 = **自身局部坐标**（区域旋转后力的方向跟着转）。
7. `Force Angle`：0→+X、90→+Y、180→−X、270→−Y（逆时针）；**默认 0**。
8. `Force Magnitude` 默认 **10**；`Angle=90` 时 10 < 重力推不动，改 20 就上升。
9. `Force Variation` 默认 0：在 **0~Variation** 之间随机取数**加到** Magnitude；填 5 → **10~15**；负数表示随机减小。
10. `Force Target` 默认 **`Rigidbody`**：作用在质心、**不产生扭矩**；选 `Collider` 且碰撞器中心偏离质心 → 产生扭矩（旋转）。
11. 课堂验证旋转：解除 `Freeze Rotation Z` + 胶囊换盒状碰撞器 → 角色进区域被推倒/带转；做完记得勾回 `Freeze Rotation Z`（角色移动一般要锁旋转）。
12. `Drag` / `Angular Drag`：区域内**额外叠加**的线/角阻力（叠加在刚体自身阻力上）。
13. 传送带（`Angle=0` 持续推）与类浮力（`Angle=90` 力 > 重力）都是区域效应器的应用；官方另有专门的 Surface / Buoyancy / Point / Platform 效应器。

---

## 七、内容正确性核查（Unity 2022.3 官方资料）

| # | 说法（课堂文稿 / AI 总结） | 结论 | 依据（Unity 2022.3 官方） |
| :--: | :-- | :-- | :-- |
| 1 | 2D 效应器配合 2D 碰撞器，在接触时产生特殊物理作用力；可做传送带、互斥、吸引、漂浮、单向碰撞等 | ✅ 正确（定位/举例） | Manual Effectors 2D：*"Use Effector 2D components with Collider 2D components to direct the forces of physics when ... colliders come into contact with each other."*；官方五类效应器正好覆盖这五类效果（各效果对应组件见第 18 行） |
| 2 | 共 5 种 2D 效应器：区域、浮力、点、平台、表面 | ✅ 正确 | Manual Effectors 2D 页面表格：`Area Effector 2D` / `Buoyancy Effector 2D` / `Point Effector 2D` / `Platform Effector 2D` / `Surface Effector 2D` |
| 3 | 区域效应器 = 在自身碰撞器定义的区域内，对其他碰撞器施力；可配置角度、大小、大小随机变化、线/角阻力 | ✅ 正确 | Manual Area Effector 2D：*"applies forces within an area defined by the attached Collider 2Ds when another (target) Collider 2D comes into contact with the Effector 2D. You can configure the force at any angle with a specific magnitude and random variation on that magnitude. You can also apply both linear and angular drag forces..."* |
| 4 | 区域碰撞器要勾 `Used By Effector`，并加 `Area Effector 2D` 组件 | ✅ 正确 | Manual Box Collider 2D：`Used by Effector` — *"Enable this if you want the Collider 2D to be used by an attached Effector 2D."*；Area Effector 2D 区域由所挂 Collider 2D 定义 |
| 5 | 必须把碰撞器勾成触发器（`Is Trigger`）才能用 | ⚠️ **半对：推荐/警告 ≠ 绝对必须** | Manual：*"would typically be set as triggers, so that other Collider 2Ds can overlap with it... Non-triggers will still work, but forces will only be applied when Collider 2Ds come into contact with them."*；API 同义（trigger→overlap 施力，非 trigger→仅 contact 施力） |
| 6 | 加 `Used By Effector` 后出现警告，加 `Area Effector 2D` 后提示设 Trigger，勾上警告消失 | ✅ 课堂实测（Inspector 行为） | 官方手册正文说明需 Trigger/建议 Trigger；警告文字属编辑器实测，无手册原文 |
| 7 | `Use Collider Mask` 勾选才出现 `Collider Mask`，用于选择效应器作用哪些层 | ✅ 正确 | Manual：*"The mask used to select specific Layers allowed to interact with the Area Effector 2D."*；API `Effector2D.colliderMask`：*"Any Collider2D used by the effector will only interact with colliders on the specified layers. The layer of this GameObject will not be used..."* |
| 8 | 取消 `Default` 层 → Default 层角色不受影响，勾回恢复 | ✅ 正确（课堂实测） | 与 `colliderMask` 定义一致 |
| 9 | 关闭 `Use Collider Mask` → 所有层对象都会受影响 | ❌ **不精确** | Manual：*"If this is not enabled, the Global Collision Matrix will be used as the default for all Collider 2Ds."*；API `useColliderMask`：*"Should the collider-mask be used or the global collision matrix?"* → 应按全局碰撞矩阵，不是无条件全层 |
| 10 | `Use Global Angle`：勾选=世界坐标系角度；不勾=局部角度 | ✅ 正确 | Manual：*"Check this to define the Force Angle as a global (world-space) angle. If this is not checked, the Force Angle is considered a local angle..."*；API `useGlobalAngle` 同义 |
| 11 | 旋转区域 90° 后：不勾 `Use Global Angle` 力的方向跟着对象转；勾选后固定世界角度 | ✅ 正确（定义推得 + 课堂实测） | 同第 10 行；`forceAngle` API：*"The actual angle will be different depending on whether the useGlobalAngle is true or false."* |
| 12 | `Force Angle`：0 指前（+X）、90 向上（+Y）、180 向后（−X）、45 为斜向前上 | ✅ 正确（课堂实测） | Manual/API 只写 *"The angle of the force to be applied"*，未给方向对照；课堂现象（90 时增大到 20 向上走、180 向后）确认逆时针方向 |
| 13 | `Force Magnitude` 默认 10 | ✅ 正确 | Manual 2022.3 官方 Inspector 截图（`AreaEffector2DInspector.png`）显示 `Force Magnitude 10` |
| 14 | 90°、`Magnitude=10` 不动、改 20 后上升 | ✅ 正确（物理结果合理 + 课堂实测） | 向上力需大于重力才能顶起；官方无该数值案例，按实测记 |
| 15 | `Force Variation`："在大小基础上随机加值和减值；填 5 → 10 到 15"（文稿）/ AI 总结："[10−5, 10+5] 即 [5,15]" | ⚠️ 文稿举例对、表述不严谨；**AI 的 [5,15] 错误** | API `forceVariation`：*"A random value between 0 and forceVariation is used and added to the force magnitude. The forceVariation can be negative to randomly reduce the force magnitude."* → 填 5 = 10~15；要减小须填负数（2019.4 API 同文） |
| 16 | `Force Target` 默认 `Rigidbody`，可选 `Collider` | ✅ 正确 | 2022.3 官方 Inspector 截图默认 `Rigidbody`；Manual 列 `Collider`/`Rigidbody` 两项；API 类型 `EffectorSelection2D` |
| 17 | `Rigidbody` 作用在质心、不产生扭矩；`Collider` 按碰撞器位置、偏移质心时产生扭矩/旋转 | ✅ 正确 | Manual：Collider — *"The target point is defined as the current position of the Collider 2D. Applying force here can generate torque (rotation) if the Collider 2D isn't positioned at the center of mass."*；Rigidbody — *"current center-of-mass... Applying force here will never generate torque (rotation)."* |
| 18 | `Drag` / `Angular Drag`：区域内提供线阻力/角阻力，"和刚体阻力一样" | ✅ 正确（可补充"叠加"） | API `drag`：*"applied in addition to the standard Rigidbody2D drag coefficient to provide additional drag in the effector area."*；`angularDrag` 同义 |
| 19 | AI：关闭 Z 旋转约束并换 Box Collider 后，角色进入区域"因力作用点偏移而发生旋转，证实扭矩力存在" | ⚠️ **现象合理，归因不严谨** | 默认 `Force Target = Rigidbody` 在质心施力、**永不产生扭矩**（第 17 行）；要验证效应器扭矩须设 `Collider` 且碰撞器中心偏离质心；课堂角色倒地还受"解除 `Freeze Rotation Z` + 地面推倒"影响 |
| 20 | 区域效应器可模拟传送带、浮力、排斥/吸引 | ✅ 可模拟（非官方指定做法） | Manual Effectors 2D：传送带官方对应 `Surface Effector 2D`、浮力/流体对应 `Buoyancy Effector 2D`、吸引/排斥对应 `Point Effector 2D`；区域效应器用定向恒力可近似（课堂实测成立） |
| 21 | 老师：做角色移动一般希望锁住 Z 轴旋转（避免打滚）；扭矩用得较少、更多用某方向力做传送带/类浮力 | ✅ 经验合理 | 非官方对错项，保留为课堂经验 |
| 22 | AI 导图参数名：`Force Randomness` / `Force Application Point` / `Use World Angle` / `Torque Resistance` | ⚠️ **名称错误（需正名）** | 官方 Inspector/API 名称：**Force Variation**（`forceVariation`）/ **Force Target**（`forceTarget`）/ **Use Global Angle**（`useGlobalAngle`）/ **Angular Drag**（`angularDrag`） |
| 23 | 转写：`area if r2D`、`area effective or`、`区域消音器/效应期/效应系`、`缸体`、`colder / consider`、`spread对象` | ⚠️ 需正名 | **Area Effector 2D**、**Rigidbody 2D**、**Collider / Collider 2D**、**Sprite** |

**核查小结**

- **无版本差异**：2022.3 与 2019.4 的 Area Effector 2D 参数名、释义、`Force Variation` 规则完全一致；五种效应器两版一致。
- **须纠正 2 处（AI 总结）**：
  1. `Force Variation` 不是 ± 随机：官方为 **0~Variation 的随机值加到 Magnitude**（填 5 → 10~15），要减小填负数；AI 的 `[5,15]` 错误，课堂文稿举例"10 到 15"反而是对的（但"加值和减值"说法不严谨）；
  2. AI 导图四个参数名是自造词（`Force Randomness` 等），应改用官方 `Force Variation` / `Force Target` / `Use Global Angle` / `Angular Drag`。
- **须补正 2 处口径**：
  1. 关闭 `Use Collider Mask` → 官方是改用**全局碰撞矩阵**，不是绝对"所有层都受影响"；
  2. 非 Trigger 的区域碰撞器**仍然生效**（仅接触时施力），Trigger 是"推荐 + Inspector 警告 + 让目标可重叠"；
  3. 课堂/ AI 用"进区域被推倒"证明扭矩：默认 `Force Target = Rigidbody` 在质心施力**不产生扭矩**，严格验证须改 `Collider` 且作用点偏离质心。
- **官方补充口径**：`Collider Mask` 判断时不使用效应器对象自身所在层；`Drag`/`Angular Drag` 是叠加在刚体原有阻力之上的区域额外阻力；`Force Target` 布尔/枚举两值含义（质心永无扭矩 / 碰撞器位置可生扭矩）。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 官方资料）
> - Effectors 2D 手册 2022.3（五类效应器及各自用途）：https://docs.unity3d.com/2022.3/Documentation/Manual/Effectors2D.html
> - Area Effector 2D 手册 2022.3（定义、Trigger 说明、全部属性、Force Target 两选项、默认 Inspector 截图）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-AreaEffector2D.html
> - `AreaEffector2D` API 2022.3（属性表、trigger/contact 行为）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/AreaEffector2D.html
> - `AreaEffector2D.forceVariation`（0~Variation 随机加值、可负）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/AreaEffector2D-forceVariation.html
> - `AreaEffector2D.forceAngle` / `forceMagnitude` / `forceTarget` / `useGlobalAngle` / `drag` / `angularDrag`：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/AreaEffector2D-useGlobalAngle.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/AreaEffector2D-drag.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/AreaEffector2D-angularDrag.html
> - `Effector2D` 基类 API（`useColliderMask` / `colliderMask`）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Effector2D.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Effector2D-colliderMask.html
> - `EffectorSelection2D` 枚举（`Rigidbody` / `Collider`）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/EffectorSelection2D.html
> - Box Collider 2D 手册 2022.3（`Used By Effector`、`Is Trigger`）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-BoxCollider2D.html
> - 版本对照 2019.4：Area Effector 2D 手册与 `forceVariation` API（同文）：https://docs.unity3d.com/2019.4/Documentation/Manual/class-AreaEffector2D.html · https://docs.unity3d.com/2019.4/Documentation/ScriptReference/AreaEffector2D-forceVariation.html

---

**相关笔记**：[[26-ConstantForce2D恒定力]]（上一课）· [[25-PhysicsMaterial2D物理材质]] · [[23-Collider2D碰撞器]] · [[学习笔记规则]]
