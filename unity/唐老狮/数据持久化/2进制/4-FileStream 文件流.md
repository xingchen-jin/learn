> 📌 **课程主题**：Unity 二进制数据持久化系列第 5 课——C# `System.IO` 命名空间下 `FileStream` 类：文件流的概念、创建/打开文件流的三种方式、核心属性与读写方法、`Flush/Close/Dispose` 资源管理、`using` 安全释放 🎯 **核心目标**：理解文件流与 `File` 类的本质区别（逐字节流式 vs 整体读写）、掌握 `new FileStream/File.Create/File.Open` 三入口与四参数、牢记 `Write/Read(buffer, offset, count)` 三参数含义、会用"字符串先写长度再写内容"协议、理解流的隐式位置指针、养成 `using` 包裹的习惯 🔎 **权威验证**：所有 API 行为已对照 Microsoft Learn（FileStream.Read / Flush / Stream 文档）逐项核验，详见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
FileStream 文件流
├── 一、什么是文件流（vs File 类的区别）
├── 二、创建/打开文件流：三种入口
│   ├── 方法一：new FileStream(path, FileMode, FileAccess, FileShare)
│   ├── 方法二：File.Create(path[, bufferSize, FileOptions])
│   └── 方法三：File.Open(path, FileMode[, FileAccess])
├── 三、重要属性与方法
│   ├── 属性：Length / CanRead / CanWrite
│   └── 方法：Flush / Close / Dispose
├── 四、写入字节（Write + 字符串先写长度协议）
├── 五、读取字节（两种方法）
│   ├── 方法一：挨个读（依赖隐式位置指针）
│   └── 方法二：一次性读满再按偏移解析
└── 六、using 语句块：更安全地释放流
```

---

## 一、什么是文件流

|项目|内容|
|---|---|
|类名|`FileStream`（文稿语音误识别为 "file stream / fell stream / file string"）|
|命名空间|`using System.IO;`|
|作用|以**读写字节**的形式处理文件——可一部分一部分地读写数据流|

### 与 File 类的本质区别

|维度|`File`（上节课）|`FileStream`（本课）|
|---|---|---|
|读写粒度|**整体**读写（一次性把整个字符串/字节数组存取）|**逐字节 / 逐段**流式读写（可一个变量一个变量地写）|
|适用|快速存取整份文本/字节|精细控制、边写边读、大文件分段处理|

> 💡 **形象理解**：文件里存的数据像一条"数据流"（可想象成一个超长字节数组/列表）。你可以先写 4 字节的 int，再写 1 字节的 byte，再写 n 字节的 string——`FileStream` 让你能一小段一小段地往这条流里塞或从里取。

---

## 二、创建 / 打开文件流的三种方式

三种入口都返回一个 `FileStream` 对象，拿到它即可读写。

### 方法一：new FileStream（四参数，最完整）

```csharp
FileStream fs = new FileStream(
    path,              // ① 文件路径
    FileMode.Create,   // ② 打开模式
    FileAccess.ReadWrite, // ③ 访问权限
    FileShare.None     // ④ 共享权限（少用）
);
```

> 📌 实际开发**前三个参数**就够用了，第四个 `FileShare` 用得少。

### 参数②：FileMode（打开模式）

|值|含义|
|---|---|
|`CreateNew`|创建新文件；**文件已存在则报错**|
|`Create`|创建文件；已存在则**覆盖**|
|`Open`|打开现有文件；**不存在则报错**|
|`OpenOrCreate`|有就打开、没有就创建 ⭐常用|
|`Append`|存在则打开并定位到**文件尾**，否则新建|
|`Truncate`|打开现有文件并**清空内容**|

### 参数③：FileAccess（访问权限）

`Read`（只读）／`Write`（只写）／`ReadWrite`（读写）——新建写文件常用 `Write` 或 `ReadWrite`。

### 参数④：FileShare（共享权限，了解即可）

`None`（拒绝共享，文稿误识为"浪"）／`Read`（允许其他程序读）／`Write`（允许其他程序写）／`ReadWrite`（允许其他程序读写）。

### 方法二：File.Create

```csharp
FileStream fs2 = File.Create(path);                       // 最常用：只传路径
// fs2 = File.Create(path, bufferSize, FileOptions.None); // 后两参可选：缓存大小 / 创建选项
```

> 返回 `FileStream`。`bufferSize`（如 1024/2048）与 `FileOptions`（异步、关闭时删除、加密等）一般不写，走默认。

### 方法三：File.Open

```csharp
FileStream fs3 = File.Open(path, FileMode.OpenOrCreate);  // 也可再加 FileAccess
```

> 用法与 `new FileStream` 高度类似，常用前两参。**"打开已有文件读取"时语义最直观，故读取场景爱用它。**

---

## 三、重要属性与方法

得到 `FileStream` 对象后，可访问：

### 属性

|属性|类型|说明|
|---|:-:|---|
|`fs.Length`|**`long`**|文件中**字节数组的总长度**（空文件为 0）|
|`fs.CanRead`|`bool`|是否可读（由打开时的 `FileAccess` 决定）|
|`fs.CanWrite`|`bool`|是否可写；`ReadWrite` 时二者皆 `true`|

> ⚠️ **`Length` 是 `long`**——`new byte[fs.Length]` 会因"无法把 long 隐式转为 int"报错，需**强转** `(int)fs.Length`。这也提示：文件超过 `int` 上限时不宜一次性读入。

### 关键方法（三者常配对出现）

|方法|作用|何时用|
|---|---|---|
|`fs.Flush()`|把内存**缓存中的字节真正写入文件**|**每次写入后必须执行**，否则可能数据丢失|
|`fs.Close()`|关闭流|读写完毕后执行，避免文件一直被占用|
|`fs.Dispose()`|销毁并回收缓存资源（**内部会先 Flush 再 Close**）|释放流；调用它就等于关流|

> 🔑 **常见组合**：`Flush()` → `Close()`，或写完直接 `Dispose()`（Dispose 已含关闭）。**流不释放，下次再 `Open` 同一文件会报错**（课程实测踩过）。

---

## 四、写入字节

### 4.1 基本写入：Write 方法

```csharp
// 路径用 persistentDataPath（可读写路径），打包到 PC/安卓/iOS 才有效；dataPath 仅编辑器可用
string path = Application.persistentDataPath + "/lesson3.唐";
FileStream fs = new FileStream(path, FileMode.OpenOrCreate, FileAccess.Write);

byte[] bytes = BitConverter.GetBytes(999);          // int → 4 字节
fs.Write(bytes, 0, bytes.Length);                    // 参数：缓冲区, 起始偏移, 写入字节数
```

`Write(byte[] buffer, int offset, int count)` 三参数：

- `buffer`：要写入的字节数组
- `offset`：从 `buffer` 的**第几个字节**开始取
- `count`：写入**多少个字节**

> 💡 **为什么要 offset/count？** 因为一个字节数组里可能装了很多数据（如前 4 字节是 int、之后是 string）。要只写其中一段，就用偏移+长度定位。图省事也可用 `bytes.Length` 自动算长度，免去记忆各类型字节数。

### 4.2 字符串写入协议（重点）：先写长度，再写内容

```csharp
byte[] strBytes = Encoding.UTF8.GetBytes("唐老师哈哈哈"); // "唐老师哈哈哈" UTF-8 = 7 字符 × 3 = 21 字节

// ① 先写"长度"（长度是 int，占 4 字节）
fs.Write(BitConverter.GetBytes(strBytes.Length), 0, 4);
// ② 再写字符串内容本身
fs.Write(strBytes, 0, strBytes.Length);
```

> 🔑 **为什么先写长度？** 字符串字节数不固定。读取时若不知道有多长，就无法分配容器去装它——所以**存的时候先把长度（int）写进去**，读的时候先读出这个长度，再据此读内容。

### 4.3 写完收尾

```csharp
fs.Flush();      // 保证缓存落盘
fs.Dispose();    // 释放（含 Close）
print(path);     // 可读写路径不好找，运行时打印出来定位
```

> 用 Sublime Text 打开 `.唐` 文件，看到的是十六进制乱码（`E7 03 00 00 ...` = 999 小端序）——**这正是二进制的安全性来源**：常人看不懂、不敢乱改。

---

## 五、读取字节

> **铁律**：读取规则必须与写入**完全一致**——先写的先读、字节数对齐，否则数据错位。

### 核心：流的隐式位置指针

文件流内部维护一个**看不见的索引指针**：

```
流:  [999(4B)] [长度21(4B)] [字符串(21B)]
位置: 0        4            8            29(=Length)
```

每次 `Read(buffer, 0, n)` 后，指针自动向后移动 n 位；下一次读就从新位置继续。**`Read` 的返回值就是本次前进的字节数**（读到流末尾时返回 0）。

### 方法一：挨个读取（边读边前进指针）

```csharp
FileStream fs2 = File.Open(path, FileMode.Open, FileAccess.Read);

// ① 读 int(999)：容器 4 字节
byte[] buf = new byte[4];
int advance = fs2.Read(buf, 0, 4);              // 返回值 = 指针前进位数
int i = BitConverter.ToInt32(buf, 0);           // 999

// ② 读 字符串长度（复用容器）
advance = fs2.Read(buf, 0, 4);                  // 又前进 4
int length = BitConverter.ToInt32(buf, 0);       // 21

// ③ 按 length 新建容器读字符串内容
byte[] strBuf = new byte[length];
advance = fs2.Read(strBuf, 0, length);          // 前进 21
string text = Encoding.UTF8.GetString(strBuf);  // "唐老师哈哈哈"

fs2.Dispose();
```

### 方法二：一次性读满，再按偏移解析

```csharp
FileStream fs3 = File.Open(path, FileMode.Open, FileAccess.Read);
byte[] all = new byte[(int)fs3.Length];         // Length 是 long → 强转 int
fs3.Read(all, 0, (int)fs3.Length);              // 一口气读出全部字节
fs3.Dispose();                                   // 读满即可关流

// 之后在内存数组里按"已知布局"切分：
print(BitConverter.ToInt32(all, 0));            // 偏移0 → 999
int len2 = BitConverter.ToInt32(all, 4);        // 偏移4 → 21
string s2 = Encoding.UTF8.GetString(all, 8, len2); // 偏移8 起取 len2 字节
```

> 💡 两种方法各有优劣：**挨个读**每次用一个容器、随指针自然推进；**一次性读**先把整块拿到内存再解析、代码更清晰，但要求文件不太大（受 `int` 限制）。按喜好选即可。

---

## 六、using 语句块：更安全地释放流

```csharp
using (FileStream fs = File.Open(path, FileMode.Open, FileAccess.Read))
{
    // 所有读写逻辑写在这里
}   // ← 语句块结束，自动调用 fs.Dispose()
```

> 🔑 **作用**：无论正常结束还是中途异常，`using` 块退出时都会**自动 Dispose**，避免"忘记关流"导致文件被占用、下次打开报错。 📌 **课程要求**：今后凡是用文件流读写，**一律用 `using` 包裹**——这是最稳妥的写法。

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|FileStream vs File|流=逐字节流式读写；File=整体读写|
|创建流三入口|`new FileStream` / `File.Create` / `File.Open`，都返回 FileStream|
|四参数|路径 / FileMode / FileAccess / FileShare（用前三个）|
|Open 读已有文件|`FileMode.Open`，不存在则报错|
|Length 类型|**long**，给 `new byte[]` 用要 `(int)` 强转|
|CanRead/CanWrite|由 FileAccess 决定，配合 if 判断|
|Flush|写完必调，缓存真正落盘防丢数据|
|Dispose|= Flush + Close，释放流；不释放下次打开会报错|
|Write 三参|`Write(缓冲区, offset起始, count字节数)`|
|字符串存储协议|**先写长度(int 4字节)，再写内容**|
|Read 三参|`Read(容器, offset, count)`，**返回值=指针前进位数**|
|隐式指针|流内部位置，每读一次自动后移|
|读两种法|挨个读（随指针）/ 一次读满再切偏移|
|using|块结束自动 Dispose，统一推荐|
|总结铁律|**读的顺序与规则必须和写一致**|

---

## ❌ 常见错误 / 易混淆对照

|错误现象|问题所在|修复|
|---|---|---|
|读出来数据全错位|读写顺序/字节数不一致|严格按写入规则读（先写先读）|
|再次打开同一文件报错|上一处流忘了关闭|用 `using`，或手动 `Dispose()`|
|`new byte[fs.Length]` 编译报错|Length 是 long|强转 `(int)fs.Length`|
|读出的字符串残缺/超长|没按"先读长度再读内容"|严格 4 字节读长度，再按长度建容器|
|写完文件没内容|只 Write 没 Flush/Dispose|写入后务必 `Flush()` 再 `Dispose()`|
|打包到手机后路径失效|用了 `Application.dataPath`|改用 `persistentDataPath`|
|读到末尾返回 0|指针已到流尾，没数据了|属正常（Read 返回 0 表示流结束）|
|字符串存进去变乱码|存/读用了不同编码|统一 `Encoding.UTF8`|

---

## 🔎 权威校验说明

|笔记要点|核验来源|结论|
|---|---|---|
|`Read(buffer, offset, count)`：offset=缓冲区起始位、count=最大读取字节数|Microsoft Learn FileStream.Read 原文|✅ 正确|
|Read 返回值=实际读取字节数，到达流末尾返回 0|Microsoft Learn："The returned value is the actual number of bytes read, or zero if the end of the stream is reached"|✅ 正确|
|读取成功后流的当前位置前进读取的字节数（隐式指针）|Microsoft Learn："the current position of the stream is advanced by the number of bytes read"|✅ 正确，印证课程"看不见的索引指针"讲解|
|`Length` 为 `long`，需强转 int 才能作数组长度|官方示例 `new byte[(int)fsSource.Length]`|✅ 正确（课程实测报错点真实）|
|`Flush()` 清除流缓冲并写入文件，且刷新 OS I/O 缓冲|Microsoft Learn FileStream.Flush："清除此流的缓冲区，并导致任何缓冲数据写入文件" + "the operating system I/O buffer is also flushed"|✅ 正确|
|`Dispose` 会先 Flush 再关闭（"Disposing a Stream flushes any buffered data and essentially calls Flush"）|Microsoft Learn Stream Class 文档|✅ 正确，印证"Dispose 时默认会 Close 一次"|
|`FileMode`/`FileAccess`/`FileShare` 各枚举语义|Microsoft Learn 枚举文档（与上节课 File.Open 一致）|✅ 正确|
|`File.Create` / `File.Open` 返回 FileStream|Microsoft Learn（上节课已核）|✅ 正确|
|字符串须先编码转字节；先写长度再写内容|自定义二进制序列化通用协议（非某 API，是设计惯例）|✅ 合理，与读写对称原则一致|
|`Application.persistentDataPath` 跨平台可读写，`dataPath` 仅编辑器|Unity 官方文档（前几课已核）|✅ 正确|

> **一句话总纲**：`FileStream` 是 `File` 的"精细版"——把文件当作一条带**隐式位置指针**的字节流，用 `Write(buf, offset, count)` / `Read(buf, offset, count)` 一段段读写（Read 的返回值就是指针前进位数）；存字符串必须先写 4 字节长度再写内容（否则读取无法分配容器）；写完必 `Flush`、用完必 `Dispose`（推荐整体用 `using` 包裹自动释放），且**读的顺序与规则要和写严格一致**——这就是二进制逐变量持久化的全部要领。