
> 📌 **课程主题**：二进制数据持久化系列第 4 课——C# `System.IO` 命名空间下 `File` 类的常用静态方法，实现文件的增删查改、复制、替换及流式打开 🎯 **核心目标**：掌握 File 类的 12 个核心 API（Exists / Create / WriteAll 三兄弟 / ReadAll 三兄弟 / Delete / Copy / Replace / Open），理解写入与读取的对称记忆法，明确 Copy 与 Replace 的区别 🔎 **权威验证**：所有 API 签名、参数含义及行为已对照 Microsoft Learn（System.IO.File 官方文档）逐项核验，详见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
File类文件操作
├── 一、File 类基本信息
├── 二、查 —— File.Exists
├── 三、增 —— File.Create
├── 四、写入（三种粒度）
│   ├── WriteAllBytes  — 字节数组
│   ├── WriteAllLines  — 字符串数组（逐行）
│   └── WriteAllText   — 单个字符串
├── 五、读取（与写入对称）
│   ├── ReadAllBytes   — → byte[]
│   ├── ReadAllLines   — → string[]
│   └── ReadAllText    — → string
├── 六、删 —— File.Delete
├── 七、复制 —— File.Copy
├── 八、替换 —— File.Replace
└── 九、流式打开 —— File.Open
```

---

## 一、File 类基本信息

|项目|内容|
|---|---|
|类名|`File`|
|命名空间|`using System.IO;`|
|性质|**静态类**，所有方法直接通过 `File.方法名()` 调用|
|定位|提供快捷的文件操作，一次调用完成「打开→操作→关闭」全流程|

> 💡 **与 FileStream 的关系**：`File` 是高层封装（一行搞定），`FileStream` 是底层类（精细控制读写位置/模式）。本课先掌握 File，下节课深入流操作。

---

## 二、查——File.Exists

```csharp
bool exist = File.Exists(@"D:\Assets\unityteach.糖");
```

|参数|返回|说明|
|---|:-:|---|
|`string path`|`bool`|文件存在 → `true`；不存在 → `false`|

> ⚠️ **注意**：该方法只对**文件**有效。若路径指向**文件夹**，即使存在也返回 `false`（文件夹判断用 `Directory.Exists`）。

---

## 三、增——File.Create

```csharp
FileStream fs = File.Create(Application.dataPath + "/unityteach.糖");
```

|项目|说明|
|---|---|
|返回值|`FileStream` 对象（下节课详解如何用它写入内容）|
|行为|文件不存在→创建；文件已存在→**截断覆盖**（内容清空）|
|路径坑|路径中必须包含 `/` 或 `\` 分隔符，否则文件名会拼接到父目录路径上|
|Unity 注意|创建后需在 Project 窗口**右键 Refresh** 才能看到新文件|

> 🔑 **Create 单独使用只是建了空文件**，要往里面写内容需要配合 FileStream 的 Write 方法（下节课讲）。日常更常用 WriteAll 系列（自动创建+写入一步到位）。

---

## 四、写入——三种粒度

### 总览

|方法|写入内容|适用场景|
|---|---|---|
|`File.WriteAllBytes(path, byte[])`|原始字节|二进制数据（int转字节后存盘）|
|`File.WriteAllLines(path, string[])`|逐行文本|日志、每行一条记录|
|`File.WriteAllText(path, string)`|整段文本|配置文件（JSON/XML 字符串）|

### WriteAllBytes——写入字节数组

```csharp
byte[] bytes = BitConverter.GetBytes(999);   // int → 4字节数组
File.WriteAllBytes(Application.dataPath + "/unityteach.糖", bytes);
```

|参数|类型|说明|
|---|---|---|
|path|`string`|目标文件路径|
|bytes|`byte[]`|要写入的字节数组|
|返回值|`void`|无返回|

> 📌 写入后文件内容为十六进制字节（用 Sublime Text 打开可见 `E7 03 00 00` = 999 小端序）。

### WriteAllLines——逐行写入字符串数组

```csharp
string[] lines = new string[] { "123", "唐老师", "第三行", "第四行" };
File.WriteAllLines(Application.dataPath + "/unityteach2.糖", lines);
```

|效果|说明|
|---|---|
|每元素 = 一行|自动在每个元素后追加换行符|
|末尾多一空行|4 个元素写入后文件实际 5 行（第 5 行为空）|
|默认编码|**UTF-8 无 BOM**（Microsoft Learn 明确说明）|

### WriteAllText——写入单个字符串

```csharp
File.WriteAllText(Application.dataPath + "/unityteach3.糖", "唐老师\n\n哈哈哈123");
```

|特性|说明|
|---|---|
|支持转义字符|`\n` 换行、`\t` 制表符等正常生效|
|文件已存在|**自动覆盖**（truncated and overwritten）|
|文件不存在|**自动创建**（含路径中已有的文件夹下）|
|编码|默认 UTF-8 无 BOM|

> ⚠️ **路径中文件夹必须已存在**——与之前 JsonUtility 课的 `DirectoryNotFoundException` 规则一致，WriteAll 系列不会自动创建不存在的中间文件夹。

---

## 五、读取——与写入完全对称

**记忆技巧**：把写入方法名的 `Write` 替换为 `Read` 即可，参数和返回值一一对应。

|写入|读取|返回类型|
|---|---|---|
|`WriteAllBytes(path, bytes)`|`ReadAllBytes(path)`|`byte[]`|
|`WriteAllLines(path, lines)`|`ReadAllLines(path)`|`string[]`|
|`WriteAllText(path, text)`|`ReadAllText(path)`|`string`|

### 实操示例

```csharp
// 读取字节 → 还原 int
byte[] data = File.ReadAllBytes(path);
int value = BitConverter.ToInt32(data, 0);   // 999

// 读取所有行 → 逐行打印
string[] allLines = File.ReadAllLines(path);
for (int i = 0; i < allLines.Length; i++)
    print(allLines[i]);

// 读取整段文本
string content = File.ReadAllText(path);
print(content);
```

---

## 六、删——File.Delete

```csharp
File.Delete(Application.dataPath + "/unityteach.糖");
```

|项目|说明|
|---|---|
|参数|`string path`|
|返回值|`void`|
|前提条件|文件**不能处于打开/锁定状态**（FileStream 未关闭会报错）|
|文件不存在|**不报错**（静默忽略）——这点与 Exists 可配合使用|

---

## 七、复制——File.Copy

```csharp
// 两个重载
File.Copy(sourcePath, destPath);              // 目标已存在 → 报 IOException
File.Copy(sourcePath, destPath, overwrite);   // overwrite=true → 强制覆盖
```

|参数|说明|
|---|---|
|sourceFileName|源文件路径（要被复制的）|
|destFileName|目标文件路径（复制到哪里）|
|overwrite|`bool`，是否允许覆盖已存在的目标文件，默认 `false`|

> ⚠️ **不传 overwrite 时目标已存在会报错**——这是 .NET 的安全设计，防止意外覆盖。

---

## 八、替换——File.Replace

```csharp
File.Replace(
    sourceFileName,           // 用来替换的文件（内容会进入目标）
    destinationFileName,      // 被替换的文件（原内容被备份）
    destinationBackupFileName // 备份文件路径（保存被替换的原内容）
);
```

### 效果图解

```
操作前：
  A.txt = "aaa"  （源）
  B.txt = "bbb"  （目标）

File.Replace("A.txt", "B.txt", "C.txt");

操作后：
  B.txt = "aaa"  （被 A 替换了）
  C.txt = "bbb"  （原 B 备份到了 C）
  A.txt = 已删除  ⚠️
```

> 🔑 **三个关键行为**：① 源文件内容→写入目标；② 目标原有内容→备份到第三个路径；③ **源文件被删除**。

### Copy vs Replace 对比

|维度|File.Copy|File.Replace|
|---|---|---|
|源文件|**保留**|**删除**|
|目标原内容|直接覆盖（无备份）|**自动备份**|
|安全性|较低（可能丢数据）|较高（有备份兜底）|
|跨磁盘|✅ 支持|❌ 不支持（源和目标须同一卷）|
|适用场景|纯复制需求|替换且需保留旧版本|

---

## 九、流式打开——File.Open

```csharp
FileStream fs = File.Open(path, FileMode.OpenOrCreate, FileAccess.ReadWrite);
```

### 三个参数

|参数|类型|常用值|
|---|---|---|
|path|`string`|文件路径|
|mode|`FileMode` 枚举|见下表|
|access|`FileAccess` 枚举|`Read` / `Write` / `ReadWrite`|

### FileMode 枚举（Microsoft Learn 确认）

|值|含义|
|---|---|
|`CreateNew`|创建新文件；已存在则抛 `IOException`|
|`Create`|创建新文件；已存在则**截断覆盖**|
|`Open`|打开现有文件；不存在则抛 `FileNotFoundException`|
|**`OpenOrCreate`**|存在就打开，不存在就创建 ⭐**最常用**|
|`Truncate`|打开现有文件并清空内容|
|`Append`|打开并定位到末尾（只能与 `FileAccess.Write` 搭配）|

### FileAccess 枚举

|值|含义|
|---|---|
|`Read`|只读|
|`Write`|只写|
|`ReadWrite`|读写|

> 📌 返回值为 `FileStream` 对象，下节课将详细讲解如何用流进行精细读写。

---

## 📋 复习速查卡

|API|签名|一句话|
|---|---|---|
|查存在|`File.Exists(path)` → bool|文件在不在|
|创建|`File.Create(path)` → FileStream|建空文件，返回流|
|写字节|`File.WriteAllBytes(path, byte[])`|二进制存盘|
|写行|`File.WriteAllLines(path, string[])`|每元素一行|
|写文本|`File.WriteAllText(path, string)`|整段字符串存盘|
|读字节|`File.ReadAllBytes(path)` → byte[]|读全部字节|
|读行|`File.ReadAllLines(path)` → string[]|每行一个元素|
|读文本|`File.ReadAllText(path)` → string|整段读回来|
|删除|`File.Delete(path)`|删文件（须关闭状态）|
|复制|`File.Copy(src, dest, overwrite?)`|源保留，目标可覆盖|
|替换|`File.Replace(src, dest, backup)`|源删除+目标备份|
|流打开|`File.Open(path, FileMode, FileAccess)` → FileStream|精细读写的前置|

---

## ❌ 常见错误 / 易混淆对照

|错误现象|原因|解决|
|---|---|---|
|`DirectoryNotFoundException`|路径中有不存在的文件夹|File 类不会自动建目录，先 `Directory.CreateDirectory`|
|路径拼错（文件名出现在上层目录）|忘记加 `/` 分隔符|`dataPath + "/文件名"` 斜杠不能省|
|Delete 报错 `IOException`|文件正被 FileStream 占用|先 `fs.Close()` 再删除|
|Copy 目标已存在报错|没传 `overwrite: true`|第三个参数填 `true`|
|Replace 报错跨卷|源文件与目标不在同一磁盘分区|改用 Copy + Delete|
|Unity 中创建文件看不到|Project 窗口未刷新|右键 → Refresh|
|读取结果全乱码|存用 UTF-8 读用其他编码|统一编码（File 类默认 UTF-8 无 BOM）|

---

## 🔎 权威校验说明

| 笔记要点                                      | 核验来源                                                                                                                            | 结论   |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ---- |
| `File.Exists` 对文件夹返回 false                | Microsoft Learn："Existence is tested by using the file system. If the caller does not have...the method returns false" + 社区实践确认 | ✅ 正确 |
| `File.Create` 返回 FileStream，文件已存在则截断      | Microsoft Learn File.Create："If the file already exists, it is overwritten"                                                     | ✅ 正确 |
| `File.WriteAllLines` 默认 UTF-8 无 BOM       | Microsoft Learn 原文："The default behavior...is to write out data by using UTF-8 encoding without a byte order mark (BOM)"        | ✅ 正确 |
| `File.WriteAllLines` 每元素后加换行              | 方法语义 + 课程实测：4 个元素 → 5 行（末尾多一空行）                                                                                                 | ✅ 正确 |
| `File.Copy` 两参数重载不允许覆盖                    | Microsoft Learn：Copy(String,String) "不允许覆盖同名文件"                                                                                 | ✅ 正确 |
| `File.Replace` 参数顺序：源→目标→备份               | Microsoft Learn：sourceFileName(替换者), destinationFileName(被替换), destinationBackupFileName(备份)                                    | ✅ 正确 |
| `File.Replace` 会删除源文件                     | Microsoft Learn 原文："deleting the original file"                                                                                 | ✅ 正确 |
| `FileMode.OpenOrCreate` 存在即打开、不存在即创建      | Microsoft Learn FileMode 枚举文档逐项确认                                                                                               | ✅ 正确 |
| `FileMode.Append` 只能配合 `FileAccess.Write` | Microsoft Learn："FileMode.Append can be used only in conjunction with FileAccess.Write"                                         | ✅ 正确 |
| WriteAll 系列文件已存在时截断覆盖                     | Microsoft Learn："If the target file already exists, it is truncated and overwritten"                                            | ✅ 正确 |

> **一句话总纲**：`File` 类是 C# 文件操作的"瑞士军刀"——一行代码搞定增删查改；核心记忆法就是 **Write ↔ Read 对称替换**（Bytes/Lines/Text 三种粒度一一对应）；Copy 保留源、Replace 删源+备份目标旧内容——替换比复制更安全；`File.Open` 返回 FileStream 是下节课流操作的入口。