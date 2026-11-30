> 📌 **课程主题**：在 `XmlDataMgr`（数据管理类，单例模式）中封装 XML 的「存储 SaveData」与「读取 LoadData」两个通用接口，把前几课的序列化/反序列化收敛为「一行调用」 🎯 **核心目标**：掌握单例封装思想、`GetType()` 反射自动取类型、读取时的「三级路径兜底」策略（持久化目录 → 随包目录 → 反射新建对象） 🔎 **权威验证**：所有技术要点已对照 Microsoft Learn 与 Unity 社区资料核验，含一处 Android 平台局限，详见文末「权威校验说明」

---

## 🗺️ 知识全景图

```
存储与读取功能实现（XmlDataMgr 单例类）
├── 一、设计定位：把 API 收敛成两个方法
├── 二、单例模式（Instance 懒汉式）
├── 三、SaveData —— 存储三步法
├── 四、LoadData —— 读取 + 三级路径兜底
├── 五、综合测试：一个类装下所有数据类型
└── 六、与 PlayerPrefs 的对比优势
```

---

## 一、设计定位

前面几课分别学了序列化（存）和反序列化（取）的散点 API。本课的任务是把它们**封装进一个全局数据管理类**，让游戏里任何对象想存想取，都只需一行调用：

```csharp
XmlDataMgr.Instance.SaveData(对象, "文件名");   // 存
object o = XmlDataMgr.Instance.LoadData(类型, "文件名");  // 取
```

> 🔑 **本质**：这是一个「工具类 / 数据管理单例」，是整个存档系统的门面。类名源码中为 `XmlDataMgr`（早期讲法也称 XmlDataManager，指同一个东西）。

---

## 二、单例模式（懒汉式）

全工程只需**一个**数据管理器实例，故用单例：

```csharp
public class XmlDataMgr
{
    private static XmlDataMgr _instance;        // 唯一实例，私有静态字段
    public static XmlDataMgr Instance
    {
        get
        {
            if (_instance == null)              // 第一次访问时才创建
                _instance = new XmlDataMgr();
            return _instance;
        }
    }

    private XmlDataMgr() { }                    // 构造函数私有 → 外部不能 new
}
```

|设计点|作用|
|---|---|
|`private` 构造函数|禁止外部 `new XmlDataMgr()`，确保实例唯一|
|`static Instance` 属性|提供全局唯一访问入口|
|`if (_instance == null)`|**懒加载**——用到才创建，不浪费内存|

> 💡 调用方式永远是 `XmlDataMgr.Instance.xxx`，不必自己创建对象。

---

## 三、SaveData —— 存储三步法

**思路**：定路径 → 开写入流（using）→ 用翻译机序列化。类型不用外部传，靠 `data.GetType()` 自动取。

```csharp
public void SaveData(object data, string fileName)
{
    // ① 路径：可读可写的持久化目录 + 文件名 + .xml 后缀
    string path = Application.persistentDataPath + "/" + fileName + ".xml";

    // ② 用 using 包住写入流，结束自动释放
    using (StreamWriter sw = new StreamWriter(path))
    {
        // ③ 翻译机：类型 = 传入对象的实际类型（反射 GetType 自动得到）
        XmlSerializer xs = new XmlSerializer(data.GetType());
        xs.Serialize(sw, data);     // 写入：流 + 对象
    }
}
```

### 关键新知识点：`data.GetType()`

|写法|来源|含义|
|---|---|---|
|`data.GetType()`|`object` 类的实例方法|在运行时取得**这个对象实际是什么类型**|
|`typeof(X)`|C# 关键字（编译期）|写死取 X 的类型|

> 🔑 **妙处**：`SaveData` 参数是 `object`（万物之父），可以接收**任意类**的对象；用 `GetType()` 让方法自己识别「到底要序列化哪种类型」，无需调用方额外传类型 → 一个方法通吃所有对象。

---

## 四、LoadData —— 读取 + 三级路径兜底

读取类型**无法**从对象反推（这里没有现成对象，只有类型信息），所以要外部传入 `Type type`。更重要的是本课新增的**健壮性设计**——文件找不到时的三级兜底。

```csharp
public object LoadData(Type type, string fileName)
{
    // 第一级：持久化目录（用户之前存过的存档）
    string path = Application.persistentDataPath + "/" + fileName + ".xml";

    if (!File.Exists(path))
    {
        // 第二级：随包只读目录（打包时内置的默认配置数据）
        path = Application.streamingAssetsPath + "/" + fileName + ".xml";

        if (!File.Exists(path))
        {
            // 第三级：两处都没有 → 反射 new 一个空对象返回（全是默认值），避免 null 崩溃
            Debug.LogWarning("文件不存在");
            return Activator.CreateInstance(type);
        }
    }

    // 文件存在（任一级）→ 正常反序列化
    using (StreamReader sr = new StreamReader(path))
    {
        XmlSerializer xs = new XmlSerializer(type);
        return xs.Deserialize(sr);   // 返回值本就是 object，直接交给外部
    }
}
```

### 三级路径兜底逻辑图

```
读存档 → ① persistentDataPath 有？ ──有──→ 用它读取
                 │没有
                 ▼
          ② streamingAssetsPath 有？ ──有──→ 用它读取（默认配置）
                 │没有
                 ▼
          ③ Activator.CreateInstance(type) → 返回全新空对象（默认值）
```

|级别|路径|用途|
|:-:|---|---|
|①|`persistentDataPath`|玩家**改过并保存**的存档，优先级最高|
|②|`streamingAssetsPath`|随游戏包**内置的默认数据**（第一次进游戏、本地还没存过时读它）|
|③|`Activator.CreateInstance`|两路都无 → 兜底返回默认对象，绝不让调用方拿到 `null`|

### 关键新知识点：`Activator.CreateInstance(type)`

- 来自 `System` 命名空间，**通过反射**按 `Type` 信息在运行时调用该类型的**无参构造函数**创建实例。
- 用于「类型编译期未知、运行期才知道」的场景——这里 `type` 是参数传入的，没法写 `new XXX()`，只能用反射。
- ⚠️ **前提**：该类型必须有 `public` 无参构造函数，否则抛 `MissingMethodException`（详见校验说明）。

> 🔑 **对比**：`SaveData` 用 `GetType()`（有对象，反推类型），`LoadData` 用传入的 `Type` + `Activator`（没对象，靠类型凭空造）。

---

## 五、综合测试：一个类装下所有数据类型

为验证封装是否健壮，定义一个「什么成员都有」的测试类（注意字典用的是上节课自定义的 `SerializableDictionary`）：

```csharp
public class TestClass99
{
    public int test1;                                          // 基本类型
    public string test2;                                       // 字符串
    public TestItem99 item;                                    // 嵌套类对象
    public TestItem99[] array;                                 // 数组
    public List<TestItem99> list;                              // 列表
    public SerializableDictionary<int, TestItem99> dict;        // 自定义可序列化字典
}
```

**存：**

```csharp
TestClass99 t99 = new TestClass99();
t99.test1 = 1;  t99.test2 = "唐老师";
t99.item = new TestItem99();
t99.array = new TestItem99[2];
t99.list = new List<TestItem99>();  t99.list.Add(new TestItem99());
t99.dict = new SerializableDictionary<int, TestItem99>();
t99.dict.Add(1, new TestItem99());  t99.dict.Add(2, new TestItem99());

XmlDataMgr.Instance.SaveData(t99, "test99");   // ← 一行搞定
```

**取：**

```csharp
TestClass99 t = XmlDataMgr.Instance.LoadData(typeof(TestClass99), "test99")
                              as TestClass99;  // 返回 object，需强转
```

> 📌 **测试要点**：存的文件名和读的文件名必须一致；读出来是 `object`，用 `as` 或强转还原成 `TestClass99`。运行后打开生成的 XML 可逐项核对——基本值、道具、数组、List、字典全部正确存取，字典也成功落盘。

---

## 六、与 PlayerPrefs 的对比优势

|维度|PlayerPrefs（早期）|本课 XML 序列化封装|
|---|---|---|
|存复杂对象|需手动拆成一个个 key-value、逐个判断存取|**整个对象一行 `SaveData`**|
|嵌套/集合/字典|几乎无法直接存|数组、List、字典、嵌套类全部自动处理|
|可读性|二进制/分散|生成的 `.xml` 直观可读|
|工作量|类型一多就爆炸|系统序列化机制代劳，几行封装复用|

> 🔑 正因为系统提供了序列化/反序列化，封装后的存档系统比手写 PlayerPrefs **简单且强大**得多。

---

## 📋 复习速查卡

|知识点|一句话记忆|
|---|---|
|类定位|`XmlDataMgr` 单例，全局数据管理门面|
|单例三件套|私有静态字段 + `Instance` 属性懒加载 + 私有构造|
|存调用|`Instance.SaveData(对象, "文件名")`|
|取类型（存）|`data.GetType()`——有对象，反射反推类型|
|取类型（读）|外部传 `typeof(X)`——没对象，靠参数给类型|
|读兜底|持久化目录 → 随包目录 → `Activator.CreateInstance`|
|反射造对象|`Activator.CreateInstance(type)` 调**无参构造**|
|读取返回|`Deserialize` 返回 `object`，调用方 `as`/强转还原|
|测试字典|用 `SerializableDictionary`（上节课成果）|

---

## ❌ 常见错误对照

|错误现象|问题所在|修复方法|
|---|---|---|
|`SaveData` 序列化报类型不匹配|传入对象为 null，`GetType()` 失败|存之前确保对象非空|
|读出来是 null / 崩溃|没用兜底，文件确实不存在|采用三级兜底，最后 `Activator.CreateInstance`|
|`Activator.CreateInstance` 抛 `MissingMethodException`|该类型没有 public 无参构造|补一个无参构造函数|
|读出的 List 数据翻倍|类成员声明处初始化了集合（反序列化叠加）|字段只声明不赋初值，或赋空集合|
|存进去读不出来|存与读的文件名不一致|两边文件名必须完全相同|
|读 `LoadData` 返回后访问报错|忘了把 `object` 强转回具体类|`as TestClass99` 或 `(TestClass99)`|
|Android 上读不到默认配置|第二级用 `File.Exists`/`StreamReader` 访问 StreamingAssets 在安卓失效|安卓改用 `UnityWebRequest` 读取 StreamingAssets|

---

## 🔎 权威校验说明

| 笔记要点                                                                    | 核验来源                                            | 结论                                                                                                                                                                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`LoadData` 第二级 `streamingAssetsPath` 用 `File.Exists`/`StreamReader`** | Unity 官方 + CSDN 多篇                              | ⚠️ **需修正**：该写法在 **PC / iOS 可行**，但在 **Android 上 StreamingAssets 被压缩进 APK，路径形如 `jar:file://`，`File.Exists` 恒返回 false、`StreamReader` 也读不了**，需改用 `UnityWebRequest`。故「读随包默认配置」这一**思路正确**，跨安卓时需加平台分支。本课在编辑器/PC 测试无碍。 |
