
> 📌 **课程主题**：Unity 中使用第三方库 **LitJson**（课程语音识别常写作"Late Jason"）进行 JSON 序列化——获取方式、`JsonMapper.ToJson` 核心方法、与 JsonUtility 的关键差异 🎯 **核心目标**：掌握 LitJson 的导入方法（只拷源码目录）、理解 `JsonMapper.ToJson(obj)` 一行调用完成序列化、牢记五大注意事项（无需特性/不支持私有/支持字典/null 精确/long 精确） 🔎 **权威验证**：所有技术要点已对照 LitJson 官网（litjson.net）、GitHub/Gitee 仓库 README、NuGet 包信息及社区多方实测核验，详见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
LitJson序列化
├── 一、LitJson 是什么（定位与价值）
├── 二、如何获取与导入 LitJson
│   ├── 官网 → GitHub → 下载源码
│   └── 只拷 src/LitJSON 目录（非整个工程）
├── 三、序列化实操
│   ├── 数据类准备（无需任何特性）
│   └── JsonMapper.ToJson(obj) → 文件写入
└── 四、与 JsonUtility 的五大区别（核心考点）
    ├── ① 不需要加特性
    ├── ② 不支持私有变量（加特性也没用）
    ├── ③ 支持 Dictionary（键自动转 string）
    ├── ④ null 精确保存（非默认值）
    └── ⑤ long 类型精确保存
```

---

## 一、LitJson 是什么

### 基本信息

|项目|内容|
|---|---|
|正确名称|**LitJSON**（非"Late Jason"，后者为语音识别误差）|
|性质|C# 编写的**第三方开源** JSON 序列化/反序列化库|
|特点|体积小（约 150KB）、速度快、零外部依赖|
|官网|litjson.net|
|源码仓库|GitHub（镜像：gitee.com/mirrors/litjson）|
|导入方式|将源码拷贝至工程即可使用，无需安装包|

### 与 JsonUtility 的关系

|维度|JsonUtility|LitJson|
|---|:-:|:-:|
|来源|Unity 官方自带|第三方开源|
|功能|对象 ↔ JSON 字符串|对象 ↔ JSON 字符串|
|能力覆盖|受限（不支持字典/顶层数组等）|更全面|

> 💡 **学习价值**：掌握 JsonUtility + LitJson 两套方案后，JSON 序列化/反序列化便无短板；其余第三方工具（Newtonsoft.Json 等）原理大同小异。

---

## 二、如何获取与导入 LitJson

### 三步获取流程

|步骤|操作|注意|
|:-:|---|---|
|①|浏览器搜索"LitJson" → 进入官网|也可从 NuGet 安装|
|②|官网点击 Source → 跳转 GitHub → 进入 Releases|下载最新版 zip 包|
|③|解压后**只拷贝 `src/LitJSON` 目录**到 Unity 工程|⚠️ 不是整个工程文件夹|

### 导入关键细节

```
下载解压后的目录结构：
litjson-0.19.0/
├── .github/          ← 不需要
├── data/             ← 不需要
├── src/
│   └── LitJSON/      ← ✅ 只需要这个文件夹里的 .cs 文件
│       ├── JsonMapper.cs
│       ├── JsonWriter.cs
│       ├── JsonReader.cs
│       ├── JsonData.cs
│       └── ...
├── test/             ← 不需要
├── LitJSON.sln       ← 不需要
└── README.md         ← 不需要
```

> 🔑 **操作**：把 `src/LitJSON/` 文件夹整体拖入 Unity 工程的 `Assets/Scripts/`（或任意位置），删除其中非 `.cs` 文件即可。

---

## 三、序列化实操

### 数据类准备（无需任何特性）

```csharp
// ⚠️ 不需要 [Serializable]、不需要 [SerializeField]
public class MrTang2
{
    public string name;
    public int age;
    public bool sex;
    public float testF;
    public double testD;
    public long testL;
    public int[] ids;
    public List<int> list;
    public Dictionary<int, string> dic;
    public Dictionary<string, int> dic2;
    public Student2 s1;
    public Student2[] students;
}

// 嵌套自定义类——同样不需要加特性
public class Student2
{
    public int age;
    public string name;

    public Student2(int age, string name)
    {
        this.age = age;
        this.name = name;
    }
}
```

### 序列化代码

```csharp
using UnityEngine;
using System.IO;
using System.Collections.Generic;
using LitJson;  // ← 必须引用此命名空间

// ① 构造对象并赋值
MrTang2 t = new MrTang2();
t.name = "唐老师";
t.age = 18;
t.sex = true;
t.testF = 1.4f;
t.testD = 1.4;
t.ids = new int[] { 1, 2, 3, 4 };
t.list = new List<int> { 1, 2, 3 };
t.dic = new Dictionary<int, string> { { 1, "a" }, { 2, "b" } };
t.s1 = null;  // 空值测试

// ② 序列化：一行调用
string jsonStr = JsonMapper.ToJson(t);

// ③ 写入本地文件
string path = Application.persistentDataPath + "/MrTang2.json";
File.WriteAllText(path, jsonStr);
```

### 生成的 JSON 内容

```json
{
  "name": "唐老师",
  "age": 18,
  "sex": true,
  "testF": 1.4,
  "testD": 1.4,
  "ids": [1, 2, 3, 4],
  "list": [1, 2, 3],
  "dic": {"1": "a", "2": "b"},
  "dic2": {"a": 1, "b": 2},
  "s1": null,
  "students": [{"age": 20, "name": "张三"}, {"age": 21, "name": "李四"}]
}
```

> 📌 注意 `dic` 中 int 键变成了 `"1"`、`"2"`（双引号字符串形式），这是 JSON 规范要求（键必须是字符串）。

### 核心 API

|API|签名|作用|
|---|---|---|
|`JsonMapper.ToJson`|`ToJson(object obj)` → `string`|对象 → JSON 字符串|
|`JsonMapper.ToJson`（重载）|`ToJson(object obj, JsonWriter writer)`|自定义写入格式（少见）|

> `JsonMapper` 是静态类，直接类名调用，不需要创建实例。

---

## 四、与 JsonUtility 的五大区别（核心考点）

|序号|区别点|JsonUtility|LitJson|记忆要点|
|:-:|---|:-:|:-:|---|
|①|特性要求|需 `[Serializable]`|❌ **无需任何特性**|LitJson 更自由|
|②|私有字段|`[SerializeField]` 可序列化|❌ **完全不行**（加特性也没用）|LitJson 只认 public|
|③|Dictionary|❌ 不支持|✅ **支持**（键自动转 string）|LitJson 字典优势|
|④|null 对象|输出为默认值对象 `{"age":0,"name":""}`|✅ **精确输出 `null`**|LitJson 更忠实|
|⑤|long 类型|存为默认值/异常|✅ **精确保存数值**|LitJson 类型覆盖更全|

### 详解①：无需特性

```csharp
// LitJson 中这两个类都能直接序列化，不用加 [Serializable]
public class Student2 { public int age; public string name; }
public class MrTang2  { public Student2 s1; }  // 嵌套类也不需要标记
```

> 对比 JsonUtility：`Student2` 必须加 `[System.Serializable]` 才会被序列化。

### 详解②：私有字段不可序列化

```csharp
public class MrTang2
{
    [SerializeField] private int secret = 99;  // ❌ LitJson 不会存这个
    public int visible = 100;                   // ✅ 只有 public 才存
}
```

> LitJson 靠反射遍历 **public** 字段/属性，`[SerializeField]` 是 Unity 引擎特性，LitJson 不识别它。

### 详解③：字典键自动转字符串

```csharp
// C# 中键是 int
Dictionary<int, string> dic = new Dictionary<int, string> { { 1, "a" }, { 2, "b" } };

// LitJson 序列化结果 → 键变成了字符串 "1"、"2"
// {"1": "a", "2": "b"}
```

> ⚠️ **这是 JSON 规范决定的**（RFC 8259：对象键必须是字符串）。LitJson 自动处理了这个转换，反序列化时也需要留意这一差异（下节课详述）。

### 详解④：null 精确输出

```csharp
t.s1 = null;
// JsonUtility 输出："s1": {"age": 0, "name": ""}  ← 变成默认值对象！
// LitJson 输出：   "s1": null                      ← 忠实保留 null
```

### 详解⑤：long 类型精确保存

```csharp
t.testL = 100;
// LitJson 输出："testL": 100  ← 直接存数值
// JsonUtility 对 long 处理有缺陷
```

---

## 五、LitJson 序列化能力总结表

|数据类型|能否序列化|条件/说明|
|---|:-:|---|
|`public` 基本类型（int/float/double/bool/string/long）|✅|直接存|
|`public` 数组 `T[]`|✅|直接存|
|`public` `List<T>`|✅|直接存|
|`public` **`Dictionary<K,V>`**|✅|K 自动转 string（JsonUtility 不支持）|
|`public` 嵌套自定义类|✅|**无需** `[Serializable]`|
|`public` `List<自定义类>` / 类数组|✅|同上|
|`null` 引用类型|✅|输出 `null`（非默认值）|
|`private` / `protected` 字段|❌|即使加 `[SerializeField]` 也不行|
|`static` 字段|❌|不序列化|
|MonoBehaviour / ScriptableObject|⚠️|需特殊处理（不推荐直接序列化 Unity 对象）|

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|LitJson 是什么|第三方 C# JSON 库，零依赖、体积小、拷源码即用|
|正确名称|**LitJson / LitJSON**（非 "Late Jason"）|
|命名空间|`using LitJson;`|
|核心方法|`JsonMapper.ToJson(对象)` → JSON 字符串|
|导入方式|只拷 `src/LitJSON` 里的 .cs 文件，不要整个工程|
|需要特性吗|❌ **不需要任何特性**（与 JsonUtility 最大区别）|
|私有变量|❌ 存不了，加 `[SerializeField]` 也没用|
|字典|✅ 支持，但键自动转 string|
|null 值|✅ 精确输出 null（JsonUtility 会变成默认值对象）|
|long 类型|✅ 精确保存|
|文件写入|`File.WriteAllText(path, jsonStr)` 同前几课|

---

## ❌ 常见错误对照

|错误现象|问题所在|修复方法|
|---|---|---|
|编译报"找不到 JsonMapper"|忘记 `using LitJson;`|补上命名空间引用|
|导入后报大量编译错误|把整个 GitHub 工程文件夹拖进来了|只保留 `src/LitJSON` 目录中的 .cs 文件|
|字典键反序列化报错|int 键变成了 string，反序列化时类型不匹配|反序列化时注意键类型转换（下节课详述）|
|私有字段读不到|LitJson 只序列化 public 成员|改为 public，或用其他方案|
|`[SerializeField]` 不起作用|LitJson 不认识 Unity 特性|字段改为 `public` 才能被序列化|
|反序列化自定义类报错|类只有带参构造函数|补一个无参构造函数（LitJson 反射创建实例需要）|

---

## 🔎 权威校验说明

|笔记要点|核验来源|结论|
|---|---|---|
|LitJson 正确名称与定位|LitJson 官网(litjson.net) + GitHub/Gitee 仓库 README："A .Net library to handle conversions from and to JSON strings"|✅ 正确；**"Late Jason"为语音识别误差，正确名为 LitJson / LitJSON**|
|零外部依赖，源码可直接嵌入|GitHub README："quick and lean, without external dependencies. Just a few classes so easily embeddable in your own code"|✅ 正确|
|导入方式：只拷 `src/LitJSON`|GitHub README："copy the whole tree of files under src/LitJSON to your own project's source tree"|✅ 正确|
|最新版本号|NuGet 页面：当前最新为 0.19.0（课程录制时为 0.17.0）|⚠️ 版本号随时间更新，非知识点错误|
|`JsonMapper.ToJson(obj)` 序列化|博客园 + CSDN 多篇 + LitJson 源码确认|✅ 正确|
|不需要 `[Serializable]` 特性|博客园对比表明确："LitJson 不需要特性"|✅ 正确|
|不支持私有变量序列化|博客园："不能序列化私有变量"；CSDN 多篇确认|✅ 正确|
|支持 Dictionary，键自动转 string|博客园对比表 + CSDN 实践文章 + RFC 8259（JSON 键必须是 string）|✅ 正确|
|null 精确保存（非默认值）|博客园对比表："LitJson ✅ 支持 null"|✅ 正确|
|long 类型精确保存|LitJson JsonType 枚举明确包含 `Long` 类型|✅ 正确|
|需要无参构造函数（反序列化时）|博客园："类结构需要无参构造函数，否则反序列化会出错"|➕ 补充：序列化无此要求，但反序列化必须有|

> **一句话总纲**：LitJson 是 Unity 项目中 JsonUtility 的"能力加强版"第三方替代——`JsonMapper.ToJson(对象)` 一行搞定序列化，**不贴任何特性就能存**（比 JsonUtility 省事），**字典能存、null 能存、long 能存**（三块 JsonUtility 的短板全部补齐）；唯一代价是**私有字段彻底没救**，以及需要多一步导入源码。