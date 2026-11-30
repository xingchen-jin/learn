
> 📌 **课程主题**：C# 中 `IXmlSerializable` 接口的原理与自定义序列化/反序列化规则的三种实践方式 🎯 **核心目标**：理解接口作用（解决特殊类型无法序列化的问题）、掌握 `WriteXml` / `ReadXml` 中「写属性、写节点、写包裹节点」三种配对写法、理解 XmlReader 流式「一坨一坨」读取机制 🔎 **权威验证**：所有技术要点已对照 Microsoft Learn（.NET API 文档）及社区资料核验，详见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
IXmlSerializable接口
├── 一、接口概述（为什么需要）
├── 二、接口三大方法（GetSchema / WriteXml / ReadXml）
├── 三、三种自定义方式
│   ├── 方式一：属性形式（WriteAttributeString ↔ reader["key"]）
│   ├── 方式二：节点形式（WriteElementString ↔ reader.Read() 逐块推进）
│   └── 方式三：包裹节点形式（WriteStartElement + 嵌套 XmlSerializer）
├── 四、XmlReader 流式读取机制（核心难点）
└── 五、重要细节：null 引用类型不序列化
```

---

## 一、接口概述——为什么需要

|背景问题|解决方案|
|---|---|
|`Dictionary<K,V>` 等特殊类型 **不支持** XmlSerializer 默认的序列化/反序列化|实现 `IXmlSerializable` 接口，**自定义序列化规则**|

> 💡 **本质**：`IXmlSerializable` 是 `System.Xml.Serialization` 命名空间提供的**可拓展机制**——让任何原本不能被序列化的类，通过手动定义读写逻辑，获得序列化能力。

**核心用途**（后续应用）：下一节课将基于此接口实现 `Dictionary` 的序列化。

---

## 二、接口三大方法

继承接口后，编译器强制要求实现以下三个方法：

|方法|调用时机|写法要求|
|---|---|---|
|`GetSchema()`|极少用到|**固定返回 `null`**（Microsoft 官方原文："This method is reserved and should not be used"）|
|`WriteXml(XmlWriter writer)`|**序列化时自动调用**|在此方法中自定义「对象 → XML」的写入规则|
|`ReadXml(XmlReader reader)`|**反序列化时自动调用**|在此方法中自定义「XML → 对象」的读取规则|

### 最小骨架代码

```csharp
using System.Xml.Schema;
using System.Xml;
using System.Xml.Serialization;

public class TestLesson3 : IXmlSerializable
{
    public int test1;
    public string test2;

    public XmlSchema GetSchema() => null;  // 固定返回 null

    public void WriteXml(XmlWriter writer)
    {
        // 自定义序列化规则 ← 在这里写
    }

    public void ReadXml(XmlReader reader)
    {
        // 自定义反序列化规则 ← 在这里写
    }
}
```

### 验证接口生效

继承接口但 `WriteXml` 不写任何代码 → 运行后 XML 文件只有根节点（内容为空）：

```xml
<?xml version="1.0" encoding="utf-8"?>
<TestLesson3 />   ← 空！证明序列化已转向调用自定义方法
```

> 🔑 **关键心法**：一旦实现接口，XmlSerializer **完全放弃**默认的字段遍历逻辑，**只调用你写的 `WriteXml` / `ReadXml`**。写和读的规则必须严格配对。

---

## 三、三种自定义方式

### 方式一：属性形式（Attribute）

**序列化（写属性）：**

```csharp
public void WriteXml(XmlWriter writer)
{
    // 参数1: 属性名  参数2: 属性值(必须是 string)
    writer.WriteAttributeString("test1", this.test1.ToString());
    writer.WriteAttributeString("test2", this.test2);
}
```

**反序列化（读属性）：**

```csharp
public void ReadXml(XmlReader reader)
{
    // reader 默认指向根节点，用中括号访问属性
    this.test1 = int.Parse(reader["test1"]);
    this.test2 = reader["test2"];
}
```

**生成结果：**

```xml
<TestLesson3 test1="0" test2="123" />
```

> ✅ **特点**：代码简洁，读写简单。但数据全挤在一个标签上，结构扁平。

---

### 方式二：元素节点形式（Element）

**序列化（写节点）：**

```csharp
public void WriteXml(XmlWriter writer)
{
    // 参数1: 节点名  参数2: 节点文本值(必须是 string)
    writer.WriteElementString("test1", this.test1.ToString());
    writer.WriteElementString("test2", this.test2);
}
```

**反序列化（读节点）—— 核心难点：XmlReader 是流式「一坨一坨」读取：**

#### 写法 A：手动逐次 Read（硬编码顺序）

```csharp
public void ReadXml(XmlReader reader)
{
    // 此时 reader 默认在根节点 <TestLesson3>
    reader.Read();                              // → 移动到 <test1> (Element)
    reader.Read();                              // → 移动到 test1 内的文本 (Text)
    this.test1 = int.Parse(reader.Value);       // ← 取当前块的值
    reader.Read();                              // → 移动到 </test1> (EndElement)
    reader.Read();                              // → 移动到 <test2> (Element)
    reader.Read();                              // → 移动到 test2 内的文本 (Text)
    this.test2 = reader.Value;                  // ← 取当前块的值
    // reader.Read();                           // → </test2> (可选，后续无数据时自动结束)
}
```

#### 写法 B：while 循环 + NodeType 判断（推荐 ⭐，更稳健）

```csharp
public void ReadXml(XmlReader reader)
{
    while (reader.Read())   // Read() 返回 bool：有下一块→true，到头→false
    {
        if (reader.NodeType == XmlNodeType.Element)  // 读到开始标签时判断
        {
            switch (reader.Name)
            {
                case "test1":
                    reader.Read();  // 前进到 Text 节点
                    this.test1 = int.Parse(reader.Value);
                    break;
                case "test2":
                    reader.Read();  // 前进到 Text 节点
                    this.test2 = reader.Value;
                    break;
            }
        }
    }
}
```

**生成结果：**

```xml
<?xml version="1.0" encoding="utf-8"?>
<TestLesson3>
    <test1>0</test1>
    <test2>123</test2>
</TestLesson3>
```

> ⚠️ **写节点必须配对读节点**——若只写了 `WriteElementString` 却仍用 `reader["key"]`（读属性方式），数据必然为空。

---

### 方式三：包裹节点形式（Nested + 嵌套 XmlSerializer）

适用场景：在自定义节点内部，**再让系统自带的序列化器处理子内容**，保持层级结构。

**序列化（写包裹节点）：**

```csharp
public void WriteXml(XmlWriter writer)
{
    // 在 <test1> 包裹内，用 int 类型翻译机器自动序列化
    XmlSerializer sInt = new XmlSerializer(typeof(int));
    writer.WriteStartElement("test1");       // 写 <test1>
    sInt.Serialize(writer, this.test1);      // 内部自动写入 <int>0</int>
    writer.WriteEndElement();                // 写 </test1>

    // 在 <test2> 包裹内，用 string 类型翻译机器
    XmlSerializer sStr = new XmlSerializer(typeof(string));
    writer.WriteStartElement("test2");       // 写 <test2>
    sStr.Serialize(writer, this.test2);      // 内部自动写入 <string>123</string>
    writer.WriteEndElement();                // 写 </test2>
}
```

**反序列化（读包裹节点）：**

```csharp
public void ReadXml(XmlReader reader)
{
    XmlSerializer sInt = new XmlSerializer(typeof(int));
    XmlSerializer sStr = new XmlSerializer(typeof(string));

    reader.Read();  // 跳过根节点

    reader.ReadStartElement("test1");            // 定位并跳过 <test1>
    this.test1 = (int)sInt.Deserialize(reader);  // 内部反序列化
    reader.ReadEndElement();                     // 跳过 </test1>

    reader.ReadStartElement("test2");            // 定位并跳过 <test2>
    this.test2 = sStr.Deserialize(reader).ToString(); // 内部反序列化
    reader.ReadEndElement();                     // 跳过 </test2>
}
```

**生成结果：**

```xml
<?xml version="1.0" encoding="utf-8"?>
<TestLesson3>
    <test1>
        <int>0</int>
    </test1>
    <test2>
        <string>123</string>
    </test2>
</TestLesson3>
```

> 🔑 **配对铁律**：有 `WriteStartElement` 就必须有对应的 `WriteEndElement`；有 `ReadStartElement` 就必须有 `ReadEndElement`——**成对出现，不可遗漏**。

---

## 四、XmlReader 流式读取机制（核心难点图解）

`XmlReader` 不像 `XmlDocument` 可以随机访问——它是 **Forward-only（只向前）** 的流式读取器，每次调用 `Read()` 就前进到下一个「节点块」：

```
XML 文本：<TestLesson3><test1>0</test1><test2>123</test2></TestLesson3>

reader 位置推进示意（每调一次 Read() 移一格）：

位置1: NodeType=Element,     Name="TestLesson3"   ← 进入方法时的默认位置（根节点）
位置2: NodeType=Element,     Name="test1"         ← Read() 第1次
位置3: NodeType=Text,        Value="0"            ← Read() 第2次（取内容在这里）
位置4: NodeType=EndElement,  Name="test1"         ← Read() 第3次
位置5: NodeType=Element,     Name="test2"         ← Read() 第4次
位置6: NodeType=Text,        Value="123"          ← Read() 第5次（取内容在这里）
位置7: NodeType=EndElement,  Name="test2"         ← Read() 第6次
位置8: NodeType=EndElement,  Name="TestLesson3"   ← Read() 第7次
返回false: 到达流末尾，while循环退出
```

> 💡 **比喻**：XmlReader 像走传送带——每按一次按钮（`Read()`），你往前走一站。每站有一块"牌子"（`NodeType`）标明"你当前站在哪"。你要在 `Text` 站才能取到值。

---

## 五、重要细节：null 引用类型不序列化

|现象|原因|
|---|---|
|`string test2 = null`（未初始化） → XML 中看不到 `<test2>` 标签|XmlSerializer 认为空引用 = 无数据，直接跳过|
|`test2 = "123"` → XML 中出现 `<test2>123</test2>`|有值才存|

### 强制输出 null 字段的方案

```csharp
[XmlElement(IsNullable = true)]
public string test2;
```

> ⚠️ 这是 XmlSerializer 的**已知设计行为**——"不浪费空间存无意义的数据"。实际项目中如需保留 null 字段，加 `IsNullable=true` 特性即可。

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|接口作用|让特殊类支持序列化——自定义读写规则|
|三大方法|`GetSchema` 返 null / `WriteXml` 写 / `ReadXml` 读|
|方式一（属性）|`WriteAttributeString` ↔ `reader["key"]`|
|方式二（节点）|`WriteElementString` ↔ `reader.Read()` 逐块取 `reader.Value`|
|方式三（包裹）|`WriteStartElement` + 嵌套 `XmlSerializer.Serialize` ↔ `ReadStartElement` + `Deserialize`|
|流式读取|XmlReader 每次 `Read()` 前进一块，用 `NodeType` 判断当前站|
|配对铁律|写和读规则必须严格对应|
|null 处理|引用类型为空不存 → 加 `[XmlElement(IsNullable=true)]` 强制存|

---

## ❌ 常见错误对照

|错误现象|问题所在|修复方法|
|---|---|---|
|实现接口后 XML 变成空根节点|`WriteXml` 方法体为空，没写任何内容|在 `WriteXml` 中添加写入逻辑|
|反序列化字段全是默认值(0/null)|只写了 `WriteXml` 但 `ReadXml` 为空|必须同时实现 `ReadXml`，逻辑配对|
|读属性用 `reader.Value` 得到空|写的是属性(`WriteAttributeString`)，读却按节点逻辑(`Read()`)|读属性用 `reader["key"]`，不需额外 `Read()`|
|读节点只调一次 `Read()` 取不到值|一次 Read 只到 Element 标签，不到 Text 内容|需再 Read 一次到 Text 节点再取 Value|
|`WriteEndElement` 遗漏导致 XML 结构错误|`WriteStartElement` 没有配对的 End|每个 Start 必须配对一个 End|
|包裹节点反序列化报 XmlException|读写顺序不一致（先 int 后 string vs 先 string 后 int）|Read 的顺序必须严格对应 Write 的顺序|
|编译报 "does not implement interface member"|三个方法没全部实现|补全 `GetSchema`、`WriteXml`、`ReadXml`|
