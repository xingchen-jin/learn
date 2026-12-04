> 📌 **课程主题**：Unity 中使用第三方库 **LitJson**（文稿语音识别常写作 "Late Jason / LateJson"）将 JSON 字符串反序列化为对象——`JsonMapper.ToObject` 两种重载、两大报错陷阱、三大能力优势 🎯 **核心目标**：掌握 `ToObject<T>` 泛型反序列化写法、理解 JsonData 弱类型访问、牢记「字典键必须为字符串」「自定义类必须有无参构造函数」两个必踩坑、会用 LitJson 直接读取数组/List/字典（对比 JsonUtility 需包裹） 🔎 **权威验证**：所有技术要点已对照 LitJSON 官网（litjson.net Quickstart）、博客园 JsonUtility↔LitJson 对比表及 CSDN 文库实测核验，详见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
LitJson反序列化
├── 一、基本方法：JsonMapper.ToObject（与 ToJson 对称）
│   ├── 重载A：非泛型 → 返回 JsonData（弱类型，索引器访问）
│   └── 重载B：泛型 ToObject<T> → 返回强类型对象 ⭐推荐
├── 二、两大核心陷阱（反序列化报错的根源）
│   ├── 陷阱①：Dictionary 的键必须是 string
│   └── 陷阱②：自定义类必须保留无参构造函数
├── 三、三大能力优势（对比 JsonUtility）
│   ├── 优势①：直接反序列化数组 / List（无需包裹类）
│   ├── 优势②：直接反序列化 Dictionary（键为 string）
│   └── 优势③：无需任何 [Serializable] 特性
└── 四、通用注意事项：UTF-8 编码 + 字段名严格一致
```

---

## 一、反序列化基本方法

反序列化是上节课 `JsonMapper.ToJson`（对象→字符串）的逆过程：**JSON 字符串 → 对象**。方法就是 `JsonMapper.ToObject`。

### 完整流程（读文件 → 转对象）

```csharp
using UnityEngine;
using System.IO;
using LitJson;                       // ← 必须引用命名空间

// ① 读取 JSON 文件中的字符串（路径与上节课序列化时一致）
string path = Application.persistentDataPath + "/MrTang2.json";
string jsonString = File.ReadAllText(path);

// ② 反序列化为对象（两种重载见下）
```

### 重载 A：非泛型 → 返回 JsonData（了解即可）

```csharp
// 返回值是 LitJson 自定义的通用类型 JsonData
JsonData data = JsonMapper.ToObject(jsonString);

// 用「索引器」以键值对形式访问，键是字符串（变量名）
print(data["name"]);   // "唐老师"
print(data["age"]);    // 18
```

|项目|说明|
|---|---|
|返回类型|`JsonData`——LitJson 内置的通用容器，可承载 JSON 支持的所有数据类型|
|访问方式|索引器 `data["键名"]`，对象用键名、数组用数字下标|
|取值注意|取出的仍是 `JsonData`，赋给具体类型需**强制转换**：`string s = (string)data["name"];`|
|缺点|要手写字符串键名、不能直接点出成员、易拼错——**不推荐日常使用**|

### 重载 B：泛型 `ToObject<T>` → 返回强类型对象 ⭐推荐

```csharp
// 泛型里填目标类型，直接返回强类型，可点语法访问
MrTang2 t2 = JsonMapper.ToObject<MrTang2>(jsonString);

print(t2.name);   // "唐老师"
print(t2.age);    // 18
```

> 🔑 **记忆**：`ToObject` 与序列化 `ToJson` 一一对称；日常一律用泛型 `ToObject<T>`，省去强转、可直接点成员。其余重载（自定义类型/自定义读取方式）了解即可。

### 两种重载对照

|重载|返回|访问|推荐度|
|---|---|---|:-:|
|`ToObject(string)`|`JsonData`|索引器 `data["k"]` + 强制转换|⚠️ 仅了解|
|**`ToObject<T>(string)`**|`T` 强类型|点语法 `obj.field`|⭐ **使用这个**|

---

## 二、两大核心陷阱（重点，报错几乎都是这两个）

用泛型 `ToObject<MrTang2>` 实测时，会连续撞到两个坑——这正是 LitJson 反序列化最重要的实践考点。

### 陷阱①：Dictionary 的键必须是 string

**报错**：`... 不是 Int32 类型`（文稿里的 "V61" 实为语音识别把键 `"1"` 听成了 V61）。

**根因链**：

```
JSON 规范：对象键必须是字符串（必须加双引号）
   ↓ 序列化时
C# 的 Dictionary<int, string> → 键 1,2 被自动写成 "1","2"
   ↓ 反序列化时
LitJson 读到键是字符串，但你用 int 类型去接收 → 类型不符 → 报错
```

**解决方案**：凡是要序列化/反序列化的字典，**键声明为 string**：

```csharp
public Dictionary<string, int> dic2;   // ✅ 键用 string 才能正常反序列化
// public Dictionary<int, string> dic; // ❌ int 键反序列化会报错，需注释或改类型
```

> 这与上节课「LitJson 序列化时键自动转 string」是同一个问题的两面：**写的时候键会变字符串，读的时候就只能用字符串接**。

### 陷阱②：自定义类必须有（空）无参构造函数

**报错**：`默认的构造函数不能够被找到`（指向 `Student2` 类）。

**根因**：

```
LitJson 反序列化时靠反射 new 一个实例 → 必须调用无参构造函数
   ↓
C# 规则：一旦你写了「有参构造函数」，编译器不再自动生成无参构造函数（被"顶掉"）
   ↓
Student2 只写了 Student2(int age, string name) → 没有无参构造 → new 失败 → 报错
```

**解决方案**：**手动补一个无参构造函数**，哪怕它是空的：

```csharp
public class Student2
{
    public int age;
    public string name;

    public Student2() { }                                  // ✅ 必须补上，保证存在
    public Student2(int age, string name)                  // 有参构造可保留
    {
        this.age = age;
        this.name = name;
    }
}
```

> 🔑 **为什么外层 `MrTang2` 没报错？**——因为它没写任何构造函数，编译器自带的默认无参构造仍在。**只有当你重定义了有参构造，才需要手动补无参构造。**

---

## 三、三大能力优势（对比 Unity 自带 JsonUtility）

这是 LitJson 相对 JsonUtility 的核心卖点，也是「为什么推荐 LitJson 读配置表」的答案。

### 优势①：直接反序列化数组 / List（顶层集合，无需包裹）

上节课 JsonUtility **不支持顶层数组**，必须用 `[Serializable]` 包裹类把数组装进对象成员。LitJson **可以直接读裸数组**：

```csharp
// role_info.json 本身就是纯数组结构 [{"HP":4,...},{"HP":2,...}, ...]
string jsonString = File.ReadAllText(
    Application.streamingAssetsPath + "/rowinfo.json");

// 直接用数组接 ✅
RollInfo2[] roles = JsonMapper.ToObject<RollInfo2[]>(jsonString);

// 或用 List 接 ✅（List 本质也是数组）
List<RollInfo2> list = JsonMapper.ToObject<List<RollInfo2>>(jsonString);
```

> Excel 转 JSON 工具产出的就是 `[{...},{...}]` 裸数组——用 LitJson 一行直接读，**省掉 JsonUtility 那层包裹类和改 JSON 结构的麻烦**，所以读配置表更推荐 LitJson。

### 优势②：直接反序列化 Dictionary

只要 JSON 是**键值一致**的对象结构，可直接用字典接：

```csharp
// dic.json: {"name1":1,"name2":2,"name3":3,"name4":4}
Dictionary<string, int> dicTest =
    JsonMapper.ToObject<Dictionary<string, int>>(jsonString);
```

> ⚠️ 前提：所有键都是字符串、所有值类型统一（这里全 `int`）。若用类接才要求字段名匹配；用字典接则要求键/值类型固定。

### 优势③：无需任何特性

反序列化目标类**不用加** `[System.Serializable]`、也不用 `[SerializeField]`——LitJson 纯靠反射认 `public` 成员。

### 对比总表（延续前两轮 LitJson 能力对照）

|能力|JsonUtility|LitJson|
|---|:-:|:-:|
|顶层数组/List|❌ 需包裹对象|✅ **直接读**|
|Dictionary|❌ 不支持|✅ 支持（键须 string）|
|是否需要特性|需 `[Serializable]`|❌ 不需要|
|私有字段|✅ `[SerializeField]` 可|❌ 不支持|
|null 对象|存成默认值对象|精确存 null|
|反序列化构造要求|不执行构造函数|**需要无参构造函数**|

---

## 四、通用注意事项

|注意|说明|
|---|---|
|**编码必须 UTF-8**|与 JsonUtility 一致；非 UTF-8 直接无法加载报错（前几轮已反复强调）|
|**字段名严格一致**|反序列化为类时，类的字段/属性名必须与 JSON 键名**一模一样**，否则该字段静默为默认值|
|**尾随逗号是致命伤**|JSON 末尾多加一个逗号 `{"a":1,}` → 解析失败。文稿特意演示：写枚举最后加逗号没事，**JSON 最后加逗号必报错**|

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|反序列化方法|`JsonMapper.ToObject<T>(jsonString)`，与 `ToJson` 对称|
|非泛型重载|`ToObject(json)` → `JsonData`，索引器 `data["k"]` + 强转，仅了解|
|泛型重载|`ToObject<T>` 直接返回强类型，⭐推荐使用|
|陷阱① 字典键|键必须 `string`，int 键反序列化报"不是 Int32"|
|陷阱② 无参构造|写了有参构造 → 手动补一个空无参构造，否则报"找不到默认构造函数"|
|优势① 集合|可直接读数组/List（JsonUtility 要包裹）|
|优势② 字典|可直接读 `Dictionary<string,T>`|
|优势③ 特性|不用加任何 `[Serializable]`|
|私有变量|❌ 读不到，只认 public|
|编码|必须 UTF-8|
|字段名|类字段名 = JSON 键名，差一个字就丢数据|

---

## ❌ 常见错误对照

|报错现象|问题所在|修复方法|
|---|---|---|
|`... 不是 Int32 类型`|字典用了 `int` 键|把字典键改成 `string`，或注释掉该字段|
|`默认的构造函数不能够被找到`|自定义类写了有参构造，无参构造被顶掉|手动补一个空 `public 类名(){}`|
|反序列化某字段为 null/0|类字段名与 JSON 键名不一致|严格对齐名称（大小写敏感）|
|JSON 解析报错但代码没错|JSON 末尾多写了逗号 `{},}`|删除尾随逗号|
|中文乱码 / 无法加载|文件编码非 UTF-8|用 Sublime/VS Code 另存为 UTF-8（无 BOM）|
|读私有字段为默认值|LitJson 不序列化私有字段|字段改为 `public`|

---

## 🔎 权威校验说明

|笔记要点|核验来源|结论|
|---|---|---|
|`JsonMapper.ToObject` 有泛型 `ToObject<T>` 与非泛型两种，非泛型返回 `JsonData`|LitJSON 官网 Quickstart 原文|✅ 正确|
|`JsonData` 是通用类型，索引器访问、取标量需强制转换 `(string)data[..]`|LitJSON 官网 Quickstart + 博客园示例|✅ 正确|
|LitJson 可直接反序列化为数组 / `List<T>`（顶层 `[]`）|博客园对比表："集合最外层：JsonUtility 必须对象 / LitJson 可数组"|✅ 正确|
|LitJson 支持字典，但键必须为 `string`|博客园对比表"键必须是 string" + RFC 8259（JSON 键须字符串）|✅ 正确|
|int 键反序列化报类型不符|JSON 键强制字符串 → int 接收失败，逻辑链成立|✅ 正确（文稿 "V61" 系键 `"1"` 的语音误识别）|
|反序列化自定义类需要无参构造函数|CSDN 文库"要求目标类型具备无参构造函数" + 博客园对比表|✅ 正确|
|有参构造会顶掉默认无参构造（C# 语言规则）|C# 规范：声明任一构造函数后不再合成默认无参构造|✅ 正确|
|未重写构造的外层类默认有无参构造、不报错|C# 默认构造函数规则|✅ 正确|
|LitJson 不需要 `[Serializable]` 特性|博客园对比表 LitJson 侧|✅ 正确|
|LitJson 不支持私有变量|博客园对比表"❌ 不支持私有变量"|✅ 正确|
|编码必须 UTF-8|与 JsonUtility 一致，前轮已验证|✅ 正确|
|尾随逗号导致解析失败|RFC 8259 语法（无 trailing comma 产生式）|✅ 正确（文稿特意举例）|

> **一句话总纲**：LitJson 反序列化就是 `JsonMapper.ToObject<T>(json)` 一行还原对象（泛型版，比 JsonData 索引器方便得多）；**两大必踩坑**——字典键只能是 `string`（int 键会报"不是 Int32"）、自定义类一旦写了有参构造就必须手动补空无参构造；**三大优势**让它比 JsonUtility 更值得用于读配置表——能直接吃裸数组/List、能直接装字典、不用贴任何特性。其余仍是老规矩：UTF-8 编码、字段名严格对齐、别留尾随逗号。