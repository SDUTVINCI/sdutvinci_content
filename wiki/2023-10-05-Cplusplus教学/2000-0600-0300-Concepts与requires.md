---
vinciId: 31cc7c33-6172-4df6-91bf-c2d200a82646
title: Concepts 与 requires
description: 本节解决什么问题
authors:
  - dongjiahui
publishedAt: 2026-12-30T07:39:48.842Z
updatedAt: 2026-12-30T07:39:48.842Z
---

## 本节解决什么问题

串口打包函数如果接受任意类型，传错参数后，编译器可能在多层模板展开后才报错。可以用 concept 在函数入口限定允许的字段类型，让错误更容易定位。

**前置知识**　先熟悉模板参数推导和 `type_traits`。如果只写 C++20 新代码，可以直接看下面的约束示例，再对照上一节的 SFINAE。

## 这个特性是什么

Concept 是命名的编译期约束。requires 子句将约束附加到模板；requires 表达式可以检测类型、表达式和其他条件。约束不满足的候选通常不会参与后续重载选择。

## C++ 标准版本

C++20。

## 需要的头文件

`<concepts>` 提供标准 concepts；`<type_traits>` 可组合自定义条件。

## 基本语法

```cpp
template<typename T>
concept WireField = std::is_integral_v<T>;

template<WireField T>
void pack(T value);
```

## 常用用法

| 写法 | 说明 |
|:---|:---|
| `std::integral<T>` | 整型 concept |
| `std::same_as<A,B>` | 类型相同 |
| `template<Concept T>` | 约束模板参数 |
| `requires Condition<T>` | requires 子句 |
| `requires(T x) { x.size(); }` | requires 表达式检测可用性 |
| `template<WireField... T>` | 约束参数包的每个元素 |

## 示例代码

### 示例 1：给协议字段声明白名单（C++20）

```cpp
#include <concepts>
#include <cstdint>
#include <iostream>

template<typename T>
concept WireField =
    std::same_as<T, std::uint8_t> ||
    std::same_as<T, std::uint16_t>;

template<WireField T>
void report(T value)
{
    std::cout << static_cast<unsigned>(value) << "\n";
}

int main()
{
    static_assert(WireField<std::uint16_t>);
    static_assert(!WireField<double>);
    report(std::uint16_t{42});
    return 0;
}
```

**运行结果**：

```text
42
```

本例只允许两种无符号整数。若协议增加了定长数组，可以再定义数组的匹配规则，并检查每个元素的类型。

### 示例 2：requires 表达式检测访问接口（C++20）

```cpp
#include <concepts>
#include <cstddef>
#include <iostream>
#include <vector>

template<typename T>
concept Sized = requires(const T& value)
{
    { value.size() } -> std::convertible_to<std::size_t>;
};

template<Sized T>
std::size_t count(const T& value)
{
    return value.size();
}

int main()
{
    static_assert(Sized<std::vector<int>>);
    static_assert(!Sized<int>);
    const std::vector<int> values = {1, 2, 3};
    std::cout << count(values) << "\n";
    return 0;
}
```

**运行结果**：

```text
3
```

拆开看 `{ value.size() } -> std::convertible_to<std::size_t>;`。先检查能否对 `const T&` 调用 `size()`，再检查结果能否转换为 `std::size_t`。只提供非 `const` 的 `size()` 会在第一步失败，返回 `void` 则在第二步失败。整个检测不执行调用，也不保证返回的数字在业务范围内。

### 示例 3：约束参数包（C++20）

```cpp
#include <concepts>
#include <iostream>
#include <type_traits>

template<std::integral... T>
auto sum(T... values)
{
    return (0 + ... + values);
}

template<typename... T>
    requires ((std::integral<T> && !std::is_const_v<T> && !std::is_volatile_v<T>) && ...)
void reset(T&... fields)
{
    ((fields = T{}), ...);
}

int main()
{
    int a = 7;
    int b = 8;
    std::cout << sum(a, b) << "\n";
    reset(a, b);
    std::cout << a << ", " << b << "\n";
    return 0;
}
```

**运行结果**：

```text
15
0, 0
```

`reset(a, b)` 的条件对每个形参分别检查，再用逻辑与合并。把 `b` 改成 `const int`，第二项就会失败，整个重载不再可选。这里只接受可写、非 `volatile` 的整数，因而可以用 `T{}` 清零。

串口协议包中，解包函数往往需要做三项检查。先用 `WireField` 限制字段类型，再用 `requires` 子句排除只读的输出参数。最后，在收到数据后比较实际负载长度与预期长度。第三项取决于本次收到的字节，无法在编译期用 `static_assert` 完成。

## 运行结果

见上方每个完整示例的运行结果。复制到单个 .cpp 文件后，启用对应的 C++ 标准即可验证。

## 示例中的关键语法解释

| 示例 | 重点 |
|:---|:---|
| 示例 1 | 给协议字段声明白名单 |
| 示例 2 | requires 表达式检测访问接口 |
| 示例 3 | 约束参数包 |

## 常见错误

**错误 1：用 concept 检查运行时数值范围**

concept 约束类型及编译期性质，运行时数据需要 if。

**错误 2：只有语法正确就以为语义可靠**

requires 不证明业务语义、线程安全或性能。

**错误 3：用 concept 自动替代全部 static_assert**

接口候选约束和函数体内部不变量各有用途。

## 使用建议

1. 新 C++20 泛型接口优先可读 concepts。
2. 白名单类型和运行时帧长度检查分开。

## 小结

- concept 命名约束，requires 表达要求。
- 可和 type_traits、参数包、fold 组合。
