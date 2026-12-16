# Qt QScopeGuard 与 QScopedValueRollback——作用域管理实战

在 `caliburn-micro-qt` 中，打开窗口需要先登记，再加载 QML，最后激活模型。假如加载失败，要把刚登记的窗口移除。假如打开成功，函数返回后这个窗口还得留在登记表里。

关窗时又遇到另一个问题。外层正在释放主窗，内层顺便清理辅助窗。两层都会把 `m_releasing` 设为 `true`。**内层退出时，这个标志应该设回 `false` 吗？** 如果这样做，主窗还没清理完，业务回调就可能再次创建窗口。

这两个问题都可以用 C++ 局部对象的析构来解决。本文以 Qt 6.8.3 和 C++17 为例，先解释执行时机，再读窗口管理源码。第 7 节有一个只依赖 Qt Core 的完整实验。

| 离开作用域时要做什么 | 选择 | 窗口管理中的例子 |
| --- | --- | --- |
| 执行一段清理代码，成功时可以取消 | `qScopeGuard` | 创建失败时撤销窗口登记 |
| 把一个变量恢复到进入时的值 | `QScopedValueRollback` | 清理结束后恢复 `m_releasing` |

## 1. 为什么函数末尾的一行清理代码不够

假设有一个刷新按钮。更新界面时，控件的变化信号可能同步触发另一次刷新。下面的代码尝试用成员变量拦住重复调用。

```cpp
void Editor::refresh()
{
    if (m_refreshing) return;
    m_refreshing = true;

    if (!loadData()) return;  // 这里直接返回
    updateControls();         // 这里也可能抛出异常

    m_refreshing = false;
}
```

第一次加载失败后，所有后续刷新都停在第一行。要是在每个 `return` 前补一行赋值，仍会漏掉异常路径。写过 C# 或 Java 的人可能马上想到 `try/finally`。C++ 可以把恢复操作交给一个局部对象，函数从哪个分支退出，都由这个对象负责收尾。

```cpp
#include <QScopedValueRollback>

void Editor::refresh()
{
    if (m_refreshing) return;
    QScopedValueRollback refreshing(m_refreshing, true);

    if (!loadData()) return;
    updateControls();
}
```

第一行判断负责拒绝重入，第二行负责暂时改变标志并在退出时恢复。去掉第一行，守卫仍会恢复变量，但重复调用依然能进入函数。

## 2. 从局部对象理解 RAII

RAII 是 Resource Acquisition Is Initialization 的缩写，常译作“资源获取即初始化”。例如，`std::unique_ptr` 构造后负责管理对象，析构时释放它。把同一个思路用于临时状态，就可以在构造时保存原值，在析构时恢复原值。

### 2.1 手写一个只管理 bool 的小类

```cpp
class ScopedFlag
{
public:
    explicit ScopedFlag(bool &flag)
        : target(flag), previous(flag)
    {
        target = true;
    }

    ~ScopedFlag() noexcept { target = previous; }

    ScopedFlag(const ScopedFlag &) = delete;
    ScopedFlag &operator=(const ScopedFlag &) = delete;

private:
    bool &target;
    bool previous;
};
```

`target` 是引用，写入它会改变调用方的变量。`previous` 是值拷贝，即使原变量已经变化，它仍记得进入时的值。禁止复制可以避免两个对象重复恢复同一个标志。

```cpp
bool busy = false;
{
    ScopedFlag outer(busy);       // 保存 false，写入 true
    {
        ScopedFlag inner(busy);   // 保存 true，写入 true
    }                             // 恢复 true，外层仍在工作
}                                 // 恢复 false
```

### 2.2 析构究竟发生在什么时候

对于已经构造完成的自动局部对象，执行到右花括号、提前 `return`，以及异常向外传播发生栈展开时，都会结束相应对象的生命周期。同一作用域内的局部对象按构造完成的逆序析构。

例如，先打开文件，再为它登记一个写入结束标记的守卫。退出时守卫先写标记，文件随后关闭。若提前手动关闭文件，守卫运行时就可能写入失败。这个顺序也解释了为什么被 Lambda 引用的局部变量通常要先于守卫声明。

作用域可以小到一对花括号。如果只希望某段控件更新期间禁止刷新，可以用花括号包住这段代码，后面的通知就能在标志恢复后执行。

## 3. QScopeGuard 与 qScopeGuard 如何配合

### 3.1 先登记清理动作，成功后取消

```cpp
#include <QScopeGuard>

bool Editor::open()
{
    if (!reserveSlot()) return false;

    auto rollback = qScopeGuard([this] {
        releaseSlot();
    });

    if (!loadData()) return false;
    if (!createView()) return false;

    rollback.dismiss();
    return true;
}
```

这里假设 `reserveSlot()` 成功后占用一个名额，`releaseSlot()` 可以无异常地归还它。预留失败时没有名额要归还，所以守卫放在预留成功之后。直到所有必要步骤完成，才调用 `dismiss()` 让这个名额继续生效。

| 执行路径 | 守卫是否已创建 | 退出时是否调用 `releaseSlot()` |
| --- | --- | --- |
| 预留失败 | 否 | 否 |
| 加载或创建返回 `false` | 是 | 是 |
| 加载或创建抛出异常并向外展开 | 是 | 是，异常继续传播 |
| 创建成功，执行了 `dismiss()` | 是 | 否 |
| 创建成功，忘记调用 `dismiss()` | 是 | 是，即使返回值是 `true` |

**守卫不会检查函数返回值。** 默认行为是离开作用域时执行回调。若要表达“只在失败时撤销”，就要在成功路径上明确调用 `dismiss()`。[Qt 6.8 的 QScopeGuard 文档](https://doc.qt.io/qt-6.8/qscopeguard.html)

### 3.2 大写 Q 和小写 q 有什么区别

`QScopeGuard<F>` 是保存可调用对象的类模板，`qScopeGuard(...)` 是创建并返回守卫的工厂函数。每个 Lambda 表达式都有自己的类型，使用 `auto` 可以让编译器推导返回类型。

在 Qt 6.8.3 的 `QtCore/qscopeguard.h` 中，可以沿着三个成员理解它的实现。

- 构造时保存可调用对象，`m_invoke` 初始为 `true`。
- `dismiss()` 把 `m_invoke` 改成 `false`，调用当下不会执行清理。
- 析构时检查 `m_invoke`，仍为真才调用保存的函数。移动构造会把执行责任交给新对象，原守卫随之失效。

### 3.3 两个容易写错的细节

```cpp
qScopeGuard([&] { releaseSlot(); });  // 错误示范，临时对象在分号处析构
doWork();                            // 工作开始前名额就已归还
```

保存为 `auto rollback = qScopeGuard(...);`，守卫才能活到当前块结束。Qt 6.8.3 还为工厂函数加了 `[[nodiscard]]`，编译器可以对忽略返回值的写法发出警告。

Lambda 捕获也有生命周期。`[&]` 会引用用到的局部变量，`[this]` 保存指针，不延长对象寿命。如果清理需要使用登记当时的编号，按值捕获 `[this, id]` 更合适。守卫需要在它访问的对象仍有效时析构。

Qt 的守卫析构函数声明为 `noexcept`。清理回调一旦让异常逃出，程序会调用 `std::terminate()`。需要记录清理错误时，在清理函数内部处理。Qt 同样要求可调用对象的复制、移动过程不抛异常。

## 4. QScopedValueRollback 如何记住原值

### 4.1 两种构造方式

```cpp
int level = 1;
{
    QScopedValueRollback saved(level);      // 只保存 1
    level = 2;
}                                           // 恢复 1

{
    QScopedValueRollback temporary(level, 3); // 保存 1，立即写入 3
}                                             // 恢复 1
```

查看 Qt 6.8.3 的 `QtCore/qscopedvaluerollback.h`，可以看到它保存了目标变量的引用和一份旧值。单参数构造复制原值，双参数构造通过交换操作取出旧值并写入新值，析构时将保存的值移回目标变量。示例中的模板参数由 C++17 自动推导。[Qt 6.8 的 QScopedValueRollback 文档](https://doc.qt.io/qt-6.8/qscopedvaluerollback.html)

### 4.2 commit() 之后还会恢复吗

先猜一下，最后的 `page` 会等于 1、2 还是 3？

```cpp
int page = 1;
{
    QScopedValueRollback saved(page);
    page = 2;
    saved.commit();
    page = 3;
}
// page == 2
```

`commit()` 把调用时的当前值保存成新的恢复目标。退出时析构仍会赋值，所以最后得到 2。如果只看到 `commit()` 后立即返回的代码，很容易误以为它和 `dismiss()` 一样。再写一次 `page = 3` 就能看清区别。

| 操作 | 调用当下 | 作用域结束时 |
| --- | --- | --- |
| `QScopeGuard::dismiss()` | 取消回调 | 跳过清理 |
| `QScopedValueRollback::commit()` | 把恢复目标更新为当前值 | 恢复到更新后的值 |

## 5. 与 C#、Java 的写法对照

以“刷新期间防止同一线程同步重入”为例，三个版本都先检查标志，再在退出时恢复它。

**C# / WPF**

```csharp
if (_refreshing) return;
bool previous = _refreshing;
_refreshing = true;
try
{
    RefreshControls();
}
finally
{
    _refreshing = previous;
}
```

**Java / Android**

```java
if (refreshing) return;
boolean previous = refreshing;
refreshing = true;
try {
    refreshControls();
} finally {
    refreshing = previous;
}
```

**Qt / C++**

```cpp
if (m_refreshing) return;
QScopedValueRollback guard(m_refreshing, true);
refreshControls();
```

在这个例子中，入口判断已经保证旧值为 `false`。仍然写出 `previous`，是为了让同样的写法适用于下一节允许嵌套调用的辅助函数。

| 需求 | C# | Java | Qt / C++ |
| --- | --- | --- | --- |
| 作用域结束时执行清理 | `finally` | `finally` | `qScopeGuard` |
| 释放有明确所有者的资源 | `using` 调用 `Dispose()` | try-with-resources 调用 `close()` | RAII 对象的析构函数 |
| 临时改变变量 | 保存旧值并在 `finally` 恢复 | 保存旧值并在 `finally` 恢复 | `QScopedValueRollback` |

C# 的 `using` 和 Java 的 try-with-resources 都有明确的资源释放协议。C++ 直接利用对象析构，可以把多种退出动作组合在一起。例如，一个局部智能指针管理资源，一个守卫管理登记表，两者各自只做一件事。

## 6. Caliburn.Micro.Qt 实战

以下片段来自 `caliburn-micro-qt` 的两个提交。重构前为 `5fe14bf`，重构后为 `77d2816`。本地源码链接指向同级仓库，单独阅读本文也可以通过摘录跟踪执行过程。

### 6.1 showWindow() 已经用了 unique_ptr，为什么还需要守卫

[WindowManager::showWindow()](</Users/guhui/Githubs/caliburn-micro-qt/modules/Caliburn/Micro/Qt/src/WindowManager.cpp#L47>) 有一个容易忽略的细节。窗口创建完成之前，管理器就已经接管了 `entry`。

```cpp
auto entry = std::make_unique<ManagedWindow>(model);
QPointer<ManagedWindow> managed = entry.get();
// 省略信号连接
if (primary) m_managedWindow = std::move(entry);
else m_auxiliaryWindows.push_back(std::move(entry));
```

此时局部变量 `entry` 已经为空。即使函数马上返回，成员变量或容器仍然持有这个窗口。若主窗口创建失败却留在登记表里，下次再创建主窗就可能因为重复登记而被拒绝。

**重构前**，普通失败和异常各有一个调用 `releaseManagedWindow()` 的入口。下面把中间的创建代码省略掉。

```cpp
auto fail = [this, managed](const QString &message) {
    releaseManagedWindow(managed);
    return failWindow(message);
};
try {
    // 加载失败时需要显式写 return fail(...)。
    // 其余创建和激活步骤省略。
    return true;
} catch (...) {
    releaseManagedWindow(managed);
    throw;
}
```

**重构后**，登记完成就安排撤销动作。下面是 [WindowManager.cpp 中的创建流程](</Users/guhui/Githubs/caliburn-micro-qt/modules/Caliburn/Micro/Qt/src/WindowManager.cpp#L79>)。

```cpp
auto rollback = qScopeGuard([&] {
    if (managed) releaseManagedWindow(managed);
});
if (!managed->create(viewModel, options, url)) return false;
// 激活钩子可使用主窗及其引擎打开弹窗。
if (primary && !attachToWindow(managed->window()))
    return failWindow(QStringLiteral("Failed to attach the managed window"));
if (!managed->activateAndShow(options)) return false;
rollback.dismiss();
```

这里的 `managed` 是先于守卫声明的局部 `QPointer`。如果激活回调已经释放了对应对象，`if (managed)` 就会跳过这次清理。只有创建、必要的主窗关联、激活和展示都成功，才取消撤销动作。

```mermaid
flowchart TD
    A[管理器接管窗口并登记] --> B[创建作用域守卫]
    B --> C[创建窗口、关联主窗、激活和显示]
    C -->|成功| D["rollback.dismiss()"]
    D --> E[保留登记并返回成功]
    C -->|提前返回| F[守卫析构]
    C -->|异常向外传播| F
    F --> G[窗口仍存在时撤销登记并释放资源]
    G --> H[返回失败或继续传播异常]
```

再顺着 [releaseManagedWindow()](</Users/guhui/Githubs/caliburn-micro-qt/modules/Caliburn/Micro/Qt/src/WindowManager.cpp#L127>) 往下看。函数把登记表中的 `unique_ptr` 移到局部变量里，离开作用域就会触发 [ManagedWindow 的析构函数](</Users/guhui/Githubs/caliburn-micro-qt/modules/Caliburn/Micro/Qt/src/ManagedWindow.cpp#L13>)。析构函数负责释放桥接和引擎，必要时关闭模型。守卫只负责发起撤销，不需要再手动 `delete` 一次。

### 6.2 releaseAuxiliaryWindows() 为什么要保存旧值

重构前，[清理辅助窗口的函数](</Users/guhui/Githubs/caliburn-micro-qt/modules/Caliburn/Micro/Qt/src/WindowManager.cpp#L144>) 手动记录了进入时的状态。

```cpp
const bool previous = m_releasing;
m_releasing = true;
while (!m_auxiliaryWindows.empty()) releaseManagedWindow(m_auxiliaryWindows.back().get());
m_releasing = previous;
```

重构后，循环保持原样，进入和退出时对标志的操作集中到一行。

```cpp
QScopedValueRollback releasing(m_releasing, true);
while (!m_auxiliaryWindows.empty()) releaseManagedWindow(m_auxiliaryWindows.back().get());
```

这个函数有两种调用场景。主窗正常关闭时，服务可以直接清理辅助窗。应用强制释放全部窗口时，外层 [releaseWindows()](</Users/guhui/Githubs/caliburn-micro-qt/modules/Caliburn/Micro/Qt/src/WindowManager.cpp#L151>) 已经设置了清理标志。下面摘录通过线程检查后的代码。

```cpp
if (m_releasing) return;
QScopedValueRollback releasing(m_releasing, true);
prepareForShutdown();
if (m_managedWindow) releaseManagedWindow(m_managedWindow.get());
else releaseAuxiliaryWindows();
```

假设主窗仍存在，外层通过 `releaseManagedWindow(主窗)` 进入内层。跟踪两个同名局部变量就能回答开篇的问题。

| 执行位置 | 外层保存值 | 内层保存值 | 当前 `m_releasing` |
| --- | --- | --- | --- |
| 进入 `releaseWindows()` 前 | — | — | `false` |
| 创建外层守卫 | `false` | — | `true` |
| 进入 `releaseAuxiliaryWindows()` 并创建内层守卫 | `false` | `true` | `true` |
| 辅助窗释放完成，内层守卫析构 | `false` | — | **`true`** |
| 继续清理主窗 | `false` | — | `true` |
| 外层守卫析构 | — | — | `false` |

内层退出时必须恢复为 `true`。如果这里写死 `m_releasing = false`，主窗清理钩子就可能在外层尚未结束时再次进入 `releaseWindows()`。如果单独调用辅助窗清理，进入时是 `false`，同一行代码也能恢复到 `false`。

## 7. 动手验证与常见误区

### 7.1 一个可以直接运行的 Qt Core 实验

把下面两个文件放在同一个空目录。程序用布尔值模拟窗口登记，直接打印调用结束后的状态，无需加载 QML 或启动事件循环。

**CMakeLists.txt**

```cmake
cmake_minimum_required(VERSION 3.21)
project(ScopeDemo LANGUAGES CXX)
find_package(Qt6 6.8.3 REQUIRED COMPONENTS Core)
add_executable(ScopeDemo main.cpp)
target_compile_features(ScopeDemo PRIVATE cxx_std_17)
target_link_libraries(ScopeDemo PRIVATE Qt6::Core)
```

**main.cpp**

```cpp
#include <QScopeGuard>
#include <QScopedValueRollback>
#include <iostream>
#include <stdexcept>

enum class Outcome { Success, Failure, Exception };

bool openWindow(bool &registered, Outcome outcome)
{
    registered = true;
    auto rollback = qScopeGuard([&registered]() noexcept {
        registered = false;
    });

    if (outcome == Outcome::Failure) return false;
    if (outcome == Outcome::Exception) throw std::runtime_error("加载失败");
    rollback.dismiss();
    return true;
}

int main()
{
    std::cout << std::boolalpha;
    bool registered = false;
    openWindow(registered, Outcome::Failure);
    std::cout << "提前返回后仍登记 " << registered << '\n';
    try {
        openWindow(registered, Outcome::Exception);
    } catch (const std::runtime_error &e) {
        std::cout << "捕获异常 " << e.what() << "，仍登记 " << registered << '\n';
    }
    openWindow(registered, Outcome::Success);
    std::cout << "成功后仍登记 " << registered << '\n';

    bool releasing = false;
    {
        QScopedValueRollback outer(releasing, true);
        {
            QScopedValueRollback inner(releasing, true);
        }
        std::cout << "内层退出后仍在清理 " << releasing << '\n';
    }
    std::cout << "外层退出后仍在清理 " << releasing << '\n';

    int page = 1;
    {
        QScopedValueRollback saved(page);
        page = 2;
        saved.commit();
        page = 3;
    }
    std::cout << "最终页码 " << page << '\n';
}
```

在 macOS 终端中，假设 Qt 安装在 `$HOME/Qt/6.8.3/macos`，并且 CMake 和 Ninja 已经加入 PATH，执行以下命令。其他平台可在 Qt Creator 里打开 CMakeLists.txt，选择对应的 Qt 6.8.3 套件运行。

```bash
cmake -S . -B build -G Ninja -DCMAKE_PREFIX_PATH="$HOME/Qt/6.8.3/macos"
cmake --build build
./build/ScopeDemo
```

输出如下。

```text
提前返回后仍登记 false
捕获异常 加载失败，仍登记 false
成功后仍登记 true
内层退出后仍在清理 true
外层退出后仍在清理 false
最终页码 2
```

试着删掉 `rollback.dismiss()` 再运行一次。成功路径也会打印 `false`。再把 `saved.commit()` 注释掉，最终页码就会从 2 变成 1。两次实验分别改变了“是否执行”和“恢复到哪个值”。

### 7.2 为什么用在异步请求上，busy 马上就变回了 false

```cpp
void Editor::save()
{
    if (m_saving) return;
    QScopedValueRollback saving(m_saving, true);
    startAsyncUpload();  // 发起上传后立即返回
}                        // 这里就已经恢复 m_saving
```

守卫跟随 `save()` 的局部作用域。网络上传可能还要几秒钟，用户此时再按保存就能发出第二次请求。需要覆盖整个上传过程时，把忙状态交给请求对象管理，在完成、失败或取消的统一收尾路径中解除。可以对照 [Qt 原生 HTTP 实战](Qt%20原生%20HTTP%20实战——从%20JSON%20请求到图片下载.md) 中的请求生命周期。

### 7.3 使用前再检查三件事

- **被保护的对象能活到析构时吗？** 守卫引用的变量必须活得足够久。若同步回调可能销毁当前对象，也要检查对成员变量的引用。捕获 `this` 或给成员变量套一个值回滚守卫都不会延长对象寿命。
- **调用可能来自多个线程吗？** `QScopedValueRollback` 只读写目标变量。跨线程共享时仍需考虑线程归属、互斥或原子操作。同步重入和跨线程并发是两个问题，可结合 [Qt connect 信号槽连接方式详解](Qt%20connect信号槽连接方式详解.md) 阅读。
- **谁在释放资源？** 若 `unique_ptr` 已经拥有对象，让它负责删除。只有登记表、临时文件、外部句柄等还有独立的撤销动作时，才需要考虑额外的守卫。回滚某个变量也不会自动撤销文件写入或网络请求。

## 8. 选型速查

| 你想写的代码 | 建议 |
| --- | --- |
| “退出时总要执行这段操作” | `auto guard = qScopeGuard(...);` |
| “先安排撤销，全部成功后保留结果” | `qScopeGuard`，成功后调用 `dismiss()` |
| “先记住当前值，稍后我自己改” | `QScopedValueRollback guard(value);` |
| “本段代码临时使用另一个值” | `QScopedValueRollback guard(value, temporary);` |
| “后面即使再修改，也恢复到现在这个值” | `guard.commit();` |
| “任务结束后再清理，函数现在就返回” | 让任务对象或完成回调负责收尾 |

回到窗口管理的两个例子，创建失败要执行“撤销登记”这个动作，所以用 `qScopeGuard`。清理辅助窗只需要记住进入时的标志，所以用 `QScopedValueRollback`。写代码前先确定清理时机，再问自己要执行什么动作、恢复哪个值。

查阅 Qt 6.8 官方文档时，可以直接对照 [QScopeGuard 的回调与 dismiss()](https://doc.qt.io/qt-6.8/qscopeguard.html) 和 [QScopedValueRollback 的构造函数与 commit()](https://doc.qt.io/qt-6.8/qscopedvaluerollback.html)。
