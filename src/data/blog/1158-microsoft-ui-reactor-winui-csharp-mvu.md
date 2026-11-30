---
pubDatetime: 2026-11-30T08:35:00+08:00
title: "用纯 C# 写 WinUI：Reactor 适合谁"
description: "微软发布实验性框架 Microsoft.UI.Reactor，用 MVU 模式和纯 C# 描述 WinUI 界面，可与 XAML 共存。本文介绍它的写法、运行方式、分析器，以及仍在变化的实验边界。"
tags: [".NET", "WinUI", "C#"]
slug: "microsoft-ui-reactor-winui-csharp-mvu"
ogImage: "../../assets/1158/01-cover.jpg"
source: "https://joho-todai.com/en/windows-native-ui-csharp-microsoft-ui-reactor/"
---

Microsoft.UI.Reactor 让你只用 C# 写 WinUI 3 桌面应用：界面是一个返回控件描述的函数，没有 XAML、代码隐藏和 ViewModel。它渲染的仍然是真正的 WinUI 控件，不是新的 UI 平台，也不取代 XAML。

这个框架目前处于实验阶段，微软明确表示没有支持政策，也不保证 API 稳定。熟悉 React、SwiftUI 或 Jetpack Compose 的开发者，可以用它很快试出 WinUI 的另一种写法；已有 XAML + MVVM 项目没有迁移压力，可以挑一个独立界面做小范围试验。下面按微软官方博客和文档，整理它怎么写、怎么跑，以及试用前要清楚的边界。日本媒体 Joho no Todai 的报道提供了第二视角，其中的评论部分在文中单独标出。

## 一个 .cs 文件就是一个应用

Reactor 的最小应用是单个文件。下面是微软文档中的计数器，包引用和构建设置都写在文件头部：

```csharp
#:package Microsoft.UI.Reactor@0.1.0-preview.18
#:package Microsoft.Windows.SDK.BuildTools.WinApp@0.7.0
#:property OutputType=WinExe
#:property TargetFramework=net10.0-windows10.0.22621.0
#:property UseWinUI=true

using Microsoft.UI.Reactor;
using Microsoft.UI.Reactor.Core;
using static Microsoft.UI.Reactor.Factories;

ReactorApp.Run<MyApp>("Hello Reactor");

class MyApp : Component
{
    public override Element Render()
    {
        var (count, setCount) = UseState(0);

        return VStack(
            Heading($"Count: {count}"),
            HStack(8,
                Button("-", () => setCount(count - 1)),
                Button("+", () => setCount(count + 1))
            )
        );
    }
}
```

文件头部的 `#:` 行是 .NET 10 的单文件应用语法。各项作用如下：

- `Microsoft.Windows.SDK.BuildTools.WinApp` 让 `dotnet run` 能为应用打包。缺少它时，直接运行会在启动时抛出 `REGDB_E_CLASSNOTREG`，错误信息不会提示缺了这个包。
- `OutputType=WinExe` 链接为 Windows 图形界面程序。缺少时构建仍能成功，但运行时会多出一个控制台窗口。
- `TargetFramework=net10.0-windows10.0.22621.0`：Reactor 发布的目标框架就是这个。使用更低的 Windows 版本，会出现 `CS0234`，看起来像包没有装上。
- `UseWinUI=true` 引入 WinUI 3 的构建目标。

前置条件有三项：.NET 10 SDK、Windows App SDK（由 Reactor 包间接引入），以及 winapp CLI 0.7.0 或更高版本（只用 `dotnet` 命令时可以不装）。保存为 `counter.cs` 后，选一种方式运行：

```powershell
winget install Microsoft.WinAppCli
winapp run counter.cs
```

```powershell
dotnet run counter.cs
```

预期结果是弹出一个原生 WinUI 窗口，显示 `Count: 0`，点击 `+` 和 `-` 数字随之变化。应用以带包标识的方式运行，需要在 Windows 设置里打开开发者模式。不想要包标识，可在文件头部加一行 `#:property WindowsPackageType=None`，作为普通 exe 运行，此时 `Package.Current` 和 `ms-appx:` URI 不可用。

## 对照 XAML：同一个计数器少了什么

微软在官方博客里把同一个计数器用 XAML + MVVM Toolkit 写了一遍：窗口标记、代码隐藏、ViewModel、`App.xaml`、`App.xaml.cs` 加一个 `.csproj`，至少五个文件和一个项目。其中 ViewModel 的存在理由是被观察，`{x:Bind ViewModel.CountText}` 里的属性名是需要编译器去理解的字符串。想知道 `Count` 为 5 时界面长什么样，得读三个文件，在脑子里运行一遍绑定引擎。

Reactor 里这个问题只需要读 `Render()`。两种模式的差别可以这样对照：

| 对比项   | XAML + MVVM          | Reactor                                           |
| -------- | -------------------- | ------------------------------------------------- |
| 界面描述 | XAML                 | C#                                                |
| 设计模式 | MVVM                 | MVU（Model-View-Update）                          |
| 状态管理 | ViewModel 加数据绑定 | Hooks（`UseState`、`UseEffect`、`UseReducer` 等） |
| 最小工程 | 多个文件             | 可以只有一个文件                                  |
| 代码分析 | XAML 专用基础设施    | 接入 Roslyn                                       |

微软的说法是，这两种模式没有谁比谁新，各有取舍，WinUI 现在可以运行两种。

## 状态改变后界面怎么更新

MVU 由 Elm 推广，React、SwiftUI 和 Jetpack Compose 都是它的变体。在 Reactor 中，`Render()` 返回一份不可变的界面描述。状态通过 `UseState` 这类 Hook 保存，调用 setter 就会重新执行 `Render()`，框架把新描述和上一份比较，只修改底层真实 WinUI 控件中变化的部分。原文把这个思路类比为在 WinUI 上实现虚拟 DOM 对比。

带输入框的例子更能看出“状态进，界面出”：

```csharp
class GettingStartedApp : Component
{
    public override Element Render()
    {
        var (name, setName) = UseState("World");

        return VStack(16,
            TextBlock($"Hello, {name}!").FontSize(24).Bold(),
            TextBox(name, setName, placeholderText: "Enter your name")
                .AutomationName("Name")
                .Width(250)
        ).Padding(24);
    }
}
```

在文本框里输入，问候语立刻更新，没有事件接线，也没有属性变更通知。派生值直接写成普通 C# 表达式，因为每次状态变化都会重新执行 `Render()`。

列表场景要给每一项 `WithKey` 一个稳定标识，框架才能在增删和排序时避免重建整个列表。官方文档的待办示例就这样写：`items.Select(...)` 生成元素，`.WithKey(item.Id)` 标识每一行。

## 60 多个分析器把界面错误提前到编译期

界面既然是普通 C#，整套 Roslyn 工具链就能直接检查它。仓库里有 60 多个 Reactor 专用分析器，覆盖 Hooks、无障碍、主题、命令和性能。微软列出的典型问题包括：列表项缺少 key、在 `if` 里调用 Hook、写死了在深色模式下失效的颜色，以及只有图标的按钮会被屏幕阅读器读成“button”。这些错误在标记里很难看到，在这里敲完代码几秒内就会提示。

## 与 XAML 在同一进程共存

微软在官方博客里直接回答了 Reactor 是否会取代 XAML：WinUI 是基础，XAML 仍是一等公民，不会弃用，仍在持续投入。两者可以在同一进程和同一视觉树中并存，互相嵌入：

- 在 XAML 页面里放一个 `ReactorHostControl`，用 `ComponentType` 指定根组件，就能嵌入 Reactor 界面。
- 第三方或自己写的 WinUI 控件可以包装成 Reactor 元素，像内置控件一样使用。
- Reactor 里验证过的功能，比如无障碍检查、主题、命令和弹性布局，有机会进入 WinUI 本体，届时 XAML 应用也能用到。

限制也要知道：Reactor 期望拥有整个窗口。官方文档的“常见错误”一节明确写到，在 WinUI `Page` 的标记里直接写 Reactor 元素行不通，因为没有对应的 XAML 加载器，必须通过 `ReactorHostControl` 嵌入。

Joho no Todai 的作者对微软的承诺保持谨慎，这部分是原文的评论，不是微软的说法。他提到 Silverlight 已于 2021 年结束支持，微软自己的文档也把 UWP 描述为不再积极开发，并认为开发者对“又一次重复”心存戒备是有经验支撑的合理反应。

## 创建完整项目

单文件适合试验和复现问题。要做正式项目，用模板创建：

```powershell
winapp new -t reactor -n MyApp
cd MyApp
dotnet run
```

`winapp new` 会按需安装模板包 `Microsoft.WindowsAppSDK.WinUI.CSharp.Templates`。官方文档列出的模板有 `reactor`（空白）、`reactor-mvu`（接好状态、动作和 reducer）、`reactor-navview`、`reactor-tabview` 和 `reactor-singlefile`。`winapp new --list` 可以查看全部。

只用 `dotnet` 命令时，要自己安装模板包。文档提示该包目前只有预览版，`dotnet new install` 默认只解析稳定版，必须显式指定版本号：

```powershell
dotnet new install Microsoft.WindowsAppSDK.WinUI.CSharp.Templates::<version>
dotnet new reactor -n MyApp
```

脚手架应用默认是单项目 MSIX 打包，`dotnet run` 需要开发者模式。想得到普通的未打包 exe，给 `dotnet new` 加 `--packaging Unpackaged`。运行成功的标志同样是弹出一个 Reactor 窗口，不再出现控制台宿主。

## 实验阶段的边界

选型前先看这几点：

- 微软称实验标签会在接下来几个月保持。DSL 语法可能变化，控件可能增删，分层也可能调整，并且正在和 C# 语言团队合作，所以创作语法本身还可能改。原文把这段时间估计为三到六个月，这个时间范围出自原文作者。
- 包版本在持续前进：微软博客里的示例用 `0.1.0-preview.16`，文档页现在写的是 `0.1.0-preview.18`。复制示例前先核对 NuGet 上的最新版本。
- 微软称 OpenClaw 的 Windows 配套应用已在生产中用 Reactor 实现聊天功能，默认开启，这个应用也是开源的，可以直接读代码。
- 原文指出，目前没有公开的性能对比能证明 Reactor 比 WebView2 或 Electron 更省内存。Reactor 使用原生控件，但增加了状态管理和差异更新这一层，内存和启动时间取决于应用规模与结构，需要用目标应用自己测量。
- 同一思路也在 Rust 一侧试验：windows-rs 项目里的 `windows-reactor` 已发布到 crates.io。它与 C# 版本是各自独立的库。

仓库使用 MIT 许可，包含框架代码、设计规格、示例应用、测试、CLI、分析器和 VS Code 扩展。示例里有注册表编辑器、聊天客户端、带 Visual Studio 风格停靠面板的 IDE 和扫雷，覆盖的场景不止计数器。

## 试用前的取舍

建议的试法是先在测试仓库跑通 `counter.cs`，再挑一个状态简单、与现有 XAML 项目隔离的界面，用 `ReactorHostControl` 嵌入对照。判断标准看微软自己想收集的几个问题：几百行的界面读起来还清楚吗，哪个控件或布局让你转回 XAML，嵌入已有应用是否足够顺滑。正式项目则等语法稳定、版本号离开预览阶段之后再评估迁移。

## 参考

- [Building Native Windows UI Entirely in C#: Microsoft.UI.Reactor Offers a New Approach Alongside XAML](https://joho-todai.com/en/windows-native-ui-csharp-microsoft-ui-reactor/)
- [Microsoft.UI.Reactor: a C#-first way to build WinUI apps（Windows 开发者博客）](https://devblogs.microsoft.com/ifdef-windows/microsoft-ui-reactor-a-c-first-way-to-build-winui-apps/)
- [Getting Started with Reactor（官方文档）](https://microsoft.github.io/microsoft-ui-reactor/latest/getting-started/)
- [microsoft/microsoft-ui-reactor（GitHub）](https://github.com/microsoft/microsoft-ui-reactor)
