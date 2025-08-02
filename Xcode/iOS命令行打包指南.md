# iOS命令行打包指南

使用命令行打包iOS应用主要通过 `xcodebuild` 命令来实现。以下是详细的打包流程和参数说明：

## 1. 基本的xcodebuild命令结构

```bash
xcodebuild -workspace MyApp.xcworkspace \
           -scheme "MyApp-Prod" \
           -configuration Release \
           -destination "generic/platform=iOS" \
           -archivePath "./build/MyApp.xcarchive" \
           archive
```

## 2. 完整的打包流程

### 第一步：清理构建目录
```bash
xcodebuild clean -workspace MyApp.xcworkspace -scheme "MyApp-Prod"
```

### 第二步：创建Archive
```bash
xcodebuild archive \
    -workspace MyApp.xcworkspace \
    -scheme "MyApp-Prod" \
    -configuration Release \
    -destination "generic/platform=iOS" \
    -archivePath "./build/MyApp-$(date +%Y%m%d-%H%M%S).xcarchive" \
    -allowProvisioningUpdates
```

### 第三步：导出IPA
```bash
xcodebuild -exportArchive \
    -archivePath "./build/MyApp-20241201-143022.xcarchive" \
    -exportPath "./build/ipa/" \
    -exportOptionsPlist ExportOptions.plist
```

## 3. 参数详解

### 必需参数：
- `-workspace`: 指定workspace文件（如果使用CocoaPods）
- `-project`: 指定project文件（如果不使用workspace）
- `-scheme`: 指定要构建的scheme
- `-configuration`: 指定构建配置（Debug/Release）
- `-destination`: 指定目标平台
- `-archivePath`: 指定archive输出路径

### 可选参数：
- `-allowProvisioningUpdates`: 允许自动更新证书
- `-quiet`: 减少输出信息
- `-verbose`: 增加详细输出
- `-derivedDataPath`: 指定派生数据路径

## 4. ExportOptions.plist配置

创建 `ExportOptions.plist` 文件来配置导出选项：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>
    <string>app-store</string>
    <key>teamID</key>
    <string>YOUR_TEAM_ID</string>
    <key>uploadBitcode</key>
    <false/>
    <key>uploadSymbols</key>
    <true/>
    <key>compileBitcode</key>
    <false/>
    <key>signingStyle</key>
    <string>automatic</string>
</dict>
</plist>
```

### 导出方法类型：
- `app-store`: App Store发布
- `ad-hoc`: Ad Hoc分发
- `enterprise`: 企业分发
- `development`: 开发测试

## 5. 多环境打包脚本

创建 `build.sh` 脚本：

```bash
#!/bin/bash

# 配置参数
WORKSPACE="MyApp.xcworkspace"
BUILD_DIR="./build"
DATE=$(date +%Y%m%d-%H%M%S)

# 创建构建目录
mkdir -p $BUILD_DIR

# 函数：打包指定scheme
build_scheme() {
    local scheme=$1
    local configuration=$2
    local export_method=$3
    
    echo "🚀 开始打包 $scheme..."
    
    # 清理
    xcodebuild clean -workspace $WORKSPACE -scheme "$scheme"
    
    # Archive
    xcodebuild archive \
        -workspace $WORKSPACE \
        -scheme "$scheme" \
        -configuration $configuration \
        -destination "generic/platform=iOS" \
        -archivePath "$BUILD_DIR/$scheme-$DATE.xcarchive" \
        -allowProvisioningUpdates \
        -quiet
    
    if [ $? -eq 0 ]; then
        echo "✅ Archive成功: $scheme"
        
        # 导出IPA
        xcodebuild -exportArchive \
            -archivePath "$BUILD_DIR/$scheme-$DATE.xcarchive" \
            -exportPath "$BUILD_DIR/$scheme-ipa/" \
            -exportOptionsPlist "ExportOptions-$export_method.plist" \
            -quiet
            
        if [ $? -eq 0 ]; then
            echo "✅ 导出IPA成功: $scheme"
        else
            echo "❌ 导出IPA失败: $scheme"
        fi
    else
        echo "❌ Archive失败: $scheme"
    fi
}

# 打包不同环境
case $1 in
    "dev")
        build_scheme "MyApp-Dev" "Debug" "development"
        ;;
    "staging")
        build_scheme "MyApp-Staging" "Release" "ad-hoc"
        ;;
    "prod")
        build_scheme "MyApp-Prod" "Release" "app-store"
        ;;
    "all")
        build_scheme "MyApp-Dev" "Debug" "development"
        build_scheme "MyApp-Staging" "Release" "ad-hoc"
        build_scheme "MyApp-Prod" "Release" "app-store"
        ;;
    *)
        echo "用法: ./build.sh [dev|staging|prod|all]"
        exit 1
        ;;
esac

echo "🎉 打包完成！"
```

## 6. 使用脚本打包

```bash
# 给脚本执行权限
chmod +x build.sh

# 打包开发版本
./build.sh dev

# 打包生产版本
./build.sh prod

# 打包所有版本
./build.sh all
```

## 7. 高级用法

### 自动上传到App Store Connect：
```bash
xcodebuild -exportArchive \
    -archivePath "./build/MyApp.xcarchive" \
    -exportPath "./build/ipa/" \
    -exportOptionsPlist ExportOptions.plist \
    -allowProvisioningUpdates \
    -authenticationKeyPath "AuthKey_XXXXXXXXXX.p8" \
    -authenticationKeyID "XXXXXXXXXX" \
    -authenticationKeyIssuerID "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

### 指定特定设备UDID（Ad Hoc）：
在ExportOptions.plist中添加：
```xml
<key>compileBitcode</key>
<false/>
<key>thinning</key>
<string>&lt;none></string>
```

## 8. 常见问题解决

### 证书问题：
```bash
# 列出可用的签名身份
security find-identity -v -p codesigning

# 指定签名身份
xcodebuild ... CODE_SIGN_IDENTITY="iPhone Distribution: Your Company"
```

### 清理派生数据：
```bash
rm -rf ~/Library/Developer/Xcode/DerivedData
```

这样你就可以通过命令行灵活地打包不同环境的iOS应用了！