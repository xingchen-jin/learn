
> 📌 **课程主题**：Unity 中使用 `JsonUtility.FromJson` 将 JSON 字符串反序列化为 C# 类对象，以及两个重要限制（不支持顶层数组、必须 UTF-8 编码） 🎯 **核心目标**：掌握两种重载写法（泛型 vs Type 参数）、理解缺失字段的容错机制、学会用包裹对象绕过集合限制、牢记编码强制要求 🔎 **权威验证**：所有技术要点已对照 Unity 官方脚本 API 文档（docs.unity3d.com）及 Unity 官方开发者回复核验，详见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
JsonUtility反序列化
├── 一、基本流程（读文件 → 转对象）
│   ├── File.ReadAllText 读取字符串
│   └── JsonUtility.FromJson 两种重载
├── 二、反序列化容错行为
│   ├── JSON 缺字段 → 不报错，赋默认值
│   ├── 字段名不匹配 → 该字段丢失，不报错
│   └── float 精度还原正确
├── 三、注意事项①：不支持顶层数组/集合
│   ├── 问题：FromJson<List<T>> 直接报错
│   └── 解决：包裹对象 + [Serializable] 类
└── 四、注意事项②：编码必须为 UTF-8
    ├── 问题：UTF-16 / BOM 导致解析失败
    └── 解决：确保文件保存为 UTF-8（无 BOM）
```

---

## 一、反序列化基本流程

**概念**：把硬盘上的 JSON 文本 → 读取到内存 → 转换为 C# 类对象。

### 完整代码

```csharp
using UnityEngine;
using System.IO;

// ① 读取文件中的 JSON 字符串
string path = Application.persistentDataPath + "/mrTang.json";
string jsonString = File.ReadAllText(path);

// ② 方式A：非泛型重载（传入 Type，返回 object，需强转）——写法繁琐
MrTang t2 = (MrTang)JsonUtility.FromJson(jsonString, typeof(MrTang));

// ② 方式B：泛型重载（直接返回目标类型）——⭐ 推荐使用
MrTang t3 = JsonUtility.FromJson<MrTang>(jsonString);

// ③ 使用还原后的对象
Debug.Log(t3.name);   // "唐老师"
Debug.Log(t3.age);    // 18
```

### 两种重载对照

|重载形式|签名|返回值|是否需要强转|推荐度|
|---|---|---|:-:|:-:|
|非泛型|`FromJson(string json, Type type)`|`object`|✅ 需要|⚠️ 不常用|
|**泛型**|`FromJson<T>(string json)`|`T`（直接得到目标类型）|❌ 不需要|⭐ **推荐**|

> 🔑 **本质**：两者内部走同一套 Unity 序列化器，只是泛型版本帮你省了一步强转。

---

## 二、反序列化容错行为（重点理解）

### 场景测试

JSON 文件中**没有** Dictionary 字段的数据（因为序列化时就没存进去），反序列化后会怎样？

|情况|结果|是否报错|
|---|---|:-:|
|JSON 中缺少类定义的某个字段|该字段被赋为**类型默认值**（int→0, string→null, bool→false, List→null）|❌ 不报错|
|JSON 中有多余字段（类中未定义）|多余字段被忽略|❌ 不报错|
|字段名拼写不匹配（大小写/字母差异）|该字段无法装载，保持默认值|❌ 不报错（但数据丢失！）|
|序列化时 float 显示为 1.3999…|反序列化后恢复为正确的 1.4|✅ 精度无损|

> ⚠️ **重要补充（权威原文）**：Unity 官方文档明确指出——缺失字段赋的是 `default(T)`，**不会执行字段初始化器**。这意味着即使你写了 `public List<int> ids = new List<int>()`，反序列化后若 JSON 无此字段，它仍然是 `null` 而非空 List！

```csharp
public class MrTang
{
    public List<int> ids = new List<int> { 1, 2, 3 };  // 声明处初始化
}
// JSON 中没有 "ids" 字段时 → 反序列化后 ids == null（而非 [1,2,3]）
// 因为构造函数/字段初始化器在反序列化期间不执行！
```

> 💡 **与 XmlSerializer 的对比**：XmlSerializer 会在构造函数执行后再填充集合（导致叠加问题）；JsonUtility **不执行构造函数**，缺失的引用类型直接为 null——设计思路完全不同。

---

## 三、注意事项①：不支持顶层数组/集合

### 问题复现

前几课用 Excel 转 JSON 工具生成的文件是纯数组格式：

```json
[{"HP":4,"SPED":6,"VOLUME":5,"name":"AIR/airplay1","scale":15},
 {"HP":2,"SPED":7,"VOLUME":5,"name":"AIR/airplay2","scale":15}, ...]
```

直接反序列化为 `List<T>` → **运行报错**：

```csharp
// ❌ 报错！JsonUtility 不支持顶层数组
List<RollInfo> list = JsonUtility.FromJson<List<RollInfo>>(jsonString);
```

### 根因

> Unity 官方开发者原话确认：**"We currently do not support array types for top-level JSON deserialization."**  
> JsonUtility 只能反序列化为**单个对象**，顶层必须是 `{...}` 而非 `[...]`。

### 解决方案：包裹对象

**Step 1**：修改 JSON 结构，用对象包裹数组：

```json
{
    "list": [
        {"HP":4,"SPED":6,"VOLUME":5,"name":"AIR/airplay1","scale":15},
        {"HP":2,"SPED":7,"VOLUME":5,"name":"AIR/airplay2","scale":15}
    ]
}
```

**Step 2**：创建数据结构类 + 包裹类：

```csharp
// 数据项类
public class RollInfo
{
    public int HP;
    public int SPED;
    public int VOLUME;
    public string name;
    public int scale;
}

// 包裹类——必须有 [System.Serializable]
[System.Serializable]
public class RowData
{
    public List<RollInfo> list;
}
```

**Step 3**：用包裹类反序列化：

```csharp
// ✅ 成功！
RowData data = JsonUtility.FromJson<RowData>(jsonString);
Debug.Log(data.list.Count);  // 5（五条角色数据全部加载）
```

### 结构对应图

```
JSON 层级                  C# 类层级
{                        → RowData（包裹类，[Serializable]）
    "list": [            →     List<RollInfo>（成员变量名 = JSON 键名）
        { "HP": 4, ... } →         RollInfo（数据项）
        { "HP": 2, ... } →         RollInfo
    ]
}
```

> 🔑 **记忆**：顶层必须是对象 `{}`，集合数组 `[]` 只能作为对象的成员。

---

## 四、注意事项②：编码必须为 UTF-8

### 问题复现

在 Sublime Text 中把 `.json` 文件另存为 UTF-16 编码后 → `File.ReadAllText` 读取 → `JsonUtility.FromJson` **解析失败**。

### 排查清单

|排查顺序|检查项|修复|
|:-:|---|---|
|1|文件编码是否为 **UTF-8**|Sublime Text → `Save with Encoding` → `UTF-8`|
|2|是否存在 UTF-8 **BOM**（`EF BB BF` 三字节头）|用无 BOM 的 UTF-8 保存（Notepad 默认带 BOM，推荐用 Sublime/VS Code）|
|3|JSON 语法是否合法（引号/逗号/括号）|在线校验工具|

> ⚠️ **BOM 问题补充**（权威校验新增）：Windows 记事本保存的 UTF-8 文件默认带 BOM 头。Unity 的 `JsonUtility` 解析字符串时，若首字符是不可见的 BOM 而非 `{`，会直接解析失败。Sublime Text / VS Code 默认保存 UTF-8 无 BOM，推荐作为日常编辑工具。

---

## 五、序列化/反序列化对称速查

```
┌───────────────────────────────────────────────────────────┐
│         JsonUtility 序列化 ↔ 反序列化 对称镜像              │
├─────────────────────────┬─────────────────────────────────┤
│     序列化（存）         │       反序列化（取）              │
├─────────────────────────┼─────────────────────────────────┤
│  JsonUtility.ToJson(obj)│  JsonUtility.FromJson<T>(json)  │
│  → string               │  → T（目标对象）                 │
│  File.WriteAllText      │  File.ReadAllText               │
│  (path, jsonStr)        │  (path) → jsonStr               │
├─────────────────────────┼─────────────────────────────────┤
│  float: 1.4→1.3999...   │  1.3999...→1.4（无损还原）      │
│  null对象→默认值对象     │  缺字段→default(T)（null/0）    │
└─────────────────────────┴─────────────────────────────────┘
```

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|反序列化方法|`JsonUtility.FromJson<T>(jsonString)`，泛型最方便|
|非泛型重载|`FromJson(jsonString, typeof(X))` → object → 强转|
|缺字段行为|**不报错**，赋 `default(T)`（注意：字段初始化器不执行！）|
|字段名匹配|必须严格一致（大小写敏感），不匹配=数据静默丢失|
|float 还原|序列化显示有误差，反序列化后值正确|
|顶层数组|**不支持**，必须用对象包裹|
|包裹方案|`[Serializable] class RowData { public List<T> list; }`|
|编码要求|必须 UTF-8（无 BOM），否则解析失败|
|Dictionary|不支持（与序列化时一致，始终 null）|

---

## ❌ 常见错误对照

|错误现象|问题所在|修复方法|
|---|---|---|
|`FromJson<List<T>>` 运行报错|JsonUtility 不支持顶层集合反序列化|定义包裹类，JSON 外层加 `{}`|
|解析出来全是 null/0|JSON 字段名与类成员名不匹配（拼错/大小写）|严格对照，区分大小写|
|某字段明明有初始值却是 null|JsonUtility 反序列化不执行构造函数/字段初始化器|代码中手动判断 null 再赋默认值|
|中文环境解析失败|文件非 UTF-8 编码或带 BOM|用 Sublime Text 保存为 UTF-8（无 BOM）|
|包裹类报错（字段为 null）|忘记加 `[System.Serializable]`|包裹类必须加此特性|
|字典字段永远是 null|JsonUtility 不支持字典|换用 LitJson 或自定义序列化|

---

## 🔎 权威校验说明

|笔记要点|核验来源|结论|
|---|---|---|
|`FromJson<T>(string json)` 返回 T，无需强转|Unity 官方 API 文档|✅ 正确|
|`FromJson(string json, Type type)` 返回 object|Unity 官方 API 文档|✅ 正确|
|缺失字段赋默认值不报错|Unity 官方原文："If the JSON representation is missing any fields, they will be given their default values"|✅ 正确|
|**字段初始化器不执行**（反序列化期间）|Unity 官方原文追加："it will not be given any value specified as a field initializer, as the constructor for the object is not executed during deserialization"|➕ **重要补充**：本课未显式提及但属关键行为——声明处 `= new List<>()` 在反序列化后无效|
|不支持顶层数组|Unity 官方开发者回复（Discussions）："We currently do not support array types for top-level JSON deserialization" + 建议包裹对象方案|✅ 正确|
|包裹类需 `[Serializable]`|Unity 官方文档 + 社区方案一致|✅ 正确|
|必须 UTF-8 编码|CSDN 深度分析 + Unity Discussions 多方确认（BOM 问题）|✅ 正确|
|不支持 MonoBehaviour / ScriptableObject|Unity 官方文档："classes derived from UnityEngine.Object... are not [supported]"|➕ 补充：反序列化目标类不能继承 MonoBehaviour|
|输入为 null/空字符串时返回 null|Unity 日文版文档："If the input is null or empty, FromJson returns null"|➕ 补充：调用前建议判空|

> **一句话总纲**：JsonUtility 反序列化 = `File.ReadAllText` 读字符串 + `FromJson<T>(json)` 一行还原对象；容错设计"缺啥补啥不报错"（但字段初始化器不执行，null 就是 null）；**两大铁律**——顶层必须是对象不能是裸数组（要包裹），文件编码必须是 UTF-8 无 BOM。