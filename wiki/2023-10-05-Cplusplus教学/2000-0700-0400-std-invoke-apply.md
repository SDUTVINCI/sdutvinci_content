---
vinciId: 792bc67b-fdd2-45d6-9e6b-bb4c1a86d428
title: std::invoke 与 std::apply
description: 本节解决什么问题
authors:
  - dongjiahui
publishedAt: 2026-12-30T07:39:48.778Z
updatedAt: 2026-12-30T07:39:48.778Z
---

## 本节解决什么问题

普通函数、成员函数指针、Lambda 和函数对象的调用形式不同；tuple 保存的参数也需要逐个 get。通用库需要统一调用接口。

## 这个特性是什么

`std::invoke` 按规则调用可调用对象及成员指针；`std::apply` 将 tuple-like 的元素按下标展开为参数，再执行调用。它们非常适合回调适配与协议解包。

## C++ 标准版本

C++17 引入 `std::invoke` 和 `std::apply`；C++23 有进一步通用化及 invoke_r。

## 需要的头文件

`<functional>` 提供 invoke；`<tuple>` 提供 apply；`<utility>` 提供 forward。

## 基本语法

```cpp
std::invoke(callable, args...);
std::apply(callable, tuple);
```

## 常用用法

| 写法 | 说明 |
|:---|:---|
| `std::invoke(f, args...)` | 调用普通可调用对象 |
| `std::invoke(&C::method, obj, args...)` | 调用成员函数 |
| `std::invoke(&C::member, obj)` | 访问成员数据 |
| `std::apply(f, t)` | 展开 tuple 中的元素 |
| `std::forward<Args>(args)...` | 在适配器中转发参数包 |

## 示例代码

### 示例 1：统一调用普通函数、Lambda 和成员函数（C++17）

```cpp
#include <functional>
#include <iostream>

int add(int a, int b) { return a + b; }

struct Motor
{
    int speed = 0;
    void set(int value) { speed = value; }
};

int main()
{
    Motor motor;
    std::cout << std::invoke(add, 1, 2) << "\n";
    std::invoke(&Motor::set, motor, 120);
    std::cout << std::invoke(&Motor::speed, motor) << "\n";
    const auto twice = [](int n) { return n * 2; };
    std::cout << std::invoke(twice, 4) << "\n";
    return 0;
}
```

**运行结果**：

```text
3
120
8
```

invoke 可以统一表达这三种调用方式，成员数据访问仍需对象生存期有效。

### 示例 2：将解码字段作为回调参数传递（C++17）

```cpp
#include <functional>
#include <iostream>
#include <tuple>
#include <utility>

template<typename Callback, typename Tuple>
decltype(auto) dispatch(Callback&& callback, Tuple&& fields)
{
    return std::apply(std::forward<Callback>(callback),
                      std::forward<Tuple>(fields));
}

int main()
{
    auto values = std::make_tuple(1, 2.5);
    const auto handler = [](int id, double speed)
    {
        std::cout << id << ", " << speed << "\n";
        return id;
    };
    std::cout << dispatch(handler, values) << "\n";
    return 0;
}
```

**运行结果**：

```text
1, 2.5
1
```

在本例里，`std::apply(handler, values)` 相当于 `std::invoke(handler, std::get<0>(values), std::get<1>(values))`。本例为了演示返回值，回调返回了 `id`。

串口协议包中经常用两次 `std::apply` 完成解包和分发。假设回调接收电机编号和转速，先准备 `std::tuple<std::uint8_t, std::uint16_t> values{};`。第一次展开时，用 `auto&...` 把两个元素交给解包函数写入。解包成功后，再用 `std::apply(handler, values)` 调用回调。若第一次写成 `auto...`，解包函数只会修改副本，回调收到的仍是两个零。

### 示例 3：用泛型 Lambda 遍历 tuple 回调（C++17）

```cpp
#include <iostream>
#include <tuple>

int main()
{
    auto callbacks = std::make_tuple(
        [] { std::cout << "read\n"; },
        [] { std::cout << "write\n"; });
    std::apply([](auto&... entries) { (entries(), ...); }, callbacks);
    return 0;
}
```

**运行结果**：

```text
read
write
```

apply 将元素传给泛型 Lambda，逗号折叠逐项执行回调。

## 运行结果

见上方每个完整示例的运行结果。复制到单个 .cpp 文件后，启用对应的 C++ 标准即可验证。

## 示例中的关键语法解释

| 示例 | 重点 |
|:---|:---|
| 示例 1 | 统一调用普通函数、Lambda 和成员函数 |
| 示例 2 | 将解码字段作为回调参数传递 |
| 示例 3 | 用泛型 Lambda 遍历 tuple 回调 |

## 常见错误

**错误 1：认为 apply 可以直接展开任意 vector**

vector 的元素数量在运行期变化，不是固定 tuple-like。

**错误 2：保存裸对象指针却没有保证生存期**

invoke 不管理目标对象。

**错误 3：返回 decltype(auto) 后随意保存引用**

向外返回的引用必须指向仍存在的对象。

## 使用建议

1. 普通调用无需强制使用 invoke，通用库中有价值。
2. tuple 参数适配优先 apply。

## 小结

- invoke 统一调用语法，apply 展开 tuple。
- 两者常与参数包、转发引用组合。
