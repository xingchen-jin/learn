> 课程：《Collider 2D · 2D 碰撞器》· 主讲：唐老师（Unity 核心 · 2D 物理系统 第 2 课）
> 用途：复习提纲 | 定位：**给刚体一个"体积"**——六种 2D 碰撞器 + 各自多出来的参数 + 六个 2D 碰撞/触发回调 | 核查基准：**Unity 2022.3**
> 承接：[[22-Rigidbody2D刚体]]（上一课：刚体负责"受力"，本课：碰撞器负责"形状/范围"）→ 下一课物理材质
> ⚠️ 本课有 3 处版本差异：① 2022.3 共 **7 种**碰撞器（多 `Custom Collider 2D`）；② Composite 的 `Edge Radius` 在 2022.3 手册变为 `Offset Distance`；③ 所有碰撞器新增 `Layer Overrides` 一组。另课程 1 处说法与官方不符：**`Points` 只读，不能手改数值**。

---

## 一、本课速览

```
Collider 2D（2D 碰撞器）
├── ① 碰撞器是干嘛的 → 在物理系统里表示物体的"体积（形状/范围）"
│     刚体拿碰撞器范围判断接触 → 接触才模拟力（速度、旋转）；没碰撞器的刚体碰不到任何东西
├── ② 六种 2D 碰撞器（2022.3 实际 7 种）
│   ├── Circle 圆形：Edit Collider / Material / Is Trigger / Used By Effector / Offset / Radius
│   ├── Box 盒状：+ Used By Composite / Auto Tiling / Size / Edge Radius
│   ├── Polygon 多边形：Edit Collider / Used By Composite / Points（只读）
│   ├── Edge 边界：只由线段组成、不必闭合 → 描不规则地形；Points / Edge Radius / 相邻端点
│   ├── Capsule 胶囊：Offset / Size / Direction（Vertical / Horizontal）→ 人物
│   ├── Composite 复合：把子 Box / Polygon 合成一个异形（省性能）
│   │     Geometry Type（Outlines / Polygons）· Generation Type（Synchronous / Manual）
│   │     · Vertex Distance · Edge Radius(2019.4) / Offset Distance(2022.3) · 必须配 Rigidbody2D
│   └── Custom（2022.3 新增，代码用 PhysicsShape2D 配置，课堂未讲）
└── ③ 2D 碰撞检测函数 → 3D 的六个回调名后面加 2D
      碰撞：OnCollisionEnter2D / Stay2D / Exit2D（参数 Collision2D）
      触发：OnTriggerEnter2D / Stay2D / Exit2D（参数 Collider2D）
```

> 一句话记忆：**碰撞器 = 给刚体一个"体积"；六种形状只记各自多出来的参数（盒状 `Used By Composite / Auto Tiling / Edge Radius`、复合的 `Geometry Type / Generation Type / Vertex Distance / 圆角`、边界"只画线");六个回调就是在 3D 名字后加 `2D`。**

---

## 二、知识点一：碰撞器是干嘛的

| 项目 | 内容 |
| :-- | :-- |
| 定义 | 在物理系统中**表示物体体积**的组件；"体积"= 形状或范围 |
| 工作方式 | 刚体拿到碰撞器的范围信息做计算，判断两个物体的范围是否接触 → 接触就模拟力的效果，产生速度与旋转 |
| 没有碰撞器的刚体 | 只受重力/力，但**不产生碰撞**（官方：没有 Collider 的 Rigidbody 2D 彼此不会碰） |
| 近似即可 | 碰撞器可以**不必和图片形状完全一致**，用简单形状近似往往更高效且观感无差 |
| 与 3D 的关系 | 参数、逻辑与 3D 碰撞器基本一致；本课只讲 2D 多出来/特别的地方 |

- 上一课结论回顾：碰撞 = 双方都有碰撞器 + 至少一方有刚体 + 动起来。

---

## 三、知识点二：2D 碰撞器逐个讲

### 3.1 七种碰撞器总览（2022.3）

| 碰撞器 | 形状 | 关键/专属参数 | 典型用途 |
| :-- | :-- | :-- | :-- |
| `Circle Collider 2D` | 圆 | `Radius`、`Offset` | 球、圆形物体 |
| `Box Collider 2D` | 矩形（轴对齐） | `Size`、`Edge Radius`、`Auto Tiling`、`Used By Composite` | 方块、平台、地面 |
| `Polygon Collider 2D` | 任意多边形（必须闭合） | `Points`、`Use Delaunay Mesh`（2022.3） | 异形图片轮廓 |
| `Edge Collider 2D` | 线段折线（可不闭合） | `Points`、`Edge Radius`、`Used Adjacent Start/End Point` | 不规则地形边缘、斜坡 |
| `Capsule Collider 2D` | 胶囊 | `Size`、`Direction`（Vertical/Horizontal） | 竖版人物 |
| `Composite Collider 2D` | 多碰撞器合并的异形 | `Geometry Type`、`Generation Type`、`Vertex Distance`、`Offset Distance` | 复杂静态地形、省性能 |
| `Custom Collider 2D` ⭐ | 自定义（代码生成） | `Custom Shape Count` / `Custom Vertex Count` | 2022.3 新增，用 `PhysicsShape2D` 编程配置，课堂不涉及 |

### 3.2 各碰撞器通用参数

| 参数 | 说明 |
| :-- | :-- |
| `Edit Collider` | Inspector 顶部按钮：进入可视化编辑，在 Scene 视图拖顶点/控制点改碰撞范围 |
| `Material` | 物理材质（摩擦/弹性）；下一课细讲 |
| `Is Trigger` | 触发器开关：勾上后物理系统**忽略它的碰撞阻挡**，物体直接穿过，只触发 `OnTrigger…2D` 回调 |
| `Used By Effector` | 是否交给 2D 效应器（Effector 2D）使用；不用效应器时**不要勾**，以后讲效应器再回看 |
| `Offset` | 碰撞器几何相对物体中心的**局部偏移**（X、Y），改它实时可见中心移动 |
| `Info` | Inspector 底部的只读信息区（查看生成碰撞器的复杂度/数据）；手册仅在 Polygon 页单列 |
| `Layer Overrides` ⭐2022.3 | 新增一组：`Layer Override Priority`、`Include Layers`、`Exclude Layers`、`Force Send Layers`、`Force Receive Layers`、`Contact Capture Layers`、`Callback Layers`——按层精细控制谁和谁碰、谁收力、谁出回调；2019.4 没有，课堂未讲 |

---

### 3.3 Circle Collider 2D（圆形碰撞器）

**课堂演示复现（lesson16）**

| 步骤 | 操作 | 现象 / 结论 |
| :--: | :-- | :-- |
| 1 | Sprite Creator 建方形当"地面"并放大；再建圆形拖入场景 | 两个占位精灵 |
| 2 | 给圆形加 `Rigidbody 2D` | 只有刚体不够——还要有碰撞器才能碰 |
| 3 | Add Component 输入 `collider 2d` 下拉选 `Circle Collider 2D` | 场景出现**绿色圆形范围** + **一条横线（半径）** |
| 4 | 给地面加 `Box Collider 2D` | 运行 → 圆与地面碰撞 |
| 5 | 拖方形去顶圆 | 圆被推动；顶边缘也能碰开（圆的范围由碰撞器决定） |

**参数表**

| 参数 | 说明 |
| :-- | :-- |
| `Edit Collider` | 点击后出现 4 个控制点，可直接在 Scene 拖点改变圆形范围 |
| `Material` / `Is Trigger` / `Used By Effector` / `Offset` | 同通用参数 |
| `Radius` | 半径：直接输数值改变圆的大小 |
| `Info` | 只读实时信息（手册未单列，Inspector 实测） |
| `Layer Overrides` | 2022.3 新增 |

---

### 3.4 Box Collider 2D（盒状碰撞器）

与圆形相同的参数不再赘述，只讲**多出来的 4 个**：

| 新增参数 | 含义 | 课堂演示 / 注意 |
| :-- | :-- | :-- |
| `Used By Composite` | 勾选后本碰撞器交给父级的 `Composite Collider 2D` 统一使用 | 勾选后 **`Material`、`Is Trigger`、`Used By Effector`、`Edge Radius` 会消失**（改由复合碰撞器控制）；单独用就不勾 |
| `Auto Tiling` | 当 `Sprite Renderer` 的 `Draw Mode = Tiled` 时，精灵尺寸变化 → **碰撞器尺寸自动跟着更新** | 切平铺 + 勾选后，在场景拖精灵大小，碰撞器同步变；不勾则保持原始尺寸 |
| `Size` | 矩形的宽（X）× 高（Y） | 本地空间单位；矩形轴对齐 |
| `Edge Radius` | 四角圆角半径；默认 0 = 尖角 | 设大后四角出现绿色圆角范围（范围向外扩）；圆球滚到角上会按圆角滚下去；要贴合圆角图就配合调 `Size` |

---

### 3.5 Polygon Collider 2D（多边形碰撞器）

| 项目 | 内容 |
| :-- | :-- |
| 适用 | 任意多边形/异形物体 |
| 创建流程 | Sprite Creator 建多边形（如 8 边）→ 拖入场景 → Add `Polygon Collider 2D` → 点 `Edit Collider` → 在 Scene 里点边加点、拖顶点改形状 |
| 自动生成 | 默认会按精灵形状生成基础轮廓；也可把 Sprite 资源直接拖到组件上让 Unity 自动确定形状 |
| `Points` | **只读**信息（查看生成碰撞器的复杂度/顶点情况）——**不要打算在面板里手改小数坐标**；编辑一律用 `Edit Collider` 可视化拖点 |
| 闭合要求 | 多边形必须**围成面积**，不闭合不生效 |
| 2022.3 面板 | `Edit Collider`、`Material`、`Is Trigger`、`Used By Effector`、`Used By Composite`、`Auto Tiling`、`Offset`、`Use Delaunay Mesh`（额外做一次 Delaunay 三角剖分生成网格）、`Points`、`Layer Overrides`、`Info` |

---

### 3.6 Edge Collider 2D（边界碰撞器）

| 项目 | 内容 |
| :-- | :-- |
| 适用 | **不规则地形边缘**（参差不齐、M 型、斜坡/下坡）；由线段组成的碰撞范围 |
| 创建流程 | 可直接建**空物体** → Add `Edge Collider 2D`（默认一条线）→ `Edit Collider` → 在 Scene 点线加点、拖点摆出地形轮廓；也无需创建精灵图 |
| 特点 | **首尾不必相接、不必围出面积**（与多边形碰撞器最大差别）；可只画一条边 |
| `Points` | 只读顶点信息，编辑靠 `Edit Collider` |
| 其他参数 | `Material`、`Is Trigger`、`Used By Effector`、`Offset`、`Edge Radius`（边缘圆角） |
| 2022.3 独有 | `Use Adjacent Start Point` / `Adjacent Start Point X/Y`、`Use Adjacent End Point` / `Adjacent End Point X/Y`：在起点/终点用"相邻点"计算碰撞法线，让首尾衔接更自然 |
| 注意 | **没有 `Used By Composite`**（不能并入复合碰撞器） |

课堂演示：空物体挂 `Edge Collider 2D` 摆成斜坡折线，运行让圆球从上面滚落 → 球始终与线段碰撞。

---

### 3.7 Capsule Collider 2D（胶囊碰撞器）

| 参数 | 说明 |
| :-- | :-- |
| `Offset` | 中心偏移 |
| `Size` | X = 宽、Y = 高（决定胶囊粗细与长度） |
| `Direction` | `Vertical`（竖直，默认，上下圆头）/ `Horizontal`（水平，左右圆头） |
| 其他 | `Material`、`Is Trigger`、`Used By Effector`、`Layer Overrides`（2022.3） |

- 官方特性：胶囊**没有顶点尖角、圆周连续**，所以**不容易卡在别的碰撞器角落里**；且它是**实心**的，别的碰撞器进入内部会被挤出。
- 课堂用途：做**竖直站立的人物**最常用（Horizontal 用于横向躺着/横向胶囊）。
- 坑：Add Component 时别选成 3D 的 `Capsule Collider`，要加的是 **`Capsule Collider 2D`**。

---

### 3.8 Composite Collider 2D（复合碰撞器，本课重点）

**原理**：自身没有固定形状，**合并**挂在同一刚体下的 `Box Collider 2D` / `Polygon Collider 2D` 的顶点，生成新的几何体；内部重叠、被包住的部分不再单独参与计算 → **省性能**（像把几个网格合成一个并去掉多余部分）。

**课堂演示步骤复现**

| 步骤 | 操作 | 现象 |
| :--: | :-- | :-- |
| 1 | 建 4 个方形碰撞器对象拼成不规则整体 | 拼成异形 |
| 2 | 建一个**父对象**，4 个拖进去当子物体 | 子碰撞器随父对象 |
| 3 | 给父对象 Add `Composite Collider 2D` | **自动加上了 `Rigidbody 2D`** |
| 4 | 把 4 个子物体的 `Used By Composite` 全部勾上 | 选中父对象 → 轮廓变成整体异形（外边缘连起来） |
| 5 | 不勾/关闭子碰撞器对比 | 内部重叠边界也参与计算；开启后只算外部轮廓 |

**参数表**

| 参数 | 选项 / 含义 | 课堂演示 |
| :-- | :-- | :-- |
| `Geometry Type` | `Outlines`：空心轮廓（等同 Edge Collider，中间空，可"装"东西）<br>`Polygons`：实心多边形（等同 Polygon Collider，实心，会挤出去） | 空心：把红球放进去带着走，不被挤出（像框/容器）<br>实心：球放进去会被排挤出去（两个实心不该重叠） |
| `Generation Type` | `Synchronous`（同步）：任一碰撞器改动立即重算几何<br>`Manual`（手动）：不自动更新，靠下方 `Regenerate Geometry` 按钮或 `CompositeCollider2D.GenerateGeometry()` 代码触发 | 自动：拖动子物体轮廓实时变<br>手动：改位置轮廓不变 → 玩家拖完再生成，避免过程中反复计算 |
| `Vertex Distance` | 收集顶点时的**最小间距**：距离小于该值的顶点被移除 | 控制顶点合并"分辨率"，避免过密的细碎顶点 |
| `Offset Distance` ⭐2022.3 | 合并多个形状时把间距在此范围内的顶点**偏移/合并**；官方建议**不超过 Sprite 长度的 1%**，否则细节丢失 | 2019.4 课堂这一位演示的是旧参数 **`Edge Radius`**（顶点变圆角，仅 Outlines 生效） |
| `Use Delaunay Mesh` ⭐2022.3 | 额外做一次 Delaunay 三角剖分生成碰撞网格 | 课堂未讲 |
| `Offset` / `Material` / `Is Trigger` / `Used By Effector` | 通用参数（材质、触发器在这里统一控制） | — |
| `Layer Overrides` ⭐2022.3 | 通用新增 | — |

**硬性要求**：复合碰撞器**必须挂在带 `Rigidbody 2D` 的对象上**；添加复合碰撞器时 Unity 会自动补一个刚体；删掉刚体会提示无法使用。子碰撞器也必须和复合碰撞器挂在**同一个** `Rigidbody 2D` 下。

**空心 vs 实心 速记**

| 类型 | 等同 | 物体进入内部 | 适合 |
| :-- | :-- | :-- | :-- |
| `Outlines` 空心 | Edge Collider | 不会被挤出，可随框移动 | 容器、框、装着东西整体移动 |
| `Polygons` 实心 | Polygon Collider | 被挤出去 | 实体障碍、不能重叠的物体 |

---

### 3.9 Custom Collider 2D（2022.3 新增，了解）

| 项目 | 内容 |
| :-- | :-- |
| 是什么 | 不在 Inspector 里配形状，而是用代码给 `PhysicsShapeGroup2D` / `PhysicsShape2D` 赋几何 |
| 能力 | 可包含任意多低层形状、模拟其它碰撞器 |
| 面板参数 | `Material`、`Is Trigger`、`Used By Effector`、`Offset`、`Custom Shape Count`、`Custom Vertex Count`、`Layer Overrides` |
| 备注 | 2019.4 无此组件；课堂 6 种的说法按 2022.3 应记 7 种 |

---

## 四、知识点三：2D 碰撞检测函数

### 4.1 六个回调（与 3D 一一对应，名字后加 `2D`）

| 类别 | 2D 函数 | 触发时机 | 参数 | 能拿到什么 |
| :-- | :-- | :-- | :-- | :-- |
| 碰撞 | `OnCollisionEnter2D(Collision2D collision)` | 两个碰撞器**开始接触** | `Collision2D` | 碰撞对象信息：`collider` / `otherCollider`、`rigidbody` / `otherRigidbody`、`gameObject`、`transform`、`relativeVelocity`、`contacts` / `contactCount`（接触点）等 |
| 碰撞 | `OnCollisionStay2D(Collision2D collision)` | 接触**持续中**（每帧/每个物理步） | `Collision2D` | 同上 |
| 碰撞 | `OnCollisionExit2D(Collision2D collision)` | **结束接触** | `Collision2D` | 同上（退出时无 contacts） |
| 触发 | `OnTriggerEnter2D(Collider2D other)` | 进入触发器范围 | `Collider2D` | 对方的碰撞器（`name`、`gameObject`、`transform` 等） |
| 触发 | `OnTriggerStay2D(Collider2D other)` | 停留在触发器内（每帧） | `Collider2D` | 同上 |
| 触发 | `OnTriggerExit2D(Collider2D other)` | 离开触发器范围 | `Collider2D` | 同上 |

### 4.2 3D → 2D 命名对照

| 3D（入门篇） | 2D（本课） |
| :-- | :-- |
| `OnCollisionEnter / Stay / Exit(Collision)` | `OnCollisionEnter2D / Stay2D / Exit2D(Collision2D)` |
| `OnTriggerEnter / Stay / Exit(Collider)` | `OnTriggerEnter2D / Stay2D / Exit2D(Collider2D)` |

### 4.3 官方补充（易忽略）

- **触发器必须至少一方有 `Rigidbody2D`**，否则不会发 Trigger 事件。
- `OnCollisionStay2D` 对**休眠中的刚体**不再发送；`OnTriggerStay2D` 是每帧发送。
- 碰撞/触发事件也会发给**已禁用（enabled=false）的 MonoBehaviour**，方便在回调里把它重新启用。

### 4.4 代码模板

```csharp
using UnityEngine;

public class ColliderCallbackDemo2D : MonoBehaviour
{
    // 碰撞：参数是 Collision2D
    private void OnCollisionEnter2D(Collision2D collision)
    {
        Debug.Log($"撞到 {collision.gameObject.name}，法向速度 {collision.relativeVelocity}，接触点 {collision.contactCount}");
    }
    private void OnCollisionStay2D(Collision2D collision) { }
    private void OnCollisionExit2D(Collision2D collision) { }

    // 触发：参数是 Collider2D
    private void OnTriggerEnter2D(Collider2D other)
    {
        Debug.Log($"进入触发：{other.name}");
    }
    private void OnTriggerStay2D(Collider2D other) { }
    private void OnTriggerExit2D(Collider2D other) { }
}
```

---

## 五、课后练习（课堂布置）

> **题目**：在之前练习题的基础上，用 **2D 刚体 + 碰撞器**做一个玩家角色，实现玩家在平台上的**移动和跳跃**；移动和跳跃**必须通过刚体 API** 实现（参考 3D 物理的加力/给速度）。

**复习思路（非课堂讲解，自行完成时参考）**

| 目标 | 做法提示 |
| :-- | :-- |
| 角色组件 | `Rigidbody2D`（Dynamic）+ `Box Collider 2D`（或 `Capsule Collider 2D`）+ 脚本 |
| 站立不翻倒 | `Constraints > Freeze Rotation Z`，或 `Angular Drag` 调大 |
| 左右移动 | `rb.velocity = new Vector2(h * speed, rb.velocity.y);` 或 `AddForce` |
| 跳跃 | `rb.AddForce(Vector2.up * jumpForce, ForceMode2D.Impulse)`，或直接给 `velocity.y` |
| 只在地面能跳 | 用碰撞回调/射线判断是否落地（后续课程会讲） |
| 平台 | 静态物体（`Static` 刚体或只挂 `Box Collider 2D`）+ `Box Collider 2D` |

---

## 六、易错点排查

| 现象 | 排查方向 |
| :-- | :-- |
| 加了刚体但物体不碰撞/直接穿过去 | 没加碰撞器；或碰撞器 `Is Trigger` 勾了；或 `Used By Composite` 勾了但父级没有复合碰撞器 |
| 碰撞范围和图片对不上 | 改 `Offset` / `Size` / `Radius` / `Points`（用 `Edit Collider` 拖点）；`Edge Radius` 让范围向外扩，需配合缩小 `Size` |
| 圆形/矩形在高处看是圆的但边缘能碰 | 正常，`Circle Collider 2D` 半径 + 圆角半径都在扩大范围 |
| 拖动精灵缩放，平铺图的碰撞器不变 | 没勾 `Auto Tiling`，或 `Sprite Renderer` 的 `Draw Mode` 不是 `Tiled` |
| 多边形碰撞器形状不对 | 进入 `Edit Collider` 手工调顶点；`Points` 只读，改不了数值 |
| 想用边界碰撞器封住地面但没碰撞 | 边界只画线，确认球/角色有刚体与碰撞器；线段是否真的经过掉落路径 |
| 给胶囊加了 3D 版本 | Add Component 选错了 `Capsule Collider`（3D）→ 应为 `Capsule Collider 2D` |
| 复合碰撞器加不上/报错 | 父对象没有 `Rigidbody 2D`；或子物体没勾 `Used By Composite`；或子碰撞器不是 Box/Polygon |
| 复合碰撞器轮廓不更新 | `Generation Type = Manual` → 点 `Regenerate Geometry` 或调 `composite.GenerateGeometry()` |
| 实心复合碰撞器把里面东西弹飞 | `Geometry Type = Polygons` 实心 → 要"容器"改 `Outlines` |
| 触发器没反应 | 至少一方没 `Rigidbody2D`；`Is Trigger` 没勾；脚本没挂对对象 |
| 角色跳一下翻倒 | 没锁 `Freeze Rotation Z` |

---

## 七、版本差异（2019.4 课堂 ↔ 2022.3 基准）

| 项目 | 2019.4（课堂） | 2022.3（实际使用） | 影响 |
| :-- | :-- | :-- | :-- |
| 碰撞器数量 | 6 种 | **7 种**：多 `Custom Collider 2D`（代码用 PhysicsShape2D 配置） | 课堂不涉及 |
| Composite `Edge Radius` | 有（顶点圆角，仅 Outlines 生效） | 手册面板为 **`Offset Distance`**（合并间距内顶点，建议 ≤ Sprite 长度 1%）；API 仍保留 `edgeRadius` | 按 2022.3 面板记 |
| Composite `Use Delaunay Mesh` | 无 | 新增 | 了解即可 |
| Composite `Density` | 面板列 `Density` | 不再单列（`density` 由 `Collider2D.density` 提供，`Use Auto Mass` 开启时在碰撞器上显示） | 了解 |
| `Layer Overrides` 组 | 无 | 所有碰撞器新增：Override Priority / Include / Exclude / Force Send / Force Receive / Contact Capture / Callback Layers | 课堂未讲 |
| Circle / Box / Polygon / Edge / Capsule 参数 | 见各节 | 基本一致（Box、Polygon、Circle、Capsule 仅多 `Layer Overrides`；Edge 的相邻端点参数 2019.4 已有） | 可直接按课堂记 |
| 六个 2D 回调函数 | 有 | 完全一致 | 可直接用 |

---

## 八、背诵版小结

1. **碰撞器 = 物理系统里的"体积（形状/范围）"**；刚体拿它算接触，接触才产生力的效果；没碰撞器的刚体碰不到东西。
2. 2D 共有（课堂）6 种：**Circle 圆形、Box 盒状、Polygon 多边形、Edge 边界、Capsule 胶囊、Composite 复合**；2022.3 多第 7 种 `Custom Collider 2D`。
3. 通用参数：`Edit Collider`（可视化拖点）、`Material`、`Is Trigger`（不阻挡、只出触发回调）、`Used By Effector`（默认不勾）、`Offset`、`Info`（只读）；2022.3 多 `Layer Overrides`。
4. **Circle**：`Radius` + `Offset`；绿色圆 + 半径线就是它的范围。
5. **Box** 新增：`Used By Composite`（勾选后 `Material / Is Trigger / Used By Effector / Edge Radius` 消失，交给复合碰撞器）、`Auto Tiling`（平铺精灵尺寸变 → 碰撞器自动变）、`Size`、`Edge Radius`（四角圆角，0=尖角，>0 范围外扩）。
6. **Polygon**：`Edit Collider` 拖顶点；`Points` **只读**不能手改数值；多边形必须闭合围成面积；2022.3 有 `Use Delaunay Mesh`、`Auto Tiling`。
7. **Edge**：只由线段组成、**首尾不必闭合** → 描不规则地形边缘/斜坡；可挂在空物体上；有 `Edge Radius` 与相邻端点参数；**没有 `Used By Composite`**。
8. **Capsule**：`Size` + `Direction`（Vertical 默认 / Horizontal）；无尖角、不易卡角、实心会把重叠物挤出；做人物用 Vertical。
9. **Composite**：合并 Box / Polygon 子碰撞器顶点成一个异形，省略内部重叠 → 省性能；**必须配 `Rigidbody 2D`**（添加时自动加）；子碰撞器勾 `Used By Composite`。
10. Composite 参数：`Geometry Type`（`Outlines` 空心=可装东西 / `Polygons` 实心=挤出重叠物）、`Generation Type`（`Synchronous` 实时 / `Manual` 手动→`Regenerate Geometry` 或 `GenerateGeometry()`）、`Vertex Distance`（顶点最小间距）、`Offset Distance`（2022.3；课堂 2019.4 是 `Edge Radius` 圆角）。
11. 六个 2D 回调：`OnCollisionEnter2D / Stay2D / Exit2D(Collision2D)`，`OnTriggerEnter2D / Stay2D / Exit2D(Collider2D)`——就是 3D 名字后加 `2D`。
12. `Collision2D` 可拿碰撞器、刚体、`gameObject`、`transform`、`relativeVelocity`、`contacts/contactCount`；`Collider2D` 可拿对方碰撞器/物体。
13. 官方补充：触发器至少一方要有 `Rigidbody2D`；`OnCollisionStay2D` 不作用于休眠刚体；事件也会发给被禁用的 MonoBehaviour。

---

## 九、内容正确性核查（权威资料验证）

> **核查基准：Unity 2022.3（规则3：先核 2022.3；本课发现版本差异 3 处，已针对差异回查 2019.4 / 2022.1 / 2022.2 并汇总）。** 结论分：**正确** / **正确（教学简化）** / **需修正或补充** / **版本差异** / **未核实（实测经验）**。

| 序号 | 课程 / AI 总结中的说法 | 核查结论 | 依据与说明 |
| :--: | :-- | :--: | :-- |
| 1 | 碰撞器用于表示物体体积（形状/范围），刚体据此判断是否接触、接触才模拟力 | 正确 | 2022.3 `Collider2D` 手册：*"Collider 2D components define the shape of a 2D GameObject for the purposes of physical collisions."* |
| 2 | 只有刚体没有碰撞器不会产生碰撞 | 正确 | `rigidbody2D`：*"Rigidbody 2Ds can't collide with each other without Colliders."* |
| 3 | 碰撞器只需近似物体形状 | 正确 | 手册：*"doesn't need to be the exact same shape as the GameObject's mesh"* |
| 4 | 2D 碰撞器一共 6 种 | **2019.4 正确；2022.3 为 7 种** | 2022.3 `Collider2D` 总览列 7 种（多 `Custom Collider 2D`）；2019.4 `Collider2D` 总览仅 6 种（已回查） |
| 5 | 圆形碰撞器：`Edit Collider / Material / Is Trigger / Used By Effector / Offset / Radius` | 正确 | 2022.3 `class-CircleCollider2D` 属性表逐项对应（2022.3 另有 `Layer Overrides`） |
| 6 | `Edit Collider` 可在 Scene 拖控制点改碰撞范围 | 正确 | 2022.3 Polygon/Edge 页：*"Edit Collider: Select this to edit the collider's geometry by editing and moving its vertices."* 圆形 4 控制点为课堂实测 |
| 7 | 圆形碰撞器下有 `Info` 实时看信息 | 未核实（实测） | 2022.3 手册仅 Polygon 页单列 `Info`（查看生成碰撞器复杂度），Circle/Capsule 页未列；按课堂 Inspector 实测记 |
| 8 | Box：`Used By Composite` 勾选后消失一些属性，交给复合碰撞器 | 正确（补隐藏项） | 2022.3 `class-BoxCollider2D`：消失的是 **`Material`、`Is Trigger`、`Used By Effector`、`Edge Radius`** |
| 9 | Box：`Auto Tiling` 在 SpriteRenderer `Draw Mode = Tiled` 时随精灵尺寸自动更新碰撞器 | 正确 | Box 页逐字：*"Enable this if the Sprite Renderer component ... has the Draw Mode set to Tiled. This enables automatic updates to the shape of the Collider 2D ... when the Sprite's dimensions change."* 未开则 *"doesn't automatically repeat"* |
| 10 | Box：`Edge Radius` 设四角圆角，0 尖角，>0 范围外扩、碰到按圆角判断 | 正确 | Box 页：*"Set a value that forms a radius around the edge of the Collider. This results in a larger Collider 2D with rounded convex corners. The default value is 0."* |
| 11 | 多边形碰撞器用 `Edit Collider` 编辑顶点 | 正确 | Polygon 页：*"edit the collider's geometry by editing and moving its vertices"* |
| 12 | 老师/AI：`Points` 可手动改数值，只是太复杂不推荐 | **需修正** | 2019.4 与 2022.3 Polygon/Edge 手册均写 Points = *"Non-editable information about the complexity of the generated Collider"*（只读）；编辑只能靠 `Edit Collider` |
| 13 | 多边形必须闭合围成面积才生效 | 正确 | Polygon 页：*"The edge must enclose an area for the collider to work."* |
| 14 | 多边形默认按精灵轮廓生成/可拖 Sprite 自动生成 | 正确 | 2019.4 Polygon 页：*"often more convenient to let Unity determine the shape automatically. You can do this by dragging a Sprite Asset from the Project view onto the Polygon Collider 2D component"*；添加即生成属实测 |
| 15 | 边界碰撞器由线段组成、首尾可不闭合 | 正确 | Edge 页：*"start and end points do not need to meet or completely enclose an area to function (unlike the Polygon Collider 2D)"* |
| 16 | 边界碰撞器适合不规则地形边缘，可挂空物体 | 正确 | Edge 页：自由折线适配形状；课堂空物体演示 |
| 17 | 边界碰撞器参数：`Points`、`Edge Radius` 等，另有相邻端点 | 正确 | 2022.3 Edge 属性表：`Edit Collider`、`Offset`、`Edge Radius`、`Points`、`Use Adjacent Start/End Point`、`Adjacent Start/End Point X/Y` |
| 18 | 边界碰撞器没有 `Used By Composite` | 正确（补充） | 2022.3 Edge 属性表无 `Used By Composite`；Composite 页只提 Box 2D 与 Polygon 2D 有该属性 |
| 19 | 胶囊：`Size`（宽高）+ `Direction`（Vertical/Horizontal） | 正确 | Capsule 页：`Size` *"x and y values to define the size of the box region that the Capsule Collider 2D fills"*；`Direction`：Vertical 上下圆头 / Horizontal 左右圆头 |
| 20 | 胶囊适合人物；无尖角不易卡；实心 | 正确 | Capsule 页：*"has no vertex corners and has a continuous round circumference ... not get easily caught in the corners of other Colliders"*；*"considered solid and not hollow ... forced out"* |
| 21 | 复合碰撞器合并 Box/Polygon 子碰撞器顶点为一个几何体 | 正确 | Composite 页：*"it merges the shapes of any Box Collider 2D or Polygon Collider 2D ... uses the vertices ... merges them together into new geometry"* |
| 22 | 勾 `Used By Composite` 后内部/重叠部分不再单独计算 → 省性能 | 正确（机制解释） | 手册：属性由 Composite 统一控制、单一合并几何体参与碰撞；"网格合并"类比成立 |
| 23 | 复合碰撞器必须有 `Rigidbody 2D`，添加时自动加，删掉会警告 | 正确（半实测） | Composite 页：子碰撞器 *"must also be attached to the same Rigidbody 2D as the Composite Collider 2D"*；自动添加刚体与删除警告为 Inspector 实测行为 |
| 24 | `Geometry Type`：`Outlines` 空心（像 Edge）/ `Polygons` 实心（像 Polygon） | 正确 | Composite 页逐字：Outlines *"hollow outlines, identical to an Edge Collider 2D"*；Polygons *"solid polygons, identical to a Polygon Collider 2D"* |
| 25 | 空心可装东西不被挤出、实心会把重叠物挤出 | 正确（行为） | 由 Outlines≈Edge（空框）/ Polygons≈Polygon（实心）与课堂红球实验得出；Capsule 等实心同理 |
| 26 | `Generation Type`：`Synchronous` 即时 / `Manual` 需代码或 `Regenerate Geometry` | 正确 | Composite 页：Manual → *"call the CompositeCollider2D.GenerateGeometry scripting API, or select Regenerate Geometry"* |
| 27 | `Vertex Distance` = 顶点最小间距，过近顶点被移除 | 正确 | Composite 页：*"Any vertex closer than this limit is removed."* |
| 28 | 课堂："偏移位置影响圆润程度，调大不棱角分明、调到 0 是尖的" | **2019.4 正确；2022.3 参数已变** | 2019.4 Composite 面板有 **`Edge Radius`**：*"Controls a radius around edges, so that vertices are circular ... only works when the Geometry Type is set to Outlines"*；2022.3 手册面板改为 **`Offset Distance`**（顶点偏移/合并，建议 ≤ Sprite 长度 1%），API 仍保留 `edgeRadius` |
| 29 | AI："复合碰撞器额外参数为 Edge Radius 偏移圆角半径" | **版本差异（2019.4 口径）** | 同第 28 行；2022.3 按 `Offset Distance` 记 |
| 30 | 六个 2D 回调：`OnCollisionEnter2D / Stay2D / Exit2D(Collision2D)`、`OnTriggerEnter2D / Stay2D / Exit2D(Collider2D)` | 正确 | 2022.3 脚本 API 六个 `MonoBehaviour.*` 页面全部为 *(2D physics only)*，签名与参数一致 |
| 31 | `Collision2D` 可拿碰撞器、位置、`gameObject` 等 | 正确 | `Collision2D`：`collider` / `otherCollider` / `rigidbody` / `otherRigidbody` / `contacts` / `contactCount` / `relativeVelocity` / `gameObject` / `transform` 等 |
| 32 | 触发器参数是 `Collider2D` | 正确 | 三个 Trigger 回调签名均为 `(Collider2D other)`；`OnTriggerEnter2D`：*"information about the other collider is reported in the Collider2D parameter"* |
| 33 | 2D 碰撞检测与 3D 只差名字后加 2D | 正确（可补充） | 与 3D 六个回调一一对应；补充官方点：触发器**至少一方要有 `Rigidbody2D`**、`OnCollisionStay2D` 不对休眠刚体发送、事件会发给禁用的 MonoBehaviour |
| 34 | 2022.3 碰撞器多 `Layer Overrides` 一组 | **版本差异** | 2022.3 各碰撞器页均含：`Layer Override Priority` / `Include Layers` / `Exclude Layers` / `Force Send Layers` / `Force Receive Layers` / `Contact Capture Layers` / `Callback Layers`；2019.4 无 |
| 35 | 转写：`connect der` / `candide` / `canada RD` / `COMTOSITE` / `colder 2D`、`box connect ed 2D`、`spread crater`、`surprise creator`、`水乳相融` | 需修正（转写） | 正名：**Collider 2D**、**Box Collider 2D**、**Composite Collider 2D**、**Sprite Creator**、**OnTriggerStay2D** |

**核查小结**：

- **版本差异 3 处（2022.3 按新口径记）**：
  1. **碰撞器 6 → 7 种**：2022.3 新增 `Custom Collider 2D`（代码用 PhysicsShapeGroup2D/PhysicsShape2D 配置），课堂 6 种是 2019.4 口径；
  2. **Composite `Edge Radius` → `Offset Distance`**：课堂演示的"圆角"是 2019.4 的 `Edge Radius`（仅 Outlines 生效）；2022.3 手册面板该位置是 `Offset Distance`（合并近邻顶点，建议 ≤ Sprite 长度 1%），API 仍保留 `edgeRadius`；
  3. **`Layer Overrides` 组**：2022.3 全部碰撞器新增 7 个子项（Priority / Include / Exclude / Force Send / Force Receive / Contact Capture / Callback）。
- **需修正 1 处（说法问题，非版本）**：老师/AI 说 `Points` 可手动改数值——官方 2019.4 与 2022.3 均标注 **Non-editable**（只读），顶点只能用 `Edit Collider` 拖。
- **两版一致的（放心记）**：六种碰撞器的形状与核心参数（圆 `Radius`、方 `Size/Edge Radius/Used By Composite/Auto Tiling`、多边形 `Edit Collider/闭合要求`、边界"线段不必闭合/Edge Radius/相邻端点"、胶囊 `Size/Direction`、复合 `Geometry Type / Generation Type / Vertex Distance`）；`Composite` 必须配刚体、子碰撞器须在同一 `Rigidbody 2D`；六个 2D 回调函数。
- **官方补充口径**：`Points` 只读；触发器至少一方有刚体；`OnCollisionStay2D` 不对休眠刚体触发；事件也发给禁用的 MonoBehaviour；胶囊为实心。

> **核查参考来源**（检索于 2026-12-24，均为 Unity 官方资料）
> - Collider 2D 总览 2022.3（7 种碰撞器清单、与 3D 碰撞器不可混用）：https://docs.unity3d.com/2022.3/Documentation/Manual/Collider2D.html
> - Circle Collider 2D 2022.3：https://docs.unity3d.com/2022.3/Documentation/Manual/class-CircleCollider2D.html
> - Box Collider 2D 2022.3（Used by Composite 隐藏项、Auto Tiling、Edge Radius）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-BoxCollider2D.html
> - Polygon Collider 2D 2022.3（Edit Collider、Points、闭合要求、Use Delaunay Mesh、Auto Tiling）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-PolygonCollider2D.html
> - Edge Collider 2D 2022.3（线段不必闭合、Edge Radius、相邻端点）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-EdgeCollider2D.html
> - Capsule Collider 2D 2022.3（Size/Direction、无尖角、实心）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-CapsuleCollider2D.html
> - Composite Collider 2D 2022.3（合并原理、Geometry Type、Generation Type、Vertex Distance、Offset Distance、Rigidbody 要求）：https://docs.unity3d.com/2022.3/Documentation/Manual/class-CompositeCollider2D.html
> - Custom Collider 2D 2022.3：https://docs.unity3d.com/2022.3/Documentation/Manual/class-CustomCollider2D.html
> - 脚本 API 2022.3：`Collision2D`、`OnCollisionEnter2D / Stay2D / Exit2D`、`OnTriggerEnter2D / Stay2D / Exit2D`、`CompositeCollider2D.GenerateGeometry`：https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Collision2D.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/MonoBehaviour.OnCollisionEnter2D.html · https://docs.unity3d.com/2022.3/Documentation/ScriptReference/MonoBehaviour.OnTriggerEnter2D.html
> - 版本对照：2019.4 Collider 2D / 各碰撞器页（6 种、无 Layer Overrides、Composite 有 Edge Radius）：https://docs.unity3d.com/2019.4/Documentation/Manual/Collider2D.html · https://docs.unity3d.com/2019.4/Documentation/Manual/class-CompositeCollider2D.html ｜ 2022.1 Composite（仍有 Edge Radius）、2022.2 Composite（出现 Offset Distance）：https://docs.unity3d.com/2022.1/Documentation/Manual/class-CompositeCollider2D.html · https://docs.unity3d.com/2022.2/Documentation/Manual/class-CompositeCollider2D.html

---

**相关笔记**：[[22-Rigidbody2D刚体]]（上一课）· [[20-SpriteAtlas精灵图集]] · [[学习笔记规则]] ｜ 下一课：物理材质（Physics Material 2D）
