---
vinciId: 73f7f3bb-1acf-4ace-a11b-3771c56b6b74
title: unordered_map 容器
description: 本节解决什么问题
authors:
  - dongjiahui
publishedAt: 2026-12-30T07:39:49.055Z
updatedAt: 2026-12-30T07:39:49.055Z
---

## 本节解决什么问题

在机器人软件中经常根据电机 ID、话题名称、栅格索引等键快速查找状态；不要求键排序时，可以考虑哈希映射。

## 这个特性是什么

`std::unordered_map` 按哈希和键相等关系保存键值对，唯一键对应一个值。平均查找 O(1)，最坏 O(n)，与按键排序的 map 不同。

## C++ 标准版本

C++11；C++17 有 try_emplace、insert_or_assign；C++20 有 contains。

## 需要的头文件

`<unordered_map>`，字符串键另需 `<string>`。

## 基本语法

```cpp
std::unordered_map<int, double> speed;
speed.emplace(1, 2.5);
auto it = speed.find(1);
```

## 常用用法

| 写法 | 说明 |
|:---|:---|
| `m[key]` | 键不存在时插入值初始化元素 |
| `m.at(key)` | 访问存在键，不存在抛 out_of_range |
| `m.find(key)` | 不插入地查找 |
| `try_emplace(key, args...)` | 不存在时构造值 |
| `insert_or_assign(key, value)` | 插入或更新 |

## 示例代码

### 示例 1：根据 ID 读取速度（C++11）

```cpp
#include <iostream>
#include <unordered_map>

int main()
{
    std::unordered_map<int, double> speed = {{1, 2.5}, {2, 3.0}};
    const auto it = speed.find(1);
    if (it != speed.end())
    {
        std::cout << it->second << "\n";
    }
    std::cout << speed.size() << "\n";
    std::cout << speed[3] << "\n";
    std::cout << speed.size() << "\n";
    return 0;
}
```

**运行结果**：

```text
2.5
2
0
3
```

find 只查找，operator[] 会在缺键时插入 double 的初始值 0。读取无意中改变容器是常见错误。

### 示例 2：注册并更新命令处理状态（C++17）

```cpp
#include <iostream>
#include <string>
#include <unordered_map>

int main()
{
    std::unordered_map<int, std::string> status;
    status.reserve(4);
    const auto [it, inserted] = status.try_emplace(1, "ready");
    std::cout << std::boolalpha << inserted << ", " << it->second << "\n";

    status.try_emplace(1, "ignored");
    std::cout << status.at(1) << "\n";
    status.insert_or_assign(1, "running");
    std::cout << status.at(1) << "\n";
    return 0;
}
```

**运行结果**：

```text
true, ready
ready
running
```

try_emplace 在已有键时不替换其值；insert_or_assign 可以更新。注意插入可能使旧迭代器失效。

## 运行结果

见上方每个完整示例的运行结果。复制到单个 .cpp 文件后，启用对应的 C++ 标准即可验证。

## 示例中的关键语法解释

| 示例 | 重点 |
|:---|:---|
| 示例 1 | 根据 ID 读取速度 |
| 示例 2 | 注册并更新命令处理状态 |

## 常见错误

**错误 1：读操作使用 []**

只读查询优先 find、contains、at。

**错误 2：认为哈希表天然线程安全**

同时读写仍需要同步，预留空间也不能使其线程安全。

**错误 3：将无序遍历作为固定序列化顺序**

如需确定性，排序键或使用固定格式。

## 使用建议

1. 选择 map 或 unordered_map 要看排序需求、容量、最坏耗时。
2. 初始化阶段 reserve，运行时避免不必要的插入。

## 小结

- unordered_map 提供唯一键值映射。
- find 与 [] 语义不同。
