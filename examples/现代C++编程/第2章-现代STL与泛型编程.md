# 第二章：现代STL与泛型编程

## 本章概述

欢迎来到现代C++泛型编程的世界！在第一章中，你已经掌握了现代C++的核心特性。本章将带你深入STL（Standard Template Library）和C++的泛型编程能力，特别是C++20引入的革命性特性—— **Ranges库**和**Concepts**。

STL是C++中最强大也最常用的库。传统STL基于迭代器对，使用起来略显繁琐且容易出错。C++20的Ranges库彻底改变了这一局面，让数据处理流水线变得简洁优雅。同时，Concepts为模板编程带来了前所未有的类型安全和清晰的错误信息。

**与前后章节的关系**：本章建立在第一章的`auto`、Lambda和移动语义基础上。你会看到这些特性如何与STL算法完美结合。本章的模板知识将在第三章（并发编程）和第五章（高级系统编程）中被频繁使用。

**学习周期**：建议用3-4周时间完成本章，每天2小时。前2-3周学习理论和练习，最后1周完成数据处理框架项目。

---

## 本章学习目标

完成本章后，你将能够：

1. **熟练使用现代STL容器**：理解各容器的性能特征，正确选择容器类型
2. **掌握C++20 Ranges库**：用函数式风格编写数据处理流水线，提高代码可读性
3. **精通模板元编程**：编写变参模板，理解类型萃取和SFINAE
4. **运用Concepts约束模板**：写出类型安全且错误信息友好的模板代码
5. **实现编译期计算**：利用`constexpr`和`consteval`在编译期完成计算，优化性能

---

## 2.1 现代STL容器深度解析

### 本节目标与意义

深入理解C++11/14/17引入的现代STL容器，掌握它们的性能特征和最佳使用场景。

**为什么重要**：选择合适的容器是性能优化的第一步。不同容器的时间复杂度差异巨大，错误选择可能导致10倍甚至100倍的性能差距。

### 学习步骤

**步骤1：`std::array` vs. 传统数组**（30分钟）
- **核心概念**：`std::array`是固定大小的容器，结合了C数组的性能和STL容器的安全性
```cpp
#include <array>
#include <algorithm>

int main() {
    // C数组的问题
    int c_arr[5] = {1, 2, 3, 4, 5};
    // sizeof(c_arr) / sizeof(c_arr[0]);  // 易错
    // 传递给函数会退化为指针，丢失大小信息
    
    // std::array的优势
    std::array<int, 5> arr = {1, 2, 3, 4, 5};
    std::cout << arr.size() << "\n";  // 5，不会丢失
    
    // 支持STL算法
    std::sort(arr.begin(), arr.end());
    
    // bounds检查（at()方法）
    try {
        arr.at(10);  // 抛出异常
    } catch (const std::out_of_range& e) {
        std::cout << "Index out of range\n";
    }
    
    // 零开销：性能等同于C数组
}
```
- **使用场景**：
  - 固定大小的数据（如3D坐标、颜色RGB值）
  - 需要STL算法但又要性能的场景
  - 替代C数组，提高安全性

**步骤2：无序关联容器**（60分钟）
- **`std::unordered_map` / `std::unordered_set`（C++11）**：基于哈希表
```cpp
#include <unordered_map>
#include <string>
#include <chrono>

int main() {
    // unordered_map vs map 性能对比
    std::unordered_map<int, std::string> umap;
    std::map<int, std::string> omap;
    
    // 插入操作：unordered_map O(1) avg, map O(log n)
    for (int i = 0; i < 100000; ++i) {
        umap[i] = "value" + std::to_string(i);
    }
    
    // 查找操作：unordered_map O(1) avg, map O(log n)
    auto start = std::chrono::high_resolution_clock::now();
    for (int i = 0; i < 1000; ++i) {
        auto it = umap.find(50000);
    }
    auto end = std::chrono::high_resolution_clock::now();
    
    // 注意：unordered_map不保证元素顺序
    // 如需顺序遍历，使用map
}
```
- **性能特征对比**：

| 容器 | 查找 | 插入 | 删除 | 有序 | 内存 |
|-----|------|------|------|------|------|
| `map` | O(log n) | O(log n) | O(log n) | ✅ | 较高 |
| `unordered_map` | O(1)平均 | O(1)平均 | O(1)平均 | ❌ | 更高 |

- **何时使用**：
  - ✅ 使用`unordered_map`：频繁查找，不需要排序
  - ✅ 使用`map`：需要排序，范围查询

**步骤3：`std::tuple`与结构化绑定**（45分钟）
- **`std::tuple`（C++11）**：固定大小的异质集合
```cpp
#include <tuple>
#include <string>

// 传统方式：定义结构体
struct Person {
    std::string name;
    int age;
    double height;
};

int main() {
    // 使用tuple：轻量级，无需定义结构体
    std::tuple<std::string, int, double> person("Alice", 30, 1.75);
    
    // 访问元素（C++11方式）
    std::cout << std::get<0>(person) << "\n";  // Alice
    std::cout << std::get<1>(person) << "\n";  // 30
    
    // 结构化绑定（C++17）
    auto [name, age, height] = person;
    std::cout << name << " is " << age << " years old\n";
    
    // 返回多个值（无需out参数）
    auto [min, max] = std::minmax({1, 5, 3, 9, 2});
    std::cout << "Min: " << min << ", Max: " << max << "\n";
}
```

**步骤4：`std::optional`、`std::variant`、`std::any`（C++17）**（60分钟）
- **`std::optional`**：可能有值，也可能没有（类似其他语言的Maybe/Option）
```cpp
#include <optional>
#include <string>

std::optional<std::string> findUser(int id) {
    if (id == 42) {
        return "Alice";  // 有值
    }
    return std::nullopt;  // 无值
}

int main() {
    auto user = findUser(42);
    
    // 检查是否有值
    if (user.has_value()) {
        std::cout << "Found: " << user.value() << "\n";
    }
    
    // 或者使用bool转换
    if (user) {
        std::cout << "Found: " << *user << "\n";
    }
    
    // 提供默认值
    std::string name = findUser(99).value_or("Unknown");
    
    // ❌ 避免这样做（C风格）
    // std::string* findUser(int id);  // 返回指针，容易nullptr错误
}
```

- **`std::variant`**：类型安全的union
```cpp
#include <variant>
#include <iostream>

int main() {
    // variant可以存储多种类型之一
    std::variant<int, double, std::string> data;
    
    data = 42;  // 存储int
    std::cout << std::get<int>(data) << "\n";
    
    data = 3.14;  // 现在存储double
    std::cout << std::get<double>(data) << "\n";
    
    data = "Hello";  // 现在存储string
    
    // 访问variant：使用std::visit
    std::visit([](auto&& arg) {
        using T = std::decay_t<decltype(arg)>;
        if constexpr (std::is_same_v<T, int>) {
            std::cout << "int: " << arg << "\n";
        } else if constexpr (std::is_same_v<T, double>) {
            std::cout << "double: " << arg << "\n";
        } else {
            std::cout << "string: " << arg << "\n";
        }
    }, data);
}
```

### 本节练习

**练习1：容器性能基准测试**
实现一个基准测试程序，对比以下容器的性能：
- `std::vector` vs `std::list` vs `std::deque`：随机插入、删除、遍历
- `std::map` vs `std::unordered_map`：查找性能

**练习2：实现一个配置管理器**
使用`std::unordered_map`和`std::variant`实现：
```cpp
class ConfigManager {
    std::unordered_map<std::string, std::variant<int, double, std::string>> configs;
public:
    template<typename T>
    void set(const std::string& key, T value);
    
    template<typename T>
    std::optional<T> get(const std::string& key);
};
```

---

## 2.2 STL算法与Ranges库（C++20）

### 本节目标与意义

掌握C++20 Ranges库，学会用函数式编程风格编写优雅的数据处理代码。

**为什么重要**：Ranges是C++20最重要的特性之一。它让C++代码可读性接近Python/JavaScript等高级语言，但保持零开销抽象。

### 学习步骤

**步骤1：传统STL算法的问题**（30分钟）
```cpp
#include <algorithm>
#include <vector>

int main() {
    std::vector<int> nums = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    
    // 传统方式：过滤偶数，平方，取前5个
    std::vector<int> result;
    
    // 步骤1：过滤偶数
    std::vector<int> evens;
    std::copy_if(nums.begin(), nums.end(), std::back_inserter(evens),
                 [](int n) { return n % 2 == 0; });
    
    // 步骤2：平方
    std::vector<int> squared;
    std::transform(evens.begin(), evens.end(), std::back_inserter(squared),
                   [](int n) { return n * n; });
    
    // 步骤3：取前5个
    result.assign(squared.begin(), squared.begin() + 5);
    
    // 问题：
    // 1. 需要多个临时容器（evens, squared）
    // 2. 重复写begin()、end()
    // 3. 代码冗长，不直观
}
```

**步骤2：Ranges库基础**（60分钟）
- **Range概念**：任何可以迭代的东西（容器、数组、字符串等）
- **View**：轻量级、延迟计算的Range视图
```cpp
#include <ranges>
#include <vector>
#include <iostream>

namespace rn = std::ranges;
namespace rv = std::ranges::views;

int main() {
    std::vector<int> nums = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    
    // Ranges方式：管道操作符 |
    auto result = nums
        | rv::filter([](int n) { return n % 2 == 0; })  // 过滤偶数
        | rv::transform([](int n) { return n * n; })     // 平方
        | rv::take(5);                                   // 取前5个
    
    // 延迟计算：只在遍历时才执行
    for (int n : result) {
        std::cout << n << " ";  // 4 16 36 64 100
    }
    
    // 优势：
    // 1. 无临时容器
    // 2. 延迟计算（lazy evaluation）
    // 3. 代码清晰、函数式风格
}
```

**步骤3：常用Ranges视图**（90分钟）
```cpp
#include <ranges>
#include <iostream>
#include <vector>

namespace rv = std::ranges::views;

int main() {
    std::vector<int> nums = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    
    // 1. filter - 过滤元素
    auto evens = nums | rv::filter([](int n) { return n % 2 == 0; });
    
    // 2. transform - 转换元素
    auto squared = nums | rv::transform([](int n) { return n * n; });
    
    // 3. take - 取前N个
    auto first3 = nums | rv::take(3);  // {1, 2, 3}
    
    // 4. drop - 跳过前N个
    auto skip3 = nums | rv::drop(3);  // {4, 5, 6, ...}
    
    // 5. reverse - 反转
    auto reversed = nums | rv::reverse;
    
    // 6. split - 分割
    std::string text = "hello,world,cpp";
    auto words = text | rv::split(',');
    for (auto word : words) {
        std::cout << std::string_view(word.begin(), word.end()) << "\n";
    }
    
    // 7. join - 连接
    std::vector<std::vector<int>> matrix = {{1, 2}, {3, 4}, {5, 6}};
    auto flattened = matrix | rv::join;  // {1, 2, 3, 4, 5, 6}
    
    // 8. keys / values（用于map）
    std::map<std::string, int> ages = {{"Alice", 30}, {"Bob", 25}};
    auto names = ages | rv::keys;    // {"Alice", "Bob"}
    auto values = ages | rv::values;  // {30, 25}
    
    // 9. iota - 生成序列
    auto range = rv::iota(1, 11);  // {1, 2, 3, ..., 10}
    
    // 10. 组合使用
    auto complex = rv::iota(1, 100)
        | rv::filter([](int n) { return n % 3 == 0; })
        | rv::transform([](int n) { return n * n; })
        | rv::take(10);
}
```

**步骤4：Ranges算法**（45分钟）
```cpp
#include <ranges>
#include <algorithm>
#include <vector>

namespace rn = std::ranges;

int main() {
    std::vector<int> nums = {3, 1, 4, 1, 5, 9, 2, 6};
    
    // 传统STL
    std::sort(nums.begin(), nums.end());
    
    // Ranges算法：直接接受Range
    rn::sort(nums);  // 更简洁！
    
    // 其他Ranges算法
    auto it = rn::find(nums, 5);  // 查找
    rn::reverse(nums);            // 反转
    rn::copy(nums, std::ostream_iterator<int>(std::cout, " "));
    
    // 投影（projection）：在比较前转换元素
    std::vector<std::string> words = {"apple", "Banana", "cherry"};
    
    // 按长度排序
    rn::sort(words, {}, &std::string::size);
    
    // 忽略大小写排序
    rn::sort(words, {}, [](const std::string& s) {
        std::string lower = s;
        rn::transform(lower, lower.begin(), ::tolower);
        return lower;
    });
}
```

### 本节练习

**练习1：数据分析流水线**
使用Ranges实现以下数据处理：
```cpp
// 给定销售数据
struct Sale {
    std::string product;
    double price;
    int quantity;
};

std::vector<Sale> sales = {/* ... */};

// 任务：
// 1. 过滤出价格>100的销售
// 2. 计算总金额（price * quantity）
// 3. 按金额降序排序
// 4. 取前10名
// 5. 输出产品名和金额
```

**练习2：实现自定义Range适配器**
```cpp
// 实现一个"chunk"视图，将Range分成固定大小的块
auto chunked = nums | views::chunk(3);
// {1,2,3,4,5,6,7} -> {{1,2,3}, {4,5,6}, {7}}
```

---

## 2.3 模板进阶：变参模板与类型萃取

### 本节目标与意义

掌握C++11引入的变参模板和类型萃取，编写高度通用的模板代码。

**为什么重要**：变参模板是`std::tuple`、`std::function`等标准库组件的基础。理解它们是成为C++高手的必经之路。

### 学习步骤

**步骤1：变参模板基础**（60分钟）
```cpp
#include <iostream>

// 传统方式：有限数量的重载
void print() { std::cout << "\n"; }

void print(int a) { std::cout << a << "\n"; }

void print(int a, int b) { std::cout << a << ", " << b << "\n"; }
// ... 需要很多重载

// 变参模板：任意数量的参数
template<typename... Args>
void print(Args... args) {
    // 参数包展开
    ((std::cout << args << " "), ...) << "\n";  // C++17 fold expression
}

int main() {
    print(1);                    // 1
    print(1, 2, 3);              // 1 2 3
    print("Hello", 42, 3.14);    // Hello 42 3.14
}
```

**步骤2：参数包展开模式**（90分钟）
```cpp
#include <iostream>

// 模式1：递归展开（C++11/14常用）
void printRecursive() {
    std::cout << "\n";  // 基础情况
}

template<typename T, typename... Args>
void printRecursive(T first, Args... rest) {
    std::cout << first << " ";
    printRecursive(rest...);  // 递归调用
}

// 模式2：初始化列表展开
template<typename... Args>
void printInit(Args... args) {
    int dummy[] = {(std::cout << args << " ", 0)...};
    std::cout << "\n";
}

// 模式3：fold expression（C++17最佳）
template<typename... Args>
void printFold(Args... args) {
    ((std::cout << args << " "), ...) << "\n";  // 左折叠
}

// fold expression的不同形式
template<typename... Args>
auto sum(Args... args) {
    return (args + ...);  // 右折叠：(1 + (2 + (3 + 4)))
}

template<typename... Args>
auto sumLeft(Args... args) {
    return (... + args);  // 左折叠：(((1 + 2) + 3) + 4)
}

int main() {
    printRecursive(1, 2, 3, 4, 5);
    std::cout << "Sum: " << sum(1, 2, 3, 4, 5) << "\n";  // 15
}
```

**步骤3：完美转发工厂函数**（60分钟）
```cpp
#include <memory>
#include <utility>

// 简化版make_unique实现
template<typename T, typename... Args>
std::unique_ptr<T> make_unique(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}

// 工厂函数示例
class Widget {
    int x, y;
    std::string name;
public:
    Widget(int x, int y, std::string name) 
        : x(x), y(y), name(std::move(name)) {
        std::cout << "Widget(" << x << ", " << y << ", " << name << ")\n";
    }
};

int main() {
    // 完美转发所有参数到Widget构造函数
    auto w = make_unique<Widget>(10, 20, "MyWidget");
    
    // 参数类型和值类别都被保留
    std::string name = "Test";
    auto w2 = make_unique<Widget>(1, 2, name);        // 拷贝name
    auto w3 = make_unique<Widget>(3, 4, std::move(name));  // 移动name
}
```

**步骤4：类型萃取（Type Traits）**（75分钟）
```cpp
#include <type_traits>
#include <iostream>

// 1. 类型检查
template<typename T>
void process(T value) {
    if constexpr (std::is_integral_v<T>) {
        std::cout << "Processing integer: " << value << "\n";
    } else if constexpr (std::is_floating_point_v<T>) {
        std::cout << "Processing float: " << value << "\n";
    } else {
        std::cout << "Processing other type\n";
    }
}

// 2. 类型转换
template<typename T>
void printType() {
    using NoRef = std::remove_reference_t<T>;
    using NoConst = std::remove_const_t<NoRef>;
    
    std::cout << std::boolalpha;
    std::cout << "Is reference: " << std::is_reference_v<T> << "\n";
    std::cout << "Is const: " << std::is_const_v<T> << "\n";
}

// 3. SFINAE（Substitution Failure Is Not An Error）
// 旧式写法（C++11/14）
template<typename T>
typename std::enable_if_t<std::is_arithmetic_v<T>, T>
square(T value) {
    return value * value;
}

// 现代写法应该用Concepts（见2.4节）

int main() {
    process(42);         // Processing integer
    process(3.14);       // Processing float
    process("Hello");    // Processing other type
    
    int x = 10;
    const int& y = x;
    printType<decltype(y)>();
    
    std::cout << square(5) << "\n";      // 25
    std::cout << square(2.5) << "\n";    // 6.25
    // square("text");  // 编译错误：SFINAE排除此重载
}
```

### 本节练习

**练习1：实现通用print函数**
```cpp
// 要求：
// 1. 支持任意数量和类型的参数
// 2. 自动处理容器（vector, map等）
// 3. 自定义类型需要重载operator<<
template<typename... Args>
void print(Args&&... args) {
    // 你的实现...
}

// 使用示例
print(1, 2, 3);  // 1 2 3
print(std::vector{1, 2, 3});  // [1, 2, 3]
print(std::map{{"a", 1}, {"b", 2}});  // {a: 1, b: 2}
```

**练习2：实现类型安全的tuple_get**
```cpp
// 在编译期检查索引是否越界
template<size_t I, typename... Ts>
auto safe_get(std::tuple<Ts...>& t) {
    static_assert(I < sizeof...(Ts), "Index out of bounds");
    return std::get<I>(t);
}
```

---

## 2.4 Concepts（C++20）

### 本节目标与意义

掌握C++20 Concepts，编写类型安全且错误信息清晰的模板代码。

**为什么重要**：Concepts彻底解决了模板错误信息难以理解的问题。它让模板编程从"黑魔法"变成清晰可读的代码。

### 学习步骤

**步骤1：为什么需要Concepts**（30分钟）
```cpp
// 没有Concepts的问题
template<typename T>
T add(T a, T b) {
    return a + b;
}

struct MyClass {};

int main() {
    auto result = add(1, 2);  // OK
    // auto result2 = add(MyClass{}, MyClass{});  
    // 编译错误：几十行模板实例化错误信息！
}

// 使用Concepts后
template<typename T>
concept Addable = requires(T a, T b) {
    { a + b } -> std::convertible_to<T>;
};

template<Addable T>
T addConcept(T a, T b) {
    return a + b;
}

// auto result3 = addConcept(MyClass{}, MyClass{});
// 清晰错误：MyClass does not satisfy Addable concept
```

**步骤2：定义Concepts**（60分钟）
```cpp
#include <concepts>

// 1. 基于类型要求
template<typename T>
concept Numeric = std::is_arithmetic_v<T>;

// 2. 基于表达式要求
template<typename T>
concept Incrementable = requires(T x) {
    { ++x } -> std::same_as<T&>;
    { x++ } -> std::same_as<T>;
};

// 3. 组合多个要求
template<typename T>
concept Container = requires(T c) {
    typename T::value_type;       // 嵌套类型
    typename T::iterator;
    { c.begin() } -> std::same_as<typename T::iterator>;
    { c.end() } -> std::same_as<typename T::iterator>;
    { c.size() } -> std::convertible_to<std::size_t>;
};

// 4. 复合Concepts
template<typename T>
concept Sortable = Container<T> && requires(T c) {
    std::ranges::sort(c);
};

// 使用Concepts
template<Numeric T>
T square(T x) {
    return x * x;
}

template<Container C>
void print(const C& container) {
    for (const auto& elem : container) {
        std::cout << elem << " ";
    }
    std::cout << "\n";
}
```

**步骤3：标准库Concepts**（60分钟）
```cpp
#include <concepts>
#include <ranges>

// 常用标准Concepts
template<std::integral T>  // 整数类型
T factorial(T n) {
    return (n <= 1) ? 1 : n * factorial(n - 1);
}

template<std::floating_point T>  // 浮点类型
T sqrt_approx(T x) {
    // ...
}

template<std::regular T>  // 可默认构造、可拷贝、可比较
class Stack {
    std::vector<T> data;
public:
    void push(const T& value) { data.push_back(value); }
    // ...
};

// Ranges相关Concepts
template<std::ranges::input_range R>
void processRange(R&& range) {
    for (auto&& elem : range) {
        // 处理元素
    }
}

template<std::ranges::random_access_range R>
auto getMiddle(R&& range) {
    auto size = std::ranges::size(range);
    return range[size / 2];
}
```

**步骤4：约束模板的不同方式**（45分钟）
```cpp
// 方式1：requires子句
template<typename T>
requires std::integral<T>
T add1(T a, T b) {
    return a + b;
}

// 方式2：简写函数模板（最推荐）
auto add2(std::integral auto a, std::integral auto b) {
    return a + b;
}

// 方式3：尾置requires
template<typename T>
T add3(T a, T b) requires std::integral<T> {
    return a + b;
}

// 方式4：约束模板参数
template<std::integral T>
T add4(T a, T b) {
    return a + b;
}

// 所有方式效果相同，选择最readable的
```

### 本节练习

**练习1：定义自定义Concepts**
```cpp
// 1. 定义Printable concept（要求类型可以输出到std::cout）
template<typename T>
concept Printable = requires(T t) {
    // 你的要求...
};

// 2. 定义Comparable concept（支持<、>、==等比较）
template<typename T>
concept Comparable = requires(T a, T b) {
    // 你的要求...
};

// 3. 定义Iterator concept（具有迭代器接口）
template<typename T>
concept Iterator = requires(T it) {
    // 你的要求...
};
```

**练习2：用Concepts重构**
将以下SFINAE代码用Concepts重写：
```cpp
// 旧代码：
template<typename T, typename = std::enable_if_t<std::is_arithmetic_v<T>>>
T clamp(T value, T min, T max) {
    return std::min(std::max(value, min), max);
}

// 重构为Concepts版本
```

---

## 2.5 编译期编程：`constexpr`与`consteval`

### 本节目标与意义

掌握C++的编译期计算能力，将运行时计算移到编译期，提升性能。

**为什么重要**：编译期计算可以消除运行时开销，常用于性能关键代码。C++20的`consteval`保证函数必须在编译期执行。

### 学习步骤

**步骤1：`constexpr`基础**（45分钟）
```cpp
// 编译期常量
constexpr int square(int x) {
    return x * x;
}

constexpr int sum(int n) {
    int result = 0;
    for (int i = 1; i <= n; ++i) {
        result += i;
    }
    return result;
}

int main() {
    // 编译期计算
    constexpr int s1 = square(5);  // 在编译期计算为25
    constexpr int s2 = sum(100);   // 在编译期计算为5050
    
    // 可以用于数组大小
    int arr[square(10)];  // int arr[100];
    
    // 也可以运行期调用
    int runtime_value = 10;
    int s3 = square(runtime_value);  // 运行期计算
}
```

**步骤2：`constexpr`函数的限制（C++11 vs C++14/17/20）**（60分钟）
```cpp
// C++11限制：只能有一个return语句
constexpr int factorial_cpp11(int n) {
    return (n <= 1) ? 1 : n * factorial_cpp11(n - 1);
}

// C++14开始：可以有多个语句、循环、局部变量
constexpr int factorial_cpp14(int n) {
    int result = 1;
    for (int i = 2; i <= n; ++i) {
        result *= i;
    }
    return result;
}

// C++17：可以有lambda表达式
constexpr int apply(int x) {
    auto lambda = [](int n) { return n * 2; };
    return lambda(x);
}

// C++20：可以有动态内存分配、虚函数
constexpr int dynamicAlloc() {
    std::vector<int> vec = {1, 2, 3, 4, 5};
    int sum = 0;
    for (int n : vec) {
        sum += n;
    }
    return sum;  // vec在编译期被销毁
}
```

**步骤3：`consteval`（C++20）**（45分钟）
```cpp
// consteval：立即函数，必须在编译期执行
consteval int sqr(int x) {
    return x * x;
}

int main() {
    constexpr int a = sqr(5);  // OK：编译期
    
    int runtime = 10;
    // int b = sqr(runtime);  // 错误：runtime不是常量表达式
    
    // consteval保证了性能：永远不会有运行时开销
}

// 使用场景：确保配置、魔数等在编译期计算
consteval size_t bufferSize() {
    return 1024 * 1024;  // 1MB
}

char buffer[bufferSize()];  // 保证在编译期计算
```

**步骤4：`constinit`（C++20）**（30分钟）
```cpp
// constinit：保证静态变量在编译期初始化
constexpr int getValue() {
    return 42;
}

// 传统方式：不确定初始化顺序
int globalValue = getValue();  // 可能在运行期初始化

// constinit：保证编译期初始化
constinit int globalValue2 = getValue();  // 必须编译期初始化

// 与constexpr的区别：
// - constexpr变量：编译期常量，不可修改
// - constinit变量：编译期初始化，但可以后续修改
```

**步骤5：编译期字符串处理**（60分钟）
```cpp
#include <algorithm>
#include <array>

// 编译期字符串长度
constexpr size_t strLen(const char* str) {
    size_t len = 0;
    while (str[len] != '\0') {
        ++len;
    }
    return len;
}

// 编译期字符串反转
constexpr auto reverseString(const char* str) {
    constexpr size_t len = strLen(str);
    std::array<char, len + 1> result{};
    
    for (size_t i = 0; i < len; ++i) {
        result[i] = str[len - 1 - i];
    }
    result[len] = '\0';
    
    return result;
}

int main() {
    constexpr auto reversed = reverseString("Hello");
    static_assert(reversed[0] == 'o');
    static_assert(reversed[4] == 'H');
}
```

### 本节练习

**练习1：编译期质数判断**
```cpp
constexpr bool isPrime(int n) {
    // 实现编译期质数判断
    // 提示：使用埃拉托斯特尼筛法
}

static_assert(isPrime(17));
static_assert(!isPrime(18));
```

**练习2：编译期排序**
```cpp
template<int... Nums>
constexpr auto sortNumbers() {
    std::array<int, sizeof...(Nums)> arr = {Nums...};
    // 实现编译期排序
    // 使用std::sort（C++20 constexpr）
    return arr;
}

constexpr auto sorted = sortNumbers<5, 2, 8, 1, 9>();
static_assert(sorted[0] == 1);
```

---

## 本章综合实践

### 项目：支持Ranges的数据处理框架

**项目目标**：实现一个通用的数据处理框架，综合运用本章所学知识。

**功能需求**：
1. 支持Ranges风格的流式API
2. 使用Concepts约束模板参数
3. 使用变参模板实现灵活的操作链
4. 编译期优化（constexpr）

**项目结构**：

```cpp
// DataFrame.hpp
template<typename T>
concept DataType = std::regular<T> && requires(T a, T b) {
    { a < b } -> std::convertible_to<bool>;
};

template<DataType T>
class DataFrame {
    std::vector<T> data_;
    
public:
    DataFrame(std::vector<T> data) : data_(std::move(data)) {}
    
    // Ranges接口
    auto begin() { return data_.begin(); }
    auto end() { return data_.end(); }
    auto begin() const { return data_.begin(); }
    auto end() const { return data_.end(); }
    
    // 流式API
    template<typename Pred>
    auto filter(Pred pred) const;
    
    template<typename Func>
    auto map(Func func) const;
    
    auto sort() const;
    auto take(size_t n) const;
    auto drop(size_t n) const;
    
    // 聚合操作
    template<typename Acc, typename Func>
    auto reduce(Acc init, Func func) const;
    
    auto sum() const requires std::is_arithmetic_v<T>;
    auto min() const;
    auto max() const;
    
    // 输出
    void print() const;
};
```

**实现步骤**：

**步骤1：基础DataFrame实现**（3小时）
```cpp
template<DataType T>
template<typename Pred>
auto DataFrame<T>::filter(Pred pred) const {
    std::vector<T> result;
    for (const auto& item : data_) {
        if (pred(item)) {
            result.push_back(item);
        }
    }
    return DataFrame<T>(std::move(result));
}

template<DataType T>
template<typename Func>
auto DataFrame<T>::map(Func func) const {
    using ResultType = std::invoke_result_t<Func, T>;
    std::vector<ResultType> result;
    result.reserve(data_.size());
    
    for (const auto& item : data_) {
        result.push_back(func(item));
    }
    return DataFrame<ResultType>(std::move(result));
}

template<DataType T>
auto DataFrame<T>::sort() const {
    auto result = data_;
    std::ranges::sort(result);
    return DataFrame<T>(std::move(result));
}
```

**步骤2：Ranges集成**（2小时）
```cpp
template<DataType T>
class DataFrame {
    // ... 前面的代码 ...
    
    // 转换为Range视图
    auto asRange() const {
        return std::ranges::views::all(data_);
    }
    
    // 从Range构造
    template<std::ranges::input_range R>
    static auto from(R&& range) {
        using ValueType = std::ranges::range_value_t<R>;
        std::vector<ValueType> vec(
            std::ranges::begin(range),
            std::ranges::end(range)
        );
        return DataFrame<ValueType>(std::move(vec));
    }
};

// 使用示例
auto df = DataFrame<int>::from(std::views::iota(1, 100));
auto result = df
    .filter([](int x) { return x % 2 == 0; })
    .map([](int x) { return x * x; })
    .take(10);
```

**步骤3：性能优化与基准测试**（2小时）
```cpp
// 使用Ranges优化（延迟计算）
template<DataType T>
class DataFrameLazy {
    // 存储视图而非实际数据
    std::ranges::view auto data_;
    
public:
    template<std::ranges::input_range R>
    DataFrameLazy(R&& range) : data_(std::views::all(range)) {}
    
    // 惰性操作
    auto filter(auto pred) {
        return DataFrameLazy(data_ | std::views::filter(pred));
    }
    
    // 终结操作：收集结果
    auto collect() {
        using T = std::ranges::range_value_t<decltype(data_)>;
        return DataFrame<T>::from(data_);
    }
};

// 性能对比
void benchmark() {
    std::vector<int> data(1'000'000);
    std::iota(data.begin(), data.end(), 1);
    
    // 急切求值
    auto start = std::chrono::high_resolution_clock::now();
    auto result1 = DataFrame(data)
        .filter([](int x) { return x % 2 == 0; })
        .map([](int x) { return x * x; })
        .take(1000);
    auto end = std::chrono::high_resolution_clock::now();
    
    // 惰性求值
    start = std::chrono::high_resolution_clock::now();
    auto result2 = DataFrameLazy(data)
        .filter([](int x) { return x % 2 == 0; })
        .map([](int x) { return x * x; })
        .take(1000)
        .collect();
    end = std::chrono::high_resolution_clock::now();
}
```

**步骤4：高级功能**（3小时）
```cpp
// GroupBy支持
template<DataType T>
template<typename KeyFunc>
auto DataFrame<T>::groupBy(KeyFunc keyFunc) const {
    using Key = std::invoke_result_t<KeyFunc, T>;
    std::unordered_map<Key, DataFrame<T>> groups;
    
    for (const auto& item : data_) {
        auto key = keyFunc(item);
        groups[key].data_.push_back(item);
    }
    
    return groups;
}

// Join操作
template<DataType T>
template<DataType U, typename KeyFunc>
auto DataFrame<T>::join(
    const DataFrame<U>& other,
    KeyFunc leftKey,
    KeyFunc rightKey
) const {
    // 实现hash join
    // ...
}
```

**预期时间**：10-12小时完成完整实现和测试

---

## 本章检查清单

### 知识检查点
- [ ] 理解各STL容器的时间复杂度
- [ ] 知道何时使用`map` vs `unordered_map`
- [ ] 理解Ranges的延迟计算特性
- [ ] 掌握变参模板的展开方式
- [ ] 理解Concepts的作用和优势
- [ ] 知道`constexpr` vs `consteval` vs `constinit`的区别

### 技能检查点
- [ ] 能够使用Ranges编写数据处理流水线
- [ ] 能够定义自定义Concepts
- [ ] 能够编写变参模板函数
- [ ] 能够使用fold expression
- [ ] 能够编写constexpr函数
- [ ] 能够正确选择容器类型

### 项目检查点
- [ ] DataFrame支持基本操作（filter、map、reduce）
- [ ] DataFrame集成Ranges库
- [ ] 实现了惰性求值版本
- [ ] 性能测试显示优化效果
- [ ] 代码使用Concepts约束

---

## 学习资源推荐

### 📺 视频教程
- [CppCon 2021: C++20 Ranges in Practice](https://www.youtube.com/results?search_query=cppcon+ranges)
- [CppCon 2021: C++20 Concepts](https://www.youtube.com/results?search_query=cppcon+concepts)
- [Jason Turner - C++ Weekly (constexpr专题)](https://www.youtube.com/c/lefticus)

### 📖 阅读材料
- [C++ Reference - Ranges](https://en.cppreference.com/w/cpp/ranges)
- [C++ Reference - Concepts](https://en.cppreference.com/w/cpp/language/constraints)
- 书籍：《C++20 - The Complete Guide》by Nicolai Josuttis

### 💻 在线资源
- [Compiler Explorer](https://godbolt.org/) - 查看各编译器对C++20特性的支持
- [C++ Insights](https://cppinsights.io/) - 查看模板实例化和编译器生成的代码

---

## 下一步

恭喜完成第二章！你已经掌握了现代C++的泛型编程能力。

**下一章预告**：第三章将学习并发编程，包括：
- 多线程与线程管理
- 互斥与同步
- 原子操作与内存模型
- 异步任务与Future
- C++20协程

确保完成本章检查清单80%以上后，再进入下一章！
