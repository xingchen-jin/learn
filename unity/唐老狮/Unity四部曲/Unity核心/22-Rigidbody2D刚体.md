> 课程：《Rigidbody 2D · 2D 刚体》· 主讲：唐老师（Unity 核心 · 2D 物理系统开篇）
> 用途：复习提纲 | 定位：**让 2D 对象受力动起来**；核心是 `Body Type` 三选一的参数差异 + 与 3D 刚体对照 | 核查基准：**Unity 2022.3**
> 承接：[[20-SpriteAtlas精灵图集]]（2D 渲染收尾）→ 本课（2D 物理起点，下一课 2D 碰撞器）；前置：Unity 入门「3D 物理系统」
> ⚠️ 本课参数与 2019.4/2022.3 基本一致（2022.3 仅新增 `Layer Overrides`）；但**课程与 AI 总结有 3 处说法与官方不符**（见第十二节核查表：`Simulated` 名称、`Full Kinematic Contact` 名称、"裸碰撞器能与所有刚体碰撞"）

---

## 一、本课速览

```
Rigidbody 2D（2D 刚体）
├── ① 学习前提 → 先学入门篇「3D 物理系统」（两套几乎一样，2D 只少一根 Z 轴）
├── ② 2D 刚体是什么 → 让物体受力移动/旋转；只沿 XY 移动、只绕 Z 轴旋转、忽略 Z 坐标
│     碰撞条件（同 3D）：双方都有碰撞器 + 至少一方有刚体
├── ③ 参数详解（按 Body Type 分三套界面）
│   ├── Dynamic（默认，参数最全）
│   │   ├── Material（优先级：碰撞器 > 刚体 > Project Settings > Physics 2D > Default Material）
│   │   ├── Simulated / Use Auto Mass / Mass / Linear Drag / Angular Drag / Gravity Scale
│   │   ├── Collision Detection（Discrete / Continuous，只有两种）
│   │   ├── Sleeping Mode（Never Sleep / Start Awake / Start Asleep）
│   │   ├── Interpolate（None / Interpolate / Extrapolate）
│   │   ├── Constraints（Freeze Position X、Y / Freeze Rotation Z）+ Info（只读）
│   │   └── Layer Overrides（2022.3 新增）
│   ├── Kinematic（不受力，代码驱动）
│   │   → 没有 Use Auto Mass / Mass / Linear & Angular Drag / Gravity Scale
│   │   → 多了 Full Kinematic Contact（默认只与 Dynamic 碰撞）
│   └── Static（不动、只挨撞）
│       → 只剩 Body Type / Material / Simulated（+ Layer Overrides）
├── ④ 怎么选 → 受力会动 = Dynamic；代码控制仍要碰撞检测 = Kinematic；不动挨撞 = Static
└── ⑤ API → Rigidbody2D：AddForce(Vector2, ForceMode2D) / velocity / AddTorque / MovePosition
```

> 一句话记忆：**2D 刚体 = 3D 刚体砍掉 Z 轴 + 多一个 `Body Type` 三选一 + 重力从"开关"变成"系数 `Gravity Scale`"；其余参数与 API 照搬 3D。**

---

## 二、知识点一：学习前提（3D ↔ 2D 对照）

| 3D 物理系统（入门篇） | 2D 物理系统（本系列） | 说明 |
| :-- | :-- | :-- |
| `Rigidbody` | `Rigidbody2D` | 刚体，物理模拟核心组件 |
| `BoxCollider` 等 3D 碰撞器 | `BoxCollider2D` 等 2D 碰撞器 | 下一课讲；本课先用 `Box Collider 2D` 做演示 |
| `Physics Material` | `Physics Material 2D` | 摩擦 / 弹性 |
| `ForceMode`（Force / Acceleration / Impulse / VelocityChange） | `ForceMode2D`（**只有 Force / Impulse**） | 力的模式少两种 |
| `Vector3` | `Vector2` | 没有 Z 分量 |
| `Edit > Project Settings > Physics` | `Edit > Project Settings > Physics 2D` | 全局重力、默认材质等 |

- 官方定位：`Rigidbody2D` *"essentially provides the same functionality in 2D that the Rigidbody class provides in 3D"* —— 课堂因此只讲"不一样的地方"，重复部分不再演示。
- 3D 物理要先学：碰撞条件、力、阻力、质量、插值、约束这些概念完全通用。

---

## 三、知识点二：2D 刚体是什么

### 3.1 核心概念

| 项目 | 内容 |
| :-- | :-- |
| 作用 | 让物体在物理世界中**受力、移动、旋转**、参与碰撞 |
| 与 3D 刚体的关系 | 机制基本一样，最大区别只有一条：**只在 XY 平面移动、只绕垂直于平面的 Z 轴旋转** |
| 忽略 Z 轴 | 2D 物理忽略物体 Z 坐标，碰撞只按 XY 坐标判断（课堂把方块 Z 拖到前面仍能碰） |
| 覆盖 Transform | 刚体会接管 Transform 的位置/旋转；**不要再手动改动态刚体的 Transform**（会抖、穿模） |
| 附着规则 | 同一物体或**子物体**上的 `Collider2D` 都隐式挂在这个 `Rigidbody2D` 下，随它一起动 |
| 碰撞必要条件（同 3D） | ①双方都有**碰撞器** ②至少一方有**刚体**（且动起来） |
| 注意 | 是碰撞器在碰撞，不是刚体互相碰；没有碰撞器的刚体碰不到任何东西 |

### 3.2 课堂演示复现（lesson15 新建文件夹 / 脚本 / 空场景）

| 步骤 | 操作 | 现象 / 结论 |
| :--: | :-- | :-- |
| 1 | 用 Sprite Creator 建方形拖入场景，放大当"地面" | 占位 |
| 2 | 给地面挂 `Box Collider 2D` | 碰撞器尺寸自动匹配精灵 |
| 3 | 再建一个方形放上方，挂 `Box Collider 2D` + `Rigidbody 2D` | 刚体默认 `Dynamic` |
| 4 | 运行 | 上方方块**下落并停在地面** → 碰撞产生 |
| 5 | 把方块 Z 坐标拖到前面（两者不共面）再运行 | **照样碰撞** → 2D 物理忽略 Z 轴 |
| 6 | 另拖一个方形（同样加 2D 刚体 + 2D 碰撞器）去撞它 | 被撞方块**只在 Z 轴上改变角度**，不会前后翻倒 |

---

## 四、知识点三：参数详解 —— Dynamic（动态刚体，重点）

### 4.1 参数总览（Inspector 顺序）

| # | 参数 | 选项 / 单位 | 作用 | 记忆点 |
| :--: | :-- | :-- | :-- | :-- |
| 1 | `Body Type` | `Dynamic`（默认）/ `Kinematic` / `Static` | 选择刚体行为类型，**切换后下方参数会增减** | 3D 没有此下拉（只有 `Is Kinematic`） |
| 2 | `Material` | Physics Material 2D | 给本刚体及所有附属碰撞器设统一物理材质 | 有子碰撞器时最有用 |
| 3 | `Simulated` | 勾选（默认） | 是否参与物理模拟；关闭后刚体 + 附属 Collider2D / Joint2D **全部不参与** | 不是"启用刚体"，默认开就行 |
| 4 | `Use Auto Mass` | 勾选 / 不勾 | 勾选后质量由碰撞器自动算出，`Mass` 置灰 | 自动 = 各碰撞器 `density × area` 之和 |
| 5 | `Mass` | kg（默认 1） | 质量；越大越难推动（F = ma） | 想做手感精准就手动设 |
| 6 | `Linear Drag` | 数值（默认 0） | 移动（位移）阻力系数；越大动得越慢 | 填 100 下落会非常慢 |
| 7 | `Angular Drag` | 数值（默认 0.05） | 旋转阻力系数；越大越难转 | 与 3D `Angular Drag` 一致（3D 手册明写默认 0.05） |
| 8 | `Gravity Scale` | 数值（默认 1） | **重力系数**：1 正常、5 五倍、0 不受重力、负数反向 | 3D 只有 `Use Gravity` 开关 |
| 9 | `Collision Detection` | `Discrete`（默认）/ `Continuous` | 碰撞检测算法 | 2D 只有两种；高速物体选 Continuous |
| 10 | `Sleeping Mode` | `Never Sleep` / `Start Awake`（默认）/ `Start Asleep` | 静止时何时进入睡眠以省性能 | 官方建议尽量别用 Never Sleep |
| 11 | `Interpolate` | `None`（默认）/ `Interpolate` / `Extrapolate` | 物理帧之间的平滑显示 | 物理更新间隔长时防抖动用 |
| 12 | `Constraints` | Freeze Position X / Y；Freeze Rotation Z | 冻结某轴移动 / 旋转 | 2D 只有 X、Y 平移 + Z 旋转 |
| 13 | `Info` | 只读 | 实时物理数据（速度、角速度等） | 只看不改 |
| 14 | `Layer Overrides` | Include Layers / Exclude Layers | 额外包含 / 排除参与碰撞的层 | **2022.3 新增**，课堂未讲 |

### 4.2 物理材质（Material）与使用优先级

**2D 刚体材质优先级（高 → 低）**

| 优先级 | 在哪里设 | 何时生效 |
| :--: | :-- | :-- |
| ① 最高 | **2D 碰撞器**的 `Material` | 碰撞器自己填了材质就用它 |
| ② 中 | **2D 刚体**的 `Material` | 附属碰撞器没填材质时，统一用刚体上的 |
| ③ 低 | `Project Settings > Physics 2D > Default Material` | 前两处都没填时用全局默认 |
| ④ 兜底 | Unity 内置默认值 | 全局也没配时由引擎内部值计算 |

- **子物体**：子物体挂 `Collider2D` 会自动挂到父物体的 `Rigidbody2D` 上一起受力；子碰撞器**没设材质**时，就用**父刚体**上的 `Material`（课堂上子物体把父物体带倒即为此机制）。
- 课堂结论：**平时在碰撞器上设就行**；刚体上的 `Material` 主要服务于"带子碰撞器"的对象。
- 官方原话：Collider 2D 自己有 Material 就用它自己的；刚体与碰撞器都没填 → 用 Physics 2D 窗口里设的默认材质。

### 4.3 Simulated（参与模拟开关）

- 含义：勾选 → 刚体及附属 Collider2D、Joint2D 与物理模拟交互；不勾 → 全部**退出模拟**。
- 课堂表现：勾着 → 方块下落、被撞会受力；取消勾选再运行 → **方块完全不动**。
- 默认勾选，平时不用动；以后学关节、做进阶运动时还会回来用到它。
- 注意：关闭后附属碰撞器不再产生新接触（旧接触被销毁），相当于从物理世界"隐身"。

### 4.4 质量：Use Auto Mass 与 Mass

| 项目 | 说明 |
| :-- | :-- |
| `Use Auto Mass` 勾选 | `Mass` 变只读并自动计算：`质量 = Σ(每个 Collider2D 的 density × 面积)`；Inspector 会在碰撞器上显示 `density` |
| 不勾选 | 用你手填的 `Mass`（单位 **千克 kg**），碰撞器上不显示 `density` |
| 课堂建议 | 想要手感/表现更准确地手动设质量，别开自动 |
| 质量效果 | 受力时 `F = ma`：质量越大越难推动 |
| 注意 | 只有 Dynamic 有这组参数（Kinematic / Static 没有） |

### 4.5 阻力：Linear Drag 与 Angular Drag

| 参数 | 影响 | 课堂演示 |
| :-- | :-- | :-- |
| `Linear Drag` | 平移（位移）阻力 | 默认 0 正常下落；改成 100 后**下落极慢**，填得越大移动越慢 |
| `Angular Drag` | 旋转阻力 | 越大越难被转起来；与 3D 一致 |

### 4.6 重力：Gravity Scale

| 取值 | 效果 | 说明 |
| :--: | :-- | :-- |
| `1`（默认） | 正常重力 | 等于全局 `Physics 2D > Gravity` |
| `5` | 下落的受重力变成 5 倍，落得更快 | 课堂实测 |
| `0` | **不受重力** | 课堂实测：填 0 完全不下落 |
| 负数 | 反向受重力（向上加速） | 课堂实测；官方只说明它是全局重力的"比例系数"，负值属数值推导 |

- **和 3D 的区别**：3D 的 `Rigidbody` 只有 `Use Gravity`（勾/不勾），没有比例系数；2D 是"系数 × 全局重力"，更灵活（例如飞行角色把 `Gravity Scale` 设 0 即可）。
- 全局重力在 `Edit > Project Settings > Physics 2D > Gravity`（通常只设 Y 轴负方向）。

### 4.7 碰撞检测：Collision Detection

| 选项 | 原理 | 代价 | 风险 |
| :-- | :-- | :-- | :-- |
| `Discrete`（默认） | 只在新位置检测碰撞 | 计算量小、开销低 | 速度过快时**可能穿过**（子弹穿墙） |
| `Continuous` | 计算两个位置之间是否穿过物体，并移到第一个碰撞点 | 更耗 CPU | 不会穿过 |

- 课堂画图示意：子弹按帧位移太快，离散检测采样点全在墙两侧 → 漏检；连续检测会检查两点之间的路径 → 检出。
- **2D 只有 2 种**；3D 有 4 种（`Discrete` / `Continuous` / `Continuous Dynamic` / `Continuous Speculative`）。
- 结论：高速物体（子弹、快速冲刺）改 `Continuous`，一般物体保持 `Discrete` 省性能。

### 4.8 睡眠模式：Sleeping Mode

| 选项 | 含义 | 性能 |
| :-- | :-- | :-- |
| `Never Sleep` | 永不休眠，一直做碰撞检测 | 消耗最大；**官方明确建议尽量避免**（影响系统资源） |
| `Start Awake`（默认） | 初始唤醒；静止下来后入睡，再次受力/运动时被唤醒 | 折中，适合会动的物体 |
| `Start Asleep` | 初始就睡眠，需碰撞才唤醒 | 最省，适合长期静止的物体 |

- 睡眠是**优化手段**：物体静止时临时退出物理模拟。静止不动的选择 `Start Asleep`，一直移动的选 `Start Awake`。

### 4.9 插值：Interpolate

| 选项 | 含义 |
| :-- | :-- |
| `None`（默认） | 不处理平滑 |
| `Interpolate` | 根据**前几帧**的位置平滑 |
| `Extrapolate` | 根据**下一帧**位置的预测来平滑 |

- 用途：物理帧更新间隔较长时，画面看起来卡顿/抖动，用插值让它平滑（3D 中讲过，不再展开）。
- 官方提示：画面出现抖动（jerky）时启用。

### 4.10 约束：Constraints

| 选项 | 作用 |
| :--: | :-- |
| `Freeze Position X` | 冻结 X 轴移动 |
| `Freeze Position Y` | 冻结 Y 轴移动 |
| `Freeze Rotation Z` | 冻结绕 Z 轴旋转（完全不能转） |

- 3D 是 X/Y/Z + X/Y/Z 各三轴；**2D 只有 X、Y 平移与 Z 旋转**。冻结某方向后，该方向就不再受力和碰撞影响（如俯视角游戏常锁 Rotation Z）。

### 4.11 Info 与 Layer Overrides

| 参数 | 说明 |
| :-- | :-- |
| `Info` | 只读实时物理数据（速度、角速度等），只观测不修改；官方手册未单列该折叠面板（Inspector 实测可见） |
| `Layer Overrides` | 2022.3 新增：`Include Layers` / `Exclude Layers`，给本刚体附着的所有 Collider2D 额外增加/排除碰撞层；2019.4 没有，课堂未讲 |

---

## 五、参数详解 —— Kinematic（运动学刚体）

### 5.1 特性

| 项目 | 内容 |
| :-- | :-- |
| 是否受力 | **不受重力与力**（`AddForce`/重力对它无效） |
| 怎么动 | 只能由**代码**驱动：`MovePosition` / `MoveRotation`（也可设 `velocity`，但速度不受力/重力影响） |
| 能否碰撞 | 可被 Dynamic 撞到；**默认只与 Dynamic 碰撞**，并进入碰撞回调函数 |
| 质量 | 视为**无限质量、不可移动**的对象（撞它如撞墙） |
| 性能 | 消耗**低于 Dynamic**（不用算受力和受压） |
| 参数变化 | 少了 `Use Auto Mass`、`Mass`、`Linear Drag`、`Angular Drag`、`Gravity Scale`；保留 `Collision Detection`、`Sleeping Mode`、`Interpolate`、`Constraints` 等 |

### 5.2 多出来的参数：Full Kinematic Contact

| 状态 | 可碰撞对象 | 说明 |
| :-- | :-- | :-- |
| 不勾（默认） | **只有 Dynamic** | 不与 Kinematic、Static 碰撞（对应官方 `Use Full Kinematic Contacts = false`） |
| 勾选 | **所有 Body Type**（Dynamic / Kinematic / Static） | 行为类似 Dynamic，但碰撞时**自身不动**（无限质量）；会触发碰撞回调，但**不产生碰撞响应**（可互相重叠） |

- ⚠️ 名称正名：AI 总结写成 `Enable Collision Detection` / `Is Kinematic`，**都是错的**。2022.3 Inspector 叫 **`Full Kinematic Contact`**（API：`Rigidbody2D.useFullKinematicContacts`），另一个开关是 **`Simulated`**。
- 注意：`Kinematic` 与 `Static` 之间若一方碰撞器是 **Trigger（触发器）**，仍会产生交互（官方注）。

---

## 六、参数详解 —— Static（静态刚体）

### 6.1 特性

| 项目 | 内容 |
| :-- | :-- |
| 是否动 | **完全不动**（模拟中不移动）；被撞时像无限质量的墙 |
| 碰撞对象 | **只与 Dynamic 碰撞**；两个 Static 之间不支持碰撞（不注册） |
| 性能 | **最省资源**的类型 |
| 参数 | 只有 `Body Type`、`Material`、`Simulated`（+ 2022.3 `Layer Overrides`），其它全没有 |
| 用途 | 地面、墙壁等静态环境物体 |

### 6.2 ⚠️ 与"裸碰撞器（不加刚体）"到底有没有区别？

| | 老师 / AI 的说法 | 官方实际（2022.3 与 2019.4 同） |
| :-- | :-- | :-- |
| 只挂 `Collider2D`、不加刚体 | "与**所有**刚体都能碰撞，所以和 Static 刚体有区别" | **内部等价于挂了一个隐藏的 Static Rigidbody2D**：*"All Collider 2Ds without a Rigidbody 2D component are internally considered to be attached to a single hidden Static Rigidbody 2D component."* |
| 挂 `Rigidbody2D` 且设 `Static` | 只与 Dynamic 碰撞 | 只与 Dynamic 碰撞（*"A Static body only collides with Dynamic Rigidbody 2Ds"*） |
| 结论 | 有区别 | **2D 中两者碰撞行为一致**（都只与 Dynamic 碰，Trigger 例外）；区别只是"有没有显式刚体组件"：显式刚体在运行时移动/改配置时模拟更快，隐藏静态体适合大量静态碰撞器。**别把"裸碰撞器更通用"记成考点** |

---

## 七、知识点四：如何选择三种类型的刚体

### 7.1 选择对照表

| 类型 | 受力 / 重力 | 靠什么动 | 和谁碰撞 | 性能 | 典型用途 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| **Dynamic** | 受重力与力 | 物理模拟（也可设 velocity / AddForce） | **所有类型** | 最耗（最交互） | 玩家、怪物、掉落物、可推箱子、子弹 |
| **Kinematic** | 不受力 / 不受重力 | 代码 `MovePosition` / `MoveRotation` / `velocity` | 默认仅 Dynamic（勾 Full Kinematic Contact → 所有） | 较低 | 移动平台、门、代码控制的机关；需要碰撞回调 |
| **Static** | 不受力 / 不受重力 | 不动 | 仅 Dynamic（Trigger 例外） | 最省 | 地面、墙壁、地形 |

- 课堂总结：**"动态刚体 + 碰撞器"就能做出大部分 2D 游戏**；运动学刚体实际用得不多（要靠代码算运动，较复杂）；静态刚体（或干脆不挂刚体）用于不动但要被撞的环境。

### 7.2 2D 碰撞矩阵（非 Trigger）

| 主动方 ＼ 对方 | Dynamic | Kinematic（默认） | Kinematic（勾 Full Kinematic Contact） | Static / 裸 Collider2D |
| :-- | :--: | :--: | :--: | :--: |
| **Dynamic** | ✔ | ✔ | ✔ | ✔ |
| **Kinematic（默认）** | ✔ | ✘ | ✘ | ✘ |
| **Kinematic（勾 Full Kinematic Contact）** | ✔ | ✔ | ✔ | ✔ |
| **Static / 裸 Collider2D** | ✔ | ✘ | ✘ | ✘ |

> 记忆：**Dynamic 是"万人迷"（和谁都能碰）；Kinematic 默认只跟 Dynamic 玩；Static 只被动挨 Dynamic 撞。**

---

## 八、知识点五：2D 刚体 API

### 8.1 常用 API 一览

| 目的 | 写法（2022.3） | 说明 |
| :-- | :-- | :-- |
| 取刚体 | `Rigidbody2D rb = GetComponent<Rigidbody2D>();` | 类名是 `Rigidbody2D` |
| 加力 | `rb.AddForce(new Vector2(0, 100), ForceMode2D.Force);` | 第二参数默认 `ForceMode2D.Force`；力只有 X、Y 分量 |
| 力的模式 | `ForceMode2D.Force` / `ForceMode2D.Impulse` | **只有 2 种**；3D 有 4 种（多 Acceleration、VelocityChange） |
| 直接设速度 | `rb.velocity = new Vector2(3f, rb.velocity.y);` | 单位/秒；2022.3 属性名仍为 `velocity` |
| 加扭矩（旋转） | `rb.AddTorque(50f, ForceMode2D.Force);` | 2D 是绕 Z 轴，参数是 `float` 而非 `Vector3` |
| 绝对速度 | `rb.angularVelocity = 180f;` | 度/秒 |
| 运动学移动 | `rb.MovePosition(pos);` / `rb.MoveRotation(angle);` | 按下次物理更新算出合适速度移过去；`MoveRotation` 单位度 |
| 质量开关 | `rb.useAutoMass = true;` | 对应 `Use Auto Mass` |
| 全身开关 | `rb.simulated = false;` | 对应 `Simulated` |

### 8.2 复习代码模板（课堂未挂脚本演示，按官方 API 整理）

```csharp
using UnityEngine;

// 挂在带 Rigidbody2D(+Collider2D) 的 Dynamic 物体上
public class Rigidbody2DDemo : MonoBehaviour
{
    private Rigidbody2D rb;

    private void Awake() => rb = GetComponent<Rigidbody2D>();

    private void Update()
    {
        // 1) 瞬时冲量（跳一下 / 发射子弹常用 Impulse）
        if (Input.GetKeyDown(KeyCode.Space))
            rb.AddForce(new Vector2(0, 5f), ForceMode2D.Impulse);

        // 2) 直接改速度（左右移动常见写法：只改 X，保留 Y 方向原速度）
        float h = Input.GetAxisRaw("Horizontal");
        if (h != 0f)
            rb.velocity = new Vector2(h * 3f, rb.velocity.y);

        // 3) 绕 Z 轴加扭矩
        if (Input.GetKeyDown(KeyCode.R))
            rb.AddTorque(50f);
    }
}
```

---

## 九、易错点排查

| 现象 | 排查方向 |
| :-- | :-- |
| 挂了刚体，运行却完全不动 | `Simulated` 被取消勾选 / `Body Type` 成了 `Kinematic` 或 `Static` |
| 物体下落很慢 / 几乎不动 | `Linear Drag` 太大、`Gravity Scale` 小于 1、`Mass` 设置过大（配合外力时） |
| 物体撞完一直打转停不下来 | 没勾 `Constraints > Freeze Rotation Z`；`Angular Drag` 太小 |
| 子弹/高速物体穿墙 | `Collision Detection` 还是 `Discrete` → 改 `Continuous` |
| 子物体碰撞表现（滑/弹）跟预期不符 | 子碰撞器没设材质，用的是**父刚体** `Material`；优先给碰撞器自己设材质 |
| 改了子刚体 `AddForce` 没反应 | `Body Type` 是 Kinematic / Static（不受力）；或 `Simulated` 关了 |
| 运动学平台穿墙、撞不到别的运动学物体 | 默认只与 Dynamic 碰撞 → 勾 `Full Kinematic Contact`（注意只出回调、无碰撞响应） |
| 两个静态物体互相不碰 | 正常：Static 只与 Dynamic 碰（Trigger 例外） |
| 直接改 `transform.position` 后抖动/穿模 | 动态刚体不要直接改 Transform：改 `velocity` / `AddForce` / `MovePosition` |
| 游戏越玩越卡 | 静止物体用了 `Never Sleep`；静态物体给了 Dynamic；可改 `Start Asleep` / `Static` |

---

## 十、版本差异（2019.4 课堂 ↔ 2022.3 基准）

| 项目 | 2019.4（课堂工程） | 2022.3（实际使用） | 是否影响学习 |
| :-- | :-- | :-- | :--: |
| 手册结构 | 单页 `class-Rigidbody2D.html` | 拆为总览 + `Dynamic` / `Kinematic` / `Static` 三个分页，内容一致 | 否 |
| `Layer Overrides`（Include / Exclude Layers） | 无 | **新增**，三种 Body Type 都有 | 否（课堂未讲，了解即可） |
| `Simulated`、`Use Auto Mass`、`Gravity Scale`、`Collision Detection`（2 项）、`Sleeping Mode`（3 项）、`Interpolate`（3 项）、`Constraints`（X/Y + Z 旋转） | 有 | 相同 | 否 |
| `Full Kinematic Contact`（`useFullKinematicContacts`） | 有 | 相同（2022.3 手册叫 Full Kinematic Contact） | 否 |
| `ForceMode2D` | Force / Impulse | 相同 | 否 |
| 裸 Collider2D 挂隐藏 Static 刚体 | 手册有同样表述 | 相同 | 否（不是版本差异，是课程说法有误） |

> 结论：**本课几乎所有内容照 2022.3 直接用即可**；唯一新增项是 `Layer Overrides`。

---

## 十一、背诵版小结

1. 学 2D 物理前先学 3D 物理：`Rigidbody2D / Collider2D / Physics Material 2D / ForceMode2D / Vector2` 一一对应。
2. 2D 与 3D 刚体最大区别：**只在 XY 平面移动、只绕 Z 轴旋转、忽略 Z 坐标**。
3. 2D 碰撞产生条件同 3D：**双方都有碰撞器 + 至少一方有刚体**。
4. 2D 刚体多了 **`Body Type`** 三选一：`Dynamic`（默认）/ `Kinematic` / `Static`，切换会增减参数。
5. `Dynamic` 参数最全：Material、Simulated、Use Auto Mass、Mass、Linear Drag、Angular Drag、Gravity Scale、Collision Detection、Sleeping Mode、Interpolate、Constraints、Info。
6. 物理材质优先级：**碰撞器 Material > 刚体 Material > Physics 2D 的 Default Material > 引擎默认**；子碰撞器没设就用父刚体材质。
7. `Simulated` = 是否参与物理模拟（默认勾）；关闭后附属碰撞器/关节都退出模拟。
8. `Use Auto Mass` 勾选后质量 = 各 Collider2D 的 `density × area` 之和，`Mass` 只读；一般建议手动设质量（kg）。
9. `Linear Drag` 管平移阻力、`Angular Drag` 管旋转阻力；`Gravity Scale` 是重力系数（1 正常、0 不受重力、负数反向），3D 只有 `Use Gravity` 开关。
10. `Collision Detection` 2D 只有 `Discrete`（省、可能穿透）和 `Continuous`（贵、不穿透）；3D 有四种。
11. `Sleeping Mode`：`Never Sleep`（最耗，官方建议避免）/ `Start Awake`（默认，静止后睡）/ `Start Asleep`（最省，碰撞唤醒）。
12. `Interpolate`：None / Interpolate（按前几帧）/ Extrapolate（预测下一帧）；`Constraints`：Freeze Position X、Y + Freeze Rotation Z。
13. `Kinematic`：不受力、不受重力、质量无限，靠 `MovePosition / MoveRotation`（或 velocity）动；默认**只与 Dynamic 碰撞**；`Full Kinematic Contact` 勾选后可与所有 Body Type 碰撞（出回调、无碰撞响应）。
14. `Static`：不动、无限质量、最省，**只与 Dynamic 碰撞**；只挂 Collider2D 不挂刚体 = 隐藏的 Static 刚体，行为一样。
15. 选择：**要受力会动 → Dynamic；代码控制还要碰撞回调 → Kinematic；不动挨撞 → Static**；"Dynamic + 碰撞器"能覆盖大部分 2D 游戏。
16. API 照搬 3D：`GetComponent<Rigidbody2D>()`、`AddForce(Vector2, ForceMode2D)`、`velocity`、`AddTorque(float)`、`MovePosition / MoveRotation`；`ForceMode2D` 只有 `Force` 与 `Impulse`。
17. 2022.3 相对 2019.4 仅新增 `Layer Overrides`（Include / Exclude Layers）。

---

## 十二、内容正确性核查（权威资料验证）

> **核查基准：Unity 2022.3（规则3：先核 2022.3；本课参数基本一致，未发现需按版本重记的差异，仅见 1 处新增项；发现的是课程说法本身的问题，已针对该点回查 2019.4 确认两版口径相同）。** 结论分：**正确** / **正确（教学简化）** / **需修正或补充** / **版本差异** / **未核实（实测经验）**。

| 序号 | 课程 / AI 总结中的说法 | 核查结论 | 依据与说明 |
| :--: | :-- | :--: | :-- |
| 1 | 学 2D 物理前先学 3D 物理，两者非常类似 | 正确 | 2022.3 `rigidbody2D`：Rigidbody 2D 与标准 Rigidbody 共享类似属性，*"essentially provides the same functionality in 2D that the Rigidbody class provides in 3D"* |
| 2 | 2D 刚体用于模拟受力移动/旋转 | 正确 | `Rigidbody2D` 页：*"Rigidbody physics component for 2D sprites"*，加刚体后受重力并可用脚本施力 |
| 3 | 2D 与 3D 最大区别：只在 XY 平面移动、只绕垂直轴旋转 | 正确 | `rigidbody2D` 手册逐字：*"can only move along the XY plane and can only rotate on an axis perpendicular to that plane."* |
| 4 | 2D 物理忽略 Z 轴，Z 不同也能碰撞 | 正确 | 官方"只在 XY 平面移动"；演示为课堂实测 |
| 5 | 碰撞条件：双方都有碰撞器，至少一方有刚体 | 正确 | 手册 Glossary：collision *"when at least one has a Rigidbody component and is in motion"*；且 *"Rigidbody 2Ds can't collide with each other without Colliders"* |
| 6 | 动态刚体受重力与力，是默认类型，最耗性能 | 正确 | `Rigidbody2D-Dynamic`：默认类型、*"affected by gravity and forces"*、*"most performance-expensive Body Type"* |
| 7 | 材质优先级：碰撞器 > 刚体 > Physics 2D 默认材质 | 正确 | `Rigidbody2D-Dynamic` Material：*"A Collider 2D uses its own Material property if it has one set"*；都没有则用 Physics 2D 窗口默认材质；`class-Physics2DSettings` Default Material = 未单独指定时使用 |
| 8 | 子碰撞器没设材质会用父刚体材质 | 正确 | 手册：*"Any Collider 2D component added to the same GameObject or child GameObject is implicitly attached to that Rigidbody 2D"*；刚体 Material 为其所有附属碰撞器的公共材质 |
| 9 | AI："启用刚体（Body Type）"——勾选后受重力/力/碰撞影响 | **需修正（名称错）** | 该复选框是 **`Simulated`**（`Rigidbody2D.simulated`）：是否参与物理模拟；`Body Type` 是上方三选一下拉，两者不是一回事 |
| 10 | `Simulated` 控制刚体与子碰撞器/关节是否参与模拟 | 正确 | `Rigidbody2D.simulated`：「关闭时附属 Collider2D / Joint2D 也不参与物理模拟」；手册：默认勾选 |
| 11 | 勾选自动质量后 `Mass` 置灰，质量由碰撞器自动计算 | 正确（可补充） | `useAutoMass`：勾选时质量 = 所有附属 Collider2D 的 `density × area` 之和，mass 只读、碰撞器上出现 density |
| 12 | 建议手动设质量更准确 | 教学建议（非官方条款） | 官方只说明 false 时用显式 mass、true 时自动计算，未评价准确度；属经验建议 |
| 13 | 质量单位 kg，质量越大越难推动 | 正确 | 3D 手册 Mass 单位 kg（2D 同义）；`AddForce` 页：受力按 F = m·a |
| 14 | Linear Drag / Angular Drag 分别影响位移/旋转阻力 | 正确 | 手册：*"drag coefficient affecting positional movement"* / *"affecting rotational movement"* |
| 15 | `Gravity Scale` 可设 1/5/0/负数，3D 只有一个重力开关 | 正确（负值属实测） | `gravityScale`：*"control the proportion of that gravity applied"*，0 可关闭重力；负值反向为课堂实测+数值推导，手册未直述；3D `class-Rigidbody` 只有 `Use Gravity`、无 Gravity Scale（已核） |
| 16 | 2D 碰撞检测只有离散、连续两种；离散可能穿透 | 正确 | `CollisionDetectionMode2D` 仅 `Discrete` / `Continuous`；手册：Discrete *"allow ... to overlap or pass through ... if moving fast enough"*，Continuous 会算首个碰撞点、*"takes more CPU time than Discrete"*；3D 另有 Continuous Dynamic / Continuous Speculative（已核） |
| 17 | AI："离散（Discrete）：性能低" | **需修正（措辞）** | 离散是**性能开销低/计算量小**，不是"性能低"（低性能指卡）；Continuous 才更耗 CPU |
| 18 | 睡眠模式三种含义及用途 | 正确 | 手册 `Sleeping Mode`：Never Sleep / Start Awake / Start Asleep；`RigidbodySleepMode2D` API 同 |
| 19 | 课堂："最无脑就选 Never Sleep" | **需补充（官方不建议）** | 手册 Never Sleep：*"This should be avoided where possible, as it can impact system resources."* 与课堂建议相反，记 `Start Awake`（会动）/ `Start Asleep`（常静）更稳 |
| 20 | Interpolate：None / Interpolate（前一帧平滑）/ Extrapolate（预测下一帧） | 正确 | `RigidbodyInterpolation2D` 与手册逐项对应 |
| 21 | 约束为 Freeze Position X/Y、Freeze Rotation Z | 正确 | `RigidbodyConstraints2D`：FreezePositionX/Y、FreezeRotation（沿 Z 轴）；3D 为三轴平移+三轴旋转 |
| 22 | Info 显示实时物理数据，只读不改 | 未核实（实测） | 2022.3 与 2019.4 手册均未单列该 Inspector 折叠区；按课堂 Inspector 实测记，不影响使用 |
| 23 | 运动学刚体不受力、代码驱动、性能低于 Dynamic、只与 Dynamic 碰撞 | 正确 | `Rigidbody2D-Kinematic`：不受重力与力、需 `MovePosition` / `MoveRotation` 显式移动、*"only collide with Dynamic Rigidbody 2Ds"*、性能开销低于 Dynamic；补充：可用 velocity 移动但不受力/重力 |
| 24 | 切到运动学后质量、阻力、重力等参数消失 | 正确 | 手册 Kinematic 属性表：无 Use Auto Mass / Mass / Linear & Angular Drag / Gravity Scale；保留 Collision Detection、Sleeping Mode、Interpolate、Constraints |
| 25 | AI："Kinematic 额外参数：Enable Collision Detection / Is Kinematic" | **需修正（名称错）** | 实际是 **`Simulated`** 与 **`Full Kinematic Contact`**（`useFullKinematicContacts`）；"Is Kinematic" 是 3D Rigidbody 的字段，2D 用的是 Body Type 下拉 |
| 26 | Full Kinematic Contacts：启用可与所有类型碰撞，禁用只与动态碰撞 | 正确（可补充） | 手册：启用后可与所有 Body Type 碰撞，类似 Dynamic 但自身不被推走（无限质量）；API：会产生碰撞回调但**无碰撞响应**（碰撞器可重叠）；Kinematic/Static 若一方为 Trigger 仍会交互 |
| 27 | 静态刚体完全不动、无限质量、只与 Dynamic 碰撞、最省资源 | 正确 | `Rigidbody2D-Static`：*"immovable object with infinite mass"*、*"least resource intensive"*、*"only collides with Dynamic Rigidbody 2Ds"*、两个 Static 不支持碰撞 |
| 28 | 静态刚体参数最少（只有类型/材质/模拟开关） | 正确 | 手册 Static 属性表：Body Type、Material、Simulated（2022.3 另有 Layer Overrides） |
| 29 | 老师/AI："只加碰撞器的物体与所有刚体都能碰撞，与静态刚体有区别" | **需修正（关键）** | 2022.3 `Rigidbody2D-Static`：无 Rigidbody2D 的 Collider2D *"internally considered to be attached to a single hidden Static Rigidbody 2D component"*；2019.4 手册原文相同 → 裸碰撞器与 Static 刚体行为一致：都**只与 Dynamic 碰撞**（Trigger 例外）。两版一致，非版本差异 |
| 30 | 如何选择：Dynamic 受力会动 / Kinematic 代码控制 + 碰撞检测 / Static 不动挨撞 | 正确（教学总结） | 与三页 Body Type 手册定位一致；"Dynamic + 碰撞器能做大部分 2D 游戏"属经验 |
| 31 | API：`Rigidbody2D`、`AddForce(Vector2, ForceMode2D)`、`velocity`、`AddTorque` 与 3D 类似 | 正确 | API：`AddForce(Vector2 force, ForceMode2D mode = ForceMode2D.Force)`、`velocity`、`AddTorque(float, ForceMode2D)`、`MovePosition(Vector2)`、`MoveRotation(float)`；`ForceMode2D` 仅 Force / Impulse，3D `ForceMode` 有 4 种（已核） |
| 32 | 2D 力的模式只有两种 | 正确 | `ForceMode2D` 属性仅 Force、Impulse（3D 为 Force / Acceleration / Impulse / VelocityChange） |
| 33 | 2022.3 新增 `Layer Overrides`（Include / Exclude Layers） | **版本差异** | 2022.3 三种 Body Type 手册均列 Layer Overrides；2019.4 `class-Rigidbody2D` 无此项（已回查） |
| 34 | 转写噪声：`缸体`/`钢铁`、`rigid body 2D`、`box connect 2D`、`candide`、`StartAwake`、`佳丽` | 需修正（转写） | 正名 **刚体（Rigidbody 2D）**、`Rigidbody2D`、`Box Collider 2D`、`AddForce`、`AddTorque`、`Start Awake` |

**核查小结**：

- **无实质版本差异**：2019.4 与 2022.3 的 `Body Type` 体系、`Simulated`、`Use Auto Mass`、`Gravity Scale`、`Collision Detection`、`Sleeping Mode`、`Interpolate`、`Constraints`、`Full Kinematic Contact`、`ForceMode2D` 完全一致；**2022.3 仅新增 `Layer Overrides`**（课堂未讲，可忽略）。
- **必须修正的 4 处（都是说法/名称问题，不是版本问题）**：
  1. **"裸碰撞器能与所有刚体碰撞" ✘** —— 无刚体的 Collider2D 内部挂在隐藏 Static Rigidbody2D 上，**只与 Dynamic 碰撞**；与 Static 刚体没有行为区别（2022.3 与 2019.4 手册一致）。
  2. **AI 把 `Simulated` 写成"启用刚体（Body Type）" ✘** —— `Simulated` 是参与模拟开关，`Body Type` 是类型下拉。
  3. **AI 把 `Full Kinematic Contact` 写成 "Enable Collision Detection"、把 2D 参数写成 "Is Kinematic" ✘** —— 2D 是 `Body Type` 下拉 + `Full Kinematic Contact`。
  4. **AI "离散性能低" ✘** —— 应为"性能开销低、可能穿透"。
- **需补充的官方口径**：`Never Sleep` 官方建议避免（课堂说"最无脑选它"）；`Use Auto Mass` 的算法是 `density × area`；`Full Kinematic Contact` 只出回调、无碰撞响应；Kinematic 可用 `velocity` 移动但不受力。
- **上课实测、手册未明文的**：`Gravity Scale` 负数反向、`Info` 面板、Z 轴不同仍碰撞（由"仅 XY 平面"推出）。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 官方资料）
> - Rigidbody 2D 总览 2022.3（只沿 XY 平面移动、只绕垂直轴旋转、 overarching 说明）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-Rigidbody2D.html · https://docs.unity3d.com/2022.3/Documentation/Manual/rigidbody2D.html
> - Body Type 总览 2022.3（三种类型定义、切换会重算质量相关内部属性）：https://docs.unity3d.com/2022.3/Documentation/Manual/rigidbody2D-body-types.html
> - Body Type: Dynamic 2022.3（全部参数表、Discrete/Continuous、Sleeping Mode、Interpolate、Constraints、Material 说明）：https://docs.unity3d.com/2022.3/Documentation/Manual/Rigidbody2D-Dynamic.html
> - Body Type: Kinematic 2022.3（不受力、MovePosition/MoveRotation、只与 Dynamic 碰撞、Full Kinematic Contacts 说明）：https://docs.unity3d.com/2022.3/Documentation/Manual/Rigidbody2D-Kinematic.html
> - Body Type: Static 2022.3（只与 Dynamic 碰撞、最省、无限质量、隐藏 Static Rigidbody2D）：https://docs.unity3d.com/2022.3/Documentation/Manual/Rigidbody2D-Static.html
> - Physics 2D 设置 2022.3（Default Material、Gravity）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-Physics2DSettings.html
> - Scripting API 2022.3：`Rigidbody2D`（simulated / useAutoMass / gravityScale / useFullKinematicContacts / sleepMode / bodyType / AddForce / AddTorque / MovePosition / MoveRotation）、`RigidbodyType2D`、`CollisionDetectionMode2D`、`RigidbodySleepMode2D`、`RigidbodyInterpolation2D`、`RigidbodyConstraints2D`、`ForceMode2D`：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rigidbody2D.html
> - 3D 对照 2022.3：`class-Rigidbody`（Use Gravity / Is Kinematic / 四种 Collision Detection / 无 Gravity Scale）、`ForceMode`（4 种）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-Rigidbody.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/ForceMode.html
> - 2019.4 对照（隐藏 Static Rigidbody 2D 的同样表述、无 Layer Overrides）：https://docs.unity3d.com/2019.4/Documentation/Manual/class-Rigidbody2D.html

---

**相关笔记**：[[20-SpriteAtlas精灵图集]]（上一课 · 2D 渲染收尾）· [[学习笔记规则]] ｜ 下一课：2D 碰撞器
