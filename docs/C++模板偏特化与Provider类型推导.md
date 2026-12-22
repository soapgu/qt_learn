# C++ 模板偏特化实战——从工厂函数推导 Provider 类型

在 `caliburn-micro-qt` 的 IoC 重构中，启动器要注册一个 Provider，业务代码要通过同一类型的 Provider 获取服务。应用只写一次工厂函数，就可以让两边共用同一份类型信息。

```cpp
using IoC = ApplicationIoC<makeApplicationProvider>;

// 在启动器的 configure() 中
configureIoC<IoC>(m_session, m_settings);

// 在绑定生效后
auto windows = IoC::Get<IWindowManager>();
auto model = IoC::Create<GameViewModel>();
```

第一次读框架代码，最容易卡在这行继承声明上。

```cpp
template<auto Factory>
class ApplicationIoC
    : public TypedIoC<typename IoCDetail::ProviderFactoryTraits<decltype(Factory)>::Provider>
{
public:
    static constexpr auto makeProvider = Factory;
};
```

**如果工厂返回 `std::shared_ptr<MyProvider>`，上面的基类就是 `TypedIoC<MyProvider>`。** 编译器只读工厂的签名就能确定基类。下面用 C++17 一步步还原这个过程，最后有一份无需 Qt 和 Boost.DI 的完整示例。

## 1. 先分清函数、函数指针和返回类型

从一个普通函数开始。

```cpp
int add(int a, int b) { return a + b; }

int (*func)(int, int) = &add;
```

读声明时，先找到变量名 `func`。`(*func)` 表示它是一个指针，右边的 `(int, int)` 表示它指向的函数接收两个整数，最左边的 `int` 是返回类型。

去掉变量名，就得到了能用作模板参数的函数指针类型。

```cpp
using FunctionType = int (*)(int, int);
FunctionType func2 = &add;
```

换成一个创建 Provider 的工厂。这里只声明函数，已经足够进行类型推导。

```cpp
struct MyProvider {};
std::shared_ptr<MyProvider> makeProvider(int, double);
```

| 表达式 | 编译器得到的类型 |
| --- | --- |
| `decltype(makeProvider)` | `std::shared_ptr<MyProvider>(int, double)`，函数类型 |
| `decltype(&makeProvider)` | `std::shared_ptr<MyProvider> (*)(int, double)`，函数指针类型 |
| `decltype(makeProvider(1, 2.0))` | `std::shared_ptr<MyProvider>`，调用表达式的结果类型 |

第三行看起来像调用，但 `decltype` 中的表达式不会执行。它的局限在于必须写出一组合法实参。框架事先不知道应用需要哪些参数，所以选择从第二行的函数指针类型入手。

## 2. 用最小例子理解偏特化

先把函数指针放到一边。假设输入只有 `std::shared_ptr<int>`，怎样取出里面的 `int`？

```cpp
template<class T>
struct ExtractType {};                      // 主模板

template<class T>
struct ExtractType<std::shared_ptr<T>>      // 偏特化
{
    using Type = T;
};

using Result = ExtractType<std::shared_ptr<int>>::Type;
static_assert(std::is_same_v<Result, int>);
```

主模板给出一般形式，偏特化为某一类输入提供更具体的定义。这里仍然保留了待推导的 `T`，所以叫**偏特化**。

把实际输入和偏特化写在上下两行，就能看到编译器如何推导。

```text
实际输入    std::shared_ptr<int>
匹配模式    std::shared_ptr<T>
推导结果                    T = int
```

两个定义里的 `T` 各有自己的作用域。在主模板中，参数代表整个输入类型。在偏特化中，参数代表智能指针里面的类型。对于上面的输入，编译器选用偏特化。

如果改用 `ExtractType<int>`，它无法匹配 `std::shared_ptr<T>`，于是选用主模板。空的主模板本身合法，但访问 `ExtractType<int>::Type` 会失败，因为它没有定义 `Type`。

## 3. 为什么要写 using Provider = P？

先看一个普通类。

```cpp
struct Example
{
    using Number = int;
};

Example::Number value = 100;  // 等价于 int value = 100;
```

`using` 给已有类型起了一个名字。这里的 `Number` 是公开的成员类型别名，可以通过 `Example::Number` 访问。

同理，在下面的偏特化中，编译器通过匹配已经知道了 `P`，但外部还需要一个名字来读取推导结果。

```cpp
template<class P, class... Args>
struct ProviderFactoryTraits<std::shared_ptr<P> (*)(Args...)>
{
    using Provider = P;
};
```

- `P` 是偏特化的模板参数，只在相应的模板作用域中可见。
- `Provider` 是这个结构体公开的类型别名，外部可以通过 `::Provider` 访问。
- `using Provider = P;` 不会创建对象，也不会再推导一次类型。

```cpp
using FactoryType = decltype(&makeProvider);
using Traits = IoCDetail::ProviderFactoryTraits<FactoryType>;

using Result = Traits::Provider;  // MyProvider
// using Wrong = Traits::P;      // 错误，P 不是类成员
```

这里的 `Provider` 是作者选择的名称。若改成 `using type = P;`，外部相应改用 `Traits::type` 即可。

## 4. 同一个 ProviderFactoryTraits 为什么写了三遍？

完整定义如下。这里有**一个类模板的主模板和两个偏特化**。函数重载会根据调用实参选择函数，这里则根据模板实参选择类的定义。

```cpp
namespace IoCDetail {

template<class>
inline constexpr bool alwaysFalse = false;

// ① 主模板，处理无法匹配的类型
template<class Factory>
struct ProviderFactoryTraits
{
    static_assert(alwaysFalse<Factory>,
                  "ApplicationIoC 要求工厂函数返回 std::shared_ptr<P>");
};

// ② 普通函数指针，提取返回值里的 P
template<class P, class... Args>
struct ProviderFactoryTraits<std::shared_ptr<P> (*)(Args...)>
{
    using Provider = P;
};

// ③ noexcept 函数指针，继承②公开的类型别名
template<class P, class... Args>
struct ProviderFactoryTraits<std::shared_ptr<P> (*)(Args...) noexcept>
    : ProviderFactoryTraits<std::shared_ptr<P> (*)(Args...)> {};

} // namespace IoCDetail
```

| 输入类型 | 选用的定义 | 如何得到结果 |
| --- | --- | --- |
| `std::shared_ptr<MyProvider> (*)(int)` | ② | 直接定义 `Provider = MyProvider` |
| `std::shared_ptr<MyProvider> (*)() noexcept` | ③ | 继承②中的 `Provider` |
| `std::unique_ptr<MyProvider> (*)()` | ① | 实例化主模板时给出编译错误 |
| `int` | ① | 同样无法匹配函数指针模式 |

编译器不会按书写顺序执行三段代码。能匹配偏特化时，选用最匹配的定义。只有③显式继承了②，偏特化与主模板之间没有自动继承关系。

### 4.1 先看②，P 和 Args... 是怎样分开的？

把贪吃蛇项目的两个服务参数代入，暂时用 `MyProvider` 代替真实的长类型名。

```cpp
std::shared_ptr<MyProvider> makeApplicationProvider(
    GameSessionService &session,
    SettingsService &settings);
```

```text
实际类型    std::shared_ptr<MyProvider> (*)(GameSessionService &, SettingsService &)
匹配模式    std::shared_ptr<P>          (*)(Args...)
```

编译器同时推导出两部分。

| 模板参数 | 推导结果 |
| --- | --- |
| `P` | `MyProvider` |
| `Args...` | `GameSessionService &`、`SettingsService &`，两个引用类型 |

`class... Args` 声明了一个类型参数包，`(Args...)` 将它展开成函数参数列表。这个包可以为空，也能包含多个类型。

| 工厂签名 | P | Args... |
| --- | --- | --- |
| `std::shared_ptr<A> f()` | `A` | 空 |
| `std::shared_ptr<A> f(int)` | `A` | `int` |
| `std::shared_ptr<B> f(int, double &)` | `B` | `int`、`double &` |

匹配函数签名时需要接住参数列表，但基类只关心 `P`，所以类体里只公开 `Provider`。参数类型仍保留在原函数指针中，真正调用工厂时编译器会检查实参。

### 4.2 再看③，空的花括号为什么有用？

从 C++17 起，`noexcept` 会影响函数类型。下面两个指针类型不同。

```cpp
using Normal = std::shared_ptr<MyProvider> (*)();
using Safe   = std::shared_ptr<MyProvider> (*)() noexcept;

static_assert(!std::is_same_v<Normal, Safe>);
```

第三个定义中，关键代码写在花括号前面的继承列表里。将模板参数替换成具体类型后，可以这样理解它的结构。

```cpp
struct NormalTraits
{
    using Provider = MyProvider;
};

struct SafeTraits : NormalTraits {};

using Result = SafeTraits::Provider;  // 在基类中找到 MyProvider
```

③匹配带 `noexcept` 的签名，再用相同的 `P` 和 `Args...` 构造一个不带 `noexcept` 的签名作为②的模板实参。这样既能复用②的类型别名，也不会修改实际保存的工厂函数指针。

如果直接在③中再写一次 `using Provider = P;`，当前也能得到相同结果。继承让提取逻辑只需维护一份。

### 4.3 最后看①，alwaysFalse 为什么要写成模板？

假设工厂返回了独占指针。

```cpp
std::unique_ptr<MyProvider> badFactory();
using BadTraits = IoCDetail::ProviderFactoryTraits<decltype(&badFactory)>;
// using BadProvider = BadTraits::Provider;  // 取消注释可观察断言
```

函数返回类型无法匹配 `std::shared_ptr<P>`。当编译器需要查找 `BadTraits::Provider` 时，就必须实例化主模板，触发 `static_assert`。仅给类模板特化取个别名，未必会立即实例化它的类体。

```cpp
template<class>
inline constexpr bool alwaysFalse = false;
```

这是一个变量模板。写成 `template<class T>` 也可以，定义中用不到参数名，所以省掉了。对任意给定类型，`alwaysFalse<T>` 的值都是 `false`。

为什么不直接写 `static_assert(false, "...")`？部分按早期 C++17 规则工作的编译器会在读取模板定义时直接报错，即使应用只使用合法的工厂。把条件写成依赖模板参数的 `alwaysFalse<Factory>`，可以把检查推迟到主模板实际实例化时。较新的编译器可能已经实现相关缺陷修正，允许直接写 `false`。

## 5. 从内向外读懂整行继承声明

```cpp
public TypedIoC<typename IoCDetail::ProviderFactoryTraits<decltype(Factory)>::Provider>
```

### 5.1 为什么外面是 template<auto Factory>，里面是 template<class Factory>？

这两个同名参数属于不同模板，含义也不同。

| 声明位置 | 参数代表什么 | 例子 |
| --- | --- | --- |
| `ApplicationIoC` 的 `template<auto Factory>` | 编译期确定的值 | 函数指针 `&makeProvider` |
| `ProviderFactoryTraits` 的 `template<class Factory>` | 类型 | `std::shared_ptr<MyProvider> (*)(int, double)` |

C++17 的 `template<auto Factory>` 允许编译器推导非类型模板参数的类型。传入普通函数名时，这里的按值参数会得到函数指针。因此 `decltype(Factory)` 正好完成从值到类型的转换。

即使两个工厂签名一样，也可以指向不同的函数。保留指针值才能在启动时调用指定的那一个。

### 5.2 typename 又是什么意思？

看两个同名成员。

```cpp
struct A { using Value = int; };
struct B { static constexpr int Value = 100; };
```

`A::Value` 是类型，`B::Value` 是数值。当写成 `T::Value` 时，具体含义取决于模板参数 `T`。在本文的 C++17 模板实参位置，使用 `typename` 告诉编译器把后面的依赖名称解析为类型。

```cpp
typename IoCDetail::ProviderFactoryTraits<decltype(Factory)>::Provider
```

这里 `typename` 修饰的是整个以 `::Provider` 结尾的限定名称。它只帮助编译器解析语法，具体的推导已经由偏特化完成。

### 5.3 把长表达式拆成四行

以 `ApplicationIoC<makeProvider>` 为例，用具体类型还原。

```cpp
using FactoryType = decltype(&makeProvider);
using Traits      = IoCDetail::ProviderFactoryTraits<FactoryType>;
using Provider    = Traits::Provider;
using Base        = TypedIoC<Provider>;  // TypedIoC<MyProvider>
```

这里的 `Traits` 已经是具体类型，编译器能查到 `Provider` 的定义，所以可以省略 `typename`。

如果想让框架的继承声明读起来更短，可以给提取过程起一个别名。下面是等价的阅读辅助写法。

```cpp
namespace IoCDetail {
template<auto Factory>
using ProviderOf = typename ProviderFactoryTraits<decltype(Factory)>::Provider;
}

template<auto Factory>
class ApplicationIoC : public TypedIoC<IoCDetail::ProviderOf<Factory>>
{
public:
    static constexpr auto makeProvider = Factory;
};
```

## 6. 为什么注册和访问能用同一个 Provider？

启动器中与类型推导相关的代码可以简化为下面几行，省略了登记阶段和重复注册检查。

```cpp
template<class AppIoC, class... Args>
bool configureIoC(Args&&... args)
{
    return setInstanceProvider(
        AppIoC::makeProvider(std::forward<Args>(args)...));
}
```

注意这里又出现了一个 `Args...`。它由调用 `configureIoC` 时传入的实参推导，负责完美转发。前面偏特化里的 `Args...` 来自工厂声明的形参列表。两个参数包彼此独立。

```text
应用定义   using IoC = ApplicationIoC<makeApplicationProvider>
                              │
             ┌────────────────┴────────────────┐
             ▼                                 ▼
编译期读取工厂签名                       配置时调用工厂
ProviderFactoryTraits                    IoC::makeProvider(...)
             │                                 │
             ▼                                 ▼
提取出 MyProvider                        返回 shared_ptr<MyProvider>
             │                                 │
             ▼                                 ▼
TypedIoC<MyProvider>                     setInstanceProvider<MyProvider>
```

两侧的模板参数都在编译期确定。运行时才会调用工厂、创建 Provider 并登记实例。只要两边使用同一个应用别名，工厂返回的类型在各编译单元中一致，就无需手动重复填写 Provider 类型。

**项目中的一个实际边界。** 在 macOS Clang 与贪吃蛇项目使用的 Boost.DI v1.3.2 联调中，直接将 `make_injector` 返回的局部类型放入公开的 Provider 类型，曾导致不同 `.cpp` 文件之间出现 `ProviderTypeMismatch`。联调时采用了具有稳定类型身份的 `boost::di::injector<...>`，在头文件声明返回类型，在一个 `.cpp` 中完成组装。单纯给局部类型增加一个 `using` 别名无法改变它的类型身份。

## 7. 完整实验，验证推导过程中没有调用工厂

将下面的代码保存为 `provider_traits.cpp`。实验用一个只保存类型信息的 `TypedIoC` 代替框架实现，便于单独观察模板行为。

```cpp
#include <iostream>
#include <memory>
#include <type_traits>

namespace IoCDetail {

template<class>
inline constexpr bool alwaysFalse = false;

template<class Factory>
struct ProviderFactoryTraits
{
    static_assert(alwaysFalse<Factory>,
                  "ApplicationIoC 要求工厂函数返回 std::shared_ptr<P>");
};

template<class P, class... Args>
struct ProviderFactoryTraits<std::shared_ptr<P> (*)(Args...)>
{
    using Provider = P;
};

template<class P, class... Args>
struct ProviderFactoryTraits<std::shared_ptr<P> (*)(Args...) noexcept>
    : ProviderFactoryTraits<std::shared_ptr<P> (*)(Args...)> {};

} // namespace IoCDetail

template<class P>
struct TypedIoC {};

template<auto Factory>
class ApplicationIoC
    : public TypedIoC<typename IoCDetail::ProviderFactoryTraits<decltype(Factory)>::Provider>
{
    static_assert(Factory != nullptr, "工厂函数不能为空");

public:
    static constexpr auto makeProvider = Factory;
};

struct MyProvider {};
int calls = 0;

std::shared_ptr<MyProvider> makeProvider(int, double)
{
    ++calls;
    return std::make_shared<MyProvider>();
}

std::shared_ptr<MyProvider> emptyFactory() noexcept { return {}; }
std::unique_ptr<MyProvider> badFactory() { return {}; }

int main()
{
    using IoC = ApplicationIoC<makeProvider>;
    using SafeIoC = ApplicationIoC<emptyFactory>;
    using Expected = TypedIoC<MyProvider>;

    static_assert(std::is_base_of_v<Expected, IoC>);
    static_assert(std::is_base_of_v<Expected, SafeIoC>);
    static_assert(noexcept(SafeIoC::makeProvider()));

    // 取消下一行注释，观察主模板的错误提示。
    // using Bad = IoCDetail::ProviderFactoryTraits<decltype(&badFactory)>::Provider;

    std::cout << "创建前调用次数 = " << calls << '\n';
    auto provider = IoC::makeProvider(1, 2.0);
    std::cout << "创建后调用次数 = " << calls << '\n';
    return provider && calls == 1 ? 0 : 1;
}
```

在 macOS 或 Linux 下编译运行。

```sh
c++ -std=c++17 -Wall -Wextra -pedantic provider_traits.cpp -o provider_traits
./provider_traits
```

预期输出如下。

```text
创建前调用次数 = 0
创建后调用次数 = 1
```

前两个 `static_assert` 验证两种工厂推导出的基类相同，第三个验证原工厂的 `noexcept` 属性仍然保留。运行结果则说明，只有执行 `IoC::makeProvider(1, 2.0)` 时工厂才真正被调用。

## 8. 回头再看三个定义

再次读到这段代码时，可以先找 `using Provider = P;`，再往上看 `P` 出现在匹配模式的哪个位置。

- **普通工厂**从返回值 `std::shared_ptr<P>` 中推导出 `P`，用 `::Provider` 公开结果。
- **带 noexcept 的工厂**通过继承取得同一个类型别名，所以类体可以为空。
- **其他输入**在实例化主模板时触发断言，因而无需提供任何结果类型。

这也解释了为什么写了三个定义，却只需要写一次 `using Provider = P;`。
