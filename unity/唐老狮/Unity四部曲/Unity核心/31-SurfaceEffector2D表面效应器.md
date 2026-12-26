> 课程：《Surface Effector 2D · 表面效应器》· 主讲：唐老师（Unity 核心 · 2D 物理系统 · 效应器专题收官）
> 用途：复习提纲 | 定位：**让"表面"产生切向速度**——模拟传送带、恒速电梯；本课也是五种 2D 效应器的收尾总结 | 核查基准：**Unity 2022.3**
> 承接：[[30-PlatformEffector2D平台效应器]]（上一课：单向碰撞平台）→ 本课：**沿表面施加切向力**（跑得慢就往目标速度推）→ 专题收尾：五种效应器回顾 + 不迷信内置组件
> ⚠️ 按**规则3**：2022.3 核对通过，**未回查 2019.4**，不列版本差异项。⚠️ 需纠正/精确 4 处：① 不勾 `Is Trigger` 是官方**通常做法**而非强制（触发源重叠时同样施力）；同时**修正第 30 课说法**——表面效应器官方同样是 typically non-trigger，"平台是唯一不用 Trigger"不成立；② **`Force Scale` 不是最终速度**：最终沿面速度由 `Speed(+Variation)` 决定，`Force Scale` 只是"冲向目标速度所施加冲量力"的缩放；③ `Use Friction` / `Use Bounce` 是**放行/屏蔽已有物理材质**的摩擦、弹力，不是凭空造摩擦/弹力；④ AI 把 `Use Contact Force` 解释成"接触物体的表面出点"是转写笔误，应为**接触点（point of contact）**。

---

## 一、本课速览

```
2D 物理系统 · 效应器（Effectors 2D）· 第 8 讲：Surface Effector 2D 表面效应器（专题收官）
├── ① 是什么
│     官方：沿碰撞器表面施加切向力，使物体达到指定沿面速度 —— 类比传送带
│     课堂：做传送带 / 恒速电梯，让站上去的物体被"带着走"
│     与平台效应器同样：碰撞器**通常不勾 Is Trigger**（要真实接触），只勾 Used By Effector
├── ② 怎么搭
│     方形 Sprite（紫色半透明、Order in Layer 10）+ Box Collider 2D（勾 Used By Effector、不勾 Is Trigger）
│     + Surface Effector 2D（添加后无警告）
├── ③ 参数（2022.3 Inspector 顺序）
│      Use Collider Mask / Collider Mask
│      Speed                ← 沿表面要维持的目标速度（默认 1）
│      Speed Variation      ← 0~该值的随机数加到 Speed（填 5 → 1~6；负值 → 随机减速）
│      Force Scale          ← 冲向目标速度所施加冲量力的缩放（0=完全不出力；1=全力，官方建议 <1；课堂默认 0.1）
│      Use Contact Force    ← 冲量力施在"接触点"还是"质心"（接触点可能让目标旋转）
│      Use Friction         ← 是否放行物理材质的摩擦
│      Use Bounce           ← 是否放行物理材质的弹力
└── ④ 收尾：五种效应器各管什么 + 效应器只是封装好的代码，不匹配就自己写
```

> 一句话记忆：**表面效应器 = "看不见的传送带"：`Speed` 定目标带速、`Speed Variation` 加随机抖动、`Force Scale` 定推力大小（不是速度本身，别填 1）；`Use Contact Force` 决定力打在接触点还是质心（打接触点会翻滚）；`Use Friction/Bounce` 决定表面让不让材质的摩擦/弹力生效。**

---

## 二、知识点一：表面效应器是什么

| 项目 | 内容 | 官方依据 |
| :-- | :-- | :-- |
| 官方定义 | `Surface Effector 2D`：沿效应器所用碰撞器的**表面施加切向力**，尝试让物体达到指定的沿面速度；**类比传送带** | 2022.3 Manual `class-SurfaceEffector2D` |
| API 一句话 | "Applies tangent forces along the surfaces of colliders."；可做**恒速电梯**和**移动表面** | `SurfaceEffector2D` API |
| **Trigger 用法** | 官方：与效应器配合的碰撞器**通常设为非 Trigger**，以便其它碰撞器能与表面**接触**；API：源是 Trigger → 目标**重叠**就施力，源非 Trigger → 目标**接触**时才施力 | Manual 顶部 + API |
| 课堂做法 | 添加 `Box Collider 2D` 勾 `Used By Effector`，**不勾** `Is Trigger`；加组件后**没有报警告** | 课堂演示 + 官方"typically non-triggers" |
| 受力对象 | 官方 `speed` 说明：通过**持续对目标 `Rigidbody2D` 施加冲量力**来维持该速度（目标需是 Dynamic 刚体才会被带动） | `speed` API + [[22-Rigidbody2D刚体]] |
| 与平台效应器的区别 | 平台：筛碰撞方向（单向）；表面：不改碰撞方向，只给**沿表面的切向速度** | Manual 对照 |

> **课堂关注点**：老师强调"表面"二字——要的是**接触表面**时触发，所以不勾 `Is Trigger`。官方口径是"通常"而非"必须"：非 Trigger 走接触判定，Trigger 走重叠判定（API 明文支持）。

---

## 三、知识点二：参数详解（2022.3 Inspector）

| # | 参数（Inspector） | 作用 | 要点 / 取值 | 官方依据 |
| :-- | :-- | :-- | :-- | :-- |
| 1 | `Use Collider Mask` | 是否用碰撞器遮罩筛选可交互层；关闭则改用**全局碰撞矩阵** | 同其它效应器（Effectors 通用） | Manual / `Effector2D` |
| 2 | `Collider Mask` | 选哪些 Layer 的目标能和效应器交互 | 仅勾选 `Use Collider Mask` 时显示 | Manual |
| 3 | `Speed` | **沿表面要维持的目标速度** | 默认 1（课堂/Inspector）；持续施加冲量力维持 | Manual + `speed` API |
| 4 | `Speed Variation` | **速度随机增加量**：取 `0 ~ Speed Variation` 的随机数**加到 Speed** | 填 5、Speed=1 → 1~6；填 0 → 恒为 1；**填负值 → 随机减少速度** | Manual + `speedVariation` API |
| 5 | `Force Scale` | **冲向目标速度时所施加冲量力的缩放** | 0 = 不施加任何力（等于禁用）；1 = 全力；官方**建议 < 1**（1 会压制物体上其它力，如跳跃力）；课堂默认 0.1 | Manual + `forceScale` API |
| 6 | `Use Contact Force` | 冲量力施加在**接触点**（true）还是**质心**（false） | true → 可能使目标**旋转**；false → 施于质心，**不产生旋转** | `useContactForce` API |
| 7 | `Use Friction` | 是否让接触面的**物理材质摩擦**生效 | false：任何已指派材质的摩擦都不用；true：已有摩擦才用 | `useFriction` API |
| 8 | `Use Bounce` | 是否让接触面的**物理材质弹力**生效 | false：任何已指派材质的弹力都不用；true：已有弹力才用 | `useBounce` API |

### 3.1 `Speed` 与 `Force Scale` 的分工（最容易混）

| 参数 | 管什么 | 改动效果 | 常见误区 |
| :-- | :-- | :-- | :-- |
| `Speed`（+ `Speed Variation`） | **目标带速**（最终沿面速度） | 改成 3 → 传送带目标速度变成 3 | 以为 `Force Scale` 也决定最终速度 |
| `Force Scale` | 达到/维持该速度时的**冲量力大小** | 0 → 不施力（失效）；调大 → 更快逼向目标速度、更不容易被摩擦/外力拖慢 | 以为"值越高最终速度越快"；老师所说"最终速度由 Speed 和 Force Scale 共同计算"**不够严谨** |

- 官方原文：`forceScale` 是 "the scale of the impulse force applied **while attempting to reach the surface speed**"——对象是"力"，目标是 `Speed`。
- 课堂现象（Force Scale 调到 0.5 后"感觉更快"）可解释为**加速更猛、更快到速**，不是稳态速度变了。
- 官方警告：`Force Scale = 1` 施加全力，**可能抵消施加到目标上的其它力**（如跳跃），建议取 **< 1**。

### 3.2 `Speed Variation` 数值速查

| Speed | Variation | 实际速度范围 | 说明 |
| :--: | :--: | :--: | :-- |
| 1 | 0 | 恒 1 | 不随机 |
| 1 | 5 | 1 ~ 6 | 课堂例子：`1 + random(0,5)`，每次接触/周期随机 |
| 3 | 1 | 3 ~ 4 | 每帧/每次取随机加到基础速度上 |
| 1 | -0.5 | 0.5 ~ 1 | 官方补充：**负值 = 随机减速** |

### 3.3 `Use Contact Force`：力打在哪儿

| 状态 | 施力点 | 结果 | 课堂演示 |
| :-- | :-- | :-- | :-- |
| `false`（默认） | 刚体**质心** | 只平动、**不产生旋转**（官方：no rotation is produced） | 开/关都不转 |
| `true` | **接触点** | 力臂偏离质心 → 产生**扭矩**，可能让目标旋转 | 关掉角色 Z 轴旋转约束后勾选 → 角色被带倒 |

- 用途：方块/箱子在传送带上**打滚**（勾 `Use Contact Force`）；角色一般**不希望被转倒**，所以给角色 `Rigidbody 2D` 加 Z 轴旋转约束（`Freeze Rotation Z`，见 [[22-Rigidbody2D刚体]] `Constraints`）并保持 `Use Contact Force` 关闭。

### 3.4 `Use Friction` / `Use Bounce`

| 参数 | 关闭（false） | 开启（true） | 注意 |
| :-- | :-- | :-- | :-- |
| `Use Friction` | 忽略任何已指派物理材质的摩擦 | 使用材质中**已有**的摩擦 | 材质摩擦为 0 时开了也没摩擦 |
| `Use Bounce` | 忽略任何已指派物理材质的弹力 | 使用材质中**已有**的弹力 | 物体没弹性时开了也不弹；弹力来自碰撞双方的物理材质（见 [[25-PhysicsMaterial2D物理材质]]） |

---

## 四、课堂演示复现

### 4.1 搭建步骤

1. 场景中创建 **2D Sprite**（方形图）→ 颜色改为**紫色、半透明** → 拉长作为传送带 → `Order in Layer` 设为 **10**（盖在角色上方/明显可见）。
2. 加 `Box Collider 2D`，勾选组件底部的 **`Used By Effector`**；**不勾 `Is Trigger`**。
3. 加 `Surface Effector 2D`（添加后**没有警告**）。

### 4.2 第一次运行：站上去为什么不动？（重点排查）

| 现象 | 原因 | 解决 |
| :-- | :-- | :-- |
| 角色能正常移动到平面上，但站上去**没有被带动** | **不是效应器问题**：角色脚本每帧 `rigidbody2D.velocity = new Vector2(h * moveSpeed, velocity.y)`，没按键时 `h = 0`，每帧把 **X 速度硬写回 0**，把效应器刚给的速度覆盖掉了 | 只在有输入时才改 X 速度：`if (h != 0) rigidbody2D.velocity = new Vector2(h * moveSpeed, rigidbody2D.velocity.y);` |

```csharp
void Update()
{
    h = Input.GetAxis("Horizontal");
    // 只有玩家有输入时才改 X 速度；没输入就保留物理/效应器给出的速度
    if (h != 0)
        rigidbody2D.velocity = new Vector2(h * moveSpeed, rigidbody2D.velocity.y);

    if (h < 0)      sr.flipX = true;
    else if (h > 0) sr.flipX = false;

    if (Input.GetKeyDown(KeyCode.Space))
    {
        GameObject obj = Instantiate(Resources.Load<GameObject>("BulletObj"),
                                     transform.position, Quaternion.identity);
        obj.GetComponent<BulletObj>().ChangeMoveDir(sr.flipX ? Vector3.left : Vector3.right);
    }
}
```

> **核心提醒**：直接给 `velocity` 赋值是**覆盖**，不是叠加；它会把其它力/效应器产生的速度一并抹掉。要叠加力请用 `AddForce` 系列或像上面这样加条件保护（见 [[26-ConstantForce2D恒定力]] 的 `AddForce` 用法）。

### 4.3 参数实验记录

| 操作 | 观察到的现象 | 对应机制 |
| :-- | :-- | :-- |
| 修正代码后站上去仍不动 → 调整 `Speed`（改到 **3**） | 角色像站在**传送带上**被持续带着走 | `Speed` = 目标沿面速度 |
| `Force Scale` 从 0.1 改到 **0.5** | 上去后"变化更快"，很快到速 | 推力更大，更快逼向 `Speed`；**不改变最终带速** |
| 勾 `Use Contact Force`，**关闭**角色 Z 轴旋转约束 | 角色被带得**旋转、直接倒下** | 力作用于接触点 → 产生扭矩 |
| 不勾 `Use Contact Force`（或重新打开 Z 轴约束） | 角色保持直立，不被转倒 | 力作用于质心 / 约束锁死 Z 旋转 |
| 想让物体在带上**打滚** | 必须打开 `Use Contact Force` | 同上 |
| 角色类游戏 | 一般给 `Rigidbody 2D` 加 Z 轴旋转约束 + 不勾 `Use Contact Force` | 防止被传送带甩倒 |

---

## 五、专题收尾：五种效应器回顾与自定义

### 5.1 五种 2D 效应器分工（官方 + 课堂）

| 效应器 | 官方一句话 | 课堂定位 |
| :-- | :-- | :-- |
| `Area Effector 2D` | 灵活地改变力的**大小与方向** | "效应器综合体"，区域内可任意施力（[[27-AreaEffector2D区域效应器]]） |
| `Buoyancy Effector 2D` | 模拟**浮力、流体流动与流体阻力** | 默认向上浮力，用 `Density` 比较确定沉浮（[[28-BuoyancyEffector2D浮力效应器]]） |
| `Point Effector 2D` | 以某点为中心**吸引或排斥** | 吸引/排斥（[[29-PointEffector2D点效应器]]） |
| `Platform Effector 2D` | 平台行为，如**单向碰撞** | 平台跳跃游戏（[[30-PlatformEffector2D平台效应器]]） |
| `Surface Effector 2D` | 做**传送带** | 传送带 / 恒速电梯 |

### 5.2 不要把效应器当"黑盒信仰"

| 观点 | 说明 |
| :-- | :-- |
| 本质 | 效应器只是 Unity 预先写好、暴露了一堆参数的**代码**（组件）；官方也把它描述为"配合 Collider 2D 引导物理力的组件" |
| 不匹配怎么办 | 需求只是"类似"而不完全匹配时，完全可以**自己写**：在物体上挂碰撞器 → 脚本里检测碰撞/触发（`OnCollisionStay2D` / `OnTriggerStay2D`，见 [[23-Collider2D碰撞器]]）→ 对进入的目标**持续施加力**（`AddForce`） |
| 心态 | 不要过度依赖内置效应器；理解原理后自己实现更灵活 |

### 5.3 课后练习

> 在上一道练习题（角色场景）的基础上，**自己动手在场景中加入各种对应的效应器**（区域/浮力/点/平台/表面），让场景玩法更具多样性——相当于独立复现一遍课堂演示，加深印象。

---

## 六、易错点排查表

| # | 易错点 | 正确认识 |
| :-- | :-- | :-- |
| 1 | 以为效应器没生效，其实是**代码每帧覆盖 velocity** | 只有输入时才赋值 X 速度；不要在无输入时把 X 速度写回 0 |
| 2 | 把 `Force Scale` 当"最终速度" | 最终速度看 `Speed(+Variation)`；`Force Scale` 只是冲量力缩放，0=不出力，1=全力（建议 <1） |
| 3 | `Speed Variation` 填 5 以为速度是 1±5 | 是 `1 + random(0,5)` = **1~6**；要减速请填**负数** |
| 4 | 认为勾了 `Use Friction`/`Use Bounce` 就一定有摩擦/反弹 | 只是**放行已有物理材质**的对应属性，没材质/材质为 0 时仍无效 |
| 5 | 角色上带后被转倒，以为是 Bug | 检查是否勾了 `Use Contact Force` 且没锁 Z 旋转；角色一般勾约束 + 不勾该项 |
| 6 | 以为表面效应器勾 `Is Trigger` 会报错/完全不可用 | 官方只说"通常非 Trigger"；Trigger 源也能施力（重叠时），但"表面接触"语义用非 Trigger 更合适 |
| 7 | 把"效应器"神化 | 它只是封装代码；不匹配就自己用碰撞检测 + 持续加力实现 |
| 8 | 转写噪声：`spread`=Sprite、`box canada 2D`/`connect 2D`=Box Collider 2D、`surface effector 2D`=Surface Effector 2D、`traver`/`trigger`=Is Trigger、`表面着色器`=表面效应器、`位移相关`=唯一相关 | 以 Inspector 名称为准 |

---

## 七、版本差异

按**规则3**：2022.3 官方手册与 API 核对通过，**未回查 2019.4**，不列差异项。

---

## 八、背诵版小结

1. `Surface Effector 2D`：沿碰撞器**表面施加切向力**，使物体达到指定沿面速度，类比**传送带**（官方也可做恒速电梯）。
2. 搭配的碰撞器**通常不勾 `Is Trigger`**，只勾 `Used By Effector`；添加组件无警告。
3. Inspector 8 项：`Use Collider Mask`、`Collider Mask`、`Speed`、`Speed Variation`、`Force Scale`、`Use Contact Force`、`Use Friction`、`Use Bounce`。
4. `Speed`：沿面要维持的目标速度（默认 1），靠**持续冲量力**维持。
5. `Speed Variation`：取 `0~该值` 的随机数**加到 Speed**；填 5 → 1~6；**负值 → 随机减速**。
6. `Force Scale`：冲向目标速度时的冲量力缩放；0=不出力，1=全力，官方建议 **<1**（1 会压制其它力，如跳跃）。
7. `Speed` 管目标速度、`Force Scale` 管推力大小——"最终速度由两者共同计算"不严谨。
8. `Use Contact Force`：true → 力打在**接触点**，可致旋转；false → 打质心，不旋转。
9. 打滚效果需开 `Use Contact Force`；角色一般加 Z 轴旋转约束（`Freeze Rotation Z`）防转倒。
10. `Use Friction` / `Use Bounce`：false 忽略已指派材质的摩擦/弹力；true 才使用已有摩擦/弹力。
11. 角色站上传送带不动：先查脚本是否在无输入时把 `velocity.x` 写成 0（覆盖了效应器给的速度）。
12. 正确写法：`if (h != 0) velocity = new Vector2(h * moveSpeed, velocity.y);`——有输入才改。
13. 五种效应器：区域（综合施力）、浮力（向上浮力+密度）、点（吸引/排斥）、平台（单向碰撞）、表面（传送带）。
14. 效应器本质是封装好的代码；不匹配时可自写：碰撞/触发检测 + 持续 `AddForce`。

---

## 九、内容正确性核查（权威资料验证 · Unity 2022.3）

| # | 说法（课堂文稿 / AI 总结） | 结论 | 官方依据 |
| :-- | :-- | :-- | :-- |
| 1 | 表面效应器用来做传送带 | ✅ 正确 | Manual："analogous to a conveyor belt"；Effectors2D："Use Surface Effector 2D to create conveyor belts" |
| 2 | 官方定义：沿表面施加切向力以达到指定沿面速度 | ✅ 正确 | Manual 首段；`SurfaceEffector2D`："Applies tangent forces along the surfaces of colliders" |
| 3 | 搭配的碰撞器不勾 `Is Trigger`，因为要接触表面 | ✅ 方向正确：官方"would typically be set as non-triggers so that other colliders can come into contact with the surface" | Manual 顶部 |
| 4 | 老师：表面效应器允许不用 Trigger，添加后没有警告 | ✅ 正确（非强制）；API 还说明源为 Trigger 时**重叠即施力** | `SurfaceEffector2D` API 首段 |
| 5 | AI："若勾选 Is Trigger 会导致物体相交而非表面接触" | ⚠️ 表述不精确：Trigger 并非不可用，只是按重叠判定；非 Trigger 才是"接触"语义 | `SurfaceEffector2D` API |
| 6 | 场景：方形 Sprite、紫色半透明、层级 10 | ✅ 课堂搭建事实（层级=Order in Layer） | 课堂文稿 |
| 7 | `Speed` 表面保持的速度，默认 1 | ✅ 功能正确；**默认值 1 手册未列**，按课堂/Inspector 记录 | Manual `Speed`；`speed` API（未写默认） |
| 8 | `Speed Variation` 填 5、Speed=1 → 速度 1~6；填 0 → 恒为 1 | ✅ 正确：`0~variation` 随机数加到 Speed | Manual + `speedVariation` API |
| 9 | （课堂/AI 未提）Variation 负值 | ✅ 官方补充：可填负值随机**减小**速度 | Manual `Speed Variation` + `speedVariation` API |
| 10 | `Force Scale` 缩放沿表面移动时施加的力；0=不施力（相当于禁用） | ✅ 正确 | `forceScale` API："0 stops any impulse force"；Manual "If this is 0, then Unity applies no force" |
| 11 | `Force Scale` 值越低越慢、越高越快；"最终速度由 Speed 和 Force Scale 共同计算" | ⚠️ 需精确：**最终沿面速度由 `Speed(+Variation)` 决定**；`Force Scale` 是"attempting to reach the surface speed"的冲量力缩放（影响加速快慢/抗阻能力） | `forceScale` API + Manual `Force Scale` |
| 12 | 建议不要把 `Force Scale` 设成 1（会抵消跳跃等其它力） | ✅ 正确；官方："Entering 1 to apply full force can counteract any other forces… recommended to enter a value less than 1" | Manual `Force Scale` |
| 13 | `Force Scale` 默认 0.1 | ⚠️ 手册未列默认值；按课堂/Inspector 口径记录（老师："默认就让它 0.1 都行"） | 课堂文稿（Manual 未载） |
| 14 | `Use Contact Force`：对接触点施加力；开启可能让对象旋转，关闭不旋转 | ✅ 正确：true → 接触点，可致旋转；false → 质心，无旋转（no rotation is produced） | `useContactForce` API + Manual |
| 15 | AI 写"对接触物体表面的**出点**施加力" | ❌ 笔误 → 应为**接触点（point of contact）** | `useContactForce` API |
| 16 | 角色勾 `Use Contact Force` 且无 Z 约束 → 被带倒 | ✅ 机制成立：力作用于接触点产生扭矩；加 Z 旋转约束后不转 | `useContactForce` API + 课堂实测 |
| 17 | 让方块在传送带上打滚需打开 `Use Contact Force` | ✅ 合理（接触点施力产生旋转） | `useContactForce` API + 课堂实测 |
| 18 | `Use Friction`：是否使用摩擦力 | ✅ 正确，更精确：false → 不用任何已指派材质的摩擦；true → 使用已有摩擦 | `useFriction` API + Manual |
| 19 | `Use Bounce`：是否使用弹力 | ✅ 正确，更精确：false → 不用任何已指派材质的弹力；true → 使用已有弹力 | `useBounce` API + Manual |
| 20 | 角色站上平面没被带动，原因是脚本每帧把 X 速度设为 0，覆盖了效应器速度 | ✅ 机制正确：直接赋 `velocity` 覆盖刚体速度；效应器靠持续冲量力提速 | `speed` API + 课堂实测 |
| 21 | 修复：仅在 `h != 0` 时改 X 速度，其余时候保留现速度 | ✅ 正确写法（示例代码逻辑无误） | 课堂文稿 |
| 22 | 效应器可视为 Unity 写好的代码；不匹配时可自写碰撞检测 + 持续加力 | ✅ 合理的工程结论（官方：效应器是配合 Collider 2D 引导物理力的组件） | `Effectors2D` + `Effector2D` API |
| 23 | 五种效应器回顾：区域=综合施力、浮力=向上浮力+密度、点=吸引排斥、平台=平台跳跃、表面=传送带 | ✅ 与官方分工一致（Area 变力与角度、Buoyancy 浮力/流体、Point 吸斥、Platform 单向碰撞、Surface 传送带） | `manual/Effectors2D` |
| 24 | 转写：`surface effector 2D`（应为 Surface Effector 2D）、`box canada 2D`（Box Collider 2D）、`traver`（Trigger）、`spread`（Sprite）、`表面着色器`（表面效应器） | ⚠️ 需正名 | Inspector/官方英文名 |

**核查小结**

- **按规则3**：2022.3 手册与 API 核对通过（定义、8 个参数、行为），**未回查 2019.4**，不形成版本差异结论。
- **须纠正 1 处**：`Force Scale` 不是"最终速度"的组成部分——最终沿面速度由 `Speed(+Variation)` 定，`Force Scale` 只是冲向该速度时冲量力的缩放（0 完全不出力、1 全力且官方建议 <1）。老师"值越高越快 / 最终速度由 Speed 和 Force Scale 共同计算"应理解为"加速更快、更快到速"。
- **须精确 2 处**：① `Use Friction` / `Use Bounce` 是"是否采用已指派物理材质的摩擦/弹力"，并非自动创造摩擦/弹力；② 不勾 `Is Trigger` 是官方"通常做法"，触发源重叠时也会施力。
- **修正旧笔记**：第 30 课曾说平台效应器是"唯一不做 Trigger 的效应器"——本课官方文档明确表面效应器同样 "typically non-triggers"，已同步改第 30 课笔记为"平台与表面这类接触型效应器通常不设 Trigger"。
- **官方补充（课堂/AI 未提）**：`Speed Variation` 支持**负值**随机减速；`Speed` 靠"持续对目标 `Rigidbody2D` 施加冲量"维持；`Force Scale = 0` 完全不施加力；`Speed` 与 `Force Scale` 的默认值手册未列（按课堂/Inspector 记录）。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 官方 2022.3 资料）
> - Surface Effector 2D 手册（定义、非 Trigger 说明、8 项属性表原文）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-SurfaceEffector2D.html
> - `SurfaceEffector2D` API（定义、Trigger/接触行为、属性清单）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SurfaceEffector2D.html
> - `SurfaceEffector2D.speed`（持续施加冲量维持速度）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SurfaceEffector2D-speed.html
> - `speedVariation`（0~variation 随机加值、可负）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SurfaceEffector2D-speedVariation.html
> - `forceScale`（0 不出力、1 全力、冲向目标速度的冲量缩放）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SurfaceEffector2D-forceScale.html
> - `useContactForce`（接触点→可旋转；质心→不旋转）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SurfaceEffector2D-useContactForce.html
> - `useFriction` / `useBounce`（是否使用已有材质的摩擦/弹力）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SurfaceEffector2D-useFriction.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/SurfaceEffector2D-useBounce.html
> - Effectors 2D 手册（五种效应器官方分工）：https://docs.unity3d.com/2022.3/Documentation/Manual/Effectors2D.html

---

**相关笔记**：[[30-PlatformEffector2D平台效应器]]（上一课）· [[29-PointEffector2D点效应器]] · [[28-BuoyancyEffector2D浮力效应器]] · [[27-AreaEffector2D区域效应器]] · [[25-PhysicsMaterial2D物理材质]] · [[22-Rigidbody2D刚体]] · [[学习笔记规则]]
