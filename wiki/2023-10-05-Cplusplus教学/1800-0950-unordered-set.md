---
vinciId: d37bb438-102b-49b3-bae0-2d7674590bee
title: unordered_set 容器
description: 本节解决什么问题
authors:
  - dongjiahui
publishedAt: 2026-12-30T07:39:49.063Z
updatedAt: 2026-12-30T07:39:49.063Z
---

## 本节解决什么问题

导航中可能需要记录已经访问的节点、去除重复标签或判断一个 ID 是否存在。若不需要排序，哈希集合通常更直接。

## 这个特性是什么

`std::unordered_set` 保存互不相同的键，通过哈希值定位桶，再使用相等比较确定键是否相同。查找平均 O(1)，最坏 O(n)；遍历顺序没有排序保证。

## C++ 标准版本

C++11；C++20 增加 contains。

## 需要的头文件

`<unordered_set>`。

## 基本语法

```cpp
std::unordered_set<int> visited;
visited.insert(10);
const bool found = visited.find(10) != visited.end();
```

## 常用用法

| 写法 | 说明 |
|:---|:---|
| `insert(k)` | 插入键，返回迭代器和是否插入 |
| `find(k)` / `count(k)` | 查找或判断存在 |
| `contains(k)` | C++20 判断存在 |
| `reserve(n)` | 预留元素容量以减少 rehash |
| `erase(k)` | 删除键 |

## 示例代码

### 示例 1：插入去重并查询（C++11）

```cpp
#include <iostream>
#include <unordered_set>

int main()
{
    std::unordered_set<int> visited;
    visited.insert(3);
    const auto duplicate = visited.insert(3);
    visited.insert(8);
    std::cout << std::boolalpha << duplicate.second << "\n";
    std::cout << visited.size() << "\n";
    std::cout << (visited.find(8) != visited.end()) << "\n";
    return 0;
}
```

**运行结果**：

```text
false
2
true
```

同一个键不会重复出现；不依赖遍历顺序生成运行结果。

### 示例 2：自定义栅格坐标的哈希（C++20）

```cpp
#include <cstddef>
#include <functional>
#include <iostream>
#include <unordered_set>

struct Cell
{
    int x;
    int y;
    bool operator==(const Cell& other) const = default;
};

struct CellHash
{
    std::size_t operator()(const Cell& cell) const noexcept
    {
        return std::hash<int>{}(cell.x) ^
               (std::hash<int>{}(cell.y) << 1);
    }
};

int main()
{
    std::unordered_set<Cell, CellHash> visited;
    visited.reserve(100);
    visited.insert({1, 2});
    visited.insert({1, 2});
    visited.insert({2, 1});
    std::cout << visited.size() << "\n";
    std::cout << std::boolalpha << visited.contains({1, 2}) << "\n";
    return 0;
}
```

**运行结果**：

```text
2
true
```

相等的 Cell 必须产生相同的哈希值。不同键的哈希碰撞是允许的，由相等比较进一步区分。默认化相等运算符是 C++20。

## 运行结果

见上方每个完整示例的运行结果。复制到单个 .cpp 文件后，启用对应的 C++ 标准即可验证。

## 示例中的关键语法解释

| 示例 | 重点 |
|:---|:---|
| 示例 1 | 插入去重并查询 |
| 示例 2 | 自定义栅格坐标的哈希 |

## 常见错误

**错误 1：认为遍历顺序按键排序**

需要有序遍历使用 set，哈希容器顺序不能作为协议格式。

**错误 2：插入后继续使用旧迭代器**

rehash 会使迭代器失效；引用和指针通常不因 rehash 失效，但擦除对应元素会使其失效。

**错误 3：认为 O(1) 是实时保证**

最坏可退化为 O(n)，插入也可能触发分配；硬实时循环应另行设计固定容量结构。

## 使用建议

1. 不要求排序且频繁查询时考虑 unordered_set。
2. 已知容量时在初始化阶段 reserve。
3. 自定义键要保证相等关系与哈希一致。

## 小结

- unordered_set 基于哈希去重。
- 平均常数时间不能替代最坏时间分析。
