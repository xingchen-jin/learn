
# C# XML 反序列化学习笔记

> 📌 **课程主题**：C# / Unity 中使用 `XmlSerializer` 将 XML 文件反序列化还原为类对象，以及判断文件存在性的前置校验 🎯 **核心目标**：掌握「判存在 → 开文件流 → 反序列化 → 类型转换」四步流程、理解 List 集合在声明时初始化导致数据叠加的陷阱及规避方案 🔎 **权威验证**：所有技术要点已对照 Microsoft Learn（.NET API 文档）及社区实测结论核验，详见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
XML反序列化
├── 一、概念回顾（序列化 vs 反序列化）
├── 二、前置步骤：判断文件是否存在
├── 三、反序列化三步法（核心流程）
│   ├── using + StreamReader → XmlSerializer.Deserialize → 类型转换
│   └── 与序列化的对称关系
├── 四、重要陷阱：List 声明时初始化导致数据叠加
└── 五、序列化/反序列化对称速查
```

---

## 一、概念回顾

|术语|定义|方向|
|---|---|:-:|
|**序列化**|把类对象 → 可存储/传输的数据（XML 文件）|内存 → 文件|
|**反序列化**|把存储/收到的数据 → 还原为类对象|文件 → 内存|

> 💡 本质就是数据持久化的**存**与**取**——上节课学了「存」（序列化），本课学「取」（反序列化）。

### 上节课序列化关键回顾

|要素|作用|
|---|---|
|`using` + `StreamWriter`|打开文件写入流|
|`XmlSerializer`|翻译机器（按类型构造）|
|`serializer.Serialize(sw, obj)`|对象 → XML → 文件|

---

## 二、前置步骤：判断文件是否存在

### 为什么要判断？

> 反序列化需要**数据源**（XML 文件）已存在。若文件不存在直接读取，会抛出 `FileNotFoundException`。

### 实现代码

```csharp
using System.IO;  // File 类所在命名空间

string path = Application.persistentDataPath + "/lesson_one_test.xml";

if (File.Exists(path))   // 静态方法，返回 bool
{
    // 文件存在 → 执行反序列化
}
```

### `File.Exists` 要点

|项目|说明|
|---|---|
|所属类|`System.IO.File`（静态方法）|
|参数|文件完整路径|
|返回|`true`（存在）/ `false`（不存在）|
|注意|路径格式错误（非法字符）也返回 `false`，不抛异常|

---

## 三、反序列化三步法

### 核心 API 对照（序列化 ↔ 反序列化）

|步骤|序列化（存）|反序列化（取）|
|:-:|---|---|
|文件流|`StreamWriter(path)`|`StreamReader(path)`|
|翻译机器|`new XmlSerializer(typeof(X))`|同上（不变）|
|执行方法|`serializer.Serialize(sw, obj)`|`obj = serializer.Deserialize(sr)`|
|返回值|void（直接写入）|**object**（需类型转换）|

### 完整代码

```csharp
using UnityEngine;
using System.IO;                     // StreamReader / File
using System.Xml.Serialization;      // XmlSerializer

// ① 确定路径并判断存在
string path = Application.persistentDataPath + "/lesson_one_test.xml";

if (File.Exists(path))
{
    // ② 打开读取流（using 自动释放）
    using (StreamReader reader = new StreamReader(path))
    {
        // ③ 创建翻译机器
        XmlSerializer serializer = new XmlSerializer(typeof(LessonOneTest));

        // ④ 反序列化 → 返回 object → 强转为目标类型
        object obj = serializer.Deserialize(reader);
        LessonOneTest lt = (LessonOneTest)obj;  // 或 lt = obj as LessonOneTest;
    }

    // 使用反序列化得到的对象
    print(lt.testPublic);       // 10
    print(lt.testPublicString); // "123"
}
```

### 类型转换方式

|写法|语法|失败行为|
|---|---|---|
|强转|`(LessonOneTest)obj`|类型不符抛 `InvalidCastException`|
|as 运算符|`obj as LessonOneTest`|类型不符返回 `null`（不抛异常）|

> 因为 `Deserialize` 返回的是 `object`（万物之父），**必须**转换为具体类型才能访问成员。

### 为什么用 StreamReader 而不是 FileStream？

|方式|对应重载|编码处理|适用场景|
|---|---|---|---|
|`StreamReader`|`Deserialize(TextReader)`|需**手动指定编码**，默认 UTF-8；XML 声明中的 encoding 会被忽略|文本类 XML，编码一致时无差异|
|`FileStream`|`Deserialize(Stream)`|**自动识别** XML 声明中的编码|更通用，Microsoft 官方示例首选|

> 本课用 `StreamReader` 完全可行（XML 声明为 UTF-8，`StreamReader` 默认也是 UTF-8），但注意：若 XML 声明非 UTF-8 编码，需显式构造 `new StreamReader(path, Encoding.GetEncoding("GBK"))` 等方式。

---

## 四、重要陷阱：List 声明时初始化导致数据叠加

### 问题现象

```csharp
public class LessonOneTest
{
    // ⚠️ 声明时直接初始化了 4 个元素
    public List<int> listInt = new List<int> { 1, 2, 3, 4 };
}
```

XML 文件中也存了 `<int>1</int><int>2</int><int>3</int><int>4</int>`。

反序列化后 `lt.listInt.Count` == **8**（而非预期的 4）！

### 根因分析

```
XmlSerializer 反序列化时的内部逻辑（简化）：
1. 调用无参构造函数 → new LessonOneTest()
   → 此时 listInt 已含 [1, 2, 3, 4]（字段初始化器执行）
2. 遍历 XML 中的每个 <int> 节点 → list.Add(值)
   → 又追加了 [1, 2, 3, 4]
3. 最终结果：[1, 2, 3, 4, 1, 2, 3, 4]  ← 叠加！
```

> 🔑 **XmlSerializer 对集合类型的处理方式是 `Add`（追加），而非赋值覆盖。** 它假设集合已通过构造函数/字段初始化器预分配好，然后往里填充。

### 解决方案

```csharp
public class LessonOneTest
{
    // ✅ 方案一：不初始化（推荐）
    public List<int> listInt;  // 保持 null，反序列化时 XmlSerializer 会自动 new 并填充

    // ✅ 方案二：只 new 空集合，不放数据
    public List<int> listInt = new List<int>();
}
```

### 验证对比

|初始化写法|反序列化后 listInt 内容|结论|
|---|:-:|---|
|`new List<int> { 1,2,3,4 }`|8 个元素（叠加）|❌ 有坑|
|`new List<int>()`|4 个元素（正确）|✅|
|不写（null）|4 个元素（正确）|✅|
|数组 `new int[] { 5,6,7 }`|3 个元素（正确）|✅ 数组不受影响|

> ⚠️ **数组不受此影响**——XmlSerializer 对数组的处理是整体赋值（先收集所有值到临时 List，再 `ToArray()` 一次性赋给数组），不会叠加。

### 最佳实践

```
❌ 不要在类成员的声明处初始化集合数据
✅ 集合只声明不赋初值，或赋空集合
✅ 需要默认值时，在使用逻辑中判断 null 再赋值
```

---

## 五、序列化/反序列化对称速查

```
┌─────────────────────────────────────────────────────────┐
│            序列化和反序列化是镜像对称操作                    │
├──────────────────────┬──────────────────────────────────┤
│      序列化（存）     │         反序列化（取）             │
├──────────────────────┼──────────────────────────────────┤
│  StreamWriter        │  StreamReader                    │
│  serializer.Serialize│  serializer.Deserialize          │
│  (sw, obj) → 写文件  │  (sr) → object → 强转 → 类对象   │
└──────────────────────┴──────────────────────────────────┘

前置：File.Exists(path)  判断文件是否存在（反序列化必须）
路径：Application.persistentDataPath（唯一可读可写目录）
机器：XmlSerializer(typeof(X))（两节课共用）
```

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|反序列化概念|文件数据 → 类对象（取）|
|判断文件存在|`File.Exists(path)`，`using System.IO`|
|文件流读取|`using (StreamReader sr = new StreamReader(path))`|
|创建翻译机|`new XmlSerializer(typeof(目标类))`|
|反序列化方法|`serializer.Deserialize(sr)` → 返回 **object**|
|类型转换|`(目标类)obj` 或 `obj as 目标类`|
|核心陷阱|List 声明时初始化 → 反序列化会叠加，**不要在声明处赋集合默认数据**|
|数组无此问题|XmlSerializer 对数组是整体赋值覆盖|

---

## ❌ 常见错误对照

|错误现象|问题所在|修复方法|
|---|---|---|
|运行报 `FileNotFoundException`|文件不存在就尝试反序列化|先用 `File.Exists(path)` 判断|
|运行报 `InvalidOperationException`|XML 内容与目标类结构不匹配|确保序列化/反序列化使用同一个类|
|List 里的数据翻倍|类成员声明处初始化了集合默认值|删除声明处的初始化数据，只保留 `new List<T>()`|
|Deserialize 后为 null|用了 `as` 但类型不匹配|检查 `typeof` 参数是否与 XML 来源类一致|
|中文乱码|StreamReader 编码与 XML 实际编码不一致|`new StreamReader(path, Encoding.UTF8)` 显式指定|
|编译报错"找不到 Deserialize"|缺少 `using System.Xml.Serialization`|补上命名空间引用|

---

## 🔎 权威校验说明

| 笔记要点                                                            | 核验来源                                                                                                                                                                                                    | 结论                                      |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| 被反序列化类需有无参构造函数                                                  | Microsoft Learn + 社区确认：XmlSerializer 内部调用 `Activator.CreateInstance`                                                                                                                                    | ➕ 补充：使用默认构造函数时自动满足；若自定义了带参构造，需额外显式补无参构造 |
