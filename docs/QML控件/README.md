# Qt Quick / QML 控件学习指南

红厅会务系统（`red-conf-system`）里的一个按钮，为什么在业务页面里叫 `ToolsButton`，在组件定义里却是 `Button`，再往下还能看到 `Item` 和 `Rectangle`？沿着这个例子，可以依次理解标准控件提供的交互、项目封装的样式，以及组成界面的基础图元。

初学时可以按[学习路线](#学习路线)顺序阅读。查项目代码时，先在[类型清单](#类型清单)里找 Qt 类型，遇到项目特有的名称再查[公共组件](#公共组件)。

## 知识全景

```mermaid
mindmap
  root((QML 界面开发))
    对象与数据
      属性绑定与信号
      C++ 类型与视图模型
    界面构成
      图元与文本
      锚点与布局
      绘制与动画
    用户交互
      按钮与表单
      指针与焦点
      菜单与对话框
    数据展示
      模型与委托
      列表与表格
      滚动与复用
    组件化
      控件定制与主题
      视图装配
```

## 模块与职责

| 模块 | 在会务系统中的作用 |
|---|---|
| `QtQml` | 提供对象、绑定和信号连接等基础能力，项目通过导入 `QtQuick` 使用 |
| `QtQuick` | 构建可视对象树，处理文本、定位、输入、视图和动画 |
| `QtQuick.Controls`、`QtQuick.Controls.Basic` | 提供标准控件。项目常显式使用 Basic 样式，再定制背景和内容 |
| `QtQuick.Templates` | 提供控件模板类型，`ComboBoxOption` 用 `Templates.ComboBox` 声明关联控件的属性类型 |
| `QtQuick.Layouts` | 根据子项的尺寸约束分配空间 |
| `QtQuick.Dialogs` | 打开文件和颜色选择对话框 |
| `QtQuick.Shapes` | 用路径描述线条和曲线 |
| `RedConf` | 向 QML 提供项目的业务类型和单例 |
| `Caliburn.Micro.Qt` | 用 `ViewHost` 将视图模型装配到界面中 |

## 类型清单

统计基于会务系统版本 `53d4673` 的 `src/qml`，覆盖 53 个视图文件及 20 个公共组件文件。下文的次数指源码中的类型声明次数，包含组件根类型、内联组件基类和 `Behavior on 属性`，合并了 `Basic` 别名。

例如，`ToolsButton` 的定义贡献一次 `Button` 声明，页面每写一次 `ToolsButton { … }` 就单独计一次。委托运行时创建多少行、`ToolTip.visible` 等附加属性被访问多少次，都不计入声明次数。

### 基础图元与文本

| 类型 | 次数 | 用途 | 学习重点 |
|---|---:|---|---|
| `Item` | 78 | 组织可视子项 | 坐标系、锚点和隐式尺寸 |
| `Rectangle` | 123 | 绘制背景与边框 | 圆角、边框和填充色 |
| `Text` | 81 | 展示文本 | 换行、省略和字体度量 |
| `Image` | 5 | 展示图片 | 图片来源和缩放模式 |
| `TextInput` | 2 | 单行编辑 | 光标、选择与输入限制 |
| `TextEdit` | 2 | 多行编辑 | 文本格式与选区 |
| `Window` | 3 | 承载独立窗口 | 窗口可见性和生命周期 |

### 按钮与表单

| 类型 | 次数 | 用途 | 学习重点 |
|---|---:|---|---|
| `Button` | 21 | 触发操作 | 点击信号与按压状态 |
| `ComboBox` | 9 | 下拉选择 | 模型、当前索引与显示文本 |
| `ItemDelegate` | 11 | 展示可交互的选项 | 高亮与选中状态 |
| `SpinBox` | 3 | 调整数值 | 范围、步长与格式化 |
| `CheckBox` | 1 | 确认选项 | 勾选状态与三态 |
| `Switch` | 1 | 切换功能 | 开关状态与指示器 |
| `ButtonGroup` | 1 | 协调多个按钮 | 互斥与当前选中项 |
| `Label` | 109 | 展示带样式的文本 | 与`Text`对比字体继承 |
| `TextField` | 13 | 单行表单输入 | 占位符、回显与校验 |
| `TextArea` | 2 | 多行表单输入 | 内边距与滚动配合 |
| `IntValidator` | 1 | 校验整数 | 上下限与输入中间状态 |
| `RegularExpressionValidator` | 2 | 校验文本格式 | 正则匹配与可接受输入 |

### 布局与定位

| 类型 | 次数 | 用途 | 学习重点 |
|---|---:|---|---|
| `Row` | 21 | 水平排列 | 子项宽度与间距 |
| `Column` | 4 | 垂直排列 | 子项高度与间距 |
| `Flow` | 8 | 空间不足时换行 | 容器宽度与排列方向 |
| `RowLayout` | 42 | 分配水平空间 | 填充宽度与首选宽度 |
| `ColumnLayout` | 54 | 分配垂直空间 | 填充高度与最小高度 |
| `GridLayout` | 9 | 组织网格表单 | 行列跨度与对齐 |

### 数据视图与滚动

| 类型 | 次数 | 用途 | 学习重点 |
|---|---:|---|---|
| `Repeater` | 16 | 批量生成子项 | 模型大小与创建成本 |
| `ListView` | 13 | 展示一维列表 | 委托生命周期与当前项 |
| `TableView` | 1 | 展示二维表格 | 行列模型与委托复用 |
| `HorizontalHeaderView` | 1 | 显示水平表头 | 与表格同步滚动和列宽 |
| `Flickable` | 3 | 拖动内容 | 内容尺寸与视口偏移 |
| `ScrollView` | 20 | 提供滚动容器 | 可用尺寸和内容尺寸 |
| `ScrollBar` | 19 | 显示滚动位置 | 附加方式与显示策略 |

### 交互与焦点

| 类型 | 次数 | 用途 | 学习重点 |
|---|---:|---|---|
| `HoverHandler` | 9 | 感知悬停 | 悬停状态与提示 |
| `TapHandler` | 5 | 响应点击或轻触 | 手势识别与拖动冲突 |
| `MouseArea` | 2 | 定义鼠标响应区域 | 按键过滤与事件传播 |
| `WheelHandler` | 1 | 响应滚轮 | 滚动增量与缩放 |
| `Shortcut` | 5 | 触发快捷操作 | 按键序列与生效范围 |
| `FocusScope` | 1 | 组织键盘焦点 | 局部焦点与活动焦点 |

### 弹出层、反馈与日期

| 类型 | 次数 | 用途 | 学习重点 |
|---|---:|---|---|
| `Popup` | 3 | 显示浮层 | 定位、模态与关闭策略 |
| `Menu` | 2 | 展示上下文菜单 | 弹出位置与菜单项 |
| `MenuItem` | 2 | 执行菜单操作 | 触发信号与可用状态 |
| `ToolTip` | 3 | 显示提示气泡 | 实例与附加属性两种写法 |
| `BusyIndicator` | 1 | 提示任务进行中 | 运行状态与可见性 |
| `MonthGrid` | 1 | 展示月历 | 月份索引与日期委托 |
| `DayOfWeekRow` | 1 | 展示星期标题 | 与月历共用区域设置 |
| `FileDialog` | 4 | 选择文件 | 文件模式、过滤器与结果网址 |
| `ColorDialog` | 1 | 选择颜色 | 初始颜色与确认结果 |

### 绘制、动画与变换

| 类型 | 次数 | 用途 | 学习重点 |
|---|---:|---|---|
| `Canvas` | 2 | 命令式绘图 | 二维上下文与重绘请求 |
| `Shape` | 3 | 绘制矢量图形 | 路径组合与坐标 |
| `ShapePath` | 6 | 定义路径外观 | 描边、填充与起点 |
| `PathLine` | 6 | 绘制直线 | 线段终点 |
| `PathCubic` | 2 | 绘制三次贝塞尔曲线 | 控制点与曲率 |
| `PathSvg` | 1 | 读取路径数据 | SVG路径命令 |
| `Behavior` | 5 | 为属性变化指定动画 | 触发条件 |
| `ColorAnimation` | 4 | 过渡颜色 | 悬停与按压反馈 |
| `NumberAnimation` | 1 | 过渡数值 | 滑块位置与时长 |
| `Translate` | 2 | 平移显示内容 | 局部坐标与视觉偏移 |

### 逻辑与视图装配

| 类型 | 次数 | 用途 | 学习重点 |
|---|---:|---|---|
| `Connections` | 17 | 监听目标对象的信号 | 目标切换与信号处理 |
| `Binding` | 3 | 显式建立属性绑定 | 条件绑定与恢复行为 |
| `Timer` | 2 | 延时或周期执行 | 间隔、重复与重启 |
| `QtObject` | 2 | 组织非可视属性和逻辑 | 单例与共享配置 |
| `ViewHost` | 24 | 装配子视图 | 框架根据视图模型定位视图 |

## 公共组件

下表按用途列出 `src/qml/templates/` 中的全部组件。每个组件对应同名的 QML 文件。沿着“直接根类型”一列可以追溯继承关系，例如 `SeatMapLayoutButton → SeatMapIconButton → Button`。两个单例通过名称访问，次数栏用“—”表示。

| 组件 | 直接根类型 | 次数 | 项目用途 |
|---|---|---:|---|
| `ToolsButton` | `Button` | 69 | 统一工具按钮的内容、背景与交互反馈 |
| `ToolsComboBox` | `ComboBox` | 2 | 统一下拉框样式 |
| `ComboBoxOption` | `ItemDelegate` | 6 | 绘制下拉选项 |
| `ToolsSwitch` | `Switch` | 3 | 定制开关滑块与动画 |
| `ToolCard` | `Rectangle` | 8 | 组织工具区卡片 |
| `UiTheme` | `QtObject` | — | 共享颜色、尺寸与动画时长 |
| `AgendaFormatButton` | `Button` | 8 | 切换议程文本格式 |
| `AgendaFormatComboBox` | `ComboBox` | 2 | 选择议程文本格式 |
| `AgendaLineHeightBox` | `SpinBox` | 2 | 调整行高 |
| `AgendaMarginGuides` | `Item` | 1 | 显示页边距辅助线 |
| `AgendaPreview` | `Rectangle` | 1 | 预览议程 |
| `AgendaTextCanvas` | `Rectangle` | 2 | 承载议程文本 |
| `AgendaTextLayout` | `QtObject` | — | 共享排版尺寸与计算方法 |
| `ChangePasswordButton` | `Button` | 3 | 打开密码修改入口 |
| `ConferenceDirectory` | `Rectangle` | 2 | 展示会议目录 |
| `ConferenceDeleteConfirmation` | `ColumnLayout` | 2 | 展示删除确认内容 |
| `SeatMapIconButton` | `Button` | 6 | 提供座位图图标按钮 |
| `SeatMapLayoutButton` | `SeatMapIconButton` | 1 | 切换座位图布局 |
| `VotePageText` | `Text` | 4 | 统一表决页面文字样式 |
| `OutputTextBox` | `VotePageText` | 21 | 展示投屏文本 |

页面还可以通过 `component` 定义局部类型。例如，`ConferenceButton`、`CheckInButton` 和 `PreviewButton` 都继承自 `ToolsButton`。阅读这类按钮时，可以从页面里的点击处理开始，再到 `ToolsButton.qml` 查看 `contentItem` 和 `background`，最后在 `UiTheme.qml` 中找到颜色和尺寸的来源。

## 学习路线

后续章节统一按「基础概念 → 常用属性与方法 → 独立示例 → 项目实战 → WPF / Android 对照 → 练习题」展开。章节写好后，在下表补上链接并更新进度。

| 编号 | 章节 | 带着问题读源码 | 状态 |
|---|---|---|---|
| 01 | QML 基础语法 | 属性绑定何时重新计算？ | 待编写 |
| 02 | 基础图元 | 为什么有时用 Item，有时用 Rectangle？ | 待编写 |
| 03 | 布局系统 | Row 与 RowLayout 分别由谁决定子项宽度？ | 待编写 |
| 04 | 标准控件 | 在会议表单中，TextField 比 TextInput 多提供哪些能力？ | 待编写 |
| 05 | 鼠标、键盘与交互 | 座位图如何区分悬停、点击和滚轮缩放？ | 待编写 |
| 06 | 自定义控件 | ToolsButton 如何保留按钮行为并替换外观？ | 待编写 |
| 07 | 数据模型与视图 | 人员列表为什么用 ListView？何时选 Repeater？ | 待编写 |
| 08 | 滚动系统 | 内容尺寸和视口尺寸如何影响滚动条？ | 待编写 |
| 09 | 弹窗、菜单与对话框 | 如何选择日期浮层、右键菜单和文件对话框？ | 待编写 |
| 10 | 表格系统 | 审计日志的表头如何与内容同步滚动？ | 待编写 |
| 11 | 动画与变换 | 开关状态改变后，滑块如何移动？ | 待编写 |
| 12 | 图形绘制 | 座位连线的端点和曲线如何确定？ | 待编写 |
| 13 | 组件化与主题 | 哪些样式应放进 UiTheme，哪些留给具体控件？ | 待编写 |
| 14 | C++ 与 QML 交互 | C++ 属性变化如何通知界面？ | 待编写 |
| 15 | MVVM 架构实践 | ViewHost 如何根据视图模型切换子视图？ | 待编写 |

## 相关资料

- [QML 控件的自定义属性、方法与信号](QML控件的自定义属性、方法与信号.md) 从 ListView 的自定义方法理解作用范围和组件复用，对照 WPF 派生控件。
- [Qt Quick/QML 学习资料](../QML学习资料.md) 从 WPF 和 Android 经验理解 QML 对象树。
- [QML Signal 与分层事件流](../Qt%20QML%20Signal与分层事件流.md) 跟踪控件事件如何传递给业务层。
- [Q_PROPERTY 与跨平台双向绑定对照](../Qt%20Q_PROPERTY与跨平台双向绑定对照.md) 理解属性通知与界面更新。
- [QML 附加属性与 WPF 对照](../Qt%20QML附加属性与WPF对照.md) 理解 Layout.fillWidth 等写法。
- [Qt Quick Shapes 从基础到座位连线实战](../Qt%20Quick%20Shapes从基础到座位连线实战.md) 结合座位图学习路径绘制。
