> 课程：《Point Effector 2D · 点效应器》· 主讲：唐老师（Unity 核心 · 2D 物理系统 · 效应器专题）
> 用途：复习提纲 | 定位：**按"距离"施力**——给定一个源点，吸引或排斥区域内目标（磁铁/龙卷风/鼓风机） | 核查基准：**Unity 2022.3**
> 承接：[[28-BuoyancyEffector2D浮力效应器]]（上一课：把区域变成水）→ 本课：**以某点为源点，按距离算力** → 下节：平台效应器（导图预告）
> ⚠️ 按**规则3**：2022.3 核对通过，**未回查 2019.4**，不列版本差异项。⚠️ 需注意 3 处：① **扭矩只看 `Force Target`**，`Force Source` 只决定"距离从哪算"，AI 把扭矩说明写到了 Source 下（错位）；② `Force Mode` 的第三项官方是 **Inverse Squared（反平方）**，不是"指数衰减"，AI/课堂口播"指数"是口语；③ `Force Magnitude` 的**正负含义**（负=吸、正=斥）手册未明写，属课堂实测。

---

## 一、本课速览

```
2D 物理系统 · 效应器（Effectors 2D）· 第 6 讲：Point Effector 2D 点效应器
├── ① 是什么
│     官方一句话：对某个"源点"产生吸引力/排斥力；源点 = 刚体位置 或 碰撞器中心
│     与区域效应器区别：区域效应器是"按角度给恒力"，点效应器是"按到源点的距离算力"（多了距离衰减）
├── ② 怎么搭（仍是三件套）
│     2D 对象 + 方形（黄/半透明，仅可视化）
│       ├── Box Collider 2D：勾 Is Trigger + Used By Effector（其它形状碰撞器也可以）
│       └── Point Effector 2D
└── ③ 参数（2022.3 Inspector 顺序）
      Use Collider Mask / Collider Mask        ← 同前
      Force Magnitude                          ← 力大小（课堂实测：负吸、正斥；默认界面 -10）
      Force Variation                          ← 随机变化（0~V 随机加到 Magnitude，可填负）
      Distance Scale                           ← 距离缩放（默认 1；不改动整体范围）
      Drag / Angular Drag                      ← 对刚体的线性/角阻力
      Force Source                             ← 源点：Collider / Rigidbody（只影响"距离从哪算"）
      Force Target                             ← 受力点：Collider / Rigidbody（Collider 才可能出扭矩）
      Force Mode                               ← Constant / Inverse Linear / Inverse Squared
```

> 一句话记忆：**点效应器 = 一个虚拟磁铁——`Force Magnitude` 负吸正斥、`Force Variation` 随机、`Distance Scale` 缩放距离、`Force Source` 定"磁铁在哪"、`Force Target` 定"推在哪儿"（推质心不转，推碰撞器才转）、`Force Mode` 定"远近怎么衰减"（Constant 不管距离 / 反线性 / 反平方）；源碰撞器是 Trigger 才"重叠即吸"，不是 Trigger 只能"碰到才吸"。**

---

## 二、知识点一：点效应器是什么

| 项目 | 内容 | 官方依据 |
| :-- | :-- | :-- |
| 官方一句话 | `Point Effector 2D`：**对某个源点吸引/排斥**施加力；源点可以是刚体位置，或效应器所用碰撞器的中心 | 2022.3 Manual `class-PointEffector2D` |
| API 一句话 | "Applies forces to attract/repulse against a point." | 2022.3 `PointEffector2D` API |
| 什么时候生效 | 源碰撞器是 **Trigger** → 目标 `Collider2D` **重叠**该区域即受力；源**不是** Trigger → **接触时**才受力（仍有效，官方推荐用 Trigger） | `PointEffector2D` API |
| 与区域效应器的差异 | 区域效应器：在区域内按 `Force Angle`/`Magnitude` 施恒力（可设全局/局部角度）；点效应器：**用源点与目标点的距离来决定力**（外加三种距离衰减模式，还能做吸引/排斥） | 课堂 + Manual `Force Mode` |
| 官方定位 | 官方效应器总览："Use Point Effector 2D to **attract or repulse against a given source point**." | Manual `Effectors2D` |
| 课堂定位 | 模拟**磁铁吸引或排斥**；在区域效应器基础上做了"提升"（通过刚体/碰撞器中心点与距离算力） | 课堂文稿 |
| 典型应用 | 2D 龙卷风（把物体吸向中心）、鼓风机（把物体往外推） | 课堂文稿 |

---

## 三、知识点二：课堂搭建流程复现

| 步骤 | 操作 | 要点 |
| :-- | :-- | :-- |
| 1 | 停止运行 → 新建 2D 对象（方形 Sprite），位置放到场景中 | 仅作可视化 |
| 2 | 颜色改**黄色 + 半透明**（颜色随意） | 与前几课一致的"看见区域" |
| 3 | 加 `Box Collider 2D`，勾 **`Is Trigger`** + **`Used By Effector`** | 方形用 Box，其他形状碰撞器也可以 |
| 4 | 加 `Point Effector 2D` | 面板顺序见 §四 |
| 5 | 运行，把角色移进区域 | 只要在范围内就受力，**持续被拉向区域中心** |
| 6 | 把力调大（课堂调到 **20** 量级） | 角色被"提起来"：力 > 重力 |
| 7 | 调整到 `-18`/`-19`/`-20` 附近 | 力不够就提不动：综合力 < 重力时无法上提（体现需要超过重力） |
| 8 | 角色与中心**重合**时 | 先"泄力"→ 受重力下落 → 又被中心吸回 → 反复，形成漂浮/振荡 |
| 9 | 改 `Force Mode` 看衰减 | 见 §4.4：Constant 不管距离 / 反线性 / 反平方 |
| 10 | 把 `Force Magnitude` 改**正值 20** | 中心处不动；离开一点就被推向两边（**排斥**） |
| 11 | 观察参数 `Force Variation`、`Distance Scale` | 随机力、距离缩放，一般默认即可 |

---

## 四、参数总览（2022.3 Inspector 顺序）

| # | 参数 | 官方作用（2022.3） | 课堂/实测备注 |
| :-- | :-- | :-- | :-- |
| 1 | `Use Collider Mask` | 是否使用 `Collider Mask`；不勾则用**全局碰撞矩阵**作默认 | 与区域效应器一致 |
| 2 | `Collider Mask` | 选择**哪些层**可与效应器交互的遮罩 | 要影响的层勾选，不想影响取消 |
| 3 | `Force Magnitude` | 施加力的大小 | 课堂实测：**负值吸引、正值排斥**；初始界面显示 -10 |
| 4 | `Force Variation` | 力大小的变化：随机取 **0~Variation** 的值**加到** Magnitude；可填负值随机**减小** | 课堂未细讲；官方与 Force Variation 通用规则一致 |
| 5 | `Distance Scale` | 计算源-目标距离时**对距离做缩放**，从而改变有效距离 → 改变力大小；**不改变效应器实际作用范围（范围始终由碰撞器控制）** | 默认 1；一般不动；用于特大/特小碰撞器时调距离 |
| 6 | `Drag` | 施加给刚体的**线性阻力** | 面板 `Damping` 组；课堂未展开 |
| 7 | `Angular Drag` | 施加给刚体的**角阻力** | 同上 |
| 8 | `Force Source` | **源点**：距离从该点算起。`Collider` = 碰撞器当前位置；`Rigidbody` = 刚体当前位置 | ⚠️ 只管"距离原点到哪"，不决定受力点；老师口中"用刚体不产生扭矩"属**目标**的规则（见 §4.3） |
| 9 | `Force Target` | **受力点**：力施加在目标上哪一点、距离算到哪一点。`Collider` = 碰撞器位置，若碰撞器**不在质心**则可能产生扭矩；`Rigidbody` = 刚体质心，**永不产生扭矩** | 这才是"会不会转"的开关 |
| 10 | `Force Mode` | 力的计算方式：`Constant` / `Inverse Linear` / `Inverse Squared` | 见 §4.4 |

> 面板分组提示：2022.3 实际 Inspector 中 `Drag`/`Angular Drag` 归在 `Damping` 组，`Force Source`/`Force Target`/`Force Mode` 单独列在下面（课堂截图同）。

### 4.1 `Force Magnitude` / `Force Variation` 正负与随机

| 要点 | 说明 | 官方依据 |
| :-- | :-- | :-- |
| 正负含义 | 官方手册只写"力的大小（magnitude）"，未写正负语义；**课堂实测：负值吸引、正值排斥**（老师：`-20` 往中间吸，`20` 往外推） | Manual 未明写符号 → 记"课堂实测" |
| `Force Variation` 机制 | 取 `[0, Variation]` 的随机值**加到** Magnitude 上；填**负值**可随机减小（与 `AreaEffector2D.forceVariation` 同一规则） | `PointEffector2D.forceVariation` API |
| 课堂观察到的"力要够大" | 综合力必须 > 重力才能把物体持续提起来（18/19 不行，20 才动） | 课堂实测（属物理平衡，非参数规则） |

### 4.2 `Distance Scale`

| 要点 | 说明 | 官方依据 |
| :-- | :-- | :-- |
| 作用 | 对"源与目标之间的距离"做乘法缩放，**改变参与计算的有效距离**，进而改变反线性/反平方模式下的力大小 | `distanceScale` API |
| 不改变什么 | **不改变效应器的实际作用范围**（范围永远由碰撞器决定） | 同上原文 |
| 典型场合 | 碰撞器非常大/非常小时，用来缩小或放大距离计算 | 同上原文 |
| 课堂 | 默认 1，一般不用改 | 课堂 + Inspector |

### 4.3 `Force Source` 与 `Force Target`（本课最易混）

| 项 | `Force Source`（源点） | `Force Target`（受力点） |
| :-- | :-- | :-- |
| 干什么 | 定义"吸引力/排斥力从哪一点出发"，**距离从这里算起** | 定义"力施加在目标的哪一点"，**距离算到这一点** |
| 可选值 | `Collider` / `Rigidbody`（枚举 `EffectorSelection2D`） | `Collider` / `Rigidbody`（同枚举） |
| 影响扭矩？ | **官方未说 Source 会产生扭矩**；Source 只是距离原点 | `Collider`：作用点可能偏离质心 → **可能产生扭矩（使物体旋转）**；`Rigidbody`：作用在质心 → **永不产生扭矩** |

> **纠偏**：老师口播"力源自哪个位置……用刚体不会产生扭矩、用碰撞器有偏移会产生扭矩"与 AI 总结把这两句写在 `Force Source` 下，均为**位置错位**——官方这两句在 `Force Target` 下（Manual `class-PointEffector2D` 表格）。判"转不转"只看 Target。

### 4.4 `Force Mode`：三种计算模式

| 模式（官方名） | 官方定义 | 课堂比喻 / 现象 |
| :-- | :-- | :-- |
| `Constant` | **忽略**源与目标相距多远，恒定施加力 | 只要在区域内，力大小不变（课堂默认） |
| `Inverse Linear`（反线性） | 力按"源与目标距离的反线性"计算：**重合时施加满力**，距离越远**线性衰减** | 距离越远力越小，到中心最大，呈直线下降 |
| `Inverse Squared`（反平方） | 力按"距离的反平方"计算：重合时满力，随距离**平方衰减**；**类似现实世界的重力** | 距离远时掉得比反线性更快（"指数下降"是口语说法） |

> 补充：`Constant` 下真正让角色"泄力下落"的是**源与目标重合时方向退化**（无方向即无推力），随后重力拉回、再被吸——这是课堂实测现象，手册未文字说明，别记成"Constant 有距离衰减"。

### 4.5 `Drag` / `Angular Drag`

- 官方（Manual）：`Drag` = 施加给 rigid-body 的线性阻力；`Angular Drag` = 施加给 rigid-body 的角阻力（API：`drag`、`angularDrag`）——都作用于**刚体**（被吸引/排斥的目标）。
- 与浮力效应器不同：此处字段名就叫 `Drag` / `Angular Drag`（浮力效应器里是 `Linear Drag`），不要混。

---

## 五、课堂演示复现表（现象 → 原因）

| 观察到的现象 | 对应机制 | 结论 |
| :-- | :-- | :-- |
| 角色进入区域就被拉向区域中心 | 源点=刚体/碰撞器中心；力指向源点 | 吸引（课堂实测负 Magnitude） |
| 力调大到 ≈20 后角色被"提起" | 力 > 重力 → 合力向上 | 力不足（18/19）就提不动 |
| 被吸到中心重合后"泄力"并下落 | 与源点重合时无方向 → 不施力；重力拉下 | Constant 也不衰减，但方向退化 |
| 下落一会儿又被吸回，来回起伏 | 力持续指向源点 | 振荡/浮心手感 |
| `Force Mode` 换 `Inverse Linear` | 越远力线性越小、中心满力 | 衰减曲线不同（见 §4.4） |
| `Force Mode` 换 `Inverse Squared` | 越远按距离平方更快衰减 | 类重力衰减 |
| `Force Magnitude` 改正 20：中心不动、离远点被往外推 | 方向改为背离源点 → 排斥 | 正负即吸斥（课堂实测） |
| 做龙卷风 / 鼓风机 | 吸引或排斥的连续力场 | 课堂应用举例 |

---

## 六、与区域效应器 / 浮力效应器对照

| 对比项 | Area Effector 2D | Buoyancy Effector 2D | Point Effector 2D |
| :-- | :-- | :-- | :-- |
| 力方向 | `Force Angle`（可全局/局部） | 浮力向上 + `Flow Angle` 流向 | **指向/背离源点**（`Force Source`） |
| 力大小与距离 | 不看距离（恒定） | 浮力按密度；流力恒定 | **可按距离衰减**（`Force Mode`） |
| 是否需设角度 | 要 | 流向可设 | 不要（自带指向） |
| 作用点 | `Force Target` | 浸没区中心 | `Force Target`（Collider/Rigidbody） |
| 阻力字段 | `Drag` / `Angular Drag` | `Linear Drag` / `Angular Drag` | `Drag` / `Angular Drag` |
| 公共 | `Use Collider Mask` / `Collider Mask` | 同 | 同（继承 `Effector2D`） |
| 区域碰撞器 | Trigger + `Used By Effector` | 同 | 同（Trigger 推荐） |

---

## 七、应用场景

- **磁铁 / 黑洞**：负值吸引，物体被拉向中心（龙卷风把周围物体吸向中间）。
- **鼓风机 / 排斥带 / 弹射**：正值排斥，进入范围被往外推或吹开。
- **重力井 / 行星**：用 `Inverse Squared` 模拟越近越强的引力。
- 与美术结合：视觉特效（龙卷、风）用动画，物理手感用点效应器。

---

## 八、易错点排查

| 现象 | 可能原因 | 处理 |
| :-- | :-- | :-- |
| 物体在区域内完全不动 | 力太小于重力；`Force Mode`/`Magnitude` 太小；源碰撞器非 Trigger 时只有**接触**才施力 | 加大 Magnitude；勾 `Is Trigger` + `Used By Effector` |
| 想吸变成弹飞 | `Force Magnitude` 符号反了（正斥负吸，课堂实测） | 改符号 |
| 物体被吸到中心后上下跳 | 重合时无方向 + 重力；`Constant` 模式 | 改反线性/反平方，或调小力，或加阻力 |
| 调了 `Distance Scale` 以为范围变大 | 官方：只改变距离计算，**范围仍由碰撞器决定** | 改碰撞器尺寸控制范围 |
| 物体旋转、翻倒 | `Force Target = Collider` 且碰撞器不在质心 → 扭矩 | 改 `Rigidbody`（质心施力不生扭矩）或约束旋转 |
| 想让它转，反而没反应 | `Force Target = Rigidbody`（永不生扭矩）；`Force Source` 不决定扭矩 | 把 Target 改 `Collider` 且让碰撞器中心偏离质心 |
| 某些层不受影响/受影响 | `Use Collider Mask` 未勾（用全局碰撞矩阵）或 `Collider Mask` 未勾对应层 | 检查遮罩勾选 |
| 调了 `Drag` 没感觉 | 官方面向 rigid-body；对象刚体阻力路径不同，或数值小 | 确认是同一对象刚体，适当加大 |

---

## 九、版本差异表

> 按**规则3**：本课以 2022.3 官方手册核对通过，**未回查 2019.4**，不列版本差异项。

---

## 十、背诵版小结

1. `Point Effector 2D`：对某个**源点**吸引/排斥，源点 = 刚体位置或碰撞器中心。
2. 官方总览定位："attract or repulse against a given source point."
3. 搭建：2D 对象 + `Box Collider 2D`（`Is Trigger` + `Used By Effector`）+ `Point Effector 2D`；碰撞器形状不限。
4. 源碰撞器是 Trigger → 重叠即受力；不是 Trigger → 接触才受力（仍有效，推荐 Trigger）。
5. 参数（2022.3 顺序）：`Force Magnitude`、`Force Variation`、`Distance Scale`、`Drag`、`Angular Drag`、`Force Source`、`Force Target`、`Force Mode` + 遮罩两项。
6. `Force Magnitude`：负吸引、正排斥（课堂实测；手册只称 magnitude）。
7. `Force Variation`：0~Variation 随机值加到 Magnitude，可填负随机减小。
8. `Distance Scale`：缩放"源-目标距离"以改变有效距离；**范围仍由碰撞器控制**（默认 1）。
9. `Force Source`：只决定"距离从哪点算起"（可 Collider/Rigidbody）。
10. `Force Target`：决定"力施加在哪点"；`Collider` 偏离质心 → 可能出扭矩；`Rigidbody` → 永不生扭矩。
11. `Force Mode` 三选：`Constant`（无视距离）、`Inverse Linear`（距离线性衰减）、`Inverse Squared`（反平方，类重力）。
12. 反线性/反平方：与源点重合时满力，越远越小。
13. `Drag` / `Angular Drag`：作用于**刚体**的线性/角阻力（面板 `Damping` 组）。
14. 重合时"泄力下落"是方向退化 + 重力造成（课堂实测），不是 `Constant` 会衰减。
15. 与区域效应器区别：点效应器多了"按距离算力"与"指向/背离源点"；应用：龙卷风、鼓风机、磁铁。

---

## 十一、内容正确性核查（Unity 2022.3 官方资料）

| # | 说法（课堂文稿 / AI 总结） | 结论 | 官方依据 |
| :-- | :-- | :-- | :-- |
| 1 | 点效应器主要模拟磁铁吸引或排斥效果 | ✅ 正确 | Manual/API：attract/repulse against a source point |
| 2 | 配合 2D 碰撞器使用，可让对象在接触时产生特殊物理作用力 | ✅ 正确（官方表述为 attract/repulse 施力） | `PointEffector2D` API |
| 3 | 需添加 `Box Collider 2D`，勾 `Is Trigger`、`Used By Effector` | ✅ 正确且官方推荐 | Manual：typically set as triggers so other colliders can overlap；非 Trigger 仍工作但仅接触时 |
| 4 | 也可用其它形状碰撞器 | ✅ 正确（"any number or type" 精神；效应器只认碰撞器） | Manual 起始段 |
| 5 | 遮罩：想受影响就勾层，不想就取消 | ✅ 正确 | Manual `Collider Mask` / `Use Collider Mask` |
| 6 | 关闭 `Use Collider Mask` 的后果 | ✅ 官方：改用**全局碰撞矩阵** | Manual `Use Collider Mask` 表 |
| 7 | `Force Magnitude` = 施加力的大小 | ✅ 正确（属性原文） | Manual / `forceMagnitude` |
| 8 | AI/文稿归结：负值吸引、正值排斥 | ⚠️ 手册未写正负语义 → 记为**课堂实测**（课堂：-20 吸、20 斥） | Manual 仅 "magnitude" |
| 9 | `Force Variation` 引入随机力，使施加的力在一定范围内波动 | ✅ 正确但不够具体 → 官方：取 **0~Variation** 随机值**加到** Magnitude；**可填负**随机减小 | `forceVariation` API |
| 10 | `Distance Scale` 缩放距离，默认 1 | ✅ 正确（默认 1 为课堂/Inspector 实况，手册未写默认） | Manual `Distance Scale` |
| 11 | AI：它不改变效应器实际工作范围，由碰撞器控制 | ✅ 正确 | `distanceScale` API 原文 |
| 12 | 课堂："距离越大的话，就是按该比值对距离进行缩放" | ✅ 对，注意是**乘以**比值：Distance Scale 越大 → 有效距离越大 → 反线性/反平方下力越弱 | `distanceScale` API |
| 13 | `Force Source` = 力源位置，从该点计算距离，可选碰撞器/刚体 | ✅ 正确 | Manual `Force Source` |
| 14 | 老师/AI：`Force Source` 用刚体不产生扭矩、用碰撞器有偏移会产生扭矩 | ❌ **错位**：官方"扭矩"说明在 **`Force Target`** 下；Source 只是距离原点 | Manual 属性表对比 |
| 15 | `Force Target` 用刚体不生扭矩、用碰撞器（偏离质心）可能生扭矩 | ✅ 正确 | `Force Target` 表原文（"never generate torque" / "can generate torque…"） |
| 16 | `Force Mode` 三种：Constant / Inverse Linear / Inverse Squared | ✅ 名称一致（枚举 `EffectorForceMode2D`） | `EffectorForceMode2D` |
| 17 | `Constant` 忽略源与目标间距离 | ✅ 正确 | Manual：ignoring how far apart |
| 18 | `Inverse Linear` 距离越远线性减小 | ✅ 正确，官方补：重合时为**满力** | Manual `Inverse Linear` |
| 19 | AI："Inverse Squared 力大小呈**指数**减小（按平方下降），类现实重力" | ⚠️ 正名：**反平方**（inverse-squared，随距离**平方**衰减）；"指数"为口语。类现实重力 ✅ | Manual `Inverse Squared` |
| 20 | 老师画图：线性下降平均、指数下降更快 | ✅ 合理（反平方曲线衰减更快） | 依据官方两模式定义 |
| 21 | 阻力含 `Drag` 与 `Angular Drag` | ✅ 正确（Manual 字段名即 `Drag` / `Angular Drag`，作用于 rigid-body） | Manual / API |
| 22 | 老师：`Force Magnitude` 要**大于重力**才能把对象持续提起；18/19 提不动、20 才动 | ✅ 现象合理（合力>重力） | 非参数规则，属物理平衡；课堂实测 |
| 23 | 老师：吸到中心重合时"泄力"→ 重力下落 → 又被吸回 | ⚠️ 现象成立；手册未解释，属"源与目标重合方向退化"（机制/实测） | Manual 未文字说明 → 标课堂实测 |
| 24 | 老师：正值 20 时物体在中心不排斥、离开才被推向两侧 | ✅ 与"正斥"实测一致；中心距离 0 时无方向 | 课堂实测 |
| 25 | 点效应器是区域效应器的"提升"：通过刚体/碰撞器中心点按距离算力，区域效应器没有 | ✅ 正确（区域效应器按恒定角度/大小；点效应器有 `Force Mode` 距离衰减） | 两者 Manual 对比 |
| 26 | AI 再次重复"核心定义/组件配置步骤"多段（重复段落）、"举例/比例/距离"等表述重复 | ⚠️ AI 总结结构冗余（内容无误，重复可删） | — |
| 27 | 转写：`box c的2D`、`use by effector`、`poor int effect 2D`、`施施加丽`、`力的圆`、`缸体`、`books`、`利益/谢力` | ⚠️ 需正名 | **Box Collider 2D**、**Used By Effector**、**Point Effector 2D**、**力的大小**、**力的源**、**刚体**、**Box**、**力/泄力** |

**核查小结**

- **按规则3**：2022.3 手册/API 核对通过，**未回查 2019.4**；不形成版本差异结论。
- **须纠正 1 处（归属错误）**：官方"扭矩"说明只写在 **`Force Target`**；`Force Source` 仅定义距离原点。老师口播与 AI 总结把扭矩句挂到 `Force Source` 下。
- **须正名 2 处**：`Inverse Squared` 是"**反平方**（与距离平方成反比）"，不是"指数衰减"；`Force Variation` 是 **0~Variation 随机值加到 Magnitude**（可填负），非笼统"一定范围波动"。
- **手册未明文 3 项（已标课堂实测）**：`Force Magnitude` 正负含义（负吸正斥）、`Distance Scale` 默认 1、中心重合"泄力下落"（方向退化，手册无文字）。
- **官方补充 2 项**：非 Trigger 的源碰撞器仍生效但仅接触时施力；`Distance Scale` 不改变实际作用范围。
- **AI 总结冗余**：同段"核心定义/组件配置步骤/参数详解"重复出现 4 次，内容本身无误。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 官方 2022.3 资料）
> - Point Effector 2D 手册 2022.3（定义、Trigger/contact、全部属性表、Force Source/Target、Force Mode 三模式原文）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-PointEffector2D.html
> - `PointEffector2D` API 2022.3（属性清单、trigger/contact 描述、`drag`/`angularDrag`）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PointEffector2D.html
> - `PointEffector2D.forceVariation`（0~Variation 随机加值、可负）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PointEffector2D-forceVariation.html
> - `PointEffector2D.distanceScale`（缩放距离、不改作用范围）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PointEffector2D-distanceScale.html
> - `PointEffector2D.forceSource` / `forceTarget` / `forceMode` / `forceMagnitude`：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PointEffector2D-forceSource.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PointEffector2D-forceTarget.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PointEffector2D-forceMode.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PointEffector2D-forceMagnitude.html
> - `EffectorForceMode2D`（Constant / InverseLinear / InverseSquared）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/EffectorForceMode2D.html
> - `EffectorSelection2D`（Rigidbody / Collider）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/EffectorSelection2D.html
> - Effectors 2D 手册 2022.3（五点效应器总览，Point 定位）：https://docs.unity3d.com/2022.3/Documentation/Manual/Effectors2D.html

---

**相关笔记**：[[28-BuoyancyEffector2D浮力效应器]]（上一课）· [[27-AreaEffector2D区域效应器]] · [[26-ConstantForce2D恒定力]] · [[22-Rigidbody2D刚体]] · [[学习笔记规则]]
