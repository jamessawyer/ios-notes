## 1. Swift中为了避免Retain Cycle，会使用 unowned 和 weak keywords修复属性，它们之间的区别是什么

在 Swift 中，`unowned` 和 `weak` 都是用来避免 **Retain Cycle**（循环引用）的关键字，但它们的**行为和适用场景**有重要区别：

---

### ✅ 主要区别

| 特性         | `weak`                                | `unowned`                               |
| ------------ | ------------------------------------- | --------------------------------------- |
| **是否可选** | 必须是可选类型（`Optional`）          | 通常是非可选类型（可强制解包）          |
| **引用计数** | 不增加引用计数（弱引用）              | 不增加引用计数（无主引用）              |
| **生命周期** | 被引对象销毁时自动设为 `nil`          | 被引对象销毁时不会设为 `nil`            |
| **访问行为** | 安全访问（需解包，可判空）            | **强制解包**，若对象已销毁会崩溃        |
| **使用场景** | 引用的对象可能为 `nil`（如 delegate） | 引用的对象**永远不会为 nil**（如 self） |

---

### 🎯 举个例子

#### 1. 使用 `weak`（安全，适合 delegate）

```swift
class Child {
    weak var parent: Parent?  // 可能为 nil
}

class Parent {
    var child: Child?
}
```

- 如果 `Parent` 销毁，`child.parent` 会自动变为 `nil`，不会崩溃。

---

#### 2. 使用 `unowned`（高效，但需保证对象存在）

```swift
class Customer {
    var card: CreditCard?
    deinit { print("Customer deallocated") }
}

class CreditCard {
    unowned let customer: Customer  // 必须存在，否则崩溃
    init(customer: Customer) {
        self.customer = customer
    }
    deinit { print("Card deallocated") }
}
```

- 如果 `Customer` 销毁后还访问 `creditCard.customer`，会 **直接崩溃**（野指针）。

---

### ✅ 使用建议

| 场景                                          | 推荐关键字                       |
| --------------------------------------------- | -------------------------------- |
| delegate、数据源等可能为 `nil`                | `weak`                           |
| 闭包中捕获 `self`，且闭包和 self 生命周期一致 | `unowned`（如 `[unowned self]`） |
| 不确定对象是否会在你访问前销毁                | 用 `weak`                        |
| 你**100%确定**对象在你访问时一定存在          | 用 `unowned`（性能略好）         |

---

### 🚨 小结一句话

> `weak` 是安全版的 `unowned`，而 `unowned` 是性能更好但可能崩溃的 `weak`。

用哪个，取决于你对对象生命周期的**信心程度**。



## 2. 每个关键词都给出几个具体的使用场景

下面把 `weak` 和 `unowned` 各自最常见的“**真实场景**”拆出来，每个关键词给出 **3 组** 你在日常开发里**几乎一定会碰到**的代码片段，方便直接对号入座。

---

### 🟢 weak 的典型场景

1. **Delegate 协议** 
   最经典的 `UITableView` / `UICollectionView` / 自定义协议。  
   
   ```swift
   protocol TaskListDelegate: AnyObject {
       func didUpdateTasks()
   }
   
   class TaskListViewController: UIViewController {
       weak var delegate: TaskListDelegate?   // 可能由外部控制器释放
   }
   ```
   
2. **闭包里捕获 self 但生命周期可能提前结束**  
   常见于网络请求、动画回调。  
   
   ```swift
   class PhotoDownloader {
       func fetchImage() {
           URLSession.shared.dataTask(with: url) { [weak self] data, _, _ in
               guard let self = self else { return }  // 安全解包
               self.handle(data)
           }.resume()
       }
   }
   ```
   
3. **双向引用中“下级”对“上级”的引用**  
   比如 `UIView` 对 `UIViewController`。  
   ```swift
   class CustomView: UIView {
       weak var owner: UIViewController?   // 控制器可能早于 view 释放
   }
   ```

---

### 🔴 unowned 的典型场景

1. **闭包捕获 self，且闭包和 self 同生共死**  
   常见于 UI 事件、按钮回调，生命周期完全同步。  
   
   ```swift
   class LoginViewController: UIViewController {
       @IBOutlet weak var button: UIButton!
   
       override func viewDidLoad() {
           super.viewDidLoad()
           // 控制器销毁时按钮一定已经不存在
           button.addTarget(self, action: #selector(login), for: .touchUpInside)
       }
   
       @objc func login() { ... }
   }
   ```
   
2. **Person / CreditCard 这类“拥有-被拥有”模型**  
   Card 不可能脱离 Person 存在。  
   ```swift
   class Person {
       var card: CreditCard?
   }
   
   class CreditCard {
       unowned let holder: Person   // Person 销毁时 Card 也销毁
       init(holder: Person) { self.holder = holder }
   }
   ```

3. **RxSwift / Combine 订阅链**  
   订阅链和订阅者生命周期一致，用 `unowned` 避免额外 Optional 解包。  
   ```swift
   viewModel.title
       .sink { [unowned self] text in   // self 与订阅链共存亡
           self.titleLabel.text = text
       }
       .store(in: &cancellables)
   ```

---

### 🎯 一句话速记

| 场景特征                   | 用哪个    |
| -------------------------- | --------- |
| 引用对象**可能提前为 nil** | `weak`    |
| 引用对象**永远同步存在**   | `unowned` |

把上面 6 个代码片段**收藏**起来，写代码时按图索骥即可。



## 3. 上面解释还是不够直白，能否用生活中的实际场景来帮助我理解unowned和weak的区别

把对象想成“**人**”，把引用想成“**联系方式**”——

---

### 1️⃣ weak = “**普通微信好友**”  
- 你把对方加进通讯录，但**不强制对方也留着你**。  
- 如果对方（被引用对象）把你删了（销毁），你微信里**还能看到他头像灰掉、备注变成“已删除”**。  
- 你可以随时判断“他还在不在”，不会尴尬地给死人发消息 → **不会崩**。

**生活场景**  
你（A）和房屋中介（B）互加微信。  
- 之后中介离职、注销账号，你微信里他头像变灰，你一看就知道“这人没了”。  
- 你发消息，系统提示“对方已注销”，程序继续跑，不会闪退。

---

### 2️⃣ unowned = “**铁哥们电话号**”  
- 你坚信“**他绝对不可能换号**”，于是直接把号码写在手臂上，不带通讯录。  
- 一旦他真的换号（对象销毁），你拨过去就是空号 → **直接崩溃**（野指针）。  

**生活场景**  
你（A）和双胞胎弟弟（B）从小一起长大，用同一个电话号码。  
- 你坚信“弟弟永远不会换号”，于是把他的号设成紧急联系人，手机里都不存名字，直接硬记。  
- 某天弟弟出国换号，但你忘了改，拨打旧号直接听到“您拨打的号码不存在” → 程序直接闪退。

---

### 3️⃣ 一句话总结  
- **weak** = “对方可能随时删我，我要能检测到”。  
- **unowned** = “我赌他不会删我，真删了我就崩给你看”。



2025年07月15日22:39:19