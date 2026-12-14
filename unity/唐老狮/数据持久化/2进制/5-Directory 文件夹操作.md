> 📌 **课程主题**：Unity 二进制数据持久化系列第 6 课——C# `System.IO` 命名空间下 `Directory` 静态类的文件夹增删查改与移动，以及 `DirectoryInfo` / `FileInfo` 两个信息类的用法 🎯 **核心目标**：掌握 `Directory` 的 6 个核心 API（Exists / CreateDirectory / Delete / GetDirectories / GetFiles / Move），理解 `CreateDirectory`「已存在不报错」、`Delete` 的 `recursive` 安全开关、`Move`「目标不能已存在」三大行为特性，了解 `DirectoryInfo` / `FileInfo` 如何获取文件夹/文件的详细信息并直接打开文件流 🔎 **权威验证**：所有 API 签名与行为已对照 Microsoft Learn（Directory / DirectoryInfo / FileInfo 文档）及多方实践核验，详见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
Directory 文件夹操作
├── 一、文件夹操作是什么（代码版增删查改）
├── 二、Directory 静态类（核心，6 个 API）
│   ├── 查存在：Directory.Exists
│   ├── 创建：Directory.CreateDirectory（返回 DirectoryInfo）
│   ├── 删除：Directory.Delete(path, recursive)
│   ├── 查找：GetDirectories / GetFiles
│   └── 移动：Directory.Move
└── 三、DirectoryInfo 与 FileInfo（了解为主）
    ├── DirectoryInfo：目录信息类（FullName/Name/Parent/GetFiles…）
    └── FileInfo：文件信息类（Name/Length/Extension/Open…）
```

---

## 一、文件夹操作是指什么

|项目|说明|
|---|---|
|手动操作|在系统文件管理器里右键「新建文件夹 / 删除文件夹」|
|本课目标|**用代码**完成同样的事——对文件夹的增、删、查、改|
|与文件操作关系|逻辑与上一课 `File` 类**完全对应**，只是操作对象从「文件」换成「文件夹」|

> 💡 前几课 `File` / `FileStream` 操作的是**文件**，本课 `Directory` 操作的是**文件夹（目录）**，二者同属 `System.IO`，方法名高度相似，可对照记忆。

---

## 二、Directory 静态类

|项目|内容|
|---|---|
|类名|`Directory`|
|命名空间|`using System.IO;`|
|性质|**静态类**，直接 `Directory.方法名()` 调用|

### 2.1 查存在——Directory.Exists

```csharp
if (Directory.Exists(Application.dataPath + "/数据持久化4"))
    print("存在文件夹");
else
    print("文件夹不存在");
```

|参数|返回|说明|
|---|:-:|---|
|`string path`（文件夹路径）|`bool`|存在→`true`，否则→`false`|

> 🔑 **方法名与 `File.Exists` 一模一样**，只是一个判文件、一个判文件夹。

### 2.2 创建——Directory.CreateDirectory

```csharp
DirectoryInfo dir = Directory.CreateDirectory(Application.dataPath + "/数据持久化4");
```

|项目|行为|
|---|---|
|参数|`string path`|
|返回值|**`DirectoryInfo`**（文件夹信息对象，见第三节）|
|文件夹**不存在**|真正创建出该文件夹|
|文件夹**已存在**|**不报错、不重复创建**，直接把已有文件夹的信息以 `DirectoryInfo` 形式返回|

> ⭐ **对照上节课的重要差异**：`File.WriteAllText` 系列遇到**不存在的文件夹会报错**（`DirectoryNotFoundException`），而 `Directory.CreateDirectory` 遇到已存在的文件夹**不报错**。因此「创建路径 + 再写文件」是稳妥套路。 💡 还能**自动创建多级目录**：路径中所有缺失的上级文件夹会一并建出。

### 2.3 删除——Directory.Delete

```csharp
Directory.Delete(Application.dataPath + "/数据持久化4");           // 不传第二参 → 默认 false
Directory.Delete(Application.dataPath + "/数据持久化4", true);   // true → 强制连内容一起删
```

|参数|含义|行为|
|---|---|---|
|path|文件夹路径|—|
|**recursive**|是否删除**非空**目录|`false`（默认）：**仅当文件夹为空**才删；非空 → **报 IOException**  <br>`true`：连同所有子文件、子目录**整个删除**|

> ⚠️ **安全建议（老师强调）**：为防误删，**一般不传第二参数**（保持默认 `false`）更安全——只有确认文件夹是空的才会被删。

### 2.4 查找——GetDirectories / GetFiles

```csharp
// 得到某路径下所有「子文件夹」的名字
string[] dirs = Directory.GetDirectories(Application.dataPath);
for (int i = 0; i < dirs.Length; i++) print(dirs[i]);

// 得到某路径下所有「文件」的名字
string[] files = Directory.GetFiles(Application.dataPath);
for (int i = 0; i < files.Length; i++) print(files[i]);
```

|方法|返回|内容|
|---|---|---|
|`GetDirectories(path)`|`string[]`|该路径下**同级子文件夹**的**完整路径**|
|`GetFiles(path)`|`string[]`|该路径下所有**文件**的**完整路径**|

> 📌 两个关键细节：① 返回的都是**完整路径**（带盘符、上级目录），不只是名字；② **只取同级一层**——`GetDirectories` 不会深入「子目录的子目录」，要递归需用重载或自己写递归。

### 2.5 移动——Directory.Move

```csharp
Directory.Move(Application.dataPath + "/数据持久化4",
               Application.dataPath + "/123");
```

|参数|含义|
|---|---|
|第一参数|**要移动**的源文件夹路径|
|第二参数|**移动到哪儿**（目标路径 / 新名字）|

> 效果：把「数据持久化4」**整体挪到 / 重命名为**「123」。

**两条注意事项（课程实测）：**

|情况|结果|
|---|---|
|目标路径**已存在**同名文件夹|**报错**——必须保证目标位置没有这个文件夹|
|源文件夹里**有内容**|连同里面**所有子文件、子目录一起**移动过去|

> ⚠️ 补充：`Move` 通常只能**在同一磁盘分区内**移动；跨盘需「Copy + Delete」。

### Directory 六大 API 速记

|操作|方法|返回|一句话|
|---|---|---|---|
|查|`Exists(path)`|`bool`|文件夹在不在|
|增|`CreateDirectory(path)`|`DirectoryInfo`|建文件夹，已存在也不报错|
|删|`Delete(path[, recursive])`|`void`|默认只能删空目录|
|查子目录|`GetDirectories(path)`|`string[]`|同级文件夹完整路径|
|查文件|`GetFiles(path)`|`string[]`|文件完整路径|
|移|`Move(src, dest)`|`void`|目标不能已存在，连内容一起搬|

---

## 三、DirectoryInfo 与 FileInfo（了解为主）

> 老师定调：这两个类**在单文件读写时用不到**，只在「多文件夹 / 多文件」批量操作（如将来做编辑器工具）时才会频繁使用——**了解即可**。它们的用法与 `Directory` / `File` 大同小异。

### 3.1 DirectoryInfo——目录信息类

**两种获取途径：**

```csharp
// 途径①：CreateDirectory 的返回值
DirectoryInfo dInfo = Directory.CreateDirectory(Application.dataPath + "/数据持久化123");

// 途径②：GetParent 取上级文件夹信息
dInfo = Directory.GetParent(Application.dataPath + "/数据持久化123");
```

|成员|类型|作用|
|---|---|---|
|`FullName`|属性|文件夹**全路径**（哪个盘、哪些上级目录）|
|`Name`|属性|文件夹**自己的名字**|
|`Parent`|属性|**上级**文件夹信息|
|`GetDirectories()`|方法|返回**子文件夹的 `DirectoryInfo[]`**（比 `Directory.GetDirectories` 能拿到更多信息）|
|`GetFiles()`|方法|返回该目录下所有文件的 **`FileInfo[]`**|

> 💡 与静态 `Directory.GetDirectories` 只拿到字符串不同，`DirectoryInfo.GetDirectories()` 直接返回信息对象数组，可继续点出每个子目录的详细属性。

### 3.2 FileInfo——文件信息类

通常由 `DirectoryInfo.GetFiles()` 得到，代表**某一个具体文件**。

```csharp
FileInfo[] fis = dInfo.GetFiles();
for (int i = 0; i < fis.Length; i++)
{
    print(fis[i].Name);       // 文件名（含后缀）
    print(fis[i].FullName);   // 全路径
    print(fis[i].Length);     // 字节长度
    print(fis[i].Extension);  // 后缀名
}
```

|成员|类型|作用|
|---|---|---|
|`Name`|属性|文件名|
|`FullName`|属性|文件全路径|
|`Length`|属性|文件**字节长度**（类型是 `long`）|
|`Extension`|属性|文件**后缀名**|
|`Open(...)`|方法|**直接打开文件流**（返回 `FileStream`），因为对象已锁定某个具体文件，**不用再传路径**|

> 🔑 `FileInfo.Open()` 与上节课 `File.Open()` 用法一致，区别是前者已经指向具体文件、省去路径参数。

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|Directory|文件夹操作静态类，`using System.IO`，对应 File 之于文件|
|Exists / CreateDirectory / Delete|查 / 增 / 删，方法名与 File 系列一致|
|CreateDirectory 关键|**已存在不报错**，返回 DirectoryInfo；还能自动建多级目录|
|Delete 的 recursive|默认 `false` 只能删空目录，非空报错；`true` 连内容删|
|GetDirectories/GetFiles|返回 `string[]` 完整路径，**只取同级一层**|
|Move|目标路径不能已存在，连子内容一起搬，一般限同盘|
|DirectoryInfo|目录信息类，可由 CreateDirectory 返回值 / GetParent 得到|
|DirectoryInfo 成员|FullName / Name / Parent / GetDirectories / GetFiles|
|FileInfo|文件信息类，由 DirectoryInfo.GetFiles 得到|
|FileInfo 成员|Name / FullName / Length(long) / Extension / Open()|
|定位|单文件读写用不到这两个类；多文件批处理/编辑器工具才常用|

---

## ❌ 常见错误 / 易混淆对照

|错误现象|原因|解决|
|---|---|---|
|`Delete` 报 IOException|文件夹非空却没传 `true`|确认要连内容删则传 `true`，否则先清空|
|`Move` 报错「已存在」|目标路径下已有同名文件夹|先删掉/换名，保证目标不存在|
|想取「子目录的子目录」取不到|`GetDirectories` 只返回同级一层|用带 `SearchOption.AllDirectories` 的重载或写递归|
|`CreateDirectory` 重复执行以为出错|文件夹已存在时它不报错只返回信息|属正常，正是它「幂等」的优点|
|`new byte[fi.Length]` 报错|`FileInfo.Length` 是 `long`|强转 `(int)fi.Length`（大文件不宜整读）|
|分不清 Directory / DirectoryInfo|一个静态类直接调、一个实例对象持信息|单步操作用 `Directory`，要拿/缓存详情用 `DirectoryInfo`|
|Unity 里建/移了文件夹看不见|Project 窗口未刷新|右键 → Refresh|

---

## 🔎 权威校验说明

|笔记要点|核验来源|结论|
|---|---|---|
|`Directory.CreateDirectory` 返回 `DirectoryInfo`，已存在则不报错返回现有实例|Microsoft Learn + 技术栈/CSDN 多篇：返回值表示该目录的 DirectoryInfo，存在时直接返回|✅ 正确|
|`CreateDirectory` 可自动创建多级目录|对比 `File.WriteAllText` 不自动建目录，CreateDirectory 补齐父级|✅ 正确（对照点已标注）|
|`Directory.Delete(path)` 仅删空目录，非空抛 IOException；`Delete(path,true)` 递归删除|CSDN 方法大全 + 技术栈：recursive=true 递归删除子目录和文件|✅ 正确|
|`Directory.Move` 目标已存在会抛异常、连内容一起移动|技术栈 MoveTo / 多篇确认「目标目录已存在则抛异常」|✅ 正确；补充「限同盘」为社区共识|
|`GetDirectories` 只返回同级子目录、不含子目录的子目录|CSDN 原文："无法获取子目录中的子目录，需递归"|✅ 正确|
|`GetDirectories/GetFiles` 返回完整路径字符串数组|多篇示例打印出带盘符全路径|✅ 正确|
|`Directory.GetParent` 返回父目录 DirectoryInfo|CSDN Directory 常用方法列表|✅ 正确|
|`DirectoryInfo` 的 FullName/Name/GetDirectories()/GetFiles() 成员|菜鸟教程 + 技术栈属性/方法表逐项对应|✅ 正确|
|`FileInfo.Length` 为字节数且类型是 `long(Int64)`|Microsoft Learn FileInfo.Length 原文：`public long Length { get; }`，属性值 Int64|✅ 正确（已在速查与错误表强调强转）|
|`FileInfo` 的 Name/FullName/Extension/Open 返回 FileStream|菜鸟教程：FileInfo 提供打开文件属性、助建 FileStream|✅ 正确|
|DirectoryInfo/FileInfo 用于多文件/多目录批量场景|与静态类定位差异（实例缓存元数据、链式取详情）一致|✅ 合理|

> **一句话总纲**：本课把上一课 `File` 的「文件操作」平移成 `Directory` 的「文件夹操作」——`Exists/CreateDirectory/Delete/GetDirectories/GetFiles/Move` 六个方法记牢，重点抓三处行为差异：**`CreateDirectory` 已存在也不报错（还能建多级目录）、`Delete` 默认只能删空目录、`Move` 要求目标不存在且连内容一起搬**；`DirectoryInfo` / `FileInfo` 是配套的「信息对象」，能拿到全路径/名字/字节长度/后缀并直接 `Open` 文件流，单文件读写用不到，留给将来批量处理与编辑器工具时再深化。