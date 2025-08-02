# XCode构建环境变量

在iOS开发中，这些以 `$()` 包围的是Xcode的构建设置变量（`Build Settings Variables`），也称为环境变量或预定义宏。以下是常用的构建设置变量及其作用：

## 产品相关变量
> `$(PRODUCT_MODULE_NAME)`

- 产品的模块名称，通常用于Swift模块
- 在Info.plist中用于指定SceneDelegate类名

>  `$(PRODUCT_NAME)`

- 产品名称，通常是target的名称

  

> `$(PRODUCT_BUNDLE_IDENTIFIER)`

- 应用的Bundle Identifier



> `$(EXECUTABLE_NAME)`

- 可执行文件的名称

  

  

## 路径相关变量



>  `$(SRCROOT)`

- 项目源代码根目录的绝对路径
- 指向包含.xcodeproj文件的目录



> `$(PROJECT_DIR)`

- 项目目录路径，通常与SRCROOT相同



> `$(BUILT_PRODUCTS_DIR)`

- 构建产品的输出目录



>  `$(TARGET_BUILD_DIR)`

- 当前target的构建目录



>  `$(CONFIGURATION_BUILD_DIR)`

当前配置的构建目录

## 配置相关变量

>  `$(CONFIGURATION)`

- 当前构建配置（Debug、Release等）



> `$(PLATFORM_NAME)`

- 目标平台名称（iphoneos、iphonesimulator等）



> `$(SDK_NAME)`

- SDK名称



> `$(ARCHS)`

- 目标架构列表


## 版本相关变量

>  `$(CURRENT_PROJECT_VERSION)`

当前项目版本号



>  `$(MARKETING_VERSION)`

- 市场版本号（对应CFBundleShortVersionString）



> `$(IPHONEOS_DEPLOYMENT_TARGET)`

- iOS部署目标版本



## 开发相关变量

>  `$(DEVELOPMENT_TEAM)`

- 开发团队ID



> `$(CODE_SIGN_IDENTITY)`

- 代码签名身份



`$(PROVISIONING_PROFILE_SPECIFIER)`

- 描述文件标识符



## 系统相关变量

> `$(SYSTEM_DEVELOPER_DIR)`

- 系统开发者目录路径



> `$(DEVELOPER_DIR)`

- 开发者工具目录



>  `$(XCODE_VERSION_ACTUAL)`

- 实际的Xcode版本号

## 使用示例
在你的Info.plist中，`$(PRODUCT_MODULE_NAME).SceneDelegate` 会在构建时被替换为实际的模块名，比如 `GHFollowers.SceneDelegate`。

这些变量的主要优势是：

- 保持配置的灵活性
- 避免硬编码
- 支持多target和多配置
- 便于项目重命名和迁移

你可以在Xcode的Build Settings中查看和自定义这些变量的值。





# iOS自定义构建设置变量

是的，完全可以自定义构建设置变量！Xcode提供了多种方式来创建和使用自定义变量。

## 1. 在Build Settings中自定义变量

### 创建方式：
1. 选择项目或target
2. 进入Build Settings
3. 点击"+"号 → "Add User-Defined Setting"
4. 输入变量名（建议使用大写和下划线）

### 示例：
```
API_BASE_URL = https://api.github.com
APP_VERSION_SUFFIX = -beta
CUSTOM_BUNDLE_NAME = MyCustomApp
```

## 2. 在xcconfig文件中定义

创建`.xcconfig`文件来管理构建设置：

```xcconfig
// Debug.xcconfig
API_BASE_URL = https://api-dev.github.com
LOG_LEVEL = DEBUG
ENABLE_ANALYTICS = NO

// Release.xcconfig  
API_BASE_URL = https://api.github.com
LOG_LEVEL = ERROR
ENABLE_ANALYTICS = YES
```

## 3. 使用自定义变量的方式

### 在Info.plist中使用：
```xml
<key>APIBaseURL</key>
<string>$(API_BASE_URL)</string>
<key>CFBundleDisplayName</key>
<string>$(PRODUCT_NAME)$(APP_VERSION_SUFFIX)</string>
```

### 在代码中访问：
```swift
// 通过Bundle获取Info.plist中的值
if let apiURL = Bundle.main.object(forInfoDictionaryKey: "APIBaseURL") as? String {
    print("API URL: \(apiURL)")
}

// 或者直接从环境变量获取
if let apiURL = ProcessInfo.processInfo.environment["API_BASE_URL"] {
    print("API URL: \(apiURL)")
}
```

### 在Build Phases中使用：
```bash
# Run Script Phase
echo "Building with API URL: ${API_BASE_URL}"
echo "Log level: ${LOG_LEVEL}"
```

## 4. 条件化设置

可以根据不同配置设置不同的值：

```xcconfig
// 在Build Settings中
API_BASE_URL[config=Debug] = https://api-dev.github.com
API_BASE_URL[config=Release] = https://api.github.com

// 或者根据SDK
CUSTOM_FLAG[sdk=iphoneos*] = DEVICE
CUSTOM_FLAG[sdk=iphonesimulator*] = SIMULATOR
```

## 5. 实际应用场景

### 多环境配置：
```xcconfig
// Development.xcconfig
API_BASE_URL = https://dev-api.example.com
ANALYTICS_KEY = dev-key-123
DEBUG_MODE = YES

// Production.xcconfig
API_BASE_URL = https://api.example.com  
ANALYTICS_KEY = prod-key-456
DEBUG_MODE = NO
```

### 在Swift中使用：
```swift
struct AppConfig {
    static let apiBaseURL: String = {
        guard let url = Bundle.main.object(forInfoDictionaryKey: "APIBaseURL") as? String else {
            fatalError("API Base URL not configured")
        }
        return url
    }()
    
    static let isDebugMode: Bool = {
        guard let debug = Bundle.main.object(forInfoDictionaryKey: "DebugMode") as? String else {
            return false
        }
        return debug.lowercased() == "yes"
    }()
}
```

## 6. 最佳实践

- **命名规范**：使用大写字母和下划线，如 `API_BASE_URL`
- **文档化**：为自定义变量添加注释说明
- **版本控制**：将xcconfig文件纳入版本控制
- **敏感信息**：避免在构建设置中存储密钥等敏感信息
- **环境分离**：为不同环境创建不同的配置文件

这样你就可以灵活地管理不同环境的配置，而不需要修改代码。





# iOS多环境配置切换

在iOS开发中，指定使用哪个环境配置有几种方式：

## 1. 通过Build Configuration关联xcconfig文件

### 步骤：
1. 在项目导航器中选择项目文件
2. 选择项目（不是target）
3. 在"Info"标签页中找到"Configurations"
4. 展开Debug和Release配置
5. 为每个target选择对应的xcconfig文件

### 配置示例：
```
Debug
├── MyApp (target) → Development.xcconfig
└── MyAppTests (target) → Development.xcconfig

Release  
├── MyApp (target) → Production.xcconfig
└── MyAppTests (target) → Production.xcconfig
```

## 2. 创建多个Build Configuration

### 创建步骤：
1. 项目设置 → Info → Configurations
2. 点击"+"号复制现有配置
3. 重命名为：Debug-Dev、Debug-Staging、Release-Prod等

### 配置关联：
```
Debug-Dev → Development.xcconfig
Debug-Staging → Staging.xcconfig  
Release-Prod → Production.xcconfig
```

## 3. 创建多个Scheme

### 步骤：
1. 点击scheme选择器 → "Manage Schemes"
2. 复制现有scheme
3. 重命名为：MyApp-Dev、MyApp-Staging、MyApp-Prod
4. 编辑每个scheme，在"Build Configuration"中选择对应配置

### Scheme配置示例：
```swift
// MyApp-Dev scheme
Run → Build Configuration: Debug-Dev
Archive → Build Configuration: Debug-Dev

// MyApp-Staging scheme  
Run → Build Configuration: Debug-Staging
Archive → Build Configuration: Release-Staging

// MyApp-Prod scheme
Run → Build Configuration: Release-Prod
Archive → Build Configuration: Release-Prod
```

## 4. 实际使用示例

### 文件结构：
```
Config/
├── Development.xcconfig
├── Staging.xcconfig
└── Production.xcconfig
```

### Development.xcconfig：
```xcconfig
#include "Base.xcconfig"

API_BASE_URL = https://dev-api.example.com
APP_NAME = MyApp Dev
BUNDLE_ID_SUFFIX = .dev
ANALYTICS_ENABLED = NO
LOG_LEVEL = DEBUG
```

### Staging.xcconfig：
```xcconfig
#include "Base.xcconfig"

API_BASE_URL = https://staging-api.example.com
APP_NAME = MyApp Staging
BUNDLE_ID_SUFFIX = .staging
ANALYTICS_ENABLED = YES
LOG_LEVEL = INFO
```

### Production.xcconfig：
```xcconfig
#include "Base.xcconfig"

API_BASE_URL = https://api.example.com
APP_NAME = MyApp
BUNDLE_ID_SUFFIX = 
ANALYTICS_ENABLED = YES
LOG_LEVEL = ERROR
```

### Base.xcconfig（共同配置）：
```xcconfig
// 共同的基础配置
PRODUCT_BUNDLE_IDENTIFIER = com.company.myapp$(BUNDLE_ID_SUFFIX)
PRODUCT_NAME = $(APP_NAME)
```

## 5. 在Info.plist中使用：
```xml
<key>CFBundleDisplayName</key>
<string>$(APP_NAME)</string>
<key>CFBundleIdentifier</key>
<string>$(PRODUCT_BUNDLE_IDENTIFIER)</string>
<key>APIBaseURL</key>
<string>$(API_BASE_URL)</string>
<key>AnalyticsEnabled</key>
<string>$(ANALYTICS_ENABLED)</string>
```

## 6. 切换环境的方式

### 开发时切换：
- 在Xcode顶部选择不同的scheme（MyApp-Dev、MyApp-Staging、MyApp-Prod）
- 运行时会自动使用对应的配置

### 命令行构建：
```bash
# 开发环境
xcodebuild -scheme "MyApp-Dev" -configuration "Debug-Dev"

# 生产环境
xcodebuild -scheme "MyApp-Prod" -configuration "Release-Prod" archive
```

## 7. 验证当前环境

在代码中验证当前使用的环境：

```swift
struct Environment {
    static let current: String = {
        guard let env = Bundle.main.object(forInfoDictionaryKey: "APP_NAME") as? String else {
            return "Unknown"
        }
        return env
    }()
    
    static let apiBaseURL: String = {
        guard let url = Bundle.main.object(forInfoDictionaryKey: "APIBaseURL") as? String else {
            fatalError("API Base URL not configured")
        }
        return url
    }()
}

// 使用
print("Current environment: \(Environment.current)")
print("API URL: \(Environment.apiBaseURL)")
```

这样你就可以轻松地在不同环境之间切换，而不需要修改任何代码！



2025年08月02日12:12:063