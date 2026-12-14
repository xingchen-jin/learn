> 📌 **课程主题**：Unity 二进制持久化系列「知识点补充」第 2–3 课——先导入官方 Excel 解析库（ExcelDataReader 的 DLL 包），再用它读取 Excel 表数据，为后续「Excel → 一键生成 二进制/数据结构类/容器类」的自动化工具备料 🎯 **核心目标**：理解 Excel 本质是「有规则的字节数据」、DLL 是「现成代码集合」、解析库必须放 `Editor` 文件夹；记牢读 Excel 的**三步固定套路**（文件流 → 读取器 → DataSet）与「先取表、再取行、再取列」的单元格定位法；明白为何「转二进制而不直接读 Excel」——更快、更安全 🔎 **权威验证**：所有 API 已对照 NuGet 官方 ExcelDataReader 文档及博客园/CSDN 实战核验，详见文末「权威校验说明」

---

## 🗺️ 知识全景图（两课串成一条线）

```
Excel 配置读取工具链（服务于「Excel→二进制」自动化）
├── 第2课：导入 Excel 解析 DLL 包
│   ├── Excel 本质 = 有存储/读取规则的一堆数据
│   ├── DLL = 别人写好的代码集合（库），拿来即用
│   └── 解析库放进 Editor 文件夹（打包不带走）
└── 第3课：用这个包读取 Excel 数据
    ├── 前提：脚本也必须放 Editor 才能访问包
    ├── 三步套路：FileStream → IExcelDataReader → DataSet
    ├── 表级信息：表名 / 行数 / 列数
    ├── 单元格数据：先取表 → 再取行 → 再取列（object→ToString）
    └── 意义：据数据生成 数据结构类 / 容器类 / 二进制
```

> 💡 **两课关系一句话**：第 2 课「把解析 Excel 的现成代码搬进工程」，第 3 课「用这套代码把表里的数据读出来」——**导入是因、读取是果**，导入的包只有在 `Editor` 下、且使用它的脚本也在 `Editor` 下才可用。

---

## 第一部分：导入 Excel 解析 DLL 包（第 2 课）

### 1.1 Excel 表的本质

|认知点|说明|
|---|---|
|本质|Excel 表**也是一堆数据**，只是有自己的一套「存储 + 读取规则」|
|想代码读取|必须懂它的存储规则——但**不必自己研究**（费时）|
|解法|官方提供了专门解析 Excel 的 **DLL 文件**，直接调用即可|

> 💡 **学习策略**：不去啃 Excel 内部二进制格式，而是「拿官方写好的解析代码 + 学它的 API 用法」——这正是后续所有第三方库的通用姿势。

### 1.2 DLL 是什么（C# 进阶回顾）

|项目|内容|
|---|---|
|全称|DLL = Dynamic Link Library（动态链接库）|
|本质|**库文件 = 许多代码的集合**，方便迁移与复用|
|用法|工程里有了这个库，就能直接用其中写好的类和方法|
|本课的包|官方已把「解析 Excel」的类与方法都写好 → 我们只需学 API|

### 1.3 导入操作与存放位置

```
① 资料区下载 内部技能 dll 压缩包 → 解压得到「两个代码文件」
② Assets 下新建文件夹，命名 Editor
③ 把 内部技能 dll 文件夹拖入 Editor 文件夹 → 导入成功
④ 平台选项默认即「编辑器下使用」，无需任何修改
```

|要点|说明|
|---|---|
|为什么放 `Editor`|解析 Excel 基本**只在编辑器期（做工具时）用**，游戏运行时不会现场解析|
|`Editor` 特性|一个工程可有多个 `Editor` 文件夹；其中内容**打包时不会被包含**（承接上节 Editor 文件夹规则）|
|结果|之后写的编辑器工具代码，都能直接引用这个包里的脚本|

> ⚠️ 注意：文稿语音把「DLL」误识别成 deal/dear/dial/java 包——正确术语是 **DLL（动态链接库）**。

---

## 第二部分：用这个包读取 Excel 数据（第 3 课）

### 2.1 脚本位置铁律

> **使用 Excel 解析包的脚本，自己也必须放在 `Editor` 文件夹下。**

```
Editor 里的包  ◄──访问──  Editor 外的普通脚本   ✗ 报错
Editor 里的包  ◄──访问──  Editor 内的脚本       ✓ 可用
```

原因：`Editor` 内容打包后不存在，运行时引用必然出错；只有同在 `Editor` 下才能访问。所以本课脚本不继承 `MonoBehaviour`、不需要生命周期函数，只写**静态方法 + `[MenuItem]` 菜单按钮**（承接「知识点补充第 1 课」）。

### 2.2 读取三步固定套路 ★核心

```
文件流 FileStream  ──喂给──►  读取器 IExcelDataReader  ──AsDataSet()──►  DataSet
   (File.Open 打开 xlsx)      (ExcelReaderFactory 创建)     (转成数据集合，方便取内容)
```

|类|命名空间|作用|
|---|---|---|
|`FileStream`|`System.IO`|以文件流形式打开 Excel 文件|
|`IExcelDataReader`|`ExcelDataReader`|从流中读出 Excel 数据（接口）|
|`ExcelReaderFactory`|`ExcelDataReader`|读取器工厂，按格式创建对应 reader|
|`DataSet`|`System.Data`|数据集合容器，把 Excel 数据装进去方便取用|

```csharp
using System.IO;
using System.Data;          // DataSet / DataTable / DataRow
using ExcelDataReader;      // IExcelDataReader / ExcelReaderFactory / AsDataSet 扩展

[MenuItem("GameTool/打开Excel表")]
static void OpenExcel()
{
    string path = Application.dataPath + "player_info.xlsx";

    // ① 打开文件流（读模式），一律用 using 更安全
    using (FileStream fs = File.Open(path, FileMode.Open, FileAccess.Read))
    {
        // ② 创建读取器：xlsx 用 CreateOpenXmlReader（xls 用 CreateBinaryReader）
        IExcelDataReader reader = ExcelReaderFactory.CreateOpenXmlReader(fs);

        // ③ 转成 DataSet 数据集合，方便后续取内容
        DataSet result = reader.AsDataSet();
        // ... 取数据 ...
        fs.Close();
    }
}
```

> 🔑 这是**必须背下来的固定写法**：`File.Open` 打开 → `ExcelReaderFactory.CreateOpenXmlReader(fs)` → `reader.AsDataSet()`。读取前**务必关闭 Excel 文件**（文件被占用会报错）。

### 2.3 表级信息：表名 / 行数 / 列数

```csharp
for (int i = 0; i < result.Tables.Count; i++)
{
    DataTable table = result.Tables[i];
    Debug.Log(table.TableName);          // 表名：player_info
    Debug.Log(table.Rows.Count);         // 行数：6
    Debug.Log(table.Columns.Count);      // 列数：4
}
```

|成员|含义|
|---|---|
|`result.Tables`|DataSet 中所有**有效表**的集合（DataTable[]）|
|`table.TableName`|该表名字|
|`table.Rows.Count`|行数|
|`table.Columns.Count`|列数（≈字段数）|

> ⭐ **重要实测**：Excel 里哪怕底部有多个 sheet，**内容为空的表不会被遍历到**——库会自动过滤空表，省去我们判空。

### 2.4 单元格数据：先取表 → 再取行 → 再取列 ★核心

```csharp
DataTable table = result.Tables[0];       // 确定只有一张有效表时直接取下标0
DataRow row   = table.Rows[0];            // 先取「第0行」
string name   = row[1].ToString();        // 再取「第1列」→ 返回值是 object，需 ToString()
```

> 🔑 **索引器返回 `object`**：`row[列号]` 拿到的是 `object`，取字符串用 `.ToString()`；这就是「某表·某行·某列」一个单元格的值。

### 2.5 全量遍历（行 × 列 双层循环）

```csharp
for (int i = 0; i < table.Rows.Count; i++)        // 遍历每一行
{
    Debug.Log("\n新的一行");                       // 分隔，便于看
    DataRow row = table.Rows[i];
    for (int j = 0; j < table.Columns.Count; j++)  // 遍历每一列
    {
        Debug.Log(row[j].ToString());
    }
}
```

> 若一个 Excel 含**多张有效表**，外面再套一层遍历 `result.Tables` 即成「表→行→列」三层循环。实测可完整打印 ID/name/ATK/DEF 及各行数据。

### 2.6 读取这些数据的意义（为什么要转二进制）

读出来的数据用来自动产出三样东西：

|产出|做法|
|---|---|
|**数据结构类**|按第一行字段名，生成对应 C# 脚本（类名/字段名自动对应）|
|**数据容器类**|每行数据存进 `Dictionary`（如按 ID 索引到该行数据对象）|
|**二进制数据**|把表数据序列化成二进制，供运行时快速读取|

**为何不直接读 Excel、要转成二进制？**

|原因|说明|
|---|---|
|① 提升效率|读 Excel 涉及大量类型转换、性能消耗高；读二进制最快|
|② 提升安全|Excel 明文摆在那，玩家直接打开改攻击力/金币就改坏了；二进制更难看懂与篡改|

> 💡 呼应二进制章节总纲：**Excel 只是策划「配表」的载体**，工具读它 → 生成二进制/结构类/容器类 → 游戏运行时秒读二进制，兼顾「策划好写、程序好用、玩家难改」。

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|Excel 本质|有存储/读取规则的一堆数据，用官方库解析即可|
|DLL|动态链接库 = 现成代码集合，拿来即用|
|导入位置|解析包 + 使用它的脚本，都必须在 `Editor` 文件夹|
|Editor 特性|打包不带走；外部运行时脚本访问不到 Editor 内代码|
|读取三步|`File.Open` → `ExcelReaderFactory.CreateOpenXmlReader(fs)` → `AsDataSet()`|
|xlsx / xls|xlsx 用 `CreateOpenXmlReader`，xls 用 `CreateBinaryReader`|
|命名空间|读 Excel 用 `ExcelDataReader`；取容器用 `System.Data`|
|表级信息|`result.Tables[i]` → `TableName / Rows.Count / Columns.Count`|
|空表|空表不被 `Tables` 遍历，库自动过滤|
|单元格定位|先 `Tables[i]` 取表 → 再 `Rows[i]` 取行 → 再 `row[j]` 取列|
|索引器返回|`row[j]` 是 `object`，取值要 `.ToString()`|
|读取前|先关闭 Excel 文件，否则占用报错|
|流收尾|`using` 包裹 + 读完 `fs.Close()`|
|转二进制意义|更快（免类型转换）+ 更安全（防改表）|

---

## ❌ 常见错误 / 易混淆对照

|错误现象 / 印象|正确说法|
|---|---|
|普通脚本里引用解析包报错|脚本必须放 `Editor` 下才能用 `Editor` 里的包|
|报「找不到 IExcelDataReader」|没引用 `using ExcelDataReader;`（解析包命名空间）|
|报「找不到 DataSet」|没引用 `using System.Data;`（DataSet/DataTable/DataRow 在此）|
|`row[1]` 直接当字符串用报错|索引器返回 `object`，需 `.ToString()`|
|读 Excel 运行报错|Excel 文件正处于打开状态 → 读取前先关闭|
|xlsx 用错读取方法|xlsx→`CreateOpenXmlReader`；xls→`CreateBinaryReader`|
|担心遍历到空表|空表 `Tables` 不会包含，无需手动判空|
|以为解析库要打进游戏|解析只服务编辑器工具，放 `Editor`，打包不带走|
|把 deal/dial/java 当术语|正确是 **DLL（动态链接库）**|

---

## 🔎 权威校验说明

|笔记要点|核验来源|结论|
|---|---|---|
|`ExcelReaderFactory.CreateOpenXmlReader(fs)` 读 .xlsx，`CreateBinaryReader` 读 .xls，`CreateReader` 自动检测|NuGet 官方 ExcelDataReader 文档 + 博客园「C#中使用 ExcelDataReader」|✅ 正确|
|`AsDataSet()` 扩展方法把数据填充到 `System.Data.DataSet`（需 ExcelDataReader.DataSet 包）|NuGet 官方：ExcelDataReader 为底层 reader；ExcelDataReader.DataSet 提供 `AsDataSet()`|✅ 正确（补充：扩展方法属解析包，DataSet 类型属 `System.Data`）|
|`IExcelDataReader` 继承 `IDataReader/IDataRecord`，是读取接口|NuGet 官方 Remarks|✅ 正确|
|`result.Tables[i]` 取表，`TableName` 表名，`Rows.Count/Columns.Count` 行/列数|CSDN《DataSet 对象获取列值、行列数、列名》多篇|✅ 正确|
|`table.Rows[i]` → `DataRow`；`row[j].ToString()` 取单元格（返回 object）|CSDN：`DataRow.Item[colIndex]`（Item 可省略）取值|✅ 正确（印证「先取行再取列、object 需 ToString」）|
|空表不出现在 `result.Tables` 遍历中|课程实测 + ExcelDataReader 仅返回含数据的 sheet|✅ 正确|
|解析库/脚本放 `Editor`、打包剥离、外部不可访问|承接「知识点补充第1课」已核验的 Unity Editor 文件夹规则|✅ 正确|
|DLL=动态链接库=代码集合|通用计算机概念 + C# 进阶回顾|✅ 正确|
|转二进制提升效率与安全|与二进制章节（第11课总结）已验证「三优」一致|✅ 内部自洽|

> **一句话总纲**：两课连成一条「Excel 配置读取」工具线——**先把官方 Excel 解析 DLL 导入 `Editor` 文件夹**（第2课：Excel 本质是带规则的数据、DLL 是拿来即用的代码库、解析属编辑器期工具故放 Editor），**再用三步固定套路读取数据**（第3课：`File.Open` 开文件流 → `ExcelReaderFactory.CreateOpenXmlReader` 造读取器 → `AsDataSet()` 转 DataSet，然后按「取表→取行→取列」拿单元格、`row[j].ToString()` 转值）；注意脚本也得在 Editor 下、读前关闭 Excel、空表自动跳过；最终目的是据表数据**自动生成数据结构类/容器类/二进制**，运行时直接读二进制——**比直接解析 Excel 更快、比明文 Excel 更安全**。