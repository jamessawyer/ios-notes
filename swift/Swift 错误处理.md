相关链接：

1. [**錯誤和處理：fatalError、try?、try!、do-catch** - chaocode@youtube](https://www.youtube.com/watch?v=arMeIDh4MyQ&list=PLXM8k1EWy5ki_TSdt_Gxd3JRnnaucBiFW&index=17&ab_channel=ChaoCode)
2. [**建立和拋出錯誤：throws & rethrows、轉成 NSError** - chaocode@youtube](https://www.youtube.com/watch?v=87fLFvM1Bnc&list=PLXM8k1EWy5ki_TSdt_Gxd3JRnnaucBiFW&index=18&ab_channel=ChaoCode)



以下问题来自kimi:

- [swift 错误相关问题 - kimi ](https://www.kimi.com/share/d1sftllpa8fhba6qb61g)



## 1. swift 编程中和错误相关的关键词有 throw, throws, rethrow,它们作用是什么？

在 Swift 中，错误处理是类型安全且显式的。  
围绕“抛出”错误，有三个容易混淆的关键字：`throw`、`throws` 和 `rethrows`。它们各司其职：

| 关键字       | 出现位置                                                | 作用                                                         | 典型范例                                                     |
| ------------ | ------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **throw**    | **函数体 / 闭包体内部**                                 | 真正“扔”出一个符合 `Error` 协议的值，立即中断当前控制流，开始查找匹配的 `catch`。 | `throw NetworkError.timeout`                                 |
| **throws**   | **函数（或初始化器、下标、计算属性 setter）的声明尾部** | 标记该函数是“可能抛出错误的”，调用者必须显式处理（`try`、`try?`、`try!`）或继续向上传递。 | `func read() throws -> Data`                                 |
| **rethrows** | **函数（或方法）的声明尾部**                            | 仅用于**高阶函数**（参数中包含可能抛错的函数/闭包）。<br>声明“**如果**我的某个闭包参数抛错，那么我也会把同样的错误向上传递；**否则**我不会抛错”。<br>调用者只有在真正传进来的闭包会抛时才需要写 `try`。 | `func map<T>(_ transform: (Element) throws -> T) rethrows -> [T]` |

一句话记忆  
- `throw`：扔  
- `throws`：我可能会扔  
- `rethrows`：别人扔我才扔，否则我不扔



## 2. 分别举几个实际的例子帮助我理解，尤其是rethrows

下面把三个关键字各举一个“最小可运行”片段，并重点演示 `rethrows` 的“条件传递”效果。

---

### 1. `throw` —— 在函数**内部**真正往外抛

```swift
enum FileError: Error { case notFound }

func readFile(name: String) throws -> String {
    guard name == "good.txt" else {
        throw FileError.notFound        // ← 真正扔出去
    }
    return "Hello"
}

// 调用者必须处理
do {
    let text = try readFile(name: "bad.txt")
} catch {
    print("Caught:", error)            // → Caught: notFound
}
```

---

### 2. `throws` —— 在函数**声明**上标记“我会抛”

```swift
// 函数本身会抛
func divide(_ a: Int, _ b: Int) throws -> Int {
    guard b != 0 else { throw NSError(domain: "Math", code: 1) }
    return a / b
}

let x = try divide(10, 0)   // 调用者必须写 try / try? / try!
```

---

### 3. `rethrows` —— 只在**高阶函数**里出现  
核心思想：  
- 如果使用者传进来的闭包**不抛**，那整个高阶函数**也不会抛**。  
- 只有闭包抛了，高阶函数才把同一个错误继续往上扔。

#### 3.1 官方标准库示例：`map`

```swift
let nums = [1, 2, 3]

// 1️⃣ 闭包不抛：整个 map 不抛，不需要 try
let doubled = nums.map { $0 * 2 }

// 2️⃣ 闭包抛：map 就被标记为 rethrows，调用者要写 try
enum ParseError: Error { case badDigit }

let strings = ["1", "fish", "3"]
do {
    let ints = try strings.map { str -> Int in
        guard let val = Int(str) else { throw ParseError.badDigit }
        return val
    }
} catch {
    print("Mapping failed:", error)   // → Mapping failed: badDigit
}
```

#### 3.2 自己写一个 `rethrows` 函数

```swift
// 对序列做“先转换再过滤”的通用工具
func compactMapFilter<T>(
    _ array: [Int],
    _ transform: (Int) throws -> T?
) rethrows -> [T] {
    var result: [T] = []
    for value in array {
        if let new = try transform(value) {   // 仅当 transform 抛了才抛
            result.append(new)
        }
    }
    return result
}

// 用法 1：transform 不抛 -> 不需要 try
let evens = compactMapFilter([1,2,3,4]) { $0.isMultiple(of: 2) ? $0 : nil }
print(evens)           // [2, 4]

// 用法 2：transform 抛 -> 调用者必须 try
enum NegativeError: Error { case negative }

do {
    let safe = try compactMapFilter([-1, 2, 3]) { n -> Int in
        guard n >= 0 else { throw NegativeError.negative }
        return n
    }
} catch {
    print("Error:", error)  // → Error: negative
}
```

---

### 小结图示

| 场景                              | 是否需要 `try` |
| --------------------------------- | -------------- |
| `map` 的参数闭包不抛              | 不需要         |
| `map` 的参数闭包抛                | 需要           |
| `compactMapFilter` 的参数闭包不抛 | 不需要         |
| `compactMapFilter` 的参数闭包抛   | 需要           |

这就是 `rethrows` 带来的“按需抛”能力。



## 3. 既然提到了swift中的错误处理，就不得不提到 do-try-catch, try?, try! 在使用上的区别的

在 Swift 里，**真正去“调用”一个会抛出错误的函数**时，必须显式地写出 `try`，而 `try` 有三种不同的“形态”。它们的核心区别只有一句话：  
**“要不要立即写 `catch`？如果错误真的发生了，是让程序继续跑还是崩溃？”**

| 形式                           | 语法     | 错误发生时                  | 适用场景                               | 例子                                     |
| ------------------------------ | -------- | --------------------------- | -------------------------------------- | ---------------------------------------- |
| **`do { try … } catch { … }`** | **完整** | 进入 `catch` 分支，程序继续 | 需要精确处理每一种错误                 | `do { let x = try read() } catch { … }`  |
| **`try?`**                     | **可选** | 返回 `nil`，**不抛**        | 只关心成功/失败，不关心具体错误        | `let x = try? read()` → `x` 是 `String?` |
| **`try!`**                     | **强制** | 运行时崩溃 (`fatalError`)   | 你确信**绝不会失败**，失败就是逻辑 Bug | `let x = try! read()`                    |

---

### 1. `do try catch` —— 最完整、最安全  
适合：需要区分错误类型、给用户友好提示、做恢复操作。

```swift
enum LoginError: Error { case wrongPassword, networkDown }

func login(_ pwd: String) throws {
    if pwd != "1234" { throw LoginError.wrongPassword }
    print("✅ 登录成功")
}

// 调用
do {
    try login("0000")
} catch LoginError.wrongPassword {
    print("密码错误")
} catch {
    print("其他错误:", error)
}
```

---

### 2. `try?` —— 把错误吞掉，变成可选值  
适合：失败了就当没发生，继续往下走。

```swift
let result = try? login("0000")   // 返回 Void?，失败时就是 nil
if result == nil {
    print("登录没成功，但程序继续跑")
}
```

常见用法链式调用：

```swift
let img = try? UIImage(data: try? Data(contentsOf: url))
```

---

### 3. `try!` —— 断言式调用：我**保证**不会失败  
适合：  
- 资源包里的文件一定存在  
- 单元测试里的假数据  
- 任何失败就属于“程序员的 Bug”

```swift
let appVersion = try! String(contentsOfFile: Bundle.main.path(forResource: "version", ofType: "txt")!)
```

如果文件不存在，`try!` 会直接让 App 崩溃，并打印  

```
fatal error: 'try!' expression unexpectedly raised an error: …
```

---

### 速查表（记住这张图就够了）

```
               写 catch   错误时行为
do-try-catch      ✅        进入 catch，继续跑
try?              ❌        返回 nil
try!              ❌        崩溃
```

一句话总结  
- **能恢复** → `do try catch`  
- **不能恢复但想继续跑** → `try?`  
- **绝不能失败** → `try!`



## 4. swift中自定义的错误类型需要继承自语言本身提供的父类，比如Error, NSError，还有其它的吗？并说明一下各个Error类型的使用场景

在 Swift 里“自定义错误”其实并不存在“继承层次”——**只要值类型符合 `Error` 协议即可**。  
因此，官方文档里只有 **两种** 你可以拿来“继承 / 包装”的东西：

| 名称          | 本质                | 典型写法                                                     | 场景与特点                                                   |
| ------------- | ------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **`Error`**   | **协议 (protocol)** | `enum MyError: Error { … }`                                  | ✅ **最常用**。<br>值类型（enum、struct、class）都行，轻量、无成本，跨模块、跨平台。 |
| **`NSError`** | **类 (class)**      | `class MyNSError: NSError { … }` 或直接把 `NSError` 当错误值抛出 | 仅在与 **Objective-C / Foundation** 互操作时才需要。<br>需要 `domain`/`code`/`userInfo`，方便桥接到 `NSLocalizedDescriptionKey` 等。 |

---

### 1. 用 enum 直接遵循 `Error`（99 % 场景）

```swift
enum FileError: Error {
    case notFound(path: String)
    case permissionDenied
}

func read(_ path: String) throws -> Data {
    throw FileError.notFound(path: path)
}
```

优点  
- 纯 Swift，无额外开销。  
- pattern matching 友好 (`catch FileError.notFound(let path)`)。  
- 不依赖 Foundation，可在 Linux / Server-Side Swift 使用。

---

### 2. 使用 / 继承 `NSError`（仅与 Obj-C 交互）

场景  
- 需要把错误抛给 **UIKit / AppKit / Objective-C API**。  
- 必须提供 `domain`、`code`、`localizedDescription`、`localizedRecoverySuggestion` 等键。  
- 某些系统 API 只能接受 `NSError`（如 `NSKeyedArchiver`、网络回调）。

```swift
enum NetworkError: Int, CustomNSError {
    case badURL = 400
    case timeout  = 408
    
    static var errorDomain: String { "com.example.Network" }
    
    var errorCode: Int { rawValue }
    
    var errorUserInfo: [String: Any] {
        switch self {
        case .badURL:
            return [NSLocalizedDescriptionKey: "URL 格式错误"]
        case .timeout:
            return [NSLocalizedDescriptionKey: "请求超时，请检查网络"]
        }
    }
}

// 直接作为 NSError 抛出
throw NetworkError.timeout as NSError
```

注意  
- 你也可以 **不继承**，而是把任何 `Error` 桥接到 `NSError`：`error as NSError`。  
- 只有当你需要 **自定义字段** 或 **Obj-C 子类化** 时才真正去 `class MyNSError: NSError { … }`。

---

### 3. 没有其他“官方 Error 基类”

Swift 没有 `Exception`、`Throwable` 之类更重的概念；唯一官方协议就是 `Error`。  
第三方库可能会提供自己的 `protocol SomeLibraryError: Error {}`，但那仍是 **扩展 Error 而不是新的根层级**。

---

### 速记

- **Swift-only** → `enum Foo: Error {}`  
- **需要跟 Obj-C 打交道的错误信息** → `NSError` 或 `CustomNSError`  
- **其余情况** → 没有别的官方基类可选



2025年07月17日21:47:33

