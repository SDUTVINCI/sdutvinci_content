---
vinciId: a734bd3b-be23-4437-b357-92f539eddceb
title: const 与 volatile
description: const 和 volatile 分别管什么
authors:
  - dongjiahui
publishedAt: 2026-12-30T07:39:49.123Z
updatedAt: 2026-12-30T07:39:49.123Z
---

## const 和 volatile 分别管什么

`const` 和 `volatile` 都是类型限定符。`const` 常读作“常量”或“只读”，`volatile` 常译作“易变的”。要看懂它们为什么能一起用，想象一个电机驱动器上的故障指示灯。

- 程序能读取故障状态，却没有权限直接把故障状态写成 0。写接口时，可以用 `const` 限制程序通过这个接口写入。
- 电机可能在两次读取之间过热。即使程序没写过这个寄存器，外设也可能更新它。访问这类硬件寄存器时，常用 `volatile` 告诉编译器，每一次读取本身都有意义。
- 两件事可以同时成立。`const volatile unsigned* reg` 表示通过 `reg` 只读一个可能由硬件更新的无符号整数。

| 实际需求 | 可以怎样写 | 这样写以后 |
| --- | --- | --- |
| 保存刚读到的转速 | `const int saved = speed;` | 保存这一刻的值，之后改 `speed` 不会改动 `saved` |
| 只读地查看当前转速 | `const int& live = speed;` | 读到原变量当前的值，不能通过 `live` 给它赋值 |
| 读取硬件状态 | `const volatile unsigned* reg` | 通过这个指针访问寄存器时，按平台规定执行易变读取 |

前两行都用到了 `const`，结果为什么不一样？注意第二行多了一个 `&`。先把这个区别跑出来，再看硬件读取。

## 从普通变量到指针

`const int limit = 300;` 定义了有类型、有作用域的对象。`#define LIMIT 300` 是预处理阶段的文本替换，缺少同样的作用域约束。固定的编译期数值通常可以写成 `constexpr int limit = 300;`。如果初值要等设备启动后才能读到，可以使用 `const`。

### 示例 1：快照和只读引用（C++11）

```cpp
#include <iostream>

int main()
{
    int speed = 100;
    const int snapshot = speed;
    const int& live = speed;
    speed = 120;
    std::cout << snapshot << ", " << live << "\n";
    return 0;
}
```

**运行结果**

```text
100, 120
```

假设接下来写 `speed = 150;`，再打印一次，结果会是 `100, 150`。如果去掉 `live` 声明里的 `&`，它也变成独立副本，第一次输出就会是 `100, 100`。

`snapshot` 保存当时的数值，`live` 仍指向原对象。写 `live = 80;` 会报错，但通过 `speed` 更新完全合法。这里的 `speed` 不是常量表达式，不能直接作为 `constexpr int` 的初值。

### 看星号的两边

| 声明 | 可以让 p 指向其他对象 | 可以通过 p 改写整数 |
|:---|:---|:---|
| `int* p` | 可以 | 可以 |
| `const int* p` 或 `int const* p` | 可以 | 不可以 |
| `int* const p` | 不可以 | 可以 |
| `const int* const p` | 不可以 | 不可以 |

限制指针本身的是顶层 `const`，限制所指对象的是底层 `const`。每一行都是独立的类型示意，定义常量指针时记得初始化。

### 示例 2：固定接线和切换读数（C++11）

```cpp
#include <iostream>

int main()
{
    int left = 10;
    int right = 20;
    const int* reader = &left;
    int* const writer = &right;
    reader = &right;
    *writer = 25;
    const int* const fixed = reader;
    std::cout << *fixed << "\n";
    // *reader = 0;  // 不能通过 reader 写
    // writer = &left;  // 不能改变 writer 的指向
    return 0;
}
```

**运行结果**

```text
25
```

读指针可以切换通道，写指针固定绑定右侧通道。两者最后访问同一个整数。`fixed` 既不能改指向，也不能用于写入。

### 示例 3：复制指针为什么会丢掉顶层限定（C++11）

```cpp
#include <iostream>

int main()
{
    int value = 42;
    int* const fixed = &value;
    auto copy = fixed;
    copy = nullptr;
    const int* reader = &value;
    auto another = reader;
    std::cout << std::boolalpha << (copy == nullptr) << ", " << *another << "\n";
    // *another = 0;  // 仍然是指向 const int 的指针
    return 0;
}
```

**运行结果**

```text
true, 42
```

这里的 `auto` 让编译器推导变量类型，后面有专门章节。复制指针产生了新指针，`copy` 可以换地址。但复制读指针不会授予修改所指对象的权限。

### 示例 4：只读形参和引用返回值（C++11）

```cpp
#include <iostream>

const int& observe(const int& input)
{
    return input;
}

int main()
{
    int rpm = 300;
    const int& value = observe(rpm);
    rpm = 320;
    std::cout << value << "\n";
    return 0;
}
```

**运行结果**

```text
320
```

传入的 `rpm` 在使用 `value` 时仍存活。若写 `const int& bad = observe(300);`，临时对象只活到这一整条声明结束，返回引用不会再次延长它的生命周期。小整数优先按值返回，大对象返回引用时明确谁拥有它。

`void f(int)` 和 `void f(const int)` 声明的是同一个函数，按值形参的顶层限定只影响函数内部。`void f(int*)` 和 `void f(const int*)` 则可以形成重载。函数返回普通整数时，给返回值加顶层 `const` 也不能禁止调用者修改自己的副本。

## 命名空间作用域的常量

普通头文件中单独定义 `const int limit = 300;`，各翻译单元默认各有一份。若需要共享同一地址，可用 `extern const int limit;` 配合一个源文件中的定义，或从 C++17 起使用 `inline constexpr int limit = 300;`。具体地址实验见“inline 内联函数、内联变量与单一定义规则”。

## volatile 和寄存器

**寄存器**可以先理解为芯片提供给程序读写的特殊位置。例如串口外设收到数据，会更新状态位，应用程序据此判断是否可以读取。

设想连续执行两次 `*reg`，中间没有普通代码写这个位置。对于普通内存，编译器在能证明值没有变化时可以复用第一次的结果。对于按平台要求声明的 `volatile` 寄存器，这两次读取都要保留。如果先写 `unsigned saved = *reg;`，之后只读 `saved`，就只访问了一次寄存器。

下面用普通内存模拟寄存器。中间的赋值模拟硬件更新，因此就算删掉 `volatile`，这个例子也可能打印同样的结果。它展示的是“谁可以写、读了几次”，无法在电脑上复现真实外设的异步更新。

### 示例 5：同一地址连续读取两次（C++11）

```cpp
#include <iostream>

int main()
{
    volatile unsigned status = 0;
    const volatile unsigned* reg = &status;
    const unsigned first = *reg;
    status = 1;  // 模拟设备更新
    const unsigned second = *reg;
    std::cout << first << ", " << second << "\n";
    // *reg = 0;  // 此访问路径只读
    return 0;
}
```

**运行结果**

```text
0, 1
```

`const volatile` 常用于只读状态寄存器。`const` 限制通过 `reg` 写入，`volatile` 保留对寄存器的访问。读完后使用快照，能避免一次判断中多次读取发生变化或具有读清零副作用的寄存器。

### 示例 6：指针本身也可以是易变的（C++11）

```cpp
#include <iostream>

int main()
{
    unsigned a = 7;
    unsigned b = 9;
    unsigned* volatile selected = &a;
    const unsigned first = *selected;
    selected = &b;
    std::cout << first << ", " << *selected << "\n";
    return 0;
}
```

**运行结果**

```text
7, 9
```

`unsigned* volatile selected` 限定的是指针对象。`volatile unsigned* reg` 限定的是经指针访问的整数。寄存器地址固定而内容可读写时，常见形式是 `volatile unsigned* const reg`。

## 中断、线程与 DMA 分别要处理什么

| 场景 | 建议检查 | 单靠 `volatile` 不能保证的事 |
|:---|:---|:---|
| 主循环和中断共享计数器 | 访问宽度、对齐、临界区、中断嵌套 | 读、加一、写回作为整体不可分割 |
| 两个 C++ 线程共享标志 | 适用的原子操作或互斥量 | 跨线程同步和数据可见性 |
| CPU 和 DMA 共享缓冲区 | 可访问的内存区域、所有权、缓存策略 | 缓存与主存保持一致 |
| 启动外设前写入多个描述符 | 芯片手册要求的访问顺序和屏障 | 设备按期望顺序观察到所有写入 |

### 为什么主循环可能少算一次

假设计数是 10。主循环先读到 10，尚未写回时中断把计数改为 11。主循环恢复后仍把自己计算出的 11 写回。两次加一只增加了 1。即使每次独立读写都能完成，这个操作整体仍有竞争。嵌入式程序要依据平台使用短临界区或确实支持中断上下文的原子机制。不要在中断里等待可能由被打断任务持有的普通互斥锁。

### STM32H7 上的 D-Cache

以启用数据缓存的 Cortex-M7 内核和可缓存、写回的 SRAM 为例。先查芯片手册，确认所选 DMA 能访问该内存。再按数据流向检查：

1. **发送**。CPU 写入后，最新数据可能还在脏缓存行中。交给 DMA 前按平台要求清理对应缓存行，完成必要的屏障操作。传输结束前不要改写发送区。
2. **接收**。把独立、按缓存行对齐且覆盖整行的缓冲区交给 DMA。启动前按平台要求处理已有缓存行，避免脏行稍后覆盖接收结果。接收期间 CPU 不碰该区域，完成后在 CPU 读取前失效相应缓存行。不要用接收后的写回操作把旧内容盖回去。
3. **布局**。不要让接收区与其他可写对象共用缓存行。也可按平台要求用 MPU 划出 DMA 可访问的非缓存区域。

内存屏障负责规定访存顺序或等待相关操作完成，缓存维护负责处理缓存行，两者不能相互替代。具体配置和操作以芯片参考手册及 [ST AN4839](https://www.st.com/resource/en/application_note/DM00272913-.pdf) 为准。

## 小结

读声明时先问“谁不能改”，再问“哪一次访问必须保留”。涉及并发或 DMA 时，继续检查原子性、顺序和缓存。后面的 `std::atomic` 章节会用线程例程说明同步问题。
