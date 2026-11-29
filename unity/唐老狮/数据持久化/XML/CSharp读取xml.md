
> 📌 **课程主题**：C# 中 XmlDocument 类读取 XML 文件的完整流程与 API 使用 🎯 **核心目标**：掌握 XML 文件的加载方式、节点/属性信息的提取方法、同名节点的遍历策略

---

## 🗺️ 知识全景图

```
C#读取XML文件
├── 一、C# 读取 XML 的方式概览
├── 二、XmlDocument 基础（引用与实例化）
├── 三、加载 XML 文件的两种方式
├── 四、读取元素信息（InnerText）
├── 五、读取属性信息（Attributes）
└── 六、同名节点遍历（XmlNodeList）
```

---

## 一、C# 读取 XML 的方式概览

|方式|特点|适用场景|
|---|---|---|
|**XmlDocument** ⭐|将数据加载到内存，方便读取和存储|通用场景，最容易理解|
|XmlTextReader|以流的形式加载，内存占用更少|超大文件，且只需单向只读|
|Linq|查询式操作|后续专门讲解|

> 💡 本课重点：**XmlDocument** —— 最常用、最直观的方式。

---

## 二、XmlDocument 基础

### 必要引用

```csharp
using System.Xml;  // 必须引用的命名空间
```

### 实例化

```csharp
XmlDocument xml = new XmlDocument();
```

> `XmlDocument` 是 `System.Xml` 命名空间中的公共类，内部以**树形结构**存储 XML 文件的全部信息。

---

## 三、加载 XML 文件的两种方式

### 方式一：LoadXml（基于字符串加载）

**适用场景**：加载 `Resources` 文件夹下的 XML 文件

> ⚠️ `Resources` 文件夹打包后会被压缩，**无法获取路径**，只能用字符串方式加载。

```csharp
// ① 加载文本资源
TextAsset asset = Resources.Load<TextAsset>("TestXml");

// ② 将字符串内容翻译为 XML 对象
xml.LoadXml(asset.text);
```

### 方式二：Load（基于路径加载）

**适用场景**：加载 `StreamingAssets` 或其他可读可写文件夹中的 XML 文件

> `StreamingAssets` 在所有平台下保持**只读且不压缩**，可直接通过路径访问。

```csharp
// 拼接完整路径（注意必须写后缀名 .xml）
string path = Application.streamingAssetsPath + "/TestXml.xml";

// 通过路径加载
xml.Load(path);
```

### 两种方式对比

|对比维度|LoadXml|Load|
|---|---|---|
|参数类型|字符串（XML 内容）|文件路径|
|典型目录|`Resources`|`StreamingAssets` / 可读可写目录|
|前置操作|需先通过 `Resources.Load` 获取文本|直接拼接路径即可|

---

## 四、读取元素信息

### 核心类：XmlNode（单个节点）

加载完成后，`XmlDocument` 内部存储了 XML 的树形结构。通过**父节点找子节点**的方式逐层获取信息。

### 获取流程（三步套路）

```
第一步：获取根节点 → 第二步：获取子节点 → 第三步：读取 InnerText
```

### 代码示例

假设 XML 结构如下：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Root>
    <name>唐老狮</name>
    <age>18</age>
    <Item id="1" num="10" />
    <Friend>
        <name>小明</name>
        <age>8</age>
    </Friend>
    <Friend>
        <name>小红</name>
        <age>10</age>
    </Friend>
</Root>
```

**读取元素内容的完整代码：**

```csharp
// ① 获取根节点
XmlNode root = xml.SelectSingleNode("Root");

// ② 通过父节点获取子节点
XmlNode nodeName = root.SelectSingleNode("name");
XmlNode nodeAge = root.SelectSingleNode("age");

// ③ 读取节点内的文本内容
print(nodeName.InnerText);  // 输出：唐老狮
print(nodeAge.InnerText);   // 输出：18
```

### 树形结构理解

```
xml (XmlDocument)
 └── Root              ← 根节点
     ├── name          ← "唐老狮"
     ├── age           ← "18"
     ├── Item          ← 属性节点
     ├── Friend        ← 同名子节点 1
     │   ├── name      ← "小明"
     │   └── age       ← "8"
     └── Friend        ← 同名子节点 2
         ├── name      ← "小红"
         └── age       ← "10"
```

> 🎯 **核心理解**：XML 是树形结构 → 必须通过「父节点 → SelectSingleNode → 子节点」的方式逐层向下查找。

---

## 五、读取属性信息

### 原则

> 🔑 **先获取节点，再获取属性** —— 属性依附于节点存在。

### 方式一：索引器读取（推荐 ⭐）

```csharp
// 先获取 Item 节点
XmlNode nodeItem = root.SelectSingleNode("Item");

// 通过 Attributes["属性名"].Value 获取属性值
print(nodeItem.Attributes["id"].Value);    // 输出：1
print(nodeItem.Attributes["num"].Value);   // 输出：10
```

### 方式二：GetNamedItem 读取（了解即可）

```csharp
// 效果相同，但写法更繁琐
print(nodeItem.Attributes.GetNamedItem("id").Value);    // 输出：1
print(nodeItem.Attributes.GetNamedItem("num").Value);   // 输出：10
```

### 两种方式对比

|方式|语法|返回值|
|---|---|---|
|索引器|`node.Attributes["key"].Value`|直接获取属性值|
|GetNamedItem|`node.Attributes.GetNamedItem("key").Value`|先返回 XmlAttribute 对象，再取 Value|

> 掌握第一种即可满足日常使用。

---

## 六、同名节点遍历

### 问题

当一个父节点下有**多个同名子节点**（如多个 `<Friend>`），`SelectSingleNode` 只会返回第一个。

### 解决：使用 SelectNodes + XmlNodeList

```csharp
// 获取所有名为 "Friend" 的节点集合
XmlNodeList friendList = root.SelectNodes("Friend");
```

### 核心类：XmlNodeList（节点列表）

|成员|说明|
|---|---|
|`.Count`|获取节点总数|
|`[i]`|索引器，按顺序访问第 i 个节点（返回 XmlNode）|

### 遍历方式一：foreach 迭代器（推荐）

```csharp
foreach (XmlNode item in friendList)
{
    // item 当前代表一个 Friend 节点（即父节点）
    print(item.SelectSingleNode("name").InnerText);  // 小明 / 小红
    print(item.SelectSingleNode("age").InnerText);   // 8 / 10
}
```

### 遍历方式二：for 索引循环

```csharp
for (int i = 0; i < friendList.Count; i++)
{
    // 通过索引器取节点，后续操作与 foreach 相同
    print(friendList[i].SelectSingleNode("name").InnerText);
    print(friendList[i].SelectSingleNode("age").InnerText);
}
```

### 遍历逻辑图示

```
friendList (XmlNodeList)
├── [0] → Friend 节点 1 ──→ name="小明", age="8"
└── [1] → Friend 节点 2 ──→ name="小红", age="10"
```

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|引用命名空间|`using System.Xml;`|
|实例化|`XmlDocument xml = new XmlDocument();`|
|字符串加载|`xml.LoadXml(字符串内容)` — 配合 Resources|
|路径加载|`xml.Load(文件路径)` — 配合 StreamingAssets|
|找单个子节点|`父节点.SelectSingleNode("节点名")`|
|找多个同名节点|`父节点.SelectNodes("节点名")` → XmlNodeList|
|读元素文本|`节点.InnerText`|
|读属性值|`节点.Attributes["属性名"].Value`|
|遍历节点列表|`foreach` 或 `for (i < list.Count)`|

---

## 🔑 核心套路总结

```
加载文件 → 获取根节点 → 逐层找子节点 → 读取内容
```

|步骤|API|作用|
|:-:|---|---|
|1|`new XmlDocument()`|创建文档对象|
|2|`.LoadXml()` 或 `.Load()`|加载 XML 数据|
|3|`.SelectSingleNode("Root")`|获取根节点|
|4|`.SelectSingleNode("子节点名")`|逐层向下查找|
|5|`.InnerText`|提取元素文本内容|
|6|`.Attributes["key"].Value`|提取属性值|
|7|`.SelectNodes("名称")` + 遍历|处理同名多节点|

---

## ❌ 常见错误对照

| 错误现象                       | 问题所在                                    | 修复方法                          |
| -------------------------- | --------------------------------------- | ----------------------------- |
| 运行时 NullReferenceException | 节点名与 XML 文件中不一致（大小写敏感）                  | 检查 `SelectSingleNode` 中的字符串拼写 |
| 加载失败                       | XML 文件格式有误（缺闭合标签、声明缺失等）                 | 用在线验证器排查格式                    |
| `StreamingAssets` 加载失败     | 路径未拼接文件后缀 `.xml`                        | 确保路径包含完整文件名与扩展名               |
| 只拿到第一个 Friend              | 使用了 `SelectSingleNode` 而非 `SelectNodes` | 同名多节点必须用 `SelectNodes`        |
| Resources 加载返回 null        | 文件名多写了 `.xml` 后缀                        | `Resources.Load` 不写扩展名        |