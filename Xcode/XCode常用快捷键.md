XCode常用快捷键:

- `command + option + 左方向键`：折叠当前代码块
- `command + option + shift + 左方向键`：折叠所有代码块
- `command + option + shift + 右方向键`：展开所有代码块
- `command + d`: 复制所选内容
- `comand + option + [ || ]`：上下移动所选代码
- `ctrl + shift + i`：格式化文件
- `ctrl + m`: 对选中的代码块进行格式化
- `command + B`： 编译但是不运行
- `command + R`：运行
- `comand + shift + O`：进行文件搜索，类似vscode中的 `command + p`



## SwiftUI中唤出Color Picker

比如需要添加颜色的地方输入：`Color(#colorLiteral())` 这样就可以唤出颜色选择器了

```swift
TextField("Please input something here")
  .background(Color(#colorLiteral()))
```

