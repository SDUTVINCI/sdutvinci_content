---
vinciId: 18fb968d-06ca-49c6-8347-bde1a565abdf
title: std::string_view
description: 本节解决什么问题
authors:
  - dongjiahui
publishedAt: 2026-12-30T07:39:48.767Z
updatedAt: 2026-12-30T07:39:48.767Z
---

## 本节解决什么问题

处理命令字符串、参数名称和日志标签时，函数只想读取一段字符，不需要复制整条字符串。

## 这个特性是什么

`std::string_view` 是非拥有的只读字符范围。通常保存起始地址和长度；构造、拷贝视图不复制字符。它与 `std::span` 类似，但提供字符串查找、截取操作。

## C++ 标准版本

C++17。

## 需要的头文件

`<string_view>`；从 `std::string` 获取视图时使用 `<string>`。

## 基本语法

```cpp
std::string_view text = "cmd:42";
std::string_view payload = text.substr(4);
```

## 常用用法

| 写法 | 说明 |
|:---|:---|
| `size() / empty()` | 范围长度及是否为空 |
| `find()` | 查找子串或字符 |
| `substr(pos, count)` | 取得子视图 |
| `remove_prefix(n)` | 移动视图起点 |
| `std::string(view)` | 在需要拥有数据时复制 |
| `data()` | 取得指针，不保证子视图末尾是 '\0' |

## 示例代码

### 示例 1：提取命令名称和数据（C++17）

```cpp
#include <iostream>
#include <string_view>

void parse_command(std::string_view text)
{
    const auto colon = text.find(':');
    if (colon == std::string_view::npos)
    {
        return;
    }
    const auto name = text.substr(0, colon);
    text.remove_prefix(colon + 1);
    std::cout << name << " = " << text << "\n";
}

int main()
{
    parse_command("speed:150");
    return 0;
}
```

**运行结果**：

```text
speed = 150
```

substr 和 remove_prefix 都只改变视图，原字符数据不变；先检查 npos，避免下标计算错误。

### 示例 2：在异步保存前把视图复制成拥有者（C++17）

```cpp
#include <iostream>
#include <string>
#include <string_view>

std::string save_command(std::string_view text)
{
    return std::string(text);
}

int main()
{
    std::string saved;
    {
        const std::string input = "motor:1";
        saved = save_command(input);
    }
    std::cout << saved << "\n";
    return 0;
}
```

**运行结果**：

```text
motor:1
```

输入作用域结束后，保存的 `std::string` 仍拥有数据。若保存的是 string_view，原字符串销毁或重新分配后访问将不安全。

## 运行结果

见上方每个完整示例的运行结果。复制到单个 .cpp 文件后，启用对应的 C++ 标准即可验证。

## 示例中的关键语法解释

| 示例 | 重点 |
|:---|:---|
| 示例 1 | 提取命令名称和数据 |
| 示例 2 | 在异步保存前把视图复制成拥有者 |

## 常见错误

**错误 1：从临时 string 保存 string_view**

临时字符串销毁后留下悬垂视图。

**错误 2：将子视图 data() 当 C 字符串传入**

data() 不保证以零结尾，传长度或创建拥有的字符串。

**错误 3：认为 const string_view 保证原字符串不变**

视图不能修改字符，但外部拥有者仍可能修改或使视图失效。

## 使用建议

1. 同步只读参数可用 string_view。
2. 跨异步任务、线程或生命周期保存时显式复制拥有数据。

## 小结

- string_view 借用字符串数据，不拥有内存。
- 避免不必要的复制，同时管理视图生命周期。
