> 📌 **课程主题**：Unity 二进制数据持久化系列「知识点补充」第 1 课——为后续 Excel 自动化工具做铺垫：用 `[MenuItem]` 特性在编辑器菜单栏添加可执行代码的按钮、用 `AssetDatabase.Refresh()` 代码刷新 Project 窗口、以及 `Editor` 文件夹的作用与限制 🎯 **核心目标**：牢记 `MenuItem` 的三条规则（必须静态方法 / 路径至少含一个斜杠 / 可用于任意类）、掌握 `AssetDatabase.Refresh()` 一行刷新、理解 `Editor` 文件夹「不打包、外部不可访问」的特殊处理 🔎 **权威验证**：所有要点已对照 Unity 官方 Scripting API 文档及社区多方核验，详见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
Unity 添加菜单栏按钮（知识点补充·服务后续 Excel 自动化工具）
├── 一、课程定位：为什么要提前学（编辑器系统后续专章讲，本课只取一角）
├── 二、知识点①：MenuItem 特性——给菜单栏加按钮 ★核心
│   ├── 用法：静态方法 + [MenuItem("路径/子项")]
│   ├── 规则一：必须是静态方法
│   ├── 规则二：路径至少含一个斜杠（需有下级内容）
│   └── 规则三：可用于任意类（不要求继承 MonoBehaviour）
├── 三、知识点②：AssetDatabase.Refresh()——代码刷新 Project 窗口
└── 四、知识点③：Editor 文件夹——编辑器代码的"隔离区"
```

---

## 一、课程定位

> 本课是二进制**实践小项目**的**前置知识补充**。项目要做「点击菜单按钮 → 自动生成 Excel 数据/容器类/二进制文件」的编辑器工具，所以必须先学会「往菜单栏加一个能执行代码的按钮」。

|项目|说明|
|---|---|
|与后续关系|Unity 编辑器有**专门的系统课程**详讲；本课只提前学"加菜单按钮"这一小块——**因为马上要用**|
|学习心态|这些 API 都是**引擎写好的现成东西，会用即可，不必深究原理**|
|底层原理（了解）|`MenuItem` 靠**反射 + 特性**：编辑器编译时扫描代码里的特性，自动在菜单生成按钮；`Refresh` 是引擎内部实现的刷新逻辑|

---

## 二、知识点①：MenuItem 特性（给菜单栏加按钮）

### 完整用法

```csharp
using UnityEngine;
using UnityEditor;          // ← MenuItem 所在命名空间

public class MyTool /* : 不强制继承 MonoBehaviour */
{
    [MenuItem("GameTool/Test/生成Excel信息")]   // ← 加在静态方法前
    static void Test()
    {
        Debug.Log("测试");                       // 点击菜单项即执行这里的逻辑
    }
}
```

|项目|内容|
|---|---|
|特性名|`MenuItem`|
|命名空间|`using UnityEditor;`|
|添加位置|**某个静态方法的正上方**|
|参数含义|字符串是**菜单路径**，点击对应菜单项 → 执行该方法|
|斜杠作用|用 `/` 分隔**层级**：`"GameTool/Test/生成Excel信息"` → 顶层 `GameTool`、二级 `Test`、三级 `生成Excel信息`；层级数量不限（`GameTool/Test/1/2/3/4` 都有效）|

### 三条规则（核心记忆点）

|规则|内容|原因 / 验证|
|:-:|---|---|
|**规则一**|**必须是静态方法**|菜单项没有对象实例，无法 `new` 出对象再调非静态方法，只能靠类名直接调静态方法。→ 写成非静态，**菜单项根本不出现**|
|**规则二**|路径**至少含一个斜杠**（入口下必须有子项）|只写一级名（如 `"GameTool"`）Unity **会报错**——不支持只有菜单栏入口而无下级内容。具体下级有几层随意|
|**规则三**|可用于**任意类**，不要求继承 `MonoBehaviour`|把类的 `: MonoBehaviour` 和生命周期函数全删掉，菜单按钮**照样出现、照样能执行**|

> 💡 **官方印证规则一**：Unity 文档原话 *"The MenuItem attribute turns any static function into a menu command. **Only static functions can use the MenuItem attribute.**"*

### 菜单路径速记

```
"GameTool"                    ✗ 只有一级 → 报错
"GameTool/Test"               ✓ 顶层 GameTool，点开有 Test
"GameTool/Test/生成Excel信息"  ✓ 三级嵌套
```

---

## 三、知识点②：AssetDatabase.Refresh()

### 要解决的问题

> 以往用**代码**新建文件/文件夹后，Project 窗口**不会自动出现**，必须手动右键 Refresh 一次。后续工具要"点按钮自动生成文件"，自然希望**生成后自动刷新**。

### API

|项目|内容|
|---|---|
|类名|`AssetDatabase`|
|命名空间|`using UnityEditor;`（与 `MenuItem` 同一个）|
|方法|`AssetDatabase.Refresh();`（静态方法，一行调用）|
|效果|立即刷新 Project 窗口，让代码新建的资源直接显示|

### 结合本课菜单的实战

```csharp
[MenuItem("GameTool/Test")]
static void Test()
{
    // 用第6课学的 Directory 建文件夹（需 using System.IO;）
    Directory.CreateDirectory(Application.dataPath + "/测试文件夹");

    AssetDatabase.Refresh();   // ← 建完立刻刷新，Project 窗口自动出现"测试文件夹"
}
```

> 💡 把「建文件夹」和「自动刷新」合到一个菜单按钮里，就演示了工具的基本形态：**点一下 → 自动产出内容 → 自动可见**。

---

## 四、知识点③：Editor 文件夹

### 核心特性

|特性|说明|
|---|---|
|位置|可放在项目**任何层级**，且**可以有多个**（如 `Assets/Plugins/MyTool/Editor`）|
|打包|放在 `Editor` 文件夹里的脚本，**项目打包时不会被包含进游戏包**|
|用途|凡"只服务于 Unity 编辑器、游戏运行时用不到"的代码（如本课菜单工具），都应放进来——游戏发布后玩家根本看不到引擎窗口|

> 📌 本课的菜单按钮功能就是**纯编辑器工具**，所以脚本应拖进 `Editor` 文件夹，避免无谓增大包体、引入编辑器依赖。

### ⚠️ 关键限制（必记）

> **`Editor` 文件夹之外的普通游戏代码，不能访问 `Editor` 文件夹里的代码。**

```
普通运行时脚本  ──调用──►  Editor 文件夹里的脚本   ✗ 报错
```

- **原因**：`Editor` 里的代码打包后根本不存在，运行时引用它必然出错；Unity 还把它编译进**独立程序集**做隔离。
- **推论**：若某段代码游戏运行时**也要用**，就**别放进** `Editor`（放普通文件夹，运行/编辑都能访问）；只有"纯编辑器工具"才进 `Editor`。
- **进阶（了解）**：要在运行时脚本里临时夹带编辑器代码，可用条件编译 `#if UNITY_EDITOR ... #endif` 把编辑器 API 包起来，打包时被剥离。

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|学它目的|为后续 Excel 自动化工具：点菜单按钮 → 自动生成数据|
|加按钮|静态方法上方加 `[MenuItem("路径")]`，`using UnityEditor`|
|斜杠|用 `/` 分菜单层级，层数不限|
|规则一|**必须静态方法**（否则菜单不出现）|
|规则二|路径**至少一个斜杠**（入口必须有子项，否则报错）|
|规则三|可用于**任意类**，不要求继承 MonoBehaviour|
|自动刷新|`AssetDatabase.Refresh()`，代码建完文件后调用|
|Editor 文件夹|任意位置、可多个；**打包不 included**，放纯编辑器代码|
|Editor 限制|外部运行时代码**不能访问** Editor 内代码|
|学习心态|引擎现成 API，**会用即可，不必深究**（底层=反射+特性）|

---

## ❌ 常见错误 / 易混淆对照

|错误现象 / 印象|正确说法|
|---|---|
|菜单按钮死活不出现|方法没写成 **static**（规则一）|
|只写 `[MenuItem("GameTool")]` 后报错|路径**少了一个斜杠/子项**（规则二）——补成 `"GameTool/xxx"`|
|以为必须继承 MonoBehaviour 才能用 MenuItem|❌ 任意类都行（规则三）|
|代码建完文件 Project 里看不到|忘了调 `AssetDatabase.Refresh()`|
|在普通游戏脚本里调用 Editor 文件夹的类|❌ 访问不到；要么把代码移出 Editor，要么用 `#if UNITY_EDITOR` 包裹|
|把运行时也要用的工具类放进 Editor|❌ 打包后代码不存在、运行时调不到；共享代码别放 Editor|
|担心 MenuItem 报错是引用问题|命名空间是 `UnityEditor`（非 UnityEngine），Alt+回车引用即可|

---

## 🔎 权威校验说明

|笔记要点|核验来源|结论|
|---|---|---|
|`MenuItem` **只能用静态方法**|Unity 官方 Scripting API："Only static functions can use the MenuItem attribute"|✅ 正确（规则一官方实锤）|
|路径中 `/` 创建一/多级子菜单|Unity 官方 / Timeline API："If there is a '/' in the path, it will create one (or multiple) submenu items"|✅ 正确|
|`MenuItem` 命名空间为 `UnityEditor`|官方示例 `using UnityEditor;` + 文档 "class in UnityEditor"|✅ 正确|
|可用于不继承 MonoBehaviour 的类|MenuItem 作用于方法/类元数据，官方示例虽含 MonoBehaviour 但无强制约束；与课程实测一致|✅ 正确（规则三）|
|只写一级路径会异常|课程实测 + 社区共识（菜单需有可点击的具体项）|⚠️ 经验结论，按"入口必须有子项"记|
|`AssetDatabase.Refresh()` 刷新 Project|Unity 官方 API `AssetDatabase.Refresh`；Unity Discussions 示例把 `AssetDatabase.Refresh()` 作为编辑器专用调用|✅ 正确|
|Editor 文件夹内容**打包剥离**|Unity Discussions："Folders with the name 'Editor' … everything in them gets stripped from the build"|✅ 正确|
|运行时代码不能引用 Editor 代码|GameDev StackExchange / CSDN："your editor code is not accessible from the actual game code"、编译进独立程序集|✅ 正确|
|Editor 文件夹可在任意层级、可多个|CSDN 专文："Editor 文件夹可以放在 Assets 下的任何层级"|✅ 正确|
|可用 `#if UNITY_EDITOR` 夹带编辑器代码|Unity Discussions 解决方案原文|✅ 正确（进阶补充）|

> **一句话总纲**：本课给后续 Excel 自动化工具备好两块砖——① `[MenuItem("父/子/…")]` **加在静态方法上**就能在菜单栏造按钮（记住三规则：**必须静态、路径至少一个斜杠、任意类可用**）；② `AssetDatabase.Refresh()` 让代码生成的文件自动出现在 Project 里；而这类**纯编辑器工具代码应放进 `Editor` 文件夹**——它打包时不进游戏，但代价是**运行时脚本不能反向引用它**，需混用时改用 `#if UNITY_EDITOR` 条件编译。