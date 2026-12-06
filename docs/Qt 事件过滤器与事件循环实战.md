# Qt 事件过滤器与事件循环：以会务系统的空闲退出为例

会务系统在操作员长时间没有输入时自动退出，有效输入则会重新开始倒计时。这个功能由 `IdleSessionTimeout` 实现。它把自己注册为应用级事件过滤器，在 Qt 将输入交给窗口前检查空闲时间。同时，它用一个单次定时器更新倒计时，因此用户一直没有操作时也能触发退出。 [会务系统 IdleSessionTimeout.cpp](</Users/guhui/GitLabs/project_expo/red-conf-system/src/app/IdleSessionTimeout.cpp>)

## 1. 事件循环怎么运转

调用 `exec()` 后，调用它的函数会等到事件循环结束才继续向下执行。在这段时间里，线程会处理窗口输入、已投递的事件和到期的定时器，空闲时则等待新的事件。因此，安全启动流程可以在 `exec()` 处等待登录结果，同时登录窗口仍然能响应鼠标和键盘。 [Qt 应用事件循环](https://doc.qt.io/qt-6/qcoreapplication.html#exec) · [Qt 局部事件循环](https://doc.qt.io/qt-6/qeventloop.html#exec)

### 1.1 应用主循环与局部循环

| 比较项 | `QGuiApplication &m_app` | `QEventLoop m_loop` |
| --- | --- | --- |
| 成员的含义 | 框架持有 `main()` 中创建的应用对象的引用。 | `SecurityStartup` 持有一个 `QEventLoop` 对象。 |
| 进入方式 | `m_app.exec()` 调用静态函数 `QGuiApplication::exec()`，进入应用主循环。 | `m_loop.exec()` 调用实例方法，进入这个对象对应的局部循环。 |
| 处理的事件 | 在主线程分发窗口输入、到期定时器和排队事件等。 | 在本项目中也运行于主线程，默认处理同一线程中的这些事件。 |
| 退出和返回 | `QCoreApplication::exit(code)` 请求结束应用主循环，`exec()` 返回 `code`。 | `m_loop.exit(code)` 请求结束这个循环，`exec()` 返回 `code`。`m_loop.quit()` 等价于 `m_loop.exit(0)`。 |

**会务项目的实际顺序是 `m_loop.exec()` 先返回，`m_app.exec()` 才可能开始，两处调用没有嵌套。** 启用安全启动时，`main()` 先等待 `runSecurityStartup()` 返回。认证成功且会务初始化完成后，框架才调用应用主循环。安全窗口关闭或启动失败会提前结束程序。关闭安全启动配置时，程序直接跳过安全阶段。 [main.cpp](</Users/guhui/GitLabs/project_expo/red-conf-system/src/app/main.cpp>) · [SecurityStartup.cpp](</Users/guhui/GitLabs/project_expo/red-conf-system/src/app/SecurityStartup.cpp>) · [BootstrapperBase.cpp](</Users/guhui/Githubs/caliburn-micro-qt/modules/Caliburn/Micro/Qt/src/BootstrapperBase.cpp>)

局部循环的返回码 `0` 表示这次等待正常结束，安全窗口关闭或空闲退出也可能得到同样的返回码。认证结果由 `SecurityStartup::run()` 根据操作员身份判断。进入会务阶段后，空闲到期信号会触发 `completeExit()`，由退出回调调用 `QCoreApplication::exit(0)`。 [SecurityStartup.cpp](</Users/guhui/GitLabs/project_expo/red-conf-system/src/app/SecurityStartup.cpp>) · [AppBootstrapper.cpp](</Users/guhui/GitLabs/project_expo/red-conf-system/src/app/AppBootstrapper.cpp>)

### 1.2 局部循环如何处理窗口与定时器事件

安全窗口和 `QTimer` 都在 GUI 主线程。`m_loop.exec()` 运行时，Qt 继续在该线程分发窗口输入和到期的定时器事件。排队调用也在接收对象所属的线程执行。窗口和定时器无需单独注册到 `m_loop`。这里的「局部」描述的是哪段代码进入和退出这次循环。 [QObject 的线程归属](https://doc.qt.io/qt-6/qobject.html#thread-affinity) · [Qt 局部事件循环](https://doc.qt.io/qt-6/qeventloop.html#exec)

安全阶段启动空闲计时后，Qt 分发到期的定时器事件，`QTimer` 发出 `timeout()`，进而调用 `updateCountdown()`。确认超时后，计时器发出 `expired()`，安全窗口的退出流程在完成时调用 `m_loop.quit()`。事件分发负责触发定时器，信号槽和退出回调负责结束等待。

项目先连接 `windowClosed` 再显示窗口。若相关窗口在进入 `exec()` 前就已关闭，关闭回调会设置 `m_windowClosed`，下面这行会直接跳过等待。 [SecurityStartup.cpp](</Users/guhui/GitLabs/project_expo/red-conf-system/src/app/SecurityStartup.cpp>)

```cpp
const int exitCode = m_windowClosed ? 0 : m_loop.exec();
```

### 1.3 Qt 通用示例：嵌套循环如何分发事件

以下假设主循环已经开始，某个按钮回调又调用了局部循环 `dialogLoop.exec()`。这时同一个线程会进入内层循环，外层的按钮回调停在 `exec()` 这一行。内层继续驱动这个线程的事件分发，Qt 按目标对象交付事件。

```text
QGuiApplication::exec()              应用主循环
  └─ 分发按钮点击，进入按钮回调
       └─ dialogLoop.exec()          按钮回调等待内层循环退出
            ├─ 窗口输入 → 对应的窗口
            ├─ 到期的定时器事件 → 对应的 QTimer
            └─ 等待完成 → 回调调用 dialogLoop.quit()
       ← 内层循环返回，按钮回调继续
  ← 按钮回调返回，外层循环处理后续事件
```

如果原窗口仍允许接收输入，再点一次同一个按钮，第一次回调还没返回，第二次回调就可能执行，这就是**重入**。窗口模态性可以限制用户操作哪些窗口。局部循环使用默认的 `AllEvents` 时，仍会继续处理主线程上的定时器和排队调用。 [QEventLoop::exec](https://doc.qt.io/qt-6/qeventloop.html#exec) · [Qt 对嵌套事件循环的说明](https://doc.qt.io/qt-6/qcoreapplication.html#processEvents)

### 1.4 什么时候用哪一种

- **应用正常运行**时使用应用主循环，统一驱动窗口输入、定时器和异步回调。
- **启动步骤需要先得到结果**时，可以使用局部循环。例如本项目要先取得安全阶段的认证结果，再决定是否启动会务界面。等待仍需要明确的完成或取消条件。
- **应用运行中的普通弹窗和网络请求**，通常沿用已经运行的主循环，通过关闭、完成或失败信号接续处理。这样当前回调可以先返回，也避免了嵌套循环引入的重入。

事件循环负责驱动分发。对一次即将交给窗口的按键事件，事件过滤器提供了一个提前检查的机会。过滤器返回后，Qt 根据返回值决定是否继续交付当前事件。 [Qt 事件系统](https://doc.qt.io/qt-6/eventsandfilters.html#event-filters)

## 2. Qt 怎么调用 `eventFilter()`

`QObject` 定义了虚函数 `eventFilter(QObject *watched, QEvent *event)`。项目中的 `IdleSessionTimeout` 继承 `QObject`，并在头文件中重写它。

```cpp
private:
    bool eventFilter(QObject *watched, QEvent *event) override;
```

`override` 让编译器检查签名是否匹配基类虚函数。Qt 通过注册时传入的 `QObject *` 调用虚函数，C++ 根据对象的实际类型执行 `IdleSessionTimeout::eventFilter()`。`private` 限制对派生类成员的直接访问，通过 `QObject` 公有接口发起的调用仍会分派到这个实现。项目里的 `connect()` 用于连接 `QTimer::timeout()` 与 `updateCountdown()`，过滤器回调则由 Qt 分发事件时发起。 [QObject::eventFilter](https://doc.qt.io/qt-6/qobject.html#eventFilter) · [IdleSessionTimeout.h](</Users/guhui/GitLabs/project_expo/red-conf-system/src/app/IdleSessionTimeout.h>)

### 2.1 注册位置决定过滤范围

把 `start()` 中的注册语句拆成两行，可以看清参与分发的对象。

```cpp
auto *app = QCoreApplication::instance();
app->installEventFilter(this);
```

| 名称 | 在项目中的含义 |
| --- | --- |
| `app` | 当前应用对象，实际类型是 `QGuiApplication`。过滤器装在它上面。 |
| `this` | 当前 `IdleSessionTimeout` 实例，负责执行过滤逻辑。 |
| `watched` | 当前事件的目标对象。例如，按键事件可以发给改密弹窗对应的 `QWindow`。 |
| `event` | 当前事件。过滤器用 `event->type()` 判断它的类型。 |

在单个窗口上安装过滤器时，过滤器观察发给该窗口对象的事件。安装在应用对象上时，Qt 在主线程分发事件时会先调用应用级过滤器，因此后来打开的窗口也能经过同一个过滤器。项目先用 `qobject_cast<QWindow *>(watched)` 判断目标是否为窗口，再匹配鼠标移动、按键、滚轮、快捷键覆盖等列出的事件类型。其他目标和事件直接放行。 [Qt 事件系统](https://doc.qt.io/qt-6/eventsandfilters.html#event-filters) · [QCoreApplication::notify](https://doc.qt.io/qt-6/qcoreapplication.html#notify)

### 2.2 注册与注销跟随计时器生命周期

`start()` 先检查超时时长是否为正，以及计时是否已经开始。通过检查后，它启动 `m_lastInput`、注册过滤器并立即更新倒计时。析构时，如果应用对象仍存在，就解除这次注册。

```cpp
IdleSessionTimeout::~IdleSessionTimeout()
{
    if (auto *app = QCoreApplication::instance()) app->removeEventFilter(this);
}
```

`removeEventFilter(this)` 移除的是应用对象与当前过滤器之间的注册关系。计时器对象由所在阶段持有的 `std::unique_ptr` 管理。 [QObject::removeEventFilter](https://doc.qt.io/qt-6/qobject.html#removeEventFilter)

## 3. 一次按键如何刷新倒计时或触发退出

假设 Qt 正准备把一次 `QEvent::KeyPress` 交给会务窗口。事件目标是 `QWindow`，事件类型也在代码列出的范围内，因此过滤器先检查当前空闲时长。

```text
发给 QWindow 的 KeyPress
  ↓
Qt 调用 IdleSessionTimeout::eventFilter()
  ↓
已空闲多久？
  ├─ 低于阈值 → 重置空闲计时 → 更新倒计时 → 返回 false
  │                                            ↓
  │                         Qt 继续分发，若无后续过滤器拦截则交给目标
  │
  └─ 达到阈值 → 更新倒计时并处理超时 → 返回 true
                                                 ↓
                                   Qt 停止分发本次事件
```

关键分支位于 `eventFilter()` 的输入事件分支中。未到期的分支在 `break` 后走到函数末尾的 `return false`。

```cpp
if (m_lastInput.elapsed() >= m_durationMs) {
    updateCountdown();
    return true;
}
m_lastInput.restart();
updateCountdown();
break;
```

到期检查排在 `restart()` 前面。如果主线程刚从耗时操作中恢复，这次按键有可能比已经到期的定时器回调先被处理。过滤器读取此刻的实际空闲时长，达到阈值就消费当前事件。这里比较的是 Qt 处理输入时的空闲时长，代码没有读取按键事件自身的时间戳。 [IdleSessionTimeout.cpp](</Users/guhui/GitLabs/project_expo/red-conf-system/src/app/IdleSessionTimeout.cpp>) · [Qt 定时器精度](https://doc.qt.io/qt-6/qtimer.html#accuracy-and-timer-resolution)

### 3.1 没有新输入时，倒计时怎么走

- `QElapsedTimer` 负责测量经过的时间。开始时以 `start()` 为起点，收到符合条件且未到期的输入时用 `restart()` 更新起点。`updateCountdown()` 用设定时长减去 `elapsed()`，把剩余毫秒向上取整为显示秒数。例如剩余 `2300 ms` 时显示 `00:03`。
- 单次 `QTimer` 负责安排下次检查。沿用 `2300 ms` 的例子，约 `300 ms` 后剩余时间进入 `2000 ms`，显示切换到 `00:02`。定时器发出 `timeout()` 后，`updateCountdown()` 重新读取经过的时间，并安排下一个显示边界。界面只在显示秒数变化时收到 `countdownChanged()`。
- 首次算出剩余时间为零时，方法发出显示 `00:00` 的通知，停止定时器并发出 `expired()`。后续检查若发现已显示零秒，会提前返回，避免重复发出退出信号。

即使使用 `Qt::PreciseTimer`，主线程繁忙时回调也可能延迟。每次检查都根据实际经过的时间重新计算，因此倒计时可以直接跳到正确的秒数，或者直接到期。输入分支中的到期检查也使用同一个时间基准。 [Qt QElapsedTimer](https://doc.qt.io/qt-6/qelapsedtimer.html#elapsed) · [Qt QTimer 精度说明](https://doc.qt.io/qt-6/qtimer.html#accuracy-and-timer-resolution)

进一步阅读可参考 [Qt QTimer：基础用法、事件循环与网络超时实战](Qt%20QTimer定时器-基础知识与网络超时实战.md)。
