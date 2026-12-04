> 📌 **课程主题**：Unity 数据持久化之 JSON 部分的收官总结课——把前几课零散学的两种 JSON 序列化方案（`JsonUtility` / `LitJson`）做系统性横向对比，并给出选型建议 🎯 **核心目标**：牢记两者的**三条相同点**与**七条不同点**，理解「按实际需求选、个人推荐 LitJson」的结论，形成 JSON 方案选型的完整心智地图 🔎 **权威验证**：所有对比结论已对照 CSDN、博客园多篇独立对比专文逐条核验，全部成立；文稿中的语音识别误差（late Jason / c reliable / zero lazy field）已纠正，详见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
JsonUtility vs LitJson 对比总结
├── 一、相同点（3 条）—— 都能干什么
│   ├── ① 都用于 JSON 序列化与反序列化
│   ├── ② JSON 文档编码都必须是 UTF-8
│   └── ③ 都通过静态类调用方法
├── 二、不同点（7 条）—— 到底差在哪（本课核心）
│   ├── ① 内置 vs 第三方
│   ├── ② 自定义类要不要加特性
│   ├── ③ 私有的变量能不能存
│   ├── ④ 字典支不支持
│   ├── ⑤ 数据集合能不能直接反序列化
│   ├── ⑥ 要不要无参构造函数
│   └── ⑦ 空对象存 null 还是默认值
└── 三、如何选择 —— 按需求；个人推荐 LitJson
```

---

## 〇、先认清两位"选手"

||JsonUtility|LitJson|
|---|---|---|
|正确名称|`JsonUtility`|**LitJson / LitJSON**（文稿"late Jason"、"listen 3"均为语音误识别）|
|身份|Unity **引擎自带**|**第三方开源**库|
|调用入口|静态类 `JsonUtility`|静态类 `JsonMapper`（文稿"Jason mapper"）|
|序列化方法|`JsonUtility.ToJson(对象)`|`JsonMapper.ToObject` 的逆——`JsonMapper.ToJson(对象)`|
|反序列化方法|`JsonUtility.FromJson<T>(字符串)`|`JsonMapper.ToObject<T>(字符串)`|
|使用前|开箱即用|需下载源码导入 + `using LitJson;`|

> 💡 一句话定调：两者功能目标完全一致，差别在「便利性与能力边界」的取舍。

---

## 一、相同点（三条）

|序号|相同点|说明|
|:-:|---|---|
|①|**都用于 JSON 的序列化与反序列化**|序列化：内存类对象 → JSON 字符串 → 存本地硬盘；反序列化：硬盘 JSON 字符串 → 还原为类对象 → 存内存供游戏运行时使用|
|②|**JSON 文档编码格式必须为 UTF-8**|非 UTF-8 时解析／反序列化会失败（前几课反复强调的铁律，两者通用）|
|③|**都通过静态类进行方法调用**|`JsonUtility` 直接类名调用；`LitJson` 通过 `JsonMapper` 静态类调用，但需先导入其代码（官网 / GitHub 下载）|

> 🔑 相同点本质是「它们干的是同一件事」——差异全部体现在**怎么做、能做到什么程度**。

---

## 二、不同点（七条，本课绝对核心）

> 老师原话：「重要的其实在不同点上。」七条逐一拆解如下。

|序号|对比维度|JsonUtility|LitJson|
|:-:|---|---|---|
|①|**来源 / 引用**|Unity **自带**，无需导入|**第三方**，需下载源码并 `using LitJson;`|
|②|**自定义类是否加特性**|**需要** `[System.Serializable]`|**不需要**任何特性|
|③|**私有变量能否序列化**|**支持**，但字段要加 `[SerializeField]`|**不支持**私有变量（加特性也没用）|
|④|**字典 Dictionary**|**不支持**|**支持**，但键只能是 **string**|
|⑤|**数据集合（数组/字典）直接反序列化**|**不能**直接读，数组需自定义类包裹|**能**直接用数组 / List / Dictionary 装载|
|⑥|**无参构造函数要求**|**不要求**|**强制要求**，没有则反序列化报错|
|⑦|**空对象（null）存储**|存为该类型的**默认值**|**准确存为 null**|

### 逐条详解

**① 内置 vs 第三方**：`JsonUtility` 在 `UnityEngine` 命名空间，开箱即用；`LitJson` 必须把 `src/LitJSON` 源码拷进工程、引用命名空间才能用。

**② 特性标注 `[Serializable]`**：当一个类**把另一个自定义类作为成员变量**时——

- `JsonUtility`：那个被嵌套的自定义类**必须**加 `[System.Serializable]`（文稿"c reliable"即此特性的语音误识别），否则存不进去。
- `LitJson`：纯靠反射识别 public 成员，**无需贴任何标签**。

**③ 私有字段**：

- `JsonUtility`：默认只存 public，但给私有／保护字段加 `[SerializeField]`（文稿"zero lazy field"即此特性误识别）后可序列化。
- `LitJson`：只认 public，私有字段**彻底无能为力**。

> 这是两者「一对一错」的互补点——JsonUtility 在私有字段上反而更强。

**④ 字典**：

- `JsonUtility`：字典字段直接消失，不支持。
- `LitJson`：支持，但受 JSON 规范约束（RFC 8259：键必须是字符串），**键只能是 string**。若用 `int` 键，序列化时会被写成 `"1"`、`"2"`，反序列化时类型不符**会报错**。

**⑤ 数据集合**：JSON 最外层是 `[ ]`（裸数组，Excel 转 JSON 工具常产出这种）时——

- `JsonUtility`：`FromJson<List<T>>` 直接报错，必须自建一个 `[Serializable]` 包裹类把数组装进成员。
- `LitJson`：可直接 `ToObject<T[]>` / `ToObject<List<T>>` / `ToObject<Dictionary<string,T>>`，**省掉包裹层**。

> 注意：用字典装载时，对象里的键值类型必须统一、键只能是同一类型。

**⑥ 无参构造函数**：

- `JsonUtility`：反序列化时**不执行构造函数**，所以无参构造可有可无。
- `LitJson`：反序列化靠反射 `new` 实例，**必须有 public 无参构造函数**。一旦你写了有参构造，编译器不再自动补无参构造，需**手动补一个空构造**。

**⑦ 空对象**：引用类型字段为 `null` 时——

- `JsonUtility`：输出 `{"age":0,"name":""}` 这样的**默认值对象**。
- `LitJson`：忠实输出 `null`。

---

## 三、如何选择

> 原则一句话：**根据实际需求来选择**。但老师的**个人建议是优先用 LitJson**。

### 推荐 LitJson 的四大理由

|理由|对应优势|
|---|---|
|不用加特性，**减少代码量**|不同点 ②|
|**支持字典**，使用更方便|不同点 ④|
|**支持直接反序列化为数据集合**（数组/字典），无需自定义包裹类|不同点 ⑤|
|存储空对象时**更准确**（存 null）|不同点 ⑦|

### 但 LitJson 也有代价（别忘了）

|代价|说明|
|---|---|
|私有字段无能为力|需要存私有变量时，反而得靠 JsonUtility 的 `[SerializeField]`|
|多一步导入|第三方库需下载源码、引用命名空间|
|反序列化要无参构造|自定义类若重写了有参构造，必须手动补无参构造|
|字典键只能是 string|int 键反序列化会报错|

> 💡 **更完整的选型心智**：不是"永远用 LitJson"，而是"多数配置/存档场景用 LitJson，遇到必须序列化私有字段的场景才考虑 JsonUtility"。其余第三方（Newtonsoft.Json 等）原理也大同小异，掌握这两套即可无短板。

---

## 📋 复习速查卡（七异口诀）

|序号|维度|记法|
|:-:|---|---|
|①|来源|**自带 vs 第三方**|
|②|特性|**JU 要盖 Serializable，LJ 不用**|
|③|私有|**JU 能存（加 SerializeField），LJ 不能**|
|④|字典|**JU 没有，LJ 有（键须 string）**|
|⑤|集合|**JU 要包裹，LJ 直接读**|
|⑥|构造|**JU 不管，LJ 要无参**|
|⑦|null|**JU 存默认值，LJ 存 null**|

> **记忆主线**：JsonUtility 是「引擎亲儿子但功能偏窄」，LitJson 是「外援但更全能省事」——除了「私有字段」这一格 JsonUtility 反超，其余六项 LitJson 均更宽松好用。

---

## ❌ 易混淆 / 易错对照

|错误印象|正确说法|
|---|---|
|"LitJson 支持私有变量"|❌ LitJson 只认 public，私有字段存不了也读不了|
|"LitJson 字典随便用 int 键"|⚠️ 序列化能写，但**反序列化 int 键会报错**，键必须 string|
|"JsonUtility 完全不如 LitJson"|❌ 私有字段序列化这一点 JsonUtility 反而更强（靠 `[SerializeField]`）|
|"LitJson 类有没有无参构造都行"|❌ 反序列化**强制要求**无参构造函数，缺了就报错|
|"两者存的 null 一样"|❌ JsonUtility 把 null 变成默认值对象，LitJson 精确保留 null|
|"late Jason / listen 3 / c reliable / zero lazy field"|均为语音误识别，正确为 **LitJson / JsonMapper / [Serializable] / [SerializeField]**|

---

## 🔎 权威校验说明

|笔记要点|核验来源|结论|
|---|---|---|
|三条相同点（用途一致 / UTF-8 / 静态类调用）|CSDN 课程系列笔记「相同点」三条完全对应|✅ 正确|
|不同点①：JsonUtility 自带、LitJson 第三方需引用命名空间|CSDN 对比表 + 博客园对比表|✅ 正确|
|不同点②：JsonUtility 需 `[Serializable]`，LitJson 不需要|三源一致|✅ 正确|
|不同点③：JsonUtility 加 `[SerializeField]` 可存私有，LitJson 不支持私有|三源一致|✅ 正确；文稿"zero lazy field"系 `[SerializeField]` 误识别，已纠正|
|不同点④：JsonUtility 不支持字典，LitJson 支持但键须 string|三源一致 + RFC 8259（JSON 键必须字符串）|✅ 正确|
|不同点⑤：JsonUtility 顶层集合需包裹，LitJson 可直接读数组/List/字典|博客园示例代码逐条印证|✅ 正确|
|不同点⑥：JsonUtility 反序列化不执行构造，LitJson 需无参构造|三源一致|✅ 正确|
|不同点⑦：JsonUtility 空对象存默认值，LitJson 准确存 null|三源一致|✅ 正确|
|选型建议：推荐使用 LitJson（省事、支持字典与集合、null 准确）|博客园直接标注"JsonUtility 不推荐 / LitJson 推荐使用"|✅ 正确，与主流社区意见一致|

> **一句话总纲**：JsonUtility 与 LitJson 干同一件事（都是 JSON 双向转换、都要 UTF-8、都用静态类），但在七个维度此消彼长——LitJson 赢在「不贴特性、支持字典、能直接读集合、null 准确」，JsonUtility 只在「私有字段序列化」一格扳回；因此老师结论是**多数场景优先用 LitJson**，遇到要存私有字段再考虑 JsonUtility。