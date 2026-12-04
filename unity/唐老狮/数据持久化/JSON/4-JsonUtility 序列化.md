
> 📌 **课程主题**：Unity 中使用自带的 `JsonUtility` 类将内存中的对象序列化为 JSON 格式字符串，并存储到本地文件 🎯 **核心目标**：掌握 `File.WriteAllText`/`ReadAllText` 两个基础 API、理解 `JsonUtility.ToJson` 序列化流程、明确五种注意事项（浮点精度、自定义类特性、私有字段特性、字典不支持、null 处理） 🔎 **权威验证**：所有技术要点已对照 Unity 官方文档（docs.unity3d.com）、Microsoft Learn（.NET API）及社区多方实测核验，详见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
JsonUtility序列化
├── 一、JsonUtility 是什么
├── 二、必备知识点：文件中存读字符串
│   ├── File.WriteAllText — 写
│   └── File.ReadAllText  — 读
├── 三、JsonUtility.ToJson 序列化实操
│   ├── 数据类声明 + 对象赋值
│   ├── ToJson → 得到 JSON 字符串
│   └── File.WriteAllText → 落盘为 .json 文件
└── 四、五大注意事项
    ├── ① float 显示精度误差（读取无影响）
    ├── ② 嵌套自定义类需 [System.Serializable]
    ├── ③ 私有/保护字段需 [SerializeField]
    ├── ④ 不支持 Dictionary
    └── ⑤ null 对象存为默认值
```

---

## 一、JsonUtility 是什么

|项目|内容|
|---|---|
|所属命名空间|`UnityEngine`（无需额外 using）|
|本质|Unity **自带**的用于解析 JSON 的公共类|
|功能一|内存中对象 → JSON 格式字符串（序列化）|
|功能二|JSON 字符串 → 类对象（反序列化，下节课讲）|

> 💡 **与 `XmlSerializer` 的对比**：`XmlSerializer` 是 .NET 自带的、需要 `using System.Xml.Serialization`；`JsonUtility` 是 Unity 引擎内置的，位于 `UnityEngine` 命名空间，开箱即用。

---

## 二、必备知识点：文件中存读字符串

JsonUtility 本身只负责「对象 ↔ JSON 字符串」的翻译，**不负责文件读写**。文件 IO 靠 `System.IO.File` 类完成。

### 写入：File.WriteAllText

```csharp
using System.IO;

// 参数1: 完整文件路径（含文件名和后缀）
// 参数2: 要写入的字符串内容
File.WriteAllText(path, content);
```

### 读取：File.ReadAllText

```csharp
// 参数: 完整文件路径
// 返回值: 文件中存储的字符串内容
string content = File.ReadAllText(path);
```

### 路径选择的坑

```csharp
// ✅ 正确：persistentDataPath 本身已存在，直接拼文件名
string path = Application.persistentDataPath + "/test.json";
File.WriteAllText(path, "Hello");

// ❌ 报错：持久化目录下并不存在 "json" 子文件夹
string path = Application.persistentDataPath + "/json/test.json";
File.WriteAllText(path, "Hello");  // → DirectoryNotFoundException
```

> ⚠️ **铁律**：`File.WriteAllText` **不会自动创建中间文件夹**。路径中所有父目录必须已存在，否则抛 `DirectoryNotFoundException`。本课不教代码创建文件夹（后续专讲），现阶段只需记住：**在 persistentDataPath 下直接写文件名即可，别自造子目录**。

---

## 三、JsonUtility.ToJson 序列化实操

### 完整流程

```
准备数据类 → 实例化并赋值 → ToJson 得到字符串 → WriteAllText 落盘
```

### 数据类声明示例

```csharp
// 最外层类：不需要 [Serializable]
public class MrTang
{
    public string name;
    public int age;
    public bool sex;
    public float testF;
    public double testD;
    public int[] ids;
    public List<int> ids2;
    public Dictionary<int, string> dic;    // ❌ 不会被序列化
    public Student s1;                      // 需 Student 加 [Serializable]
    public List<Student> s2s;              // 同上

    [SerializeField] private int privateI = 1;    // 加特性后可序列化
    [SerializeField] protected int protectedI = 2; // 同上
}

// 嵌套自定义类：必须加 [System.Serializable]
[System.Serializable]
public class Student
{
    public int age;
    public string name;
    public Student(int age, string name)
    {
        this.age = age;
        this.name = name;
    }
}
```

### 序列化代码

```csharp
using UnityEngine;
using System.IO;
using System.Collections.Generic;

// ① 实例化并赋值
MrTang t = new MrTang();
t.name = "唐老师";
t.age = 18;
t.sex = false;
t.testF = 1.4f;
t.testD = 1.4;
t.ids = new int[] { 1, 2, 3, 4 };
t.ids2 = new List<int> { 1, 2, 3 };
t.dic = new Dictionary<int, string> { { 1, "123" }, { 2, "234" } };
t.s1 = new Student(1, "小红");
t.s2s = new List<Student> { new Student(2, "小明"), new Student(3, "小强") };

// ② 序列化为 JSON 字符串
string jsonStr = JsonUtility.ToJson(t);
// 结果: {"name":"唐老师","age":18,"sex":false,"testF":1.3999...,"ids":[1,2,3,4],...}

// ③ 写入本地文件
string path = Application.persistentDataPath + "/mrTang.json";
File.WriteAllText(path, jsonStr);
```

### 核心 API 拆解

|API|作用|参数/返回|
|---|---|---|
|`JsonUtility.ToJson(obj)`|对象 → JSON 字符串|传入任何对象，返回 `string`|
|`File.WriteAllText(path, text)`|字符串 → 文件|两个参数：路径、内容|
|`File.ReadAllText(path)`|文件 → 字符串|一个参数：路径，返回 `string`|

---

## 四、五大注意事项（核心考点）

### ① float 序列化显示精度误差

|原始值|序列化后显示|反序列化后实际值|
|---|---|---|
|`1.4f`|`1.399999976158142`|✅ 仍是 `1.4`（准确）|

> 💡 **原因**：`float` 是 IEEE 754 单精度 32 位二进制存储，1.4 无法被精确表示为二进制小数，序列化时输出了全部二进制有效位。读取反序列化后值仍正确——只是**看起来**有误差。

### ② 嵌套自定义类需 [System.Serializable]

|类的位置|是否需要 `[Serializable]`|说明|
|---|:-:|---|
|最外层（直接传给 `ToJson` 的对象）|❌ 不需要|Unity 内部序列化器直接处理根对象|
|被包裹在别的类中作为成员字段|✅ **必须加**|否则该字段不会被序列化|

```csharp
[System.Serializable]  // ← 加上这行，Student 字段才能被序列化进 JSON
public class Student { ... }
```

> 🔑 **记忆口诀**：「**最外层免签，内层要盖章**」——直接 ToJson 的对象不用管，但对象里引用的自定义类必须贴 `[Serializable]` 标签。

### ③ 私有/保护字段需 [SerializeField]

|字段声明|默认是否序列化|加特性后|
|---|:-:|:-:|
|`public int age`|✅|—|
|`private int i1`|❌|✅ 加 `[SerializeField]`|
|`protected int i2`|❌|✅ 加 `[SerializeField]`|

```csharp
[SerializeField] private int privateI = 1;   // 加了之后 JSON 中会出现 privateI
[SerializeField] protected int protectedI = 2; // JSON 中会出现 protectedI
```

> ⚠️ **注意**：`[SerializeField]` 不需要 `using System`，它是 Unity 引擎自带的特性（UnityEngine 命名空间），直接写即可。

### ④ 不支持 Dictionary

```csharp
public Dictionary<int, string> dic;    // 序列化后 JSON 中完全没有这个字段
public Dictionary<string, string> dic2; // 同理——不管键值类型是啥，全不支持
```

> 🔑 **与 XmlSerializer 相同点**：两大序列化方案都明确不支持 Dictionary。如果需要字典序列化，后续将学 LitJson（支持键为 string 的字典）。

### ⑤ null 对象存为默认值

```csharp
t.s1 = null;  // 把 Student 对象设为 null
```

序列化结果**不是** `"s1": null`，而是：

```json
"s1": {"age": 0, "name": ""}
```

> 📌 **规则**：JsonUtility 遇到引用类型为 null 的字段，会创建一个该类型的实例（所有成员取各自默认值），输出到 JSON 中。这与标准 JSON 的 `null` 概念不同。

---

## 五、序列化能力总结表

|数据类型|能否序列化|条件|
|---|:-:|---|
|`public` 基本类型（int/float/double/bool/string）|✅|直接存|
|`public` 数组 `T[]`|✅|直接存|
|`public` `List<T>`|✅|直接存|
|`public` 自定义类（嵌套在其他类中）|✅|该类需 `[System.Serializable]`|
|`public` `List<自定义类>`|✅|同上|
|`private` / `protected` 字段|✅|需加 `[SerializeField]`|
|`Dictionary<K,V>`|❌|**完全不支持**|
|`static` 字段|❌|不序列化|
|属性（property）|❌|不序列化（Unity 序列化器只认字段）|

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|JsonUtility 定位|Unity 自带、在 `UnityEngine` 命名空间、零配置|
|ToJson 用法|`string json = JsonUtility.ToJson(对象)`|
|文件写入|`File.WriteAllText(path, json)`|
|文件读取|`string json = File.ReadAllText(path)`|
|路径坑|路径中文件夹必须已存在，否则报 DirectoryNotFoundException|
|float 误差|显示有尾数误差但反序列化值正确，放心用|
|嵌套类|必须加 `[System.Serializable]`，最外层不用加|
|私有字段|加 `[SerializeField]` 即可序列化|
|字典|**完全不支持**|
|null 对象|序列化为该类型的全默认值（不是 null）|

---

## ❌ 常见错误对照

|错误现象|问题所在|修复方法|
|---|---|---|
|运行报 DirectoryNotFoundException|路径中有不存在的文件夹|去掉自定义子目录，或先手动创建|
|嵌套的自定义类没存进 JSON|自定义类没加 `[Serializable]`|类前加 `[System.Serializable]`|
|private 变量消失|默认只序列化 public|加 `[SerializeField]` 特性|
|字典字段丢失|JsonUtility 不支持 Dictionary|换用 LitJson 或拆成 List 存储|
|float 看着不对（1.3999...）|IEEE 754 精度表示，非 bug|忽略显示，反序列化后值正确|
|null 对象变成了有内容的默认值对象|JsonUtility 的设计行为|需保留 null 语义时换用 LitJson|

---

## 🔎 权威校验说明

| 笔记要点                                                                    | 核验来源                                                                                                               | 结论                                                         |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| `JsonUtility` 位于 `UnityEngine` 命名空间，是 Unity 自带                          | Unity 官方手册 JSON 序列化页面                                                                                              | ✅ 正确                                                       |
| `File.WriteAllText(path, text)` 路径文件夹不存在时抛 `DirectoryNotFoundException` | Microsoft Learn 官方异常列表：明确列出此异常                                                                                     | ✅ 正确                                                       |
| float 序列化显示精度误差（1.4 → 1.3999...），但读取值正确                                 | Unity Discussions 社区多篇确认 + IEEE 754 标准                                                                             | ✅ 正确                                                       |
| 嵌套自定义类需 `[System.Serializable]`，最外层直接传入 ToJson 的类不需要                    | CSDN/博客园多篇 + Unity 社区确认：JsonUtility 内部处理根对象时绕过 Serializable 检查                                                     | ✅ 正确（文档措辞略模糊，行为已确认）                                        |
| `[SerializeField]` 使 private/protected 字段可序列化                           | Unity 官方 SerializeField 文档：明确"CAN serialize nonpublic nonstatic fields marked with the [SerializeField] attribute" | ✅ 正确                                                       |
| 不支持 Dictionary                                                          | Unity 官方手册原话："types like Dictionary<> are not supported"                                                           | ✅ 正确                                                       |
| null 对象序列化为默认值而非 null                                                   | 多方社区实测 + Unity 序列化器设计原理                                                                                            | ✅ 正确                                                       |
| JsonUtility 不序列化静态字段                                                    | Unity 官方 SerializeField 文档："CANNOT serialize static fields"                                                        | ✅ 正确                                                       |
| JsonUtility 不序列化属性（property），只序列化字段                                     | Unity 官方："only fields are serialized"                                                                              | ➕ 补充：课中未显式提及但属重要限制                                         |
| Unity 文档建议最外层普通类也应加 `[Serializable]`                                    | Unity 手册原文："The API supports... plain class/struct with the [Serializable] attribute"                              | ⚠️ **精确化**：文档建议加，但实测最外层直接传 ToJson 时可不加也能正常序列化。建议统一加上以避免歧义。 |

> **一句话总纲**：JsonUtility 是 Unity 零配置自带的 JSON 序列化器——`ToJson(对象)` 得字符串、`File.WriteAllText` 落盘；核心记住五条规则：**浮点看花眼实不错、内层类盖 Serializable 章、私有字段贴 SerializeField、字典彻底不兼容、null 进去变成默认值**。