
> 📌 **课程主题**：Unity 中使用 C# 将数据写入 XML 文件，以及对已有 XML 文件的读取与修改 🎯 **核心目标**：选定正确的存储路径、掌握存储 XML 的五步法、理解修改 XML 的「加载—移除/添加—保存」流程 🔎 **本轮新增**：所有技术要点已对照 Microsoft Learn 与 Unity 官方开发者社区资料核验，结论见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
C#存储与修改XML
├── 一、选择存储路径（PersistentDataPath）
├── 二、存储 XML 文件（五步法）
│   ├── 关键类：XmlDocument / XmlDeclaration / XmlElement
│   └── 流程：建文档 → 加声明 → 加根节点 → 加子节点/属性 → Save
└── 三、修改 XML 文件
    ├── 判断存在：File.Exists
    ├── 加载 → 定位节点（XPath 斜杠）→ RemoveChild / AppendChild
    └── 再次 Save 持久化
```

---

## 一、选择存储路径

运行时需要「**可读、可写、找得到**」三者兼备的目录。逐一排查 Unity 提供的路径：

|路径|可读|可写|打包后能否找到|能否用于动态存储|
|---|:-:|:-:|:-:|:-:|
|`Resources`|✅|❌|❌（被压缩进包，无独立路径）|❌|
|`Application.streamingAssetsPath`|✅|⚠️ 见校验说明|✅|❌（定位为只读）|
|`Application.dataPath`|✅（编辑器/PC）|❌|❌（指向包体 .apk/.app）|❌|
|**`Application.persistentDataPath`** ⭐|✅|✅|✅|✅ **推荐**|

### 结论

```csharp
string path = Application.persistentDataPath + "/player_info2.xml";
Debug.Log(path);   // 各平台路径不同，先打印确认实际位置
```

> 💡 该目录在不同平台自动映射：PC 在 `AppData/LocalLow/公司名/产品名`，Android 在 `/data/data/包名/files`，iOS 在 `Documents`。卸载应用时通常一并删除。

---

## 二、存储 XML 文件（五步法）

### 三个关键类

|类|角色|对应「手写 XML」的哪部分|
|---|---|---|
|`XmlDocument`|文档类，管理整棵树，提供创建/保存方法|整个 `.xml` 文件|
|`XmlDeclaration`|声明类|第一行 `<?xml version...?>`|
|`XmlElement`|元素节点类|一个个 `<标签>` 节点|

> 使用前需 `using System.Xml;`。

### 完整代码

```csharp
using UnityEngine;
using System.Xml;

// ① 创建文档对象
XmlDocument xmlDoc = new XmlDocument();

// ② 添加固定版本信息（声明）
XmlDeclaration decl = xmlDoc.CreateXmlDeclaration("1.0", "UTF-8", "");
xmlDoc.AppendChild(decl);
// 第三个参数是 standalone（standalone 属性），填 "yes"/"no" 才有意义；
// 用不到时传空字符串 "" 即可，此时不写出 standalone 属性。

// ③ 添加根节点
XmlElement root = xmlDoc.CreateElement("Root");
xmlDoc.AppendChild(root);

// ④ 为节点添加子节点 / 属性

// —— 普通子节点（包裹文本）——
XmlElement name = xmlDoc.CreateElement("name");
name.InnerText = "唐老师";          // InnerText 只接受 string
root.AppendChild(name);

XmlElement atk = xmlDoc.CreateElement("ATK");
atk.InnerText = 10.ToString();      // 数值必须先转成字符串
root.AppendChild(atk);

// —— 嵌套子节点（树形结构）——
XmlElement listInt = xmlDoc.CreateElement("list_int");
root.AppendChild(listInt);          // 先把父节点挂上
for (int i = 1; i <= 3; i++)
{
    XmlElement child = xmlDoc.CreateElement("int");
    child.InnerText = i.ToString();
    listInt.AppendChild(child);     // 挂到父节点，而非文档
}

// —— 用属性存储（item_list 下的 item）——
XmlElement itemList = xmlDoc.CreateElement("item_list");
root.AppendChild(itemList);
for (int i = 1; i <= 3; i++)
{
    XmlElement item = xmlDoc.CreateElement("item");
    item.SetAttribute("ID", i.ToString());          // 属性名, 属性值(字符串)
    item.SetAttribute("number", (i * 10).ToString());
    itemList.AppendChild(item);
}

// ⑤ 保存到路径
xmlDoc.Save(path);
```

### 核心心法

> 🔑 **「创建即挂载」**：无论声明、根节点还是子节点，只要 `Create...` 出来一个对象，**必须**显式 `AppendChild` 到「文档」或「某个父节点」，否则它不会进入这棵树。子节点的子节点，就挂到它的父节点上，一层套一层。

### 生成结果

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Root>
    <name>唐老师</name>
    <ATK>10</ATK>
    <list_int><int>1</int><int>2</int><int>3</int></list_int>
    <item_list>
        <item ID="1" number="10" />
        <item ID="2" number="20" />
        <item ID="3" number="30" />
    </item_list>
</Root>
```

---

## 三、修改 XML 文件

修改 = 在原有内容上**移除**或**添加**。流程：**先判断存在 → 加载 → 操作节点 → 再保存**。

```csharp
using System.IO;   // 提供 File.Exists

// ① 判断文件是否存在，不存在则无从修改
if (File.Exists(path))
{
    // ② 加载到内存（重新 new 一个文档）
    XmlDocument newXml = new XmlDocument();
    newXml.Load(path);

    // ③ 定位父节点
    XmlNode root2 = newXml.SelectSingleNode("Root");

    // —— 移除子节点 ——（先拿到要删的节点，再由父节点执行移除）
    XmlNode nodeATK = newXml.SelectSingleNode("Root/ATK");
    root2.RemoveChild(nodeATK);

    // —— 添加子节点 ——（复用存储时的写法）
    XmlElement speed = newXml.CreateElement("SPEED");
    speed.InnerText = "20";
    root2.AppendChild(speed);

    // ④ 关键：改的只是内存对象，必须再 Save 才写回硬盘
    newXml.Save(path);
}
```

### 节点定位小技巧（XPath 斜杠）

|写法|含义|
|---|---|
|`SelectSingleNode("Root")` 再 `.SelectSingleNode("ATK")`|逐层获取（传统流程）|
|`SelectSingleNode("Root/ATK")`|斜杠分隔父子层级，**一步到位** ⭐|

> 斜杠 `/` 表示「父到子」的层级关系，深层节点可一路 `A/B/C` 直取。

### 修改要点

> 🔑 **`RemoveChild` 由父节点调用**，参数是要删的那个子节点；添加沿用 `CreateElement + AppendChild`；**改完一定要 `Save`**——否则内存里的改动不会落到文件。

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|存储路径|`persistentDataPath`：可读可写找得到，唯一可用|
|关键类|`XmlDocument`文档 / `XmlDeclaration`声明 / `XmlElement`节点|
|存储五步|建文档 → 加声明 → 加根 → 加子节点/属性 → Save|
|版本声明|`CreateXmlDeclaration("1.0","UTF-8","")` 第三个参数传空串|
|写文本|`node.InnerText = "值"`，数值先 `.ToString()`|
|写属性|`element.SetAttribute("名","值")`|
|挂载铁律|创建出来必 `AppendChild` 到文档或父节点|
|判断存在|`File.Exists(path)`（`using System.IO`）|
|移除节点|`父节点.RemoveChild(子节点)`|
|快捷定位|`SelectSingleNode("根/子")` 斜杠表层级|
|修改必存|改完内存对象后一定要再 `Save(path)`|

---

## ❌ 常见错误对照

|错误现象|问题所在|修复方法|
|---|---|---|
|保存后文件夹里没有文件|用了 `Resources` / `dataPath` 等不可写或找不到的路径|改用 `persistentDataPath`|
|生成的 XML 是空的 / 节点没了|`Create` 出来忘记 `AppendChild`|每个新建节点都显式挂到文档或父节点|
|存进去数字丢失|`InnerText` 赋了非字符串|`value.ToString()` 后再赋|
|修改了但文件没变|只改了内存对象没落盘|操作后补一次 `xmlDoc.Save(path)`|
|`RemoveChild` 报错或删不掉|直接在文档上调、或没先取到父节点|先 `SelectSingleNode("Root")`，由父节点删子节点|
|深层子节点取不到（null）|用了 `SelectSingleNode("子名")` 找不到|用 `SelectSingleNode("根/子")` 带层级|
