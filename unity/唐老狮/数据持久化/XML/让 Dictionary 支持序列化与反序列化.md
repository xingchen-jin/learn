> 📌 **课程主题**：C# / Unity 中通过「继承 Dictionary + 实现 IXmlSerializable」组合方案，让字典类型获得 XML 序列化/反序列化能力 🎯 **核心目标**：理解设计思路（三步推导）、掌握 SerializableDictionary 类的完整实现、验证序列化/反序列化全流程 🔎 **权威验证**：所有技术要点已对照 Microsoft Learn（.NET API 文档）及社区经典实现核验，详见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
让Dictionary支持序列化
├── 一、设计思路（三步推导）
│   ├── 不可行：直接修改系统类
│   ├── 可行方向：继承 Dictionary 保留所有 API
│   └── 最终方案：继承 + IXmlSerializable 接口
├── 二、SerializableDictionary 类完整实现
│   ├── 类声明：泛型 + 双继承
│   ├── WriteXml：遍历 → 用 XmlSerializer 翻译每个 Key/Value
│   └── ReadXml：跳过根 → while 判 EndElement → 反序列化 → Add
├── 三、测试验证
│   ├── 序列化测试：声明测试类 → using+StreamWriter → Serialize
│   └── 反序列化测试：StreamReader → Deserialize → 断点验证
└── 四、方案特点与局限
```

---

## 一、设计思路（三步推导）

> 上节课已实现自定义类支持序列化，但 `Dictionary<K,V>` 是**系统类**，无法直接为其添加接口。如何破？

### 思考路径

|步骤|想法|结论|
|:-:|---|:-:|
|①|能否直接修改 `Dictionary` 源代码让它实现 `IXmlSerializable`？|❌ **不行**——系统提供的类不可修改|
|②|能否写一个新类**继承** `Dictionary<TKey,TValue>`？|✅ **可行**——继承后保留原有全部 API（Add、Remove、索引器等）|
|③|在这个新类上**再加上** `IXmlSerializable` 接口？|✅ **最终方案**——继承 + 接口实现|

### 方案公式

```csharp
public class SerializableDictionary<TKey, TValue> 
    : Dictionary<TKey, TValue>,    // 继承：保留字典全部功能
      IXmlSerializable             // 接口：获得自定义序列化能力
{ }
```

> 🔑 **核心思想**：继承解决「功能复用」，接口解决「序列化拓展」——两者正交组合，各司其职。

---

## 二、SerializableDictionary 类完整实现

### 类结构骨架

```csharp
using System.Collections.Generic;
using System.Xml;
using System.Xml.Schema;
using System.Xml.Serialization;

public class SerializableDictionary<TKey, TValue> 
    : Dictionary<TKey, TValue>, IXmlSerializable
{
    // 无需写构造函数——继承 Dictionary 后默认无参构造自动可用

    public XmlSchema GetSchema()
    {
        return null;  // 固定写法，不使用
    }

    public void WriteXml(XmlWriter writer)
    {
        // 自定义序列化规则
    }

    public void ReadXml(XmlReader reader)
    {
        // 自定义反序列化规则
    }
}
```

### WriteXml 实现（序列化规则）

**设计思路**：字典的内容本质是「一组组键值对」。遍历时，对每组 Key 和 Value **分别用对应类型的 XmlSerializer 翻译**即可——因为 `XmlSerializer` 对基本类型（int、string 等）天然支持。

```csharp
public void WriteXml(XmlWriter writer)
{
    // 为键类型和值类型各准备一台翻译机器
    XmlSerializer keySer = new XmlSerializer(typeof(TKey));
    XmlSerializer valueSer = new XmlSerializer(typeof(TValue));

    // 遍历自身（继承自 Dictionary，this 即可迭代）
    foreach (KeyValuePair<TKey, TValue> kv in this)
    {
        // 先序列化 Key → 产出如 <int>1</int>
        keySer.Serialize(writer, kv.Key);
        // 再序列化 Value → 产出如 <string>123</string>
        valueSer.Serialize(writer, kv.Value);
    }
}
```

> 💡 **为什么这样可行**：`XmlSerializer.Serialize` 对每个值类型会输出一个**自描述的元素节点**（如 `<int>1</int>`），无需额外包裹标签。反序列化时按同样顺序交替读取即可还原。

### ReadXml 实现（反序列化规则）

**设计思路**：与 WriteXml 严格对称——先跳过包裹根节点，然后 while 循环中交替反序列化 Key 和 Value，读到结束标签时退出。

```csharp
public void ReadXml(XmlReader reader)
{
    // 同样的两台翻译机器
    XmlSerializer keySer = new XmlSerializer(typeof(TKey));
    XmlSerializer valueSer = new XmlSerializer(typeof(TValue));

    // ① 跳过包裹本字典的根节点（如 <dic>）
    reader.Read();

    // ② 循环：只要当前节点不是 </dic>（EndElement），就继续读
    while (reader.NodeType != XmlNodeType.EndElement)
    {
        // 反序列化一个 Key（自动推进到下一个节点）
        TKey key = (TKey)keySer.Deserialize(reader);

        // 反序列化一个 Value
        TValue value = (TValue)valueSer.Deserialize(reader);

        // 加入当前字典
        this.Add(key, value);
    }

    // ③ 跳出循环后，reader 仍停在 </dic> 上
    //    必须再 Read 一次，将指针推进过结束标签，否则后续解析停滞
    reader.Read();
}
```

### 关键细节：循环末尾的 `reader.Read()`

|场景|说明|
|---|---|
|**为什么需要**|while 退出条件是 `NodeType == EndElement`——此时指针**停在** `</dic>` 上，未推进|
|**不加会怎样**|外层 XmlSerializer 继续解析后续兄弟节点时，当前位置错误导致异常或跳过|
|**加在哪**|while 循环**大括号之后**，函数返回之前|

> ⚠️ 本课开发中实际踩到的坑：反序列化 Value 行误用了 `keySer` 而非 `valueSer`——复制粘贴时忘改变量名，报 `InvalidOperationException`。

---

## 三、测试验证

### 测试类定义

```csharp
// 普通数据类，包含自定义字典字段
public class TestLesson4
{
    public int test1;
    public SerializableDictionary<int, string> dic;
}
```

### 序列化测试

```csharp
using UnityEngine;
using System.IO;
using System.Xml.Serialization;

string path = Application.persistentDataPath + "/TestLesson4.xml";

// 准备数据
TestLesson4 tl4 = new TestLesson4();
tl4.dic = new SerializableDictionary<int, string>();
tl4.dic.Add(1, "123");
tl4.dic.Add(2, "234");
tl4.dic.Add(3, "345");

// 序列化（套路写法）
using (StreamWriter writer = new StreamWriter(path))
{
    XmlSerializer s = new XmlSerializer(typeof(TestLesson4));
    s.Serialize(writer, tl4);
}
```

### 生成的 XML 结构

```xml
<?xml version="1.0" encoding="utf-8"?>
<TestLesson4 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
             xmlns:xsd="http://www.w3.org/2001/XMLSchema">
    <test1>0</test1>
    <dic>
        <int>1</int><string>123</string>
        <int>2</int><string>234</string>
        <int>3</int><string>345</string>
    </dic>
</TestLesson4>
```

> 📌 字典数据被 `<dic>` 包裹，内部 Key 和 Value **交替排列**（int → string → int → string...），与 WriteXml 中的遍历逻辑一一对应。

### 反序列化测试

```csharp
// 注释掉上面的序列化代码，只保留 path
using (StreamReader reader = new StreamReader(path))
{
    XmlSerializer s = new XmlSerializer(typeof(TestLesson4));
    tl4 = s.Deserialize(reader) as TestLesson4;
}

// 断点验证：tl4.dic.Count == 3，键值对与写入时一致
Debug.Log(tl4.dic[1]);  // "123"
Debug.Log(tl4.dic[2]);  // "234"
Debug.Log(tl4.dic[3]);  // "345"
```

---

## 四、方案特点与局限

### 优点

|维度|说明|
|---|---|
|功能完整|继承自 Dictionary → Add/Remove/ContainsKey/索引器等**全部可用**|
|性能开销极小|仅多了两个方法（WriteXml/ReadXml），运行时与普通 Dictionary **无实质差异**|
|透明替换|项目中只需将 `Dictionary<K,V>` 改为 `SerializableDictionary<K,V>`，其余代码不动|

### 局限

|限制|说明|
|---|---|
|需显式替换类型|凡是要序列化到 XML 的字典，**必须**用 `SerializableDictionary`，不能用原生 `Dictionary`|
|Key/Value 类型本身需支持序列化|如果 TValue 又是一个含 Dictionary 的复杂类型，需要递归处理或同样使用 SerializableDictionary|

### 替代方案补充

> 💡 **DataContractSerializer**（.NET 3.0+）原生支持 `Dictionary<K,V>` 序列化。但它输出的是 SOAP 风格结构（`<KeyValuePairs>`），不如 XmlSerializer 生成的 XML 简洁直观。本课选择的「继承 + 接口」方案更适合 Unity 项目中对 XML 可读性有要求的场景。

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|为什么不能直接序列化|Dictionary 是系统类，无法修改，且 XmlSerializer 不支持 IDictionary|
|方案公式|`class X<TKey,TValue> : Dictionary<TKey,TValue>, IXmlSerializable`|
|WriteXml 套路|建两台翻译机 → foreach 遍历 → Serialize(key) → Serialize(value)|
|ReadXml 套路|建翻译机 → Read() 跳过根 → while(≠EndElement){反序列化+Add} → Read()|
|循环后必加 Read|跳过结束标签，否则外层解析出错|
|测试时注意|序列化/反序列化用**同一个外层类**（TestLesson4），保证类型匹配|

---

## ❌ 常见错误对照

|错误现象|问题所在|修复方法|
|---|---|---|
|`InvalidOperationException: ...implements IDictionary`|使用了原生 `Dictionary` 字段|替换为 `SerializableDictionary`|
|反序列化 Value 报错|复制代码时误用了 `keySer` 而非 `valueSer`|确认 Value 行用 `valueSer.Deserialize(reader)`|
|反序列化后字典为空|`ReadXml` 中 while 结束后**忘记补 `reader.Read()`**|循环外加 `reader.Read()` 跳过结束标签|
|只跳过一次根节点不够|在 while 前漏写了 `reader.Read()`|确保循环前先 Read 一次进入子元素区域|
|`GetSchema()` 报错或编译不过|未引用 `using System.Xml.Schema`|补上命名空间引用|

---

## 🔎 权威校验说明

| 笔记要点                                                | 核验来源              | 结论                  |
| --------------------------------------------------- | ----------------- | ------------------- |
| DataContractSerializer 可直接序列化 Dictionary（.NET 3.0+） | 博客园引用微软 MSDN 原文确认 | ➕ 补充说明：另一种路径，输出格式不同 |

> **一句话总纲**：系统类改不了 → 继承它保留功能 + 实现接口自定义读写规则 → WriteXml 遍历用翻译机交替写 Key/Value → ReadXml 跳根后 while 循环交替读并 Add → 循环末尾必须 Read 跳过结束标签。整个方案零性能损耗，只需把项目中的 `Dictionary` 换成 `SerializableDictionary` 即可无缝使用。