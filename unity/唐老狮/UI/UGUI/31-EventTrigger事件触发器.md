 课程：唐老师 UGUI 系列 Lesson 19 ｜ 主题：EventTrigger 事件触发器 复习目标：能答出「EventTrigger 是什么」与「两种使用方式」，并掌握参数转换与重复监听的处理。

## 一、一句话速记

**EventTrigger 是 Unity 内置的、集成了全部 UGUI 事件接口的现成组件**；挂到控件上即可用「拖拽关联」或「代码动态添加」两种方式监听事件，无需自己实现接口，实现「视图与逻辑分离」，更面向对象、便于管理。

## 二、EventTrigger 是什么（知识点一）

|维度|说明|
|---|---|
|定位|一个**组件**，可 `Add Component → 搜索 Event → Event Trigger` 加到任意 UI 控件（Image/Button）上|
|本质|一个 C# 脚本：`EventTrigger` 继承 `MonoBehaviour` 并实现一整套 UGUI 事件接口|
|作用|更方便地为控件添加事件监听；接收事件后「抛」给外部，自身只负责管理与分发|

实现的接口（节选）：`IPointerEnterHandler`、`IPointerExitHandler`、`IPointerDownHandler`、`IPointerUpHandler`、`IPointerClickHandler`、`IDragHandler`、`IBeginDragHandler`、`IEndDragHandler`、`IDropHandler`、`IScrollHandler`、`ISelectHandler`、`IDeselectHandler`、`IMoveHandler`、`ISubmitHandler`、`ICancelHandler`、`IUpdateSelectedHandler`、`IInitializePotentialDragHandler`、`IEventSystemHandler`。

## 三、EventTriggerType 事件类型对照表（共 17 个，官方核实）

| 枚举值            | 含义    | 枚举值                     | 含义           |
| -------------- | ----- | ----------------------- | ------------ |
| PointerEnter   | 指针进入  | Select                  | 被选中时         |
| PointerExit    | 指针离开  | Deselect                | 取消选中时        |
| PointerDown    | 指针按下  | Move                    | 方向键移动        |
| PointerUp      | 指针抬起  | InitializePotentialDrag | 初始化潜在拖拽      |
| PointerClick   | 指针点击  | BeginDrag               | 开始拖拽         |
| Drag           | 拖拽中   | EndDrag                 | 结束拖拽         |
| Drop           | 拖拽放下  | Submit                  | 提交（默认 Enter） |
| Scroll         | 滚动    | Cancel                  | 取消（默认 Esc）   |
| UpdateSelected | 选中后每帧 |                         |              |

## 四、如何使用（知识点二 · 两种方式）

**方式一：拖拽脚本关联。** 选中控件 → `Add New Event Type` 选事件 → 脚本声明方法（**参数须为 `BaseEventData`**）→ Inspector 点 `+` 拖入对象选方法。推荐把逻辑脚本挂父对象（Panel）、控件作子对象，由面板类统一处理。

```csharp
using UnityEngine;
using UnityEngine.EventSystems;
public class Lesson19 : MonoBehaviour {
    public void TestPointerEnter(BaseEventData data) { print("鼠标进入"); }
}
```

**方式二：代码动态添加。** 数据结构：`et.triggers` 是 `List<EventTrigger.Entry>`；`Entry` 含 `eventID`（`EventTriggerType` 枚举）与 `callback`（`TriggerEvent`，继承 `UnityEvent<BaseEventData>`）。四步法：

```csharp
public EventTrigger et;   // Inspector 拖入带组件的子控件
void Start() {
    EventTrigger.Entry entry = new EventTrigger.Entry();          // 1 new
    entry.eventID = EventTriggerType.PointerUp;                   // 2 设类型
    entry.callback.AddListener((data) => { print("抬起"); });     // 3 绑回调
    et.triggers.Add(entry);                                       // 4 加入列表
}
```

> 每新增一种事件都要 `new` 一个 `Entry` 并 `Add`；运行后 Inspector 可能不实时刷新，但内部已生效。

## 五、参数子类转换

传入对象本质是子类（如 `PointerEventData`），要取鼠标位置需向下转型：

```csharp
PointerEventData eventData = data as PointerEventData;
if (eventData != null) print("鼠标进入 " + eventData.position);
```

## 六、同类型事件的重复监听

可直接对同一 `eventID` 重复 `new`+`Add`，不报错，回调按顺序执行；但会产生冗余对象。优化：遍历 `et.triggers`，若已有相同 `eventID`，直接对其 `callback.AddListener()` 追加即可。

## 七、注意事项与易错点

| 项    | 说明                                                       |
| ---- | -------------------------------------------------------- |
| 事件拦截 | 挂载后该对象**拦截所有事件且不向父对象传播**（官方原文提示）                         |
| 参数类型 | 拖拽关联方法参数必须是 `BaseEventData`，否则下拉选不到                      |
| 命名空间 | 需 `using UnityEngine.EventSystems;`                      |
| 获取组件 | 脚本挂父对象时，声明 `public EventTrigger et;` 在 Inspector 拖拽赋值最方便 |

## 八、三大优势

①少写代码（接口已封装）②更面向对象（面板类统一管逻辑，视图/逻辑分离）③使用灵活（拖拽 + 代码两种）。