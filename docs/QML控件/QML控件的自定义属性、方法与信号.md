# QML 控件的自定义属性、方法与信号

为什么能写 `list.revealSelection()`，却在 `ListView` 的方法列表里找不到它？先看这个列表是怎样声明的。

## 1. QML 对象声明机制

下面的片段假设页面根对象的 `id` 是 `root`，且 `root.viewModel.selectedIndex` 表示选中行的索引。

```qml
ListView {
    id: list

    function revealSelection() {
        forceLayout()

        const target = root.viewModel.selectedIndex
        if (target >= 0 && target < count)
            positionViewAtIndex(target, ListView.Contain)
    }
}
```

在能访问 `list` 的事件处理器中，可以调用 `list.revealSelection()`。读这段代码时，先分清三个方法的来源。

| 方法 | 来源 | 在这里的作用 |
|---|---|---|
| `forceLayout()` | ListView 内置 | 立即处理尚未应用的模型变化 |
| `positionViewAtIndex()` | ListView 内置 | 按指定方式将目标项定位到视口内 |
| `revealSelection()` | 当前声明自定义 | 读取选中索引，检查范围，再调用内置方法 |

QML 在声明对象时，既可以给已有属性赋值，也可以声明新的方法、属性和信号。下面的片段使用 Qt 6，标准控件示例需要导入 `QtQuick` 和 `QtQuick.Controls`。

## 2. 自定义方法 function

### Button：切换保存状态

```qml
Button {
    id: saveButton
    text: "保存"

    function resetState() {
        enabled = true
        text = "保存"
    }

    function setLoading() {
        enabled = false
        text = "保存中..."
    }
}
```

保存开始时调用 `saveButton.setLoading()`，请求结束时调用 `saveButton.resetState()`。成功和失败两条路径都要恢复按钮状态。

### TextField：校验并重置输入

```qml
TextField {
    id: nameInput

    function isValid() {
        return text.trim().length > 0
    }

    function reset() {
        clear()
        forceActiveFocus()
    }
}
```

在提交按钮的事件处理器中组合这两个控件：

```qml
onClicked: {
    if (nameInput.isValid()) {
        saveButton.setLoading()
        // 在这里发起保存请求
    } else {
        nameInput.reset()
    }
}
```

输入全是空格时，校验失败，输入框清空并重新获得焦点。校验通过时，原始文本保持不变。

## 3. 自定义属性 property、readonly property 与信号 signal

```qml
Rectangle {
    id: panel

    property bool isEditing: false
    readonly property bool canSave: isEditing && enabled
    signal saveRequested(string content)

    function beginEdit() {
        isEditing = true
    }

    function save(content: string) {
        saveRequested(content)
        isEditing = false
    }
}
```

在同一组件内，可以这样使用：

```js
panel.beginEdit()
if (panel.isEditing && panel.canSave)
    panel.save("测试内容")
```

- `isEditing` 保存可读写的编辑状态。
- `canSave` 由绑定计算。当编辑状态或控件可用性变化时，绑定会重新求值。外部不能直接给它赋值。
- `saveRequested(content)` 发出请求。在 `Rectangle` 声明内添加 `onSaveRequested: (content) => console.log(content)` 就能观察收到的内容。

这里的 `save()` 发出信号后立即退出编辑。如果需要保存成功后才退出，应在成功回调里更新 `isEditing`。

## 4. 自定义方法的作用范围

### 两个原生列表，只有一个声明了方法

```qml
Item {
    ListView {
        id: listA

        function revealSelection() {
            // 自定义逻辑
        }
    }

    ListView {
        id: listB
    }

    Component.onCompleted: {
        listA.revealSelection()  // 正常
        // listB.revealSelection()  // 取消注释后会报错，方法不存在
    }
}
```

**方法只属于声明它的那个对象。** 这段代码不会修改 Qt 原生的 `ListView` 类型，也不会给 `listB` 增加方法。

还要区分方法归属和名称可见性。`id` 用于在相应的 QML 作用域中引用对象。其他页面不能仅凭一个组件内部的 `id` 直接访问它的子控件。

### 将方法提取到 AutoScrollListView.qml

如果多个列表都需要滚动到指定行，可以让调用方传入索引。把以下内容保存为 `AutoScrollListView.qml`：

```qml
import QtQuick

ListView {
    function revealIndex(index: int) {
        forceLayout()

        if (index >= 0 && index < count)
            positionViewAtIndex(index, ListView.Contain)
    }

    function revealSelection() {
        revealIndex(currentIndex)
    }
}
```

这里保留了两种用法。已知目标行时调用 `revealIndex(index)`，要显示列表当前项时调用 `revealSelection()`。如果选中状态由视图模型管理，也可以直接传入 `root.viewModel.selectedIndex`。

### 两个实例各自滚动

将下面的 `Main.qml` 放在同一目录，运行后点击按钮观察两个列表。

```qml
import QtQuick
import QtQuick.Controls

ApplicationWindow {
    width: 440
    height: 240
    visible: true

    Column {
        Row {
            AutoScrollListView {
                id: agendaList
                width: 220
                height: 180
                clip: true
                model: 30
                delegate: Text {
                    required property int index
                    height: 30
                    text: "议程索引 " + index
                }
            }

            AutoScrollListView {
                id: memberList
                width: 220
                height: 180
                clip: true
                model: 30
                delegate: Text {
                    required property int index
                    height: 30
                    text: "成员索引 " + index
                }
            }
        }

        Button {
            text: "定位议程和成员"
            onClicked: {
                agendaList.revealIndex(10)
                memberList.revealIndex(20)
            }
        }
    }
}
```

两个列表各显示 6 行。点击后，左侧能看到索引 10，右侧能看到索引 20。把左侧参数改成 30 再运行，左侧会跳过定位，因为 30 条数据的有效索引为 0 到 29。

## 5. 与 WPF、C# 的区别

在 WPF 中，要为一类列表提供可直接调用的实例方法，一种常见做法是派生控件：

```csharp
public class AutoScrollListView : ListView
{
    public void RevealSelection()
    {
        ScrollIntoView(SelectedItem);
    }
}
```

在 QML 中，只有一个列表需要这段行为时，可以直接在对象声明中添加方法：

```qml
ListView {
    function revealSelection() {
        if (currentIndex >= 0 && currentIndex < count)
            positionViewAtIndex(currentIndex, ListView.Contain)
    }
}
```

| 关注点 | WPF 示例 | QML 示例 |
|---|---|---|
| 方法写在哪里 | C# 派生类中 | 当前对象声明中 |
| 如何指定目标 | 传入选中对象 `SelectedItem` | 传入当前项索引 `currentIndex` |
| 如何复用 | 实例化派生类 | 实例化独立的 QML 组件 |

WPF 也可以通过行为等方式复用逻辑。这里对照的是两种定义实例方法的写法。若业务支持多选，需明确要显示哪一项，不能直接把当前项等同于全部选中项。

## 6. 内置方法与自定义方法的区别

遇到陌生调用时，先查看控件的类型及其基类，再查当前声明和自定义组件文件中的 `function`。

例如，看到 `agendaList.revealSelection()`，沿着声明找到 `AutoScrollListView.qml`，就能读出调用顺序：

```text
revealSelection()                 读取当前项索引
  └─ revealIndex(currentIndex)    处理布局并检查索引
       └─ positionViewAtIndex()   执行定位
```

第 1 节的同名方法读取视图模型，第 4 节的版本读取列表自身的当前项。方法名相同，选中状态的来源可以不同。

## 7. 常见误区与最佳实践

- **滚动与选中分开处理。** `positionViewAtIndex()` 调整视口。需要改变当前项时，另行更新维护选中状态的属性。
- **目标已经可见时，列表可能不动。** `ListView.Contain` 会尽量完整显示目标项。需要居中时使用 `ListView.Center`。
- **按需调用 forceLayout()。** 刚修改模型就要定位时，它可以让列表及时处理变化。异步数据尚未返回时，应等数据到达再定位。
- **避免覆盖属性绑定。** 第 2 节按钮使用固定初值。如果 `enabled` 和 `text` 已绑定到保存状态，直接赋值会移除原绑定。此时只需修改状态，让绑定更新界面。

## 8. 知识点总结

用 `property` 保存状态，用 `readonly property` 表达派生值，用 `function` 封装操作，用 `signal` 通知外部。只在一处使用的行为可以写在对象声明里。多个页面需要相同行为时，把公共逻辑提取到独立组件，并通过参数或属性传入各页面的数据。

[返回 QML 控件学习路线](README.md)
