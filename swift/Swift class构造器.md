## 1. swift class构造器分为 Designated initializer 和 convenience initializer，这两种构造器是什么

在 Swift 中，类的构造器（initializer）分为两种：**指定构造器（Designated Initializer）** 和 **便利构造器（Convenience Initializer）**。这两种构造器的核心区别在于**职责**和**继承规则**。

---

### 1. **指定构造器（Designated Initializer）**
- **定义**：类的主构造器，负责**初始化所有存储属性**并调用父类的指定构造器（如果有父类）。
- **语法**：无特殊标记，直接写 `init(...)`。
- **规则**：
  - 每个类**至少有一个**指定构造器（可能继承自父类）。
  - 必须**向上代理**（调用父类的指定构造器），确保整个继承链的初始化完成。
  - 如果子类没有定义任何指定构造器，会自动继承父类的所有指定构造器（规则见后文）。

**示例**：
```swift
class Animal {
    let name: String
    init(name: String) { // 指定构造器
        self.name = name
    }
}

class Dog: Animal {
    let breed: String
    init(name: String, breed: String) { // 指定构造器
        self.breed = breed
        super.init(name: name) // 必须调用父类的指定构造器
    }
}
```

---

### 2. **便利构造器（Convenience Initializer）**
- **定义**：**次要构造器**，通过**横向代理**（调用同类中的其他构造器）简化初始化过程。
- **语法**：用 `convenience` 关键字标记，必须最终调用同类中的**指定构造器**。
- **规则**：
  - 不能被子类重写或继承。
  - 只能调用**同类中的其他构造器**（不能跳过指定构造器）。

**示例**：

```swift
class Animal {
    let name: String
    init(name: String) { // 指定构造器
        self.name = name
    }
    
    convenience init() { // 便利构造器
        self.init(name: "Default") // 必须调用指定构造器
    }
}

let dog = Dog(name: "Buddy", breed: "Labrador")
let defaultAnimal = Animal() // 使用便利构造器
```

---

### 3. **构造器的继承规则**
- **指定构造器**：如果子类未定义任何指定构造器，会自动继承父类的所有指定构造器。
- **便利构造器**：无论是否定义指定构造器，都不会自动继承。子类需显式定义。

---

### 总结对比表
| **特性**     | **指定构造器**                 | **便利构造器**             |
| ------------ | ------------------------------ | -------------------------- |
| **关键字**   | 无                             | `convenience`              |
| **职责**     | 初始化所有属性，调用父类构造器 | 简化初始化，横向代理       |
| **代理方向** | 向上（父类指定构造器）         | 横向（同类中的其他构造器） |
| **继承**     | 可能继承（见规则）             | 不会继承                   |
| **必须调用** | `super.init(...)`              | 同类中的指定构造器         |

---

### 实际场景
- **指定构造器**：定义完整初始化流程（如 `UIViewController` 的 `init(nibName:bundle:)`）。
- **便利构造器**：提供快捷方式（如 `UIImage` 的 `init(named:)` 封装了复杂加载逻辑）。

理解这两种构造器的区别，能更好地设计类的初始化层级，确保安全和灵活性。



## 2. 我看有一些构造器前面加上 required 关键词，这是一种什么用法？

`required` 是一个**构造器前缀**，只能用在**类的指定构造器**或**类的便利构造器**前面。  
它的核心目的是：**强制所有子类都必须实现（或继承）这个构造器**，以保证“某个初始化入口”在继承链中一直可用。

---

### 1. 基本语法

```swift
class SomeClass {
    // 指定构造器被标记为 required
    required init(parameter: Type) {
        // 初始化代码
    }
}
```

---

### 2. 为什么要用 `required`

- 常见于**协议或抽象基类**要求子类必须提供特定初始化方式。  
- 最常见、最经典的例子：**实现 NSCoding 协议**。

```swift
class Person: NSObject, NSCoding {
    var name: String

    init(name: String) {
        self.name = name
    }

    // 必须实现，否则编译错误
    required init?(coder aDecoder: NSCoder) {
        self.name = aDecoder.decodeObject(forKey: "name") as! String
    }

    func encode(with aCoder: NSCoder) {
        aCoder.encode(name, forKey: "name")
    }
}

class Student: Person {
    var grade: Int

    init(name: String, grade: Int) {
        self.grade = grade
        super.init(name: name)
    }

    // 如果父类有 required 构造器，则子类也必须写 required
    required init?(coder aDecoder: NSCoder) {
        grade = aDecoder.decodeInteger(forKey: "grade")
        super.init(coder: aDecoder)   // 必须调 super 的 required 构造器
    }
}
```

---

### 3. 规则速记

| 规则                              | 说明                                                         |
| --------------------------------- | ------------------------------------------------------------ |
| **位置**                          | 只能放在类（class）的构造器前。                              |
| **继承**                          | 子类必须**再次写 `required`**（override 可省略）。           |
| **便利 or 指定**                  | 父类用 `required` 的构造器可以是指定或便利；子类重写时必须同样用 `required`。 |
| **不能和 `convenience` 同时省略** | 如果父类是 `required convenience init(...)`，子类也必须是 `required convenience init(...)`。 |

---

### 4. 与 `convenience`、`designated` 的关系

- `required` 只是**附加标记**，不影响构造器是 **designated** 还是 **convenience**。
- 可以同时出现：

```swift
class Foo {
    required convenience init() {
        self.init(value: 0)
    }
}
```

---

### 一句话总结  
`required` 告诉编译器：**“这条初始化路径在整个继承体系里必须始终有效”**，子类若想继续继承，就必须实现或再次标记为 `required`。



2025年07月16日00:17:46

