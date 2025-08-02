# iOS真机测试安装指南

对于开发测试阶段给真机安装应用，有几种方式，是否需要UUID取决于你选择的分发方式：

## 1. Development方式（推荐用于开发测试）

### 特点：
- **需要设备UUID**
- 设备必须添加到开发者账号中
- 最多支持100台设备（每年重置）
- 适合开发团队内部测试

### 步骤：

#### 第一步：获取设备UUID
```bash
# 通过Xcode获取（设备连接到Mac）
xcrun simctl list devices

# 或者通过设备本身：设置 → 通用 → 关于本机 → 标识符
```

#### 第二步：在开发者中心添加设备
1. 登录 [Apple Developer](https://developer.apple.com)
2. 进入 Certificates, Identifiers & Profiles
3. 选择 Devices → 点击 "+"
4. 输入设备名称和UUID

#### 第三步：更新Provisioning Profile
```bash
# 重新生成包含新设备的描述文件
# 或者在Xcode中自动管理签名会自动更新
```

#### 第四步：打包
```bash
xcodebuild archive \
    -workspace MyApp.xcworkspace \
    -scheme "MyApp-Dev" \
    -configuration Debug \
    -destination "generic/platform=iOS" \
    -archivePath "./build/MyApp-Dev.xcarchive" \
    -allowProvisioningUpdates
```

#### 第五步：导出IPA（Development）
ExportOptions-development.plist：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>
    <string>development</string>
    <key>teamID</key>
    <string>YOUR_TEAM_ID</string>
    <key>signingStyle</key>
    <string>automatic</string>
    <key>compileBitcode</key>
    <false/>
</dict>
</plist>
```

## 2. Ad Hoc方式（适合更大范围测试）

### 特点：
- **需要设备UUID**
- 需要Distribution证书
- 最多支持100台设备
- 适合Beta测试

### ExportOptions-adhoc.plist：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>
    <string>ad-hoc</string>
    <key>teamID</key>
    <string>YOUR_TEAM_ID</string>
    <key>signingStyle</key>
    <string>automatic</string>
    <key>compileBitcode</key>
    <false/>
</dict>
</plist>
```

## 3. 安装IPA到设备的方法

### 方法一：通过Xcode安装
```bash
# 连接设备到Mac，然后：
xcrun devicectl device install app --device [设备ID] ./build/MyApp.ipa
```

### 方法二：通过iTunes/Finder安装
1. 连接设备到Mac
2. 打开Finder，选择设备
3. 将IPA文件拖拽到应用列表中

### 方法三：通过第三方工具
```bash
# 使用ios-deploy
npm install -g ios-deploy
ios-deploy --bundle ./build/MyApp.ipa

# 使用ideviceinstaller
brew install ideviceinstaller
ideviceinstaller -i ./build/MyApp.ipa
```

### 方法四：通过网页分发
创建一个简单的网页分发：

#### manifest.plist：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>items</key>
    <array>
        <dict>
            <key>assets</key>
            <array>
                <dict>
                    <key>kind</key>
                    <string>software-package</string>
                    <key>url</key>
                    <string>https://your-server.com/MyApp.ipa</string>
                </dict>
            </array>
            <key>metadata</key>
            <dict>
                <key>bundle-identifier</key>
                <string>com.yourcompany.myapp</string>
                <key>bundle-version</key>
                <string>1.0</string>
                <key>kind</key>
                <string>software</string>
                <key>title</key>
                <string>MyApp</string>
            </dict>
        </dict>
    </array>
</dict>
</plist>
```

#### 安装页面：
```html
<!DOCTYPE html>
<html>
<head>
    <title>MyApp 安装</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
</head>
<body>
    <h1>MyApp 测试版本</h1>
    <a href="itms-services://?action=download-manifest&url=https://your-server.com/manifest.plist">
        点击安装 MyApp
    </a>
</body>
</html>
```

## 4. 不需要UUID的方式

### TestFlight（推荐用于Beta测试）
- **不需要设备UUID**
- 通过邮箱邀请测试者
- 最多10,000名外部测试者
- 需要App Store Connect账号

```bash
# 打包上传到TestFlight
xcodebuild archive \
    -workspace MyApp.xcworkspace \
    -scheme "MyApp-TestFlight" \
    -configuration Release \
    -destination "generic/platform=iOS" \
    -archivePath "./build/MyApp-TestFlight.xcarchive"

# 导出并上传
xcodebuild -exportArchive \
    -archivePath "./build/MyApp-TestFlight.xcarchive" \
    -exportPath "./build/testflight/" \
    -exportOptionsPlist ExportOptions-appstore.plist
```

## 5. 完整的开发测试脚本

```bash
#!/bin/bash

# 开发测试打包脚本
WORKSPACE="MyApp.xcworkspace"
SCHEME="MyApp-Dev"
BUILD_DIR="./build"
DATE=$(date +%Y%m%d-%H%M%S)

echo "🚀 开始打包开发测试版本..."

# 清理并打包
xcodebuild clean -workspace $WORKSPACE -scheme $SCHEME
xcodebuild archive \
    -workspace $WORKSPACE \
    -scheme $SCHEME \
    -configuration Debug \
    -destination "generic/platform=iOS" \
    -archivePath "$BUILD_DIR/$SCHEME-$DATE.xcarchive" \
    -allowProvisioningUpdates

# 导出IPA
xcodebuild -exportArchive \
    -archivePath "$BUILD_DIR/$SCHEME-$DATE.xcarchive" \
    -exportPath "$BUILD_DIR/dev-ipa/" \
    -exportOptionsPlist ExportOptions-development.plist

echo "✅ 打包完成！"
echo "📱 IPA位置: $BUILD_DIR/dev-ipa/"

# 可选：自动安装到连接的设备
read -p "是否安装到连接的设备？(y/n): " install_choice
if [ "$install_choice" = "y" ]; then
    xcrun devicectl device install app --device $(xcrun devicectl list devices | grep -o '[A-F0-9-]\{36\}' | head -1) "$BUILD_DIR/dev-ipa/$SCHEME.ipa"
fi
```

## 总结

- **开发阶段**：使用Development方式，需要UUID，适合团队内部
- **测试阶段**：使用Ad Hoc或TestFlight，TestFlight不需要UUID
- **设备管理**：通过开发者中心管理设备UUID
- **安装方式**：Xcode、命令行工具、网页分发等多种选择

推荐在开发初期使用Development方式，后期Beta测试使用TestFlight。