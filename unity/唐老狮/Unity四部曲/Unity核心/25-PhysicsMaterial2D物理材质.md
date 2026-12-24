> 课程：《Physics Material 2D · 物理材质》· 主讲：唐老师（Unity 核心 · 2D 物理系统）
> 用途：复习提纲 | 定位：**给碰撞面定"手感"**——两个参数（摩擦 / 弹性）+ 材质挂在哪里的优先级 | 核查基准：**Unity 2022.3**
> 承接：[[23-Collider2D碰撞器]]（碰撞器给物体"形状/范围"，本课给接触面"摩擦力与反弹"）
> ⚠️ 本课有 1 处版本差异：创建入口 2022.3 为 **`Assets > Create > 2D > Physics Material 2D`**（2019.4 为 `Assets > Create > Physics Material 2D`），面板、优先级、默认值两版一致。另课堂/AI 总结有 2 处说法需纠正：**摩擦系数 = 1 是"最大摩擦"**（不会"极小角度即滑落"）；**0.5 是弹性程度/恢复系数**，不是"能量损失系数"。

---

## 一、本课速览

```
Physics Material 2D（2D 物理材质）
├── ① 什么是物理材质 → 决定两个物体碰撞时的「摩擦」与「弹性」表现
│     可做效果：斜坡不滑落（摩擦）· 小球反弹 / 蹦床（弹性）
│     它是"资源文件"（Project 里创建），不是组件；拖到碰撞器 / 刚体上才生效
├── ② 参数讲解（只有两个参数）
│   ├── Friction 摩擦系数：0 = 无摩擦 · 1 = 最大摩擦（橡胶）· 默认 0.4
│   │     课堂实验：平台转 Z 轴 → 0.4 到一定角度才滑 · 0 转一点就滑 · 1 很难滑
│   ├── Bounciness 反弹程度（弹性/恢复系数）：0 = 不弹 · 1 = 完美弹力无能量损失 · 默认 0
│   │     课堂实验：0.5 弹几次停 · 1 一直弹不停 · 0.6 弹一会儿停
│   └── 挂在谁身上？优先级：Collider2D 材质 > Rigidbody2D 材质 > Physics 2D 全局默认 > 内部默认(0.4 / 0)
└── ③ 碰撞时两材质共同决定：任一摩擦系数为 0 → 两者间无摩擦（实现层，手册未明文）
```

> 一句话记忆：**物理材质就两个滑块——`Friction` 管"滑不滑"，`Bounciness` 管"弹不弹"；找材质按"碰撞器 → 刚体 → 全局默认 → 内部 0.4/0"四级往下找。**

---

## 二、知识点一：什么是物理材质

| 项目 | 内容 |
| :-- | :-- |
| 定义 | 用于决定物体产生碰撞时，这些物体之间的**摩擦和弹性表现**（官方：adjust the friction and bounce that occur between 2D physics objects when they collide） |
| 典型效果 | **斜坡不滑落**（摩擦系数足够大，物体停在斜面上）、**小球反弹 / 蹦床**（反弹程度高） |
| 本质 | 一个**资源文件（Asset）**，在 Project 窗口创建；不是挂在物体上的组件 |
| 如何生效 | 拖到带 2D 碰撞器的物体上，或拖到 Inspector 里碰撞器的 `Material` 槽；也可设在 `Rigidbody 2D` 上 |
| 适用对象 | 2D 物理材质作用于 `Collider2D`（圆形 / 盒状 / 多边形 / 边界 / 胶囊 / 复合等） |
| 3D 对照 | 3D 的同类资源叫 **`Physic Material`**（无 s）；2D 叫 **`Physics Material 2D`**（`PhysicsMaterial2D` 带 s），脚本里别写混 |
| 重要度 | 2D 游戏有斜坡时摩擦系数很关键（为 0 上不了斜坡、永远往下滑）；反弹程度用得较少，多用于蹦床/弹簧台等特殊效果 |

---

## 三、知识点二：参数讲解

### 3.1 课堂准备：搭一个"平板 + 方块"实验场景

| 步骤 | 操作 |
| :-- | :-- |
| 1 | 新建文件夹、脚本、空场景 |
| 2 | 创建 2D Sprite（方形图）当**平台**，横向拉长 |
| 3 | 给平台加 `Box Collider 2D`（参数不动）→ 让它能和别的物体碰撞 |
| 4 | 再创建一个 2D Sprite（方形图）当**方块**，放在平台上方 |
| 5 | 给方块加 `Rigidbody 2D` + `Box Collider 2D` → 运行后它会自由下落并与平台碰撞 |
| 6 | Project 窗口右键 → `Create > 2D > Physics Material 2D`（2022.3 入口；2019.4 直接 `Create > Physics Material 2D`），命名如 `MyCustomMaterial` |
| 7 | 把材质拖到**平台的 Box Collider 2D** 的 Material 槽（刚创建默认 Friction 0.4、Bounciness 0） |

### 3.2 两个参数总览

| 参数 | 中文 | 作用 | 0 的含义 | 1 的含义 | 默认值 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| `Friction` | 摩擦系数 | 决定接触面之间摩擦力大小 | 没有摩擦力 | 最大摩擦力（官方举例：橡胶） | `0.4` |
| `Bounciness` | 反弹程度 / 弹性程度（恢复系数） | 决定碰撞后反弹的程度 | 没有弹力 | 完美弹力，无能量损失，一直弹 | `0` |

> 2022.3 的 2D 物理材质**只有这两项**；没有 3D 材质的 Dynamic/Static Friction 之分，也没有 Friction Combine / Bounce Combine 选项。

### 3.3 Friction 摩擦系数

| 数值 | 课堂现象（运行后旋转平台 Z 轴） | 解释 |
| :-- | :-- | :-- |
| `0.4`（默认） | 小角度旋转**不会滑落**，达到一定角度后才往下滑 | 有静摩擦，斜面倾角超过临界角才滑（理论临界角 ≈ arctan 0.4 ≈ 22°，为估算参考，非官方数值） |
| `0` | 只旋转**一点点**，方块立刻受影响往下滑 | 没有摩擦力；斜坡上永远停不住，来回滑落 |
| `1` | 极大摩擦力，**很难滑动**（要很大角度） | 官方：1 = 最大摩擦（如橡胶）；**不是"极小角度就滑落"** |

- 课堂设计意图：同一个平台，只改摩擦系数，对比"斜坡静止阈值"的变化。
- **口径纠偏**：文稿/口播此处"改一个 1……就这一个角度它都在往下滑落，就是因为它们之间是没有摩擦力的"与"1 = 极大摩擦力"自相矛盾，应为改到 `0` 或极小值；AI 总结把它写成"摩擦系数 = 1 → 极小倾角即滑落，印证高摩擦力对静止状态的削弱"，是错误因果（其导图自身又写"1：极高摩擦力，很难滑动"）。详见核查表第 14~15 行。

### 3.4 Bounciness 反弹程度

| 数值 | 课堂现象 | 解释 |
| :-- | :-- | :-- |
| `0`（默认） | 不弹 | 无弹力 |
| `0.5` | 弹起几次后就停下来 | 有能量损失；恢复系数 0.5 表示每次反弹法向速度保留一半，并非"能量只损失 0.5" |
| `1` | 一直不停弹下去 | 完美弹力、无能量损失（官方原文：perfect bounce with no loss of energy） |
| `0.6` | 弹一会儿，最终停下 | 中间值，自然衰减；常规 2D 游戏多用这类值 |
| 用途 | 蹦床、弹簧平台、弹性球等特殊效果 | 2D 游戏里弹跳用得相对少 |

- **口径纠偏**：老师口播"0.5 其实就是能量损失的一个系数"不严谨——官方定义是 **degree of elasticity（弹性程度）**，即恢复系数；数值 0.5 时单次碰撞动能损失约 75%，不是"损失 50%"。

### 3.5 材质挂在哪里：查找优先级

**对同一个碰撞器取材质，按下面顺序找，找到即用；都没设才落到内部默认值：**

| 优先级 | 来源 | 说明 | API（2022.3） |
| :--: | :-- | :-- | :-- |
| 1 | **碰撞器**上的 Material | 单个 Collider2D 自己设的材质优先 | `Collider2D.sharedMaterial` |
| 2 | **刚体 2D**上的 Material | 作用于该刚体身上**所有未单独设材质**的 Collider2D | `Rigidbody2D.sharedMaterial` |
| 3 | **全局默认材质** | `Project Settings → Physics 2D → Default Material` | —（Physics 2D 设置项） |
| 4 | **Unity 内部默认** | 官方给出具体值：`friction = 0.4`、`bounciness = 0` | `PhysicsMaterial2D` 默认值 |

- **两个物体都有材质时**：各自按上表取出自己的材质；碰撞时摩擦/弹性由**双方材质共同决定**。课堂结论："只要其中一方摩擦系数为 0，怎么算都是 0，于是两者之间没有摩擦力"——机制成立（Box2D 摩擦取几何平均 √(μA·μB)），但 2022.3 官方手册未写 2D 材质的合成公式，笔记按"实现层机制"记，标为未在手册明文。

---

## 四、易错点排查表

| 现象 | 原因 / 排查 |
| :-- | :-- |
| 拖了材质但没有任何变化 | ① 没拖到碰撞器的 `Material` 槽；② 拖到了 Sprite Renderer / 空物体；③ 同一对象上碰撞器或刚体另有更高优先级材质覆盖 |
| 运行时改材质数值没反应 | 改的不是"正在生效的那一个"（检查优先级），或改到了别的材质资源 |
| 方块一放上斜坡就滑 | `Friction` 为 0 / 太小；或平台碰撞器没拿到这个材质（退回默认/别的材质）；或平台角度本来就大 |
| 方块在斜坡上怎么都不滑 | `Friction` 设成了 1（最大摩擦）；调小到 0.4 左右再看 |
| 方块一直弹、停不下来 | `Bounciness = 1`（无能量损失）；改成 0.5~0.6 |
| 方块直接穿过平台 | 平台 / 方块缺 `Collider 2D`，或方块缺 `Rigidbody 2D` |
| 新建时找不到 `Physics Material 2D` | 2022.3 在 `Assets > Create > 2D > Physics Material 2D`（多一层 2D 子菜单） |
| 两个都挂了材质，到底用哪个 | 每个物体各自"碰撞器 → 刚体 → 全局 → 内部默认"取材质，再在碰撞时合成；不是简单"谁压谁" |
| 想给刚体上所有碰撞器统一材质 | 设在 `Rigidbody 2D` 的 Material 上（碰撞器单独设的会覆盖它） |

---

## 五、版本差异表（2022.3 与 2019.4）

| 项目 | 2019.4（课堂录制） | 2022.3（笔记基准） | 处理 |
| :-- | :-- | :-- | :-- |
| 创建入口 | `Assets > Create > Physics Material 2D` | **`Assets > Create > 2D > Physics Material 2D`** | 按 2022.3 记 |
| 面板参数 | `Friction`、`Bounciness` | 同左（仅两项） | 一致 |
| 优先级规则 | 碰撞器 > 刚体 > 全局默认 > 内部默认 | 同左（官方 API 明文：friction 0.4 / bounciness 0） | 一致 |
| 拖拽用法 | 拖到 2D 碰撞器或其 Inspector | 同左 | 一致 |
| 3D 对应资源 | `Physic Material`（无 s） | 同左 | 一致 |

> 结论：**只有创建菜单入口不同**，其余参数、默认值、优先级与用法两版一致，课程核心内容可放心记。

---

## 六、背诵版小结

1. 物理材质 = 决定碰撞时两个物体之间的**摩擦和弹性**的资源文件（不是组件）。
2. 典型效果：**斜坡不滑落**、**小球反弹 / 蹦床**。
3. 2D 物理材质只有两个参数：`Friction`（摩擦系数）、`Bounciness`（反弹程度）。
4. `Friction = 0` 无摩擦；`= 1` **最大摩擦**（如橡胶）；常用 0–1；**默认 0.4**。
5. `Bounciness = 0` 不弹；`= 1` 完美弹力、无能量损失；**默认 0**。
6. 斜坡实验：0.4 要转到一定角度才滑；0 转一点就滑；1 极难滑。
7. 弹跳实验：0.5 弹几次停；0.6 弹一会儿停；1 一直弹。
8. 材质优先级：**Collider2D > Rigidbody2D > Physics 2D 全局 Default Material > 内部默认（0.4 / 0）**。
9. 刚体上的材质作用于其上所有未单独设材质的碰撞器；碰撞器自己设的会覆盖。
10. 碰撞时看双方材质：**任一摩擦系数为 0，两者间就没有摩擦**（实现机制，手册未明文）。
11. 2022.3 创建入口：`Assets > Create > 2D > Physics Material 2D`（2019.4 少一层 2D）。
12. 2D 叫 `PhysicsMaterial2D`（有 s），3D 叫 `PhysicMaterial`（无 s），脚本别写混。
13. 本课无课后习题，老师建议自己调两个参数看效果。

---

## 七、内容正确性核查（Unity 2022.3 官方资料）

| # | 说法（课堂文稿 / AI 总结） | 结论 | 依据（Unity 2022.3 官方） |
| :--: | :-- | :-- | :-- |
| 1 | 物理材质用于决定物体碰撞时的摩擦和弹性表现 | ✅ 正确 | Manual：*"A Physics Material 2D is used to adjust the friction and bounce that occur between 2D physics objects when they collide."* |
| 2 | 可做出斜坡不滑落、小球反弹等效果 | ✅ 正确（用途） | 由 `Friction` / `Bounciness` 定义推得；Manual 适用说明与拖拽用法吻合 |
| 3 | 材质只有两个参数：摩擦系数、反弹程度 | ✅ 正确 | Manual 属性表与 `PhysicsMaterial2D` API 均只有 `Friction` / `Bounciness` 两属性 |
| 4 | 摩擦系数 0 = 无摩擦力，1 = 非常大/最大摩擦力 | ✅ 正确 | `PhysicsMaterial2D.friction`：*"A value of zero indicates a surface with no friction while a value of 1 indicates maximum friction (eg, rubber)."* |
| 5 | "摩擦系数一般 0 到 1 之间即可" | ⚠️ 课堂经验（官方只定义 0 与 1 两端） | API 只给 0 与 1 的含义，未说明取值范围或钳制；按 0–1 用即可，不标对错 |
| 6 | 反弹程度 0 = 无弹力，1 = 完美弹力、无能量损失、一直弹 | ✅ 正确 | Manual：*"A value of 0 indicates no bounce while a value of 1 indicates a perfect bounce with no loss of energy."*；`bounciness` API 同义 |
| 7 | 反弹 0.5 弹几次停；1 一直弹；0.6 最终停 | ✅ 正确（课堂实测） | 与 "degree of elasticity" 定义一致；无能量损失即不衰减，有损失则衰减 |
| 8 | "0.5 其实就是能量损失的一个系数" | ⚠️ 不严谨（口径问题） | 官方定义为**弹性程度 / 恢复系数**，不是损失系数；0.5 表示每次反弹保留一半法向速度，单次动能损失约 3/4 |
| 9 | 优先级：碰撞器材质 > 刚体材质 > Physics 2D 默认材质 | ✅ 正确 | `Collider2D.sharedMaterial` / `Rigidbody2D.sharedMaterial`：*"a PhysicsMaterial2D specified on the Collider2D has priority over a PhysicsMaterial2D specified on a Rigidbody2D which has priority over the global PhysicsMaterial2D."* |
| 10 | 刚体材质作用于该刚体所有（未单独设材质的）碰撞器 | ✅ 正确（补充） | `Rigidbody2D.sharedMaterial`：*"applied to all attached Collider2D unless the Collider2D specify their own PhysicsMaterial2D"* |
| 11 | 默认材质也没设时，用 Unity 内部系数 | ✅ 正确，且可给具体值 | API 明文：*"If no global PhysicsMaterial2D is specified then the defaults are: friction = 0.4 and bounciness = 0."*（与课堂新建材质默认 0.4 吻合） |
| 12 | 两个物体都设材质时，摩擦/弹性由两个材质共同决定 | ✅ 正确（原理） | 碰撞体各自取材质再参与计算；2022.3 Manual 未写 2D 合成公式，属实现机制 |
| 13 | 任一材质摩擦系数为 0，两者之间就没有摩擦力 | ⚠️ 机制成立，**手册未明文** | 与 Box2D 摩擦合成几何平均 √(μA·μB) 一致（任一为 0 则为 0）；官方手册无公式，按"实现机制/课堂实测"记 |
| 14 | 课堂口播："摩擦系数改 1 → 一个（小）角度都在往下滑，因为没有摩擦力" | ❌ **错误 / 转写或口误** | `friction` API：1 = maximum friction（橡胶），应极难滑动；此现象对应的是 0 / 极小值；应修正 |
| 15 | AI 总结："摩擦系数为 1 → 物体在极小倾角即开始滑动，印证高摩擦力对静止状态的削弱" | ❌ **错误（因果写反）** | 同第 14 行；其导图自身也写"1：极高摩擦力，很难滑动"，前后矛盾 |
| 16 | 创建路径："Project 右键 → Create → Physics Material 2D" | ⚠️ **版本差异** | 2022.3 Manual：*"go to Assets > Create > 2D > Physics Material 2D"*；2019.4 Manual：`Assets > Create > Physics Material 2D` |
| 17 | 材质创建后改名 `MyCustomMaterial`、拖到平台 Box Collider 2D 上 | ✅ 正确（用法） | Manual：*"drag it onto an object with an attached 2D Collider component or drag it onto the collider in the Inspector window."*；命名任意 |
| 18 | 材质可以设在刚体上（"钢体上面有一个材质"） | ✅ 正确 | 2022.3 存在 `Rigidbody2D.sharedMaterial`（作用见第 10 行） |
| 19 | 2D 与 3D 物理材质名称写法 | ✅ 需注意（补充） | `PhysicsMaterial2D` API 备注：3D 为 `PhysicMaterial`（无 s），2D 为 `PhysicsMaterial2D`（有 s），脚本中勿写混 |
| 20 | 2D 物理材质没有 3D 的 Dynamic/Static Friction、Combine 选项 | ✅ 补充口径 | 2022.3 2D 材质面板与 API 仅 `Friction` / `Bounciness` 两项；3D 的 `PhysicMaterial` 才有多项与合并方式 |
| 21 | "斜坡上摩擦很关键，反弹用得少" | ◻️ 经验之谈 | 无官方对错；保留为课堂经验 |
| 22 | 转写：`spread 对象`、`2D 缸体 / rigid body 2D`、`box canada 2D`、`canada 2D`、`my 那个 cost tom` | ⚠️ 需正名 | 分别为 **Sprite**、**Rigidbody 2D**、**Box Collider 2D**、**Box Collider 2D**、**MyCustomMaterial** |

**核查小结**

- **版本差异 1 处**：仅创建入口——2022.3 `Assets > Create > 2D > Physics Material 2D`，2019.4 `Assets > Create > Physics Material 2D`；面板、优先级、默认系数、用法两版一致，按 2022.3 记即可。
- **须纠正 2 处（非版本）**：
  1. **摩擦系数 = 1 是最大摩擦**（橡胶），不是"极小角度即滑落"——AI 总结按口播误写，与自身导图也矛盾；课堂该现象对应 `0`/极小值；
  2. **`Bounciness` 是弹性程度/恢复系数**，不是"能量损失系数"；0.5 表示反弹保留一半法向速度，单次动能损失约 3/4。
- **官方补充口径**：未设任何材质时内部默认 **friction 0.4 / bounciness 0**；刚体材质覆盖其所有未单独设材质的碰撞器；2D 材质仅两个参数（无 3D 的合并选项）；`PhysicsMaterial2D`（有 s）与 `PhysicMaterial`（无 s）拼写区别。
- **手册未明文（标"机制/实测"）**：摩擦/弹性两材质的合成公式（含"任一为 0 则整体为 0"）、"Friction 常用 0–1"的取值范围。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 官方资料）
> - Physics Material 2D 手册 2022.3（定义、创建入口 `Assets > Create > 2D > Physics Material 2D`、Friction/Bounciness 说明、拖拽用法）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-PhysicsMaterial2D.html
> - `PhysicsMaterial2D` 脚本 API 2022.3（仅 `bounciness` / `friction`、拼写备注）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PhysicsMaterial2D.html
> - `PhysicsMaterial2D.friction`（0 无摩擦，1 最大摩擦如橡胶）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PhysicsMaterial2D-friction.html
> - `PhysicsMaterial2D.bounciness`（0 无弹性，1 完美弹性）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/PhysicsMaterial2D-bounciness.html
> - `Collider2D.sharedMaterial`（优先级 + 内部默认 friction 0.4 / bounciness 0）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Collider2D-sharedMaterial.html
> - `Rigidbody2D.sharedMaterial`（作用于所有未单独设材质的碰撞器 + 优先级）：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rigidbody2D-sharedMaterial.html
> - Physics 2D 设置手册 2022.3（Default Material）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-Physics2DSettings.html
> - 版本对照 2019.4 手册（`Assets > Create > Physics Material 2D`）：https://docs.unity3d.com/2019.4/Documentation/Manual/class-PhysicsMaterial2D.html

---

**相关笔记**：[[23-Collider2D碰撞器]]（上一课）· [[22-Rigidbody2D刚体]] · [[学习笔记规则]]
