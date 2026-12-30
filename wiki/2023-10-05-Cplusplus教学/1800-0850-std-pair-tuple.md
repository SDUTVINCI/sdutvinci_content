---
vinciId: 064654bf-bbb3-42cc-838c-6b9127ec26ce
title: std::pair 与 std::tuple
description: 本节解决什么问题
authors:
  - dongjiahui
publishedAt: 2026-12-30T07:39:49.062Z
updatedAt: 2026-12-30T07:39:49.062Z
---

## 本节解决什么问题

函数有时需要同时返回坐标、状态和数据，或者把不同类型的值作为一组传递。若为每种临时结果定义一个结构体，会产生不少重复代码。

## 这个特性是什么

`std::pair<A, B>` 保存两个对象；`std::tuple<T...>` 保存任意数量、类型可以不同的对象。两者都拥有各自保存的值（若元素类型是引用，则借用对象）。它们不等于数组，元素类型可以不同，数量和类型在编译期确定。

## C++ 标准版本

`std::pair` 在 C++98 已有；`std::tuple`、make_tuple、按下标 get 的 pair 支持属于 C++11；C++14 可按唯一类型 get；C++17 支持结构化绑定和类模板参数推导。

## 需要的头文件

`<utility>` 提供 pair、make_pair；`<tuple>` 提供 tuple、make_tuple、tie、get。

## 基本语法

```cpp
std::pair<int, bool> result = {10, true};
std::tuple<double, double, int> pose = {1.0, 2.0, 3};
```

## 常用用法

| 写法 | 说明 |
|:---|:---|
| `p.first / p.second` | 访问 pair 的两个成员 |
| `std::get<0>(t)` | 按编译期下标取元素 |
| `std::make_tuple(a, b)` | 推导元素类型并构造 tuple |
| `std::tie(a, b)` | 创建引用组成的 tuple |
| `auto [a, b] = p` | C++17 结构化绑定 |

## 示例代码

### 示例 1：pair 表示计算结果及成功标志（C++11）

```cpp
#include <iostream>
#include <utility>

std::pair<int, bool> divide(int a, int b)
{
    if (b == 0)
    {
        return {0, false};
    }
    return {a / b, true};
}

int main()
{
    const auto result = divide(10, 2);
    std::cout << std::boolalpha << result.first << ", " << result.second << "\n";
    std::cout << divide(10, 0).second << "\n";
    return 0;
}
```

**运行结果**：

```text
5, true
false
```

first 是数据，second 是成功标志。只有成功时才应该读取有效结果。长期对外接口可以优先使用带语义名称的结构体或 expected。

### 示例 2：tuple 保存机器人位姿和状态（C++11）

```cpp
#include <iostream>
#include <tuple>

std::tuple<double, double, int> read_pose()
{
    return std::make_tuple(1.5, 2.5, 1);
}

int main()
{
    const auto pose = read_pose();
    std::cout << std::get<0>(pose) << ", " << std::get<1>(pose) << "\n";

    double x = 0.0;
    double y = 0.0;
    int state = 0;
    std::tie(x, y, state) = pose;
    std::cout << x << ", " << y << ", " << state << "\n";
    return 0;
}
```

**运行结果**：

```text
1.5, 2.5
1.5, 2.5, 1
```

get 的下标是编译期常量，从 0 开始。tie 返回引用组成的 tuple，赋值会修改原变量，而不是创建新的 x、y。

### 示例 3：结构化绑定与引用（C++17）

```cpp
#include <iostream>
#include <tuple>

int main()
{
    std::tuple<int, int> velocity = {10, 20};
    auto [vx, vy] = velocity;
    vx = 100;
    std::cout << std::get<0>(velocity) << "\n";

    auto& [rx, ry] = velocity;
    rx = 200;
    ry = 300;
    std::cout << std::get<0>(velocity) << ", " << std::get<1>(velocity) << "\n";
    return 0;
}
```

**运行结果**：

```text
10
200, 300
```

按值绑定复制 tuple；引用绑定借用原 tuple。后续 `std::apply` 一节还会介绍如何把它的元素作为函数参数展开。

## 运行结果

见上方每个完整示例的运行结果。复制到单个 .cpp 文件后，启用对应的 C++ 标准即可验证。

## 示例中的关键语法解释

| 示例 | 重点 |
|:---|:---|
| 示例 1 | pair 表示计算结果及成功标志 |
| 示例 2 | tuple 保存机器人位姿和状态 |
| 示例 3 | 结构化绑定与引用 |

## 常见错误

**错误 1：把 get 的下标写成运行期变量**

`std::get<i>` 的 i 必须编译期确定。若元素为同一类型且需要动态下标，使用 array/vector。

**错误 2：把 tie 返回结果保存到对象销毁之后**

tie 只保存引用，原对象必须在访问时仍然有效。

**错误 3：用 tuple 堆积没有名称的业务字段**

字段比较多时用 struct，避免读者需要记住第 3 个元素是什么。

## 使用建议

1. 两个临时结果适合 pair，多种固定类型适合 tuple。
2. 公共协议和位姿数据优先选择有意义的字段名。
3. 配合结构化绑定和 `std::apply` 减少手写 get。

## 小结

- pair 保存两个值，tuple 保存固定数量的异构值。
- get 使用编译期下标；tie 创建引用。
- 结构化绑定支持值绑定和引用绑定。
