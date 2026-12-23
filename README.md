# <img src="assets/selectdo.png" width="36" alt=""> 一划 SelectDo

一划（SelectDo）是一款面向 Windows 和 macOS 的跨应用划词工具。在浏览器、Word 或编辑器中选中文字，即可快速完成复制、搜索、翻译、文本处理及 AI 操作。**在 PowerPoint（PPT） 中选中对象，还能直接进行对齐、分布、尺寸调整等排版操作。**

支持横向**工具栏**和**悬浮球**两种显示模式，并且都**支持二级菜单**。横向工具栏直接显示常用功能，悬浮球在单击或悬停后展开纵向工具栏。功能入口、排列顺序和外观均可调整。

下载：https://github.com/bitbrook/selectdo/releases

## 主要功能

| 横向工具栏 | 悬浮球 |
| --- | --- |
| <img src="assets/toolbar-demo.gif" width="420" alt="横向工具栏划词与文档排版演示"> | <img src="assets/orb-demo.gif" width="420" alt="悬浮球展开菜单与文档排版演示"> |

**自定义皮肤（可以图片作为背景）：**

![工具栏皮肤展示，包含渐变、纯色和自定义图片背景，以及文字与纯图标样式](assets/skins-showcase.png)

- **复制与文本处理**　支持追加复制、PDF 断行整理、繁简转换、列表去重与排序、格式转换和字数统计。
- **搜索与翻译**　将选中文字带入常用搜索网站，支持自定义网站、批量搜索及多个翻译源。
- **AI 功能**　连接自己的模型服务，通过提示词创建解释、总结、润色等操作。
- **文档排版**　保存字体、行距和缩进等排版配方，从工具栏应用到 Word 或 WPS 的文档选区。Windows 支持桌面版 Word 和 WPS 文字，macOS 支持桌面版 Word。
- **PowerPoint 工具**　在桌面版 Microsoft PowerPoint 中选择对象，就能进行对齐、分布、尺寸统一、旋转、图层调整和组合。支持 Windows 与 macOS，需在功能中心启用。
- **实用工具**　提供计算器、单位换算、数字统计、二维码和颜色转换。
- **个性化与扩展**　调整皮肤、字体和划词小伙伴，通过自定义脚本或插件添加功能。

等等百种功能供你探索。

### PowerPoint 对象排版

框选多个对象后，在对象旁的工具栏中统一尺寸、调整对齐与间距，也可以旋转或组合对象。在「设置 → 功能中心 → 应用联动 → PowerPoint 工具」中启用，macOS 首次使用时按系统提示允许控制 Microsoft PowerPoint。

<img src="assets/powerpoint-demo.gif" width="900" alt="PowerPoint 对象排版演示，依次统一尺寸、对齐、分布和旋转多个矩形">

### 快速定位文件与文件夹

选中文本中的文件或文件夹路径，从「文件路径」菜单选择「在文件管理器中显示」，即可打开对应位置。下面以定位 VS Code 用户配置文件夹为例。

<img src="assets/reveal-in-folder-demo.gif" width="900" alt="选中 VS Code 用户配置文件夹路径，通过文件路径菜单在 Finder 中打开对应位置">

**设置页面（功能中心）：**

![一划设置中的功能中心，支持启用工具和固定常用设置](assets/settings-feature-center.png)

## 下载与安装

前往 [GitHub Releases](https://github.com/bitbrook/selectdo/releases) 下载最新版本或查看版本记录。

### Windows

支持 Windows 10 / 11（x64），仅提供安装版。

1. 在发布页的 **Assets** 中下载以 `_Windows_x64_Setup.exe` 结尾的安装包。
2. 双击安装包，按向导完成安装。

当前 Windows 版本未签名，安装或首次运行时，系统可能显示「未知发布者」或 SmartScreen 提示。

### macOS

需要 macOS 13.0（Ventura）或更高版本。

#### 选择下载版本

打开屏幕左上角的苹果菜单，选择「关于本机」，查看芯片或处理器型号。在发布页的 **Assets** 中下载匹配的 `.dmg` 文件。

| Mac 芯片类型 | 文件名结尾 |
| --- | --- |
| Apple 芯片（M 系列） | `_macOS_ARM64.dmg` |
| Intel 处理器 | `_macOS_Intel.dmg` |

#### 安装步骤

1. 双击下载的 `.dmg` 文件。
2. 将 **SelectDo** 拖入「应用程序」文件夹。
3. 从「应用程序」中打开 **SelectDo**。

#### 首次打开时被 macOS 拦截

当前版本采用 ad-hoc 签名，尚未经过 Apple 公证。首次打开时，系统可能提示「无法验证开发者」。

> [!WARNING]
> 如果系统提示应用「已损坏」或「将损坏你的电脑」，请停止操作，重新核实安装包，不要执行下方命令。

**方法一：通过系统设置打开（推荐）**

1. 确认安装包来自一划的官方发布页，且未被篡改。
2. 尝试打开 SelectDo 后，前往「系统设置 → 隐私与安全性」。
3. 向下滚动，找到 SelectDo 的提示，点击「仍要打开」，按系统提示确认。详见 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。

**方法二：通过终端解除下载隔离**

如果方法一无效，且确认仍是下载隔离导致的拦截，请先核对下载的 DMG 文件的 SHA-256 与官方发布页 `SHA256SUMS` 中对应的值是否一致。确认一致且已将 SelectDo 拖入「应用程序」后，打开「终端」，复制并执行以下命令。

```sh
xattr -d com.apple.quarantine "/Applications/SelectDo.app"
```

这条命令仅移除 SelectDo 应用包本身的下载隔离标记。执行后，从「应用程序」中重新打开 SelectDo。

#### 开启辅助功能权限

一划需要辅助功能权限来读取其他应用中选中的文字和位置，以便在选区旁显示工具栏。

1. 点击屏幕顶部菜单栏中的一划图标，打开「设置」。
2. 进入「通用 → 辅助功能权限」，点击「开启权限」。
3. 前往「系统设置 → 隐私与安全性 → 辅助功能」，开启 **SelectDo** 的权限。
4. 返回一划，若仍显示未授权，点击「重新检查」。

## 数据与权限

内置文本转换、单位换算和二维码等功能在本机处理。在线翻译和 AI 功能会将待处理的文字发送到你配置的服务，使用前需配置相应的服务或模型。

AI API Key 默认保存在本机，可按服务商选择使用 Windows Credential Manager 或 macOS Keychain进行安全存储。

第三方插件按完全信任模式运行，可能访问网络、文件或执行本机程序，请只安装你信任的插件。

## 反馈

欢迎通过 GitHub Issues 提交问题或功能建议。软件还在优化当中。

反馈问题时，请附上一划版本、操作系统版本、相关应用及版本、复现步骤，以及预期和实际结果。截图或录屏有助于说明问题，请先遮住私人文字和密钥。

[提交反馈](https://github.com/bitbrook/selectdo/issues)
