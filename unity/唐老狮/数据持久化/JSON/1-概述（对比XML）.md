> 📌 **课程主题**：Unity 数据持久化系列第三部分——JSON 格式的概念定位、与 XML 的异同对比、课程学习路线总览 🎯 **核心目标**：理解 JSON 是什么（全称/定位/优势）、掌握 JSON 与 XML 的三大相同点和两大不同点、明确本课的学习路径与最终实践目标（JsonMgr 管理器）

---

## 🗺️ 知识全景图

```
JSON概述
├── 一、知识回顾：数据持久化 & 文件后缀
├── 二、JSON 是什么（全称、定位、优势）
├── 三、JSON 与 XML 的异同
├── 四、学习内容路线
└── 五、最终实践目标：JsonMgr 管理器
```

---

## 一、知识回顾（前置铺垫）

### 1.1 什么是数据持久化

|术语|定义|通俗理解|
|---|---|---|
|**数据持久化**|将内存中的**数据模型** ↔ **存储模型** 相互转换的统称|游戏「存盘」：内存 → 硬盘（存），硬盘 → 内存（取）|

```
游戏运行时
   │
   ├── 代码声明的变量 → 分配在「内存」中
   │                        ↕ 持久化操作
   └── 游戏停止后 → 内存释放，数据丢失！
                            ↓ 解决方案
                     将数据写入「硬盘」保存
```

> 💡 本课程已学过的持久化方式：`PlayerPrefs`（第一部分）→ `XML`（第二部分）→ **`JSON`（第三部分，本课）**

### 1.2 如何理解不同后缀的文件

|要点|说明|
|---|---|
|后缀名决定了文件格式|软件根据后缀判断类型，以特定解析规则打开|
|后缀是**人为制定的规则**|可以有无数种，支持自定义|
|常见后缀举例|`.cs`(代码)、`.mp3`(音频)、`.png`(图片)、`.fbx`(模型)、`.xml`/`.json`(数据交换)|

---

## 二、JSON 是什么

### 全称与发音

|项目|内容|
|---|---|
|英文全称|**J**ava**S**cript **O**bject **N**otation|
|中文译名|JavaScript 对象表示法（亦常译作"对象简谱"）|
|发音|/ˈdʒeɪsən/（"杰森"）|
|文件后缀|`.json`|

### 核心定位

> JSON 是一种**国际通用的轻量级数据交换格式**。

- 语法**源自** JavaScript 的对象字面量（ECMAScript 子集）
- 设计上**完全独立于编程语言**（language-independent）
- 几乎所有主流语言都原生支持 JSON 解析

### 主要用途

|场景|说明|
|---|---|
|网络通讯传输数据|RESTful API、前后端数据交换的事实标准|
|本地数据存储与读取|配置文件、游戏存档（本课重点）|

### 核心优势（json.org 原文定义）

```
JSON is easy for humans to read and write.
JSON is easy for machines to parse and generate.
```

- ✅ 易于**人**阅读和编写
- ✅ 易于**机器**解析和生成
- ✅ 有效提升网络传输效率

### 文件示例

```json
{
    "name": "唐老师",
    "age": 18,
    "student": [
        {"name": "小红", "age": 16},
        {"name": "小明", "age": 15}
    ],
    "home": {"address": "成都", "street": "春熙路"},
    "son": null
}
```

> 📌 一眼看出：键值对结构、嵌套灵活、可读性强。

---

## 三、JSON 与 XML 的异同

### 共同点（三条）

|序号|相同点|说明|
|:-:|---|---|
|1|**都是纯文本**|本质上就是文本文件，可用任何文本编辑器打开|
|2|**都有层级结构**|XML 是树形结构，JSON 是键值对 + 数组结构|
|3|**都具有描述性**|看文本内容就能理解它存的是什么数据|

### 不同点（两条）

|序号|不同点|JSON 的优势|
|:-:|---|---|
|1|**配置更简单**|无繁琐标签闭合，语法极简（`{}` `[]` `:` `,` 五种符号搞定）|
|2|**某些情况下读写更快速**|文件体积比 XML 小 30–50%，解析速度快 2–5 倍|

### 为什么还要学 XML？

> 💡 虽然 JSON 逐渐取代了 XML 的许多场景，但**仍有领域在用 XML**（如 SOAP 协议、Office 文件格式 `.docx`、SVG 图形、配置文件等）。不学 XML，遇到时便无法处理。**两者都需掌握。**

---

## 四、学习内容路线

|模块|内容|说明|
|---|---|---|
|格式配置|JSON 文件的语法规则|学会怎么写 JSON|
|数据转换|Excel → JSON|把策划配置表转为 JSON|
|读写存储|C# 读取/存储 JSON 的两种方式|Unity 自带 `JsonUtility` vs 第三方 `LitJson`|
|实践项目|JsonMgr 管理器类|单例封装，提供 SaveData / LoadData|

> **学习模式**（课程一贯套路）：理论 → 习题 → 实践

### 学习意义

1. **多了一种存储和传输数据的选择**
2. **多了一种配置数据的方法**（后续结合 UGUI 第三部曲实战）

---

## 五、最终实践目标：JsonMgr 管理器

课程结束时要完成一个**全局 JSON 管理类**，把序列化/反序列化收敛成两行调用：

```csharp
// 存储
JsonMgr.Instance.SaveData(对象, "文件名", JsonType.LitJson);

// 读取
T result = JsonMgr.Instance.LoadData<T>("文件名", JsonType.LitJson);
```

### 核心代码结构（预告）

```csharp
public enum JsonType
{
    JsonUtility,   // Unity 自带
    LitJson,       // 第三方库（默认推荐）
}

public class JsonMgr
{
    // 饿汉式单例
    private static JsonMgr instance = new JsonMgr();
    public static JsonMgr Instance => instance;
    private JsonMgr() { }

    // 存储方法
    public void SaveData(object data, string fileName, 
                         JsonType type = JsonType.LitJson) { ... }

    // 读取方法
    public T LoadData<T>(string fileName, 
                         JsonType type = JsonType.LitJson) { ... }
}
```

> 🔑 **与上节课 XmlDataMgr 的对比**：结构完全对称（单例 + 存 + 取），但 JSON 序列化更简洁，且通过 `JsonType` 枚举支持**两套实现可切换**。

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|JSON 全称|JavaScript Object Notation（对象表示法）|
|定位|国际通用、轻量级、**语言无关**的数据交换格式|
|核心优势|人易读写 + 机器易解析 + 传输效率高|
|与 XML 相同点|纯文本 / 有层级 / 有描述性|
|与 XML 不同点|JSON 更简单、（某些情况）更快|
|两种 C# 读写方式|`JsonUtility`（Unity 自带）/ `LitJson`（第三方）|
|最终实践|`JsonMgr` 单例，提供 SaveData + LoadData|

---

## ❌ 易混淆对照

|错误理解|正确说法|
|---|---|
|"JSON 只能用于 JavaScript"|❌ 语法**源自** JS，但设计目标从第一天起就是**语言无关**的（RFC 4627 原文："language-independent"）|
|"JSON 完全取代了 XML"|❌ XML 在 SOAP、Office、SVG 等场景仍有不可替代地位|
|"JSON 比 XML 快"（无条件）|⚠️ 在"某些情况下"——因为 JSON 体积更小、解析器更简单；但 XML 的 Schema 校验、命名空间等能力 JSON 不具备|
|"JSON 支持注释"|❌ RFC 明确排除注释（`//` 和 `/* */` 均非法）|
|"JSON 键名可以不加引号"|❌ 标准 JSON 要求键名**必须**用双引号包裹|

---

## 🔎 权威校验说明

| 笔记要点                               | 核验来源                                                                                      | 结论                                                                                                                    |
| ---------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| 最初为 JavaScript 服务                  | RFC 4627："derived from the object literals of JavaScript"                                 | ⚠️ **需精确化**：语法**源自** JavaScript，但 RFC 同时明确其设计目标为 **"language-independent"**（语言无关）。老师的表述指"起源"层面，不意味着"仅限"JavaScript 使用。 |
| JSON 不支持注释                         | RFC 8259 / RFC 7159 明确排除                                                                  | ➕ 补充：课中未提及但属常见坑                                                                                                       |
