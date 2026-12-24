> 课程：《Constant Force 2D · 恒定力》· 主讲：唐老师（Unity 核心 · 2D 物理系统）
> 用途：复习提纲 | 定位：**每物理帧给刚体"续力"**——`Force`（世界）/ `Relative Force`（本地）/ `Torque`（绕 Z 转） | 核查基准：**Unity 2022.3**
> 承接：[[25-PhysicsMaterial2D物理材质]]（上一课给接触面"摩擦/弹性"）→ 本课：用现成组件让刚体持续加速或旋转
> ✅ 本课**无版本差异**：2022.3 与 2019.4 的 Constant Force 2D 均为同 3 个参数、同释义、同行为。⚠️ 课堂/AI 总结有 2 处说法需纠正：① AI 写"Force.X = 10 → 向上加速"自相矛盾（**X 是水平轴，向上是 Y**）；② AI 写"之后因**无阻尼**趋于匀速转动"是反的——匀速靠 **Angular Drag（默认 0.05）** 与扭矩平衡，无阻尼会一直加速。

---

## 一、本课速览

```
Constant Force 2D（恒定力 2D）
├── ① 什么是恒定力 → 一个特殊脚本/组件，每个物理更新持续给 Rigidbody 2D 施加力
│     ├── 官方定位：给刚体持续加「线性力 + 扭矩」，适合随时间加速的一次性对象（如火箭发射）
│     └── 通俗理解：加上它 + 填好参数 → 刚体一直按这个方向加速移动 / 持续旋转
├── ② 三个参数
│   ├── Force（force）         → 线性力，世界坐标系（旋转物体后方向不变）
│   ├── Relative Force         → 线性力，相对刚体自身坐标系（旋转物体后方向跟着转）
│   └── Torque（torque）       → 扭矩，绕 Z 轴旋转；转到一定程度匀速（靠 Angular Drag 平衡）
└── ③ 使用建议：常用度低，了解即可；风车等"匀速旋转"别用它（直接 Transform.Rotate 更省）
```

> 一句话记忆：**`Force` 看世界、`Relative Force` 看自己、`Torque` 管自转；都是"每个物理更新（Fixed Timestep）加一次"，所以会越推越快。**

---

## 二、知识点一：什么是恒定力

| 项目 | 内容 |
| :-- | :-- |
| 官方定义 | *"Constant Force 2D is a quick utility for adding constant forces to a Rigidbody 2D."* 每个物理更新持续施加**线性力与扭矩** |
| 官方适用场景 | *"works well for one-shot objects like rockets, if you want them to accelerate over time rather than starting with a large velocity."*（随时间加速，而不是一开始就给很大速度） |
| 通俗理解 | 一个特殊脚本：只要挂在刚体上，就会按脚本里填的参数，**持续给它力**，让它不停移动或不停旋转 |
| 底层等价 | 官方 API：等价于**每个物理更新依次调用** `Rigidbody2D.AddForce`、`AddRelativeForce`、`AddTorque` |
| 需要什么 | `Rigidbody 2D`（且为 **Dynamic** 类型）；**不需要碰撞器**（没有碰撞器也能被推动） |
| 课堂场景 | 装饰性物体、演示；火箭推进类加速效果 |
| 不划算的场景 | 风车等**匀速旋转**：恒定力要靠扭矩+物理积分实现，持续施加有点浪费性能；直接旋转（`Transform.Rotate`）或直接设 `angularVelocity` 更简单 |
| 2D / 3D 对照 | 3D 也有 `Constant Force`；3D 面板有 **4 个参数**（`Force` / `Relative Force` / `Torque` / `Relative Torque`），2D 只有 **3 个**（2D 只绕 Z 轴转，不需要"相对扭矩"） |

---

## 三、知识点二：参数讲解

### 3.1 课堂准备与复现步骤

| 步骤 | 操作 | 说明 |
| :-- | :-- | :-- |
| 1 | 新建文件夹、脚本、场景 | 课堂惯例 |
| 2 | 场景创建 2D Sprite，选**菱形**图片 | 用来观察运动与旋转 |
| 3 | 添加 `Rigidbody 2D` | 必须是 2D 刚体，**不是 3D 的 Rigidbody** |
| 4 | 把 `Gravity Scale` 设为 `0`（暂时不受重力） | 否则会先往下掉，干扰观察 |
| 5 | **不加碰撞器** | 只希望它动/转，不希望碰撞干扰 |
| 6 | `Add Component` 搜 `Constant Force 2D` 添加 | 面板出现 3 个参数：`Force`、`Relative Force`、`Torque` |
| 7 | 运行后逐个改参数观察 | 见 3.3 ~ 3.5 |

### 3.2 三个参数总览

| Inspector 参数 | API 字段 | 类型 | 含义（官方） | 坐标系 | 效果 |
| :-- | :-- | :--: | :-- | :-- | :-- |
| `Force` | `force` | Vector2 | 每个物理更新施加于刚体的**线性力** | **世界 / 全局**坐标系（与刚体旋转无关） | 推动物体平移，持续加速 |
| `Relative Force` | `relativeForce` | Vector2 | 每个物理更新施加的线性力，**相对刚体自身坐标系** | **本地**坐标系（随刚体旋转变化） | 推着物体沿"自己的前方"动 |
| `Torque` | `torque` | float | 每个物理更新施加于刚体的**扭矩** | 2D 只有 Z 轴 | 让物体绕 Z 轴旋转 |

- **补充（官方 API）**：`Force` 与 `Relative Force` 都施加在**质心**上，因此**本身不产生扭矩**；想让它转只能用 `Torque`。
- **什么时候加？** 每个"物理更新"加一次——物理更新的时间间隔由 `Project Settings → Time → Fixed Timestep` 决定（默认 `0.02` 秒，即 50 次/秒），与渲染帧率无关（渲染掉帧时物理可能一帧补多次）。

### 3.3 演示 A：`Force`（世界坐标系）

| 填法 | 运行现象 | 说明 |
| :-- | :-- | :-- |
| `Force.Y = 10` | 物体持续**向上**加速 | 世界 Y 轴正方向 |
| `Force.X = 10` | 物体持续向**世界 X 正方向（右）**加速前进 | 世界 X 轴正方向 |
| 先把物体绕 Z 轴旋转一个角度，再 `Force.X = 10` | 物体**仍然横着（沿世界 X 轴）走** | `Force` 只看世界坐标轴，不管物体自己朝哪 |

> ⚠️ AI 总结写"在 `Force` 的 X 分量填入 10，运行后物体持续受**向上（Y 方向）**世界坐标系力加速上升"——自相矛盾。课堂实际是：先演示 `Y = 10` 向上，再演示 `X = 10` 向 X 正方向前进。

### 3.4 演示 B：`Relative Force`（本地坐标系）

| 填法 | 运行现象 | 说明 |
| :-- | :-- | :-- |
| 物体绕 Z 轴旋转后，`Relative Force.X = 10` | 物体沿**自身红色 X 轴**（本地 X 轴）方向移动 | 方向跟着物体旋转而旋转 |
| 同样姿势若用 `Force.X = 10` | 仍沿世界 X 轴水平移动 | 对比出两者差别：一个看自己、一个看世界 |

**`Force` vs `Relative Force` 对照**

| 对比项 | `Force` | `Relative Force` |
| :-- | :-- | :-- |
| 参考坐标系 | 世界（全局）坐标系 | 刚体自身（本地）坐标系 |
| 物体旋转后方向是否变 | **不变**（仍沿世界轴） | **变**（跟着物体一起转） |
| 施加位置 | 质心（不产生扭矩） | 质心（不产生扭矩） |
| 适用直觉 | 固定的风、外力、发射力 | 火箭/角色"朝自己前方"推进 |

### 3.5 演示 C：`Torque`（扭矩，绕 Z 轴转）

| 填法 | 运行现象 | 说明 |
| :-- | :-- | :-- |
| `Torque` 填一个非零值 | 物体绕 Z 轴**由慢到快转起来**，转到一定程度后**保持匀速旋转** | 扭矩提供角加速度；同时刚体默认的 `Angular Drag`（0.05）提供旋转阻力 |
| 若把 `Angular Drag` 设为 `0` | 物体**一直加速转**，不会自己匀速 | 没有旋转阻力与扭矩平衡 |

- **匀速的原因（纠偏）**：不是"无阻尼"，恰恰是**有阻尼**——`Angular Drag` 随角速度增大阻力增大，与 `Torque` 平衡后角速度不再增加。AI 总结"因无阻尼趋于匀速转动"原因写反。
- **想直接匀速转**：`Transform.Rotate`（不走物理，适合无碰撞需求的风车/装饰）或 `rb.angularVelocity = 度/秒`（走物理但不用持续加扭矩）。

### 3.6 等价代码写法（帮助理解"每物理更新加一次力"）

```csharp
// 官方说明：ConstantForce2D 每个物理更新相当于调用以下三个方法
// 所以要手写等价效果，应放在 FixedUpdate 里（与物理更新同步）
void FixedUpdate()
{
    rb.AddForce(new Vector2(0f, 10f));            // = Force（世界方向）
    rb.AddRelativeForce(new Vector2(10f, 0f));    // = Relative Force（本地方向）
    rb.AddTorque(5f);                             // = Torque（绕 Z 轴）
}
```

---

## 四、易错点排查表

| 现象 | 原因 / 排查 |
| :-- | :-- |
| 加了 Constant Force 2D 物体完全不动 | 刚体是 `Kinematic` / `Static`（官方：Kinematic 不被重力与力影响，只有 `Dynamic` 受力）；或组件未启用；或物体没加 `Rigidbody 2D` |
| 物体一动就往下掉 | 忘了把 `Gravity Scale` 设 0（或不用重力时应关闭重力影响） |
| 物体旋转后 `Force` 方向跟着歪了 | 你用的是 `Relative Force`；要固定世界方向改用 `Force` |
| 填了 `Force.X = 10` 却往上走 | 轴填错：X 是水平、Y 是竖直；别被 AI 总结的错句带偏 |
| 加了 `Torque` 越转越快停不下来 | `Angular Drag` 被设成了 0；恢复默认（0.05）或有阻尼的值 |
| 想让物体匀速转，结果越转越快 | 持续加 `Torque` 是加速模型；匀速请直接 `Transform.Rotate` / 设 `rb.angularVelocity` |
| 风车/装饰物用恒定力觉得浪费 | 同意：匀速旋转不需要力；直接转 Transform 更省（课堂观点） |
| 改了力大小但运动没变化 | 检查 `Rigidbody 2D` 的 `Constraints` 是否冻结了对应轴（`Freeze Position X/Y`、`Freeze Rotation Z`）；或 `Simulated` 关闭 |
| 力和帧率有关吗 | 无关：每物理更新（`Fixed Timestep`，默认 0.02s）加一次，不是每渲染帧 |
| 找不到 Constant Force 2D | `Add Component → Physics 2D → Constant Force 2D`（不要找成 3D 的 `Constant Force`） |

---

## 五、版本差异表（2022.3 与 2019.4）

| 项目 | 2019.4 | 2022.3 | 处理 |
| :-- | :-- | :-- | :-- |
| Constant Force 2D 参数 | `Force` / `Relative Force` / `Torque` | 同左（3 个） | 一致 |
| 释义与行为 | 每个物理更新持续加线性力/扭矩；火箭类加速 | 同左（手册原文一致） | 一致 |
| API 等价关系 | 相当于每物理更新调用 `AddForce` / `AddRelativeForce` / `AddTorque` | 同左 | 一致 |

> 结论：**本课无版本差异**，按 2022.3 正常记即可。课堂算式/界面与 2022.3 一致。

---

## 六、背诵版小结

1. 恒定力 `Constant Force 2D` = 每个物理更新持续给 `Rigidbody 2D` 施加**线性力 + 扭矩**的现成组件。
2. 适合**随时间加速**的对象，官方举例：**火箭发射**；也用于装饰性物体。
3. 三个参数：`Force`（世界线性力）、`Relative Force`（本地线性力）、`Torque`（扭矩，绕 Z 轴）。
4. `Force` 用**世界坐标系**：物体怎么转，`Force.X` 都沿世界 X 轴。
5. `Relative Force` 用**刚体本地坐标系**：物体怎么转，它就沿物体自己的 X 轴。
6. `Force` / `Relative Force` 都作用于**质心**，不产生扭矩；要转必须用 `Torque`。
7. 每个物理更新加一次：受 `Project Settings → Time → Fixed Timestep`（默认 0.02s / 50Hz）控制。
8. `Torque` 先让物体加速转，随后靠 **Angular Drag（默认 0.05）** 平衡成匀速；Angular Drag = 0 则一直加速（"无阻尼匀速"是错的）。
9. 使用时：`Rigidbody 2D` 设为 **Dynamic**；不想受重力把 `Gravity Scale` 设 0；**不需要碰撞器**。
10. 底层等价：每物理更新调用 `AddForce` / `AddRelativeForce` / `AddTorque`。
11. 用法局限：匀速旋转（风车）别用恒定力，直接 `Transform.Rotate` 更省；本组件实际用得少，了解参数即可。
12. 3D 的 `Constant Force` 多一个 `Relative Torque`（共 4 个参数）；2D 只有 3 个。

---

## 七、内容正确性核查（Unity 2022.3 官方资料）

| # | 说法（课堂文稿 / AI 总结） | 结论 | 依据（Unity 2022.3 官方） |
| :--: | :-- | :-- | :-- |
| 1 | 恒定力是特殊的脚本/组件，可以给 2D 刚体持续添加力 | ✅ 正确 | Manual：*"Constant Force 2D is a quick utility for adding constant forces to a Rigidbody 2D."* |
| 2 | 适合做随时间加速的对象，如火箭发射；持续加线性力和扭矩，让其移动和旋转 | ✅ 正确 | Manual：*"This works well for one-shot objects like rockets, if you want them to accelerate over time..."*；*"applies both linear and torque (angular) forces continuously to the Rigidbody 2D, each time the physics engine updates"* |
| 3 | 参数一共三个：`Force`、`Relative Force`、`Torque` | ✅ 正确 | Manual 属性表与 `ConstantForce2D` API 均为 `force` / `relativeForce` / `torque` 三项 |
| 4 | `Force` 是物理更新时施加的线性力，相对**世界坐标系** | ✅ 正确 | `ConstantForce2D.force`：*"specified in the global coordinate frame i.e. independent of the rigid-body rotation and is applied to the center-of-mass therefore no torque is generated."* |
| 5 | `Relative Force` 是物理更新时施加的线性力，相对**刚体对象自身坐标系** | ✅ 正确 | `ConstantForce2D.relativeForce`：*"specified in the local rigid-body coordinate frame i.e. dependent on the rigid-body rotation and is applied to the center-of-mass therefore no torque is generated."* |
| 6 | 物体旋转后，`Force.X` 仍横着走；`Relative Force.X` 沿自身 X 轴走 | ✅ 正确（课堂实测） | 与第 4、5 行坐标系统一定义一致 |
| 7 | `Torque` 是施加于 2D 物体的扭矩，使其绕 Z 轴旋转 | ✅ 正确 | `ConstantForce2D.torque`：*"The torque applied to the rigidbody each physics update."*；2D 平面旋转轴即 Z |
| 8 | 物理更新时间可在 `Project Settings → Time` 设置，受 `Fixed Timestep` 影响 | ✅ 正确 | 3D 手册 Time 页：*"Fixed Timestep: A frame-rate-independent interval that dictates when physics calculations and FixedUpdate() events are performed."*（默认 0.02 秒为 Inspector 默认值，手册 2D 页面未列数值） |
| 9 | AI："`Force` 的 X 分量填入 10 → 物体持续受向上（Y 方向）力而加速上升" | ❌ **错误/自相矛盾** | X 分量为世界 X 轴（水平），向上需 `Y = 10`；课堂文稿即：先"向上的力"、后"X 上面填十 → 向 X 正方向前进" |
| 10 | 填非零 `Torque` 后物体开始加速转动，转到一定程度后保持匀速 | ✅ 正确（课堂实测） | 现象与"每物理更新加扭矩 + 刚体自带 `Angular Drag` 阻力"一致 |
| 11 | AI："随后因**无阻尼**趋于匀速转动" | ❌ **原因写反** | `Rigidbody2D.angularDrag`：*"A higher value of angular drag will cause an object's rotation to come to rest more quickly following a collision or torque."*；匀速是扭矩与角阻力平衡，`Angular Drag = 0` 会持续加速 |
| 12 | 需添加 2D 刚体（`Rigidbody 2D`），不是 3D 刚体 | ✅ 正确 | Manual 通篇为 `Rigidbody 2D`；且只有 **Dynamic** 受力：Kinematic 页 *"While a Dynamic Rigidbody 2D is affected by gravity and forces, a Kinematic Rigidbody 2D is not."* |
| 13 | 暂时不受重力影响（AI 写明 `gravityScale = 0`） | ✅ 正确 | `Rigidbody2D.gravityScale` 概念（前课已核）；0 = 不受重力影响 |
| 14 | 不需要碰撞器，也能让它动起来 | ✅ 正确 | Constant Force 2D 作用对象是 `Rigidbody 2D`，手册与 API 均未要求 Collider |
| 15 | 恒定力脚本等价于"每个物理更新加一次力" | ✅ 正确（官方明文） | `ConstantForce2D`：*"This is equivalent of calling Rigidbody2D.AddForce, Rigidbody2D.AddRelativeForce and Rigidbody2D.AddTorque each physics update."* |
| 16 | 3D 物理也有恒定力脚本（`Constant Force`） | ✅ 正确 | 3D Manual：`Constant Force component reference`；参数为 `Force` / `Relative Force` / `Torque` / `Relative Torque` 四个（2D 无 `Relative Torque`） |
| 17 | 课堂经验：风车类匀速旋转直接用旋转实现更省，恒定力用得少、了解即可 | ✅ 合理经验（非官方量化） | 官方仅说明每物理更新持续施加力/扭矩（= 持续走物理积分）；"性能更省"为课堂经验，可保留 |
| 18 | AI 命名："力（Linear Force）"、"相对力（Relative Linear Force）" | ⚠️ 名称不规范 | Inspector 与 API 正式名：**Force**（`force`）、**Relative Force**（`relativeForce`）、**Torque**（`torque`） |
| 19 | 转写：`constant false 2D`、`spread 对象`、`刚体/缸体`、`运用题当中`、`多边形就创建一个 spread` | ⚠️ 需正名 | **Constant Force 2D**、**Sprite**、**Rigidbody 2D**、运行时/编辑器、Sprite |

**核查小结**

- **无版本差异**：2022.3 与 2019.4 的 Constant Force 2D 三参数、定义、行为完全一致。
- **须纠正 2 处（课堂/AI 口径问题）**：
  1. AI 总结"`Force.X = 10` → 向上加速"轴写错；课堂是 `Y = 10` 向上、`X = 10` 向世界 X 轴正方向；
  2. AI 总结"Torque 后因**无阻尼**趋于匀速"原因反了：匀速来自 `Angular Drag`（Rigidbody 2D 默认 0.05）与扭矩平衡；`Angular Drag = 0` 会持续加速。
- **官方补充口径**：`Force` / `Relative Force` 均作用在**质心**、不产生扭矩；组件等价于每个物理更新调用 `AddForce` / `AddRelativeForce` / `AddTorque`；只有 Dynamic 刚体受力（Kinematic 不受力）；3D `Constant Force` 比 2D 多 `Relative Torque`。
- **未在官方手册明列数值**：2D 刚体 `Angular Drag` 默认 0.05（Inspector 默认值；3D 手册明写 0.05，本课按编辑器默认值与课堂现象记）；`Fixed Timestep` 默认 0.02 秒（Time 手册页只给定义）。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 官方资料）
> - Constant Force 2D 手册 2022.3（定义、火箭场景、Force / Relative Force / Torque 属性表）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-ConstantForce2D.html
> - `ConstantForce2D` 脚本 API 2022.3（三属性、等价于 AddForce/AddRelativeForce/AddTorque）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/ConstantForce2D.html
> - `ConstantForce2D.force`（世界坐标系、质心、无扭矩）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/ConstantForce2D-force.html
> - `ConstantForce2D.relativeForce`（本地刚体坐标系、质心、无扭矩）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/ConstantForce2D-relativeForce.html
> - `ConstantForce2D.torque`：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/ConstantForce2D-torque.html
> - 3D Constant Force 手册 2022.3（4 参数）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-ConstantForce.html
> - Time 设置手册 2022.3（Fixed Timestep 定义）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-TimeManager.html
> - Rigidbody 2D 手册 2022.3（Kinematic 不受力、Dynamic 受力）：https://docs.unity3d.com/2022.3/Documentation/Manual/Rigidbody2D-Kinematic.html
> - `Rigidbody2D.angularDrag` 2022.3：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rigidbody2D-angularDrag.html

---

**相关笔记**：[[25-PhysicsMaterial2D物理材质]]（上一课）· [[23-Collider2D碰撞器]] · [[22-Rigidbody2D刚体]] · [[学习笔记规则]]
