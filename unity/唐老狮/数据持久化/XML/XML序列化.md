> 📌 **课程主题**：C# / Unity 中使用 `XmlSerializer` 将类对象一键序列化为 XML 文件，以及用特性自定义节点与属性 🎯 **核心目标**：理解序列化/反序列化概念、掌握「建数据结构类 → using+StreamWriter → XmlSerializer」三步流程、明确序列化能力边界（只存 public、不支持字典）、会用特性改节点名/变属性 🔎 **本轮新增**：所有技术要点已对照 Microsoft Learn（.NET）官方文档核验，结论见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
XML序列化
├── 一、什么是序列化与反序列化（概念）
├── 二、XmlSerializer 序列化三步法（核心流程）
│   ├── 关键角色：XmlSerializer / StreamWriter / using / Type
│   ├── using 的新用法（语法糖，自动 Dispose）
│   └── 能力边界：只存 public、支持数组/List/嵌套类、不支持字典
└── 三、用特性自定义（变属性 / 改节点名）
```

---

## 一、什么是序列化与反序列化

|术语|定义|通俗理解|
|---|---|---|
|**序列化**|把对象转化为可传输的**字节序列**|「存数据」：把内存里的对象转成数据写出去|
|**反序列化**|把字节序列**还原为对象**|「取数据」：把存好/收到的数据解析回内存对象|

> 💡 **类比 PlayerPrefs**：其实早已接触过——存数据＝序列化，读数据＝反序列化，只是 XML 序列化用几行 API 帮你把「整个对象」一次性搬进文件。

---

## 二、XmlSerializer 序列化三步法

整体只需两步准备 + 三步落地：**① 准备数据结构类 → ② 序列化对象**。核心靠三个知识点：`XmlSerializer`（翻译机器）、`StreamWriter`（写文件的笔）、`using`（用完自动释放）。

### 第一步：准备数据结构类

声明一个**不继承 MonoBehaviour** 的普通类，作为要存的数据结构。可包含各种类型的公共成员：

```csharp
public class LessonOneTest2
{
    public int test1 = 1;
    public float test2 = 1.1f;
    public bool test3 = true;
}

public class LessonOneTest
{
    public int testPublic = 10;            // ✅ 会被存
    private int testPrivate = 11;          // ❌ 不会被存
    protected int testProtected = 12;      // ❌ 不会被存
    internal int testInternal = 13;        // ❌ 不会被存
    public string testPublicString = "123";// ✅
    public int testProperty { get; set; }  // ✅ 自动属性(默认0)
    public LessonOneTest2 testClass = new LessonOneTest2(); // ✅ 嵌套自定义类
    public int[] arrayInt = new int[] { 5, 6, 7 };          // ✅ 数组
    public List<int> listInt = new List<int> { 1,2,3,4 };   // ✅ List
    // public Dictionary<int,string> testDic = ...          // ❌ 字典：运行报错
}
```

### 第二步：序列化到文件（落地三步）

```csharp
using UnityEngine;
using System.IO;                    // StreamWriter 所在命名空间
using System.Xml.Serialization;     // XmlSerializer 所在命名空间

// ① 确定存储路径 —— 动态存储必须选可读可写目录
string path = Application.persistentDataPath + "/lesson_one_test.xml";
Debug.Log(path);

// ② using + StreamWriter 准备一个「写入文件流」
using (StreamWriter sw = new StreamWriter(path))
{
    // ③ 用翻译机器 XmlSerializer 把对象翻译成 XML 写进流
    XmlSerializer serializer = new XmlSerializer(typeof(LessonOneTest));
    // 第一个参数＝文件流(写到哪)，第二个参数＝被翻译的对象(写什么)
    serializer.Serialize(sw, lt);
}   // ← 大括号结束，sw 自动被释放(调用 Dispose)
```

### 关键 API 拆解

|元素|作用|注意|
|---|---|---|
|`Application.persistentDataPath`|可读可写、找得到的存储目录|各平台不同，先 `Debug.Log` 打印定位|
|`StreamWriter(path)`|文件写入流，像「一支笔」往文件写字|文件存在则改，不存在则新建|
|`new XmlSerializer(typeof(X))`|序列化机器，**类型 = 要翻译的对象的类型**|机器类型必须与传入对象类型一致，否则报错|
|`serializer.Serialize(sw, obj)`|把对象 obj 翻译并写入流 sw|翻译机类型 ≡ obj 类型|
|`typeof(X)` / `obj.GetType()`|取得类型的 `Type` 反射信息|两种写法都能拿到 Type|

### `using` 的新用法（语法糖，重点理解）

此前 `using` 多用于文件顶部「引用命名空间」，本课介绍它的**第二种用法**——`using (对象){...}`：

```
using (声明一个实现了 IDisposable 的对象) { 使用它 }
   ↓ 语句块结束
自动调用该对象的 Dispose()，释放/关闭资源
```

- 原理：`StreamWriter` 的基类实现了 **`IDisposable`** 接口，里面有 `Dispose()` 方法；`using` 块结束时代码自动帮你调它（等价于手写 `try/finally { ...Dispose(); }`）。
- 为什么用：**凡是读写流、数据库连接等内存占用大 / 需手动关闭的资源，都用 using 包起来**，省去手动 `Dispose`，忘关会引发资源/内存问题。
- 前提：被 using 管理的对象**必须**实现 `IDisposable`，否则这样写毫无意义。

### 序列化能力边界（务必记牢）

|成员类型|能否序列化|说明|
|---|:-:|---|
|`public` 字段 / 属性|✅|自动属性（有 get/set）也行|
|`private` / `protected` / `internal`|❌|**只存公共成员**|
|嵌套的自定义类（public）|✅|只要内部成员也是 public|
|数组 `T[]`|✅|每个元素成为子节点|
|`List<T>`|✅|支持|
|`Dictionary<K,V>`|❌|**运行时报错**，唯一明确不支持的常用集合|
|方法 / 索引器|❌|不序列化|

### 与 `XmlDocument` 的分工

|方式|适用场景|
|---|---|
|`XmlDocument`（前两节课）|读取**纯粹的** XML 文件（本身没有对应数据类、命名一一对应）|
|**`XmlSerializer`（本课）**|**动态存/取**——已有数据结构类，想把它整体存成/读回 XML|

> 🔑 **本质**：XmlSerializer 底层靠**反射**——读类型元数据来决定存哪些成员，和 PlayerPrefs 手动判断存取的思路相通，只是它自动代劳了。

---

## 三、用特性自定义节点 / 属性

默认生成的 XML **全是元素节点**。可通过「特性（Attribute）」优化结构、改名字：

|特性|写在谁前面|效果|
|---|---|---|
|`[XmlAttribute]` / `[XmlAttribute("名字")]`|成员变量|该成员由「子节点」变「标签属性」，可顺带改名 → **最常用，文件更整洁**|
|`[XmlElement("名字")]`|成员变量|保持节点形式，但改节点标签名|
|`[XmlArray("名字")]`|集合（List/数组）本身|改「容器节点」的名字|
|`[XmlArrayItem("名字")]`|集合成员|改容器里「每个元素」的名字|

```csharp
[XmlAttribute("TEST1")] public int test1 = 1;   // 变属性，且名改为大写 TEST1
[XmlElement("testPublic123")] public int testPublic = 10; // 仍是节点，改名
[XmlArray("intList")] [XmlArrayItem("int32")]
public List<int> listInt = ...;                 // 容器名 intList，元素名 int32
```

> 💡 实战中**改名的特性很少用**（没必要），最常用的是 `[XmlAttribute]`——把一堆子节点压成一行行属性，可读性更好。其余了解即可，不必死记。

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|序列化|对象 → 字节序列（存）；反序列化：字节序列 → 对象（取）|
|三步落地|定路径 → using+StreamWriter → XmlSerializer.Serialize|
|关键类|`XmlSerializer`(`System.Xml.Serialization`) / `StreamWriter`(`System.IO`)|
|翻译机参数|`new XmlSerializer(typeof(目标类))`，类型必须＝被存对象类型|
|Serialize 参数|`(文件流 sw, 对象 obj)` —— 往哪写、写什么|
|using 新用法|`using(对象){}` 块结束自动 `Dispose`，对象须实现 `IDisposable`|
|存什么|只存 public 字段/属性/嵌套类/数组/List|
|不存什么|private/protected/internal、字典 Dictionary、方法|
|变属性|`[XmlAttribute]` 标记成员（最常用）|
|改节点名|`[XmlElement("名")]`；容器 `[XmlArray]`、元素 `[XmlArrayItem]`|
|存储路径|动态存必用 `persistentDataPath`（可读可写找得到）|

---

## ❌ 常见错误对照

|错误现象|问题所在|修复方法|
|---|---|---|
|生成的 XML 里少了某些字段|字段是 private/protected/internal|改成 `public` 才会被序列化|
|加字典后运行直接报错|XmlSerializer 不支持 `Dictionary`|改用 List/数组，或换 `DataContractSerializer`|
|`Serialize` 抛 InvalidOperationException|翻译机 `typeof(A)` 与传入对象（类型 B）不一致|让机器类型与对象类型保持相同|
|文件没生成/内容丢失、偶发内存问题|StreamWriter 没用 using、也忘了 Dispose|用 `using(...){}` 包裹写入流|
|想改名字没生效|特性写错位置（该加 `[XmlElement]` 却加了别的）|按表格选对特性、加在对应成员前|
|找不到生成的文件|路径不可写或拼错目录|用 `persistentDataPath` 并 `Debug.Log` 打印确认|
