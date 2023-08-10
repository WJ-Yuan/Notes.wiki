## 开始

1. 全局安装 yo, generator-code

```sh
npm install -g yo generate-code
```

2. 运行命令，生成项目模板，安装依赖包

```sh
yo code
```

3. 本地开发测试代码

使用 vscode 打开项目代码，先按 `F5`，在新打开的窗口内按 `ctrl + shift + p` 输入运行命令测试

## 重要概念

插件开发最重要的两个文件是 `package.json` 和 `extension.ts`

以下三个部分是插件开发的核心：

- Activation Event: 何时激活插件的事件
- Contribution Points: 在 package.json 扩展清单中为扩展 VS Code 所做的静态声明。
- VS Code API: 可以在扩展代码中调用的一组 JavaScript API。

### Extension Manifest

每个 VS Code 扩展都必须有一个 package.json 作为其扩展清单。

- `name` 和 `publisher`: vscode 采用 `<publisher>.<name>` 作为扩展的独立 id
- `main`: 入口 Js 文件
- `activationEvents` 和 `contributes`: Activation Events 和 Contribution Points
- `engines.vscode`: 扩展所依赖的 VS Code API 的最低版本

> 兼容 1.74 版本及之前的插件必须在 `activationEvents` 显示声明 `onCommand:helloworld.helloWorld`

### Extension Entry File

`extension.ts` 里有两个函数，`activate` 和 `deactivate`。

- `activate` 在您注册的 `Activation Event` 发生时执行
- `deactivate` 让您有机会在扩展程序停用之前进行清理（大多数程序不需要）

## 插件能力

vscode 提供了多种扩展方式来扩展其功能。但是也有一些限制来确保其性能。

### Common Capabilities

公共能力是在任何扩展中都能用到的核心功能。包括：

- 注册 commands， commands, configurations, 键绑定和右键菜单项
- 存储工作区或全局数据
- 显示通知消息
- 使用快速选择来收集用户输入
- 打开系统文件选择器让用户选择文件或文件夹
- 使用 Progress API 指示长时间运行的操作

#### Command

命令是 VS Code 工作方式的核心。
您可以打开命令面板来执行命令，将自定义键绑定绑定到命令，以及右键单击以调用上下文菜单中的命令。
扩展可以：

- 使用 `vscode.commands` API 注册并执行命令
- 使用 `contributes.commands` 声明命令使其在命令面板可用

#### Configuration

扩展可以在 `contributes.configuration` 里提供特定于扩展的设置并使用 `workspace.getConfiguration` API 读取他们

#### Keybinding

扩展可以增加自定义的键绑定。声明在 `contributes.keybindings` 里

#### Context Menu

扩展可以注册自定义上下文菜单项，右键单击时这些菜单项将显示在 VS Code UI 的不同部分。
通过 `contributes.menus` 设置。

#### Data Storage

有四种存储数据的选项：

- `ExtensionContext.workspaceState`: 这个 API 使您可以在其中写入键/值对的工作区存储。 VS Code 管理存储，并在再次打开同一工作区时恢复它。
- `ExtensionContext.globalState`: 您可以在其中写入键/值对的全局存储。 VS Code 管理存储并将在每次扩展激活时恢复它。您可以通过使用 `globalState` 上的 `setKeysForSync` 方法设置同步键来选择性地同步全局存储中的键/值对。
- `ExtensionContext.storageUri`: 指向您的扩展具有读/写访问权限的本地目录的工作区特定存储 URI。如果您需要存储只能从当前工作区访问的大文件，这是一个不错的选择。
- `ExtensionContext.globalStorageUri`: 指向您的扩展具有读/写访问权限的本地目录的全局存储 URI。如果您需要存储可从所有工作区访问的大文件，这是一个不错的选择。

扩展上下文可用于 `extension.ts` 文件中的 `activate` 函数。

##### setKeysForSync

如果您的扩展需要在不同计算机上保留某些用户状态，请使用 `vscode.ExtensionContext.globalState.setKeysForSync` 向设置同步提供状态。

```ts
// on activate
const versionKey = 'shown.version';
context.globalState.setKeysForSync([versionKey]);

// later on show page
const currentVersion = context.extension.packageJSON.version;
const lastVersionShown = context.globalState.get(versionKey);
if (isHigher(currentVersion, lastVersionShown)) {
  context.globalState.update(versionKey, currentVersion);
}
```

#### Display Notifications

几乎所有扩展都需要在某个时刻向用户呈现信息。
VS Code 提供了三个 API 用于显示不同严重程度的通知消息：

- `window.showInformationMessage`
- `window.showWarningMessage`
- `window.showErrorMessage`

#### Quick Pick

使用 `vscode.QuickPick` API，您可以轻松收集用户输入或让用户从多个选项中进行选择。

#### File Picker

扩展可以使用 `window.showOpenDialog` API 打开系统文件选择器并选择文件或文件夹

#### Output Channel

输出面板显示了 `OutputChannel` 的集合，这对于日志记录非常有用。您可以通过 `window.createOutputChannel` API 轻松利用它

#### Progress API

您可以使用 `vscode.Progress` API 向用户报告进度更新。
可以使用 `ProgressLocation` 选项在不同位置显示进度：

- 在通知区域
- 在源代码管理视图中
- VS Code 窗口中的普通进度

### Theming

主题控制 VS Code 的外观，包括编辑器中源代码的颜色和 VS Code UI 的颜色。

- 改变代码的颜色
- 改变 vscode 的颜色
- 将现有 TextMate 主题移植到 VS Code
- 新增自定义的文件图标

vscode 中有三种类型的主题：

- 色彩主题
- 文件图标主题
- 产品图标主题

#### Color Theme

![color theme](https://code.visualstudio.com/assets/api/extension-capabilities/theming/color-theme.png)

如图所示，颜色主题定义了 UI 组件的颜色以及编辑器中突出显示的颜色:

- `color` 映射控制控制 UI 组件颜色
- `tokenColors` 定义在编辑器中突出显示的颜色和样式。
- `semanticTokenColors` 映射和 `SemanticHighlighting` 设置允许增强编辑器中的高亮显示。

#### File Icon Theme

![file icon](https://code.visualstudio.com/assets/api/extension-capabilities/theming/file-icon-theme.png)

#### Product Icon Theme

产品图标主题可以重新定义工作台中使用的所有内置图标。例如，过滤器操作按钮中的图标和视图图标、状态栏中的图标、断点以及树和编辑器中的折叠图标。

### Declarative Language Features

声明性语言功能为编程语言添加了基本的文本编辑支持，例如括号匹配、自动缩进和语法突出显示。
这是以声明方式完成的，无需编写任何代码。

- 将常见的 JavaScript 片段捆绑到扩展中
- 向 VS Code 介绍一种新的编程语言
- 添加或替换编程语言的语法
- 通过语法注入扩展现有语法
- 将现有 TextMate 语法移植到 VS Code

### Programmatic Language Features

编程语言功能添加了丰富的编程语言支持，例如悬停、转到定义、诊断错误、IntelliSense 和 CodeLens。
这些语言功能通过 `vscode.languages.*` API 暴露。
vscode 插件可以直接使用这些 API，也可以编写语言服务器并使用 VS Code 语言服务器库使其适应 VS Code。

- 添加显示 API 示例用法的悬停
- 使用诊断报告源代码中的拼写或 linter 错误
- 注册一个新的 HTML 代码格式化程序
- 提供丰富的、上下文感知的 IntelliSense
- 添加对语言的折叠、面包屑和大纲支持

### Workbench Extensions

工作台扩展扩展了 VS Code 工作台 UI。
向文件资源管理器添加新的右键单击操作，甚至使用 VS Code 的 TreeView API 构建自定义资源管理器。
如果您的扩展需要完全自定义的用户界面，请使用 Webview API 使用标准 HTML、CSS 和 JavaScript 构建您自己的文档预览或 UI。

- 将自定义上下文菜单操作添加到文件资源管理器
- 在侧边栏中创建一个新的交互式 TreeView
- 定义一个新的活动栏视图
- 在状态栏中显示新信息
- 使用 WebView API 呈现自定义内容
- 贡献源代码控制提供商

`Workbench` 是指包含以下 UI 组件的整个 Vscode UI：

- Title Bar
- Activity Bar
- Side Bar
- Panel
- Editor Group
- Status Bar

![workbench](https://code.visualstudio.com/assets/api/extension-capabilities/extending-workbench/workbench-contribution.png)

#### Views Container

通过 `contributes.viewsContainers` 配置，可以在内置的五个容器新增一个新的视图容器。

#### Tree View

通过 `contribute.views` 配置，可以新增一个新的 views 展示在任何视图容器中。

#### Webview

Webview 是使用 HTML/CSS/JavaScript 构建的高度可定制的视图。它们显示在编辑器组区域中的文本编辑器旁边。

#### Status Bar Item

扩展可以创建显示在状态栏中的自定义 StatusBarItem。状态栏项目可以

- 显示文本和图标
- 点击执行命令

### Debugging

您可以通过编写将 VS Code 的调试 UI 连接到特定调试器或运行时的调试器扩展来利用 VS Code 的调试功能。

- 通过提供调试适配器实现，将 VS Code 的调试 UI 连接到调试器或运行时
- 指定调试器扩展支持的语言
- 为调试器使用的调试配置属性提供丰富的 IntelliSense 和悬停信息
- 提供调试配置片段

另一方面，VS Code 还提供了一组调试扩展 API，您可以使用它们在任何 VS Code 调试器之上实现与调试相关的功能，以自动化用户的调试体验。

- 基于动态创建的调试配置启动调试会话
- 跟踪调试会话的生命周期
- 以编程方式创建和管理断点

### UX Guidelines

为了帮助您的扩展无缝地融入 VS Code 用户界面，请参阅 UX 指南，您将在其中了解创建扩展 UI 的最佳实践以及遵循首选 VS Code 工作流程的约定。

### Restrictions

vscode 对插件做了一些限制：

- 不可访问 DOM： 扩展无法访问 VS Code UI 的 DOM。您无法编写将自定义 CSS 应用到 VS Code 或将 HTML 元素添加到 VS Code UI 的扩展。
- 没有自定义样式表

## 测试和发布

### 测试插件

### 发布插件

#### vsce

vsce, 是 "Visual Studio Code Extensions" 的简称，是一个用于打包、发布和管理 vscode 插件的命令行工具

```sh
# 安装
npm install -g @vscode/vsce

# 使用
cd myExtension
$ vsce package
# myExtension.vsix generated
$ vsce publish
# <publisher id>.myExtension published to VS Code Marketplace
```

> vscode 不支持发布带 svg 图片的扩展