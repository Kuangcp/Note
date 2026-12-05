---
title: GoGui
date: 2026-11-05 16:46:13
tags: 
categories: 
---

💠

- 1. [Go GUI](#go-gui)
- 2. [概述](#概述)
    - 2.1. [分类](#分类)
    - 2.2. [框架对比](#框架对比)
    - 2.3. [选择指南](#选择指南)
- 3. [Fyne](#fyne)
    - 3.1. [安装与运行](#安装与运行)
- 4. [Gio (GioUi)](#gio-gioui)
    - 4.1. [特性](#特性)
- 5. [Walk](#walk)
    - 5.1. [特性](#特性)
- 6. [GoGTK (gtk3)](#gogtk-gtk3)
    - 6.1. [安装依赖](#安装依赖)
- 7. [MyGo](#mygo)
    - 7.1. [快速开始](#快速开始)
- 8. [NSGo](#nsgo)
    - 8.1. [快速开始](#快速开始)
- 9. [GOUI](#goui)
- 10. [go-gui](#go-gui)
- 11. [Viva](#viva)
    - 11.1. [快速开始](#快速开始)
- 12. [TUI (终端界面)](#tui-终端界面)
    - 12.1. [Bubbletea + Tview](#bubbletea--tview)
    - 12.2. [go-tui](#go-tui)
- 13. [Web-based GUI](#web-based-gui)
    - 13.1. [Wails](#wails)
        - 13.1.1. [快速开始](#快速开始)
    - 13.2. [go-flutter (Flutter+Go)](#go-flutter-fluttergo)

💠 2026-12-05 13:02:38
****************************************
# Go GUI

# 概述

Go 生态中的 GUI 开发方式，按渲染方式分为四类：

| 方式 | 特点 | 代表 |
|------|------|------|
| **原生控件** | 调用系统原生控件，外观与平台一致 | NSGo, Walk, gotk3 |
| **自绘引擎** | 自己绘制所有控件，跨平台一致性高 | Fyne, Gio, MyGo, GOUI, go-gui, Viva |
| **Web技术** | 用 HTML/CSS/JS 做 UI，Go 做后端 | Wails, MyGo 的 webview 窗口 |
| **终端界面** | 在终端里创建富文本界面 | Bubbletea, Tview, go-tui |

## 分类

2025-2026 年 Go GUI 有两个明显趋势：

- **去 cgo 化**：MyGo, GOUI, go-gui 都能 `CGO_ENABLED=0` 构建并交叉编译，避免分发时要求用户装编译器或 GTK 开发包。
- **原生视图回流**：NSGo 走"Go 写逻辑 + 各平台原生视图"的路线（移植 Rust 的 [NSH](https://nsh.dev/) 设计），与自绘派形成对照。

## 框架对比

> 版本与数据截至 2026-12，各项目迭代很快，以官网为准。

| 框架 | 渲染方式 | 目标平台 | cgo / 运行时依赖 | 版本 |
|------|----------|----------|------------------|------|
| [Fyne](https://fyne.io/) | 自绘（OpenGL） | 桌面 / 移动 / Web / BSD | 需 CGO 与 OpenGL | v2.8 |
| [Gio](https://gioui.org/) | 自绘（GPU） | 桌面 / 移动 / WebAssembly | Windows 纯 Go；Linux/macOS/iOS/Android 需 cgo | v0.10 |
| [Walk](https://github.com/lxn/walk) | Win32 原生控件 | Windows | 默认无 cgo，`walk_use_cgo` 构建标签可切 | — |
| [gotk3](https://github.com/gotk3/gotk3) | GTK3 原生控件 | Linux 为主 | CGO + GTK3 | — |
| [MyGo](https://github.com/egoist/mygo) | 自绘 GPU + 系统 WebView | 桌面 / iOS / Android | 纯 Go | v0.11 |
| [NSGo](https://github.com/nsgo-dev/nsgo) | 各平台原生视图 | 桌面 / 移动 / TV / Watch / Web / 小程序 | 纯 Go，Linux 需 GTK 4.14+ | v0.5 |
| [GOUI](https://github.com/golang-gui/goui) | 原生绘图 API + 自绘控件 | Windows amd64 / macOS arm64 / Linux X11 amd64 | 纯 Go，运行时加载系统库 | v0.8 |
| [go-gui](https://github.com/go-gui-org/go-gui) | 自绘（Metal / OpenGL） | 桌面 / Web / iOS | 桌面纯 Go | v0.101 |
| [Viva](https://github.com/vivaui/viva) | 自绘（Metal / D3D11 / Vulkan） | 桌面 / WASM | macOS 需 cgo | v0.6 |
| [Wails](https://wails.io/) | 系统 WebView | 桌面 / 移动 | 纯 Go + WebView | v3.1 |
| [Bubbletea](https://github.com/charmbracelet/bubbletea) | 终端 | TUI | 纯 Go | — |

## 选择指南
> [go-gtk alternatives](https://go.libhunt.com/go-gtk-alternatives) `gui框架对比`

```
需要原生外观且覆盖手机？  → NSGo（各平台原生视图）
只做 Windows 原生？       → Walk
只做 Linux / GTK？        → gotk3
要小体积、无 cgo、多桌面？ → MyGo（推荐）, GOUI, go-gui
要 GPU 高性能自绘？        → Viva, go-gui, Gio
想要现代 UI / 移动端？     → Gio, NSGo, MyGo
想用 Web 技术栈？          → Wails, MyGo 的 webview 窗口
只需要终端工具？           → Bubbletea / tview / go-tui
追求简单快速上手？         → Fyne（纯 Go，无需 C 依赖）
```

- [awesome-go GUI section](https://github.com/avelino/awesome-go#gui)
- [Go GUI 框架评测文章](https://www.calhoun.com/gui-programming-with-go/)
- [The Complete Guide to Building Cross-Platform Desktop Apps with Go and Fyne](https://dev.to/jordan_d_burton/the-complete-guide-to-building-cross-platform-desktop-apps-with-go-and-fyne-2394)
- [Ebitengine 游戏引擎](https://ebiten.org/) — 偏游戏渲染，也可做高刷新率自定义界面

---

# Fyne

> [Official](https://fyne.io/) | [GitHub](https://github.com/fyne-io/fyne)

最流行的跨平台 Go GUI 框架，纯 Go 实现，自绘引擎，API 简洁。

## 安装与运行

```sh
# 安装 fyne 命令行工具
go install fyne.io/fyne/v2/cmd/fyne@latest

# 导入依赖
go get fyne.io/fyne/v2
```

> **注意**：构建时需要 C 编译器（用于 CGO），因为底层调用 OpenGL/native 库。
> Linux 需要安装相关 dev 包（见下方依赖章节）。


> 跨平台打包

```sh
# macOS 打包
fyne package --os darwin

# Windows 打包
fyne package --os windows

# Linux 打包
fyne package --os linux

# 指定图标
fyne package --icon icon.png

# 生成安装包 (.app/.exe/.deb)
fyne bundle --overwrite --output bundled.go resources/
```

---

# Gio (GioUi)

> [Official](https://gioui.org/) | [GitHub](https://github.com/gioui/gio)

Google 出品的图形/UI 框架，高性能自绘引擎，支持桌面 + 移动端。

## 特性

- **自绘引擎** — 所有渲染走自己管线，不依赖系统 GUI toolkit
- **跨平台** — Windows, macOS, Linux, Android, iOS, WebGL
- **高性能** — GPU 加速，适合动画密集型应用
- **纯 Go** — 无 CGO 依赖（某些后端可能例外）
- **操作式编程模型** — 每帧重新执行 UI 布局代码，类似 Flutter 的 build


> Gio API 比较复杂，建议使用 [gio-example](https://github.com/gioui/gio-example) 作为起点。实际项目中可以搭配 [gio-x](https://github.com/gioui/gio-x) 的额外组件，或使用更上层的封装项目来降低门槛。

---

# Walk

> [GitHub](https://github.com/lxn/walk)

Windows 专属的原生 GUI 框架，基于 Win32 API。

## 特性

- **Windows 专用** — 仅支持 Windows (amd64/386)
- **原生控件** — 调用 Win32 原生控件，性能极好
- **声明式 UI** — 支持 declarative 语法，写法简洁
- **Signal/Slot** — 信号槽机制连接事件
- **MVC 模式** — 内置 Model-View-Controller 架构

---

# GoGTK (gtk3)

> [GitHub: gotk3/gotk3](https://github.com/gotk3/gotk3) | [mattn/go-gtk](https://github.com/mattn/go-gtk) (`deprecated`, 仍可用)

通过 CGO 绑定 GTK3，需要 C 语言环境的 GUI 框架。

## 安装依赖

```sh
# Ubuntu/Debian
sudo apt install libgtk-3-dev pkg-config

# Fedora
sudo dnf install gtk3-devel pkgconfig

# Arch
sudo pacman -S gtk3
```

> GTK 绑定社区维护较不活跃，新项目建议考虑 **Fyne**、**Gio**，或无需 cgo 的 **MyGo / GOUI**。

---

# MyGo

> [Official](https://mygo.egoist.dev/) | [GitHub](https://github.com/egoist/mygo) | MIT | v0.11

egoist 出品的桌面应用框架，"每个窗口二选一"：系统 WebView 页面，或 MyGo 自己在 GPU 上绘制的原生 UI（可混用）。

- **双界面模式** — 页面窗口走 WKWebView / WebKitGTK / WebView2；原生 UI 用 `ui` 包，直接绘制在 Metal（macOS）或 Direct3D 11（Windows）上
- **纯 Go 无 cgo** — 任意机器交叉编译全部桌面目标；Linux 原生 UI 只需 GTK 3
- **小体积** — counter 示例（NSGo 对比基准，macOS M4 Pro）：二进制约 10 MB，空闲 RSS 约 34 MB，冷启动约 0.8s
- **类型安全 IPC** — Go 服务绑定、channel 流式值、typed events，从 Go 代码生成 TypeScript 客户端
- **原生 UI 能力** — flexbox/grid 布局、输入法、虚拟列表、SVG 图标、动画、无障碍、Liquid Glass 插件
- **桌面 API** — 窗口/菜单/tray/对话框/通知/全局快捷键/deep link/文件关联/最近文档
- **手机端** — iOS 与 Android 同一套代码，模拟器/真机热重载与商店打包
- **可发布** — 签名、公证、安装包，以及 Sparkle 风格的签名增量自动更新

## 快速开始

```sh
# Web 前端项目
bunx mygo-cli init my-app
cd my-app && bun run dev

# 纯原生 UI 项目
go run github.com/egoist/mygo/cmd/mygo@latest init -template native my-app
cd my-app && go tool mygo dev
```

```go
// 原生 UI：view 是状态的函数，每帧重建
type counter struct{ n int }

func (s *counter) view(c *ui.Context) {
	ui.Column(c).Fill().Center().Gap(12).Children(func() {
		ui.Text(c, fmt.Sprint(s.n)).FontSize(40).Bold()
		if ui.PrimaryButton(c, "Increment").Clicked() {
			s.n++
		}
	})
}
```

> 与 NSGo 的关键差异：MyGo 每帧从 view 函数重建界面（类似 Flutter），NSGo 用 signal 只更新读取它的部分。要桌面端一致的像素级外观选 MyGo，要多端原生控件选 NSGo。

---

# NSGo

> [Official](https://nsgo.dev/) | [GitHub](https://github.com/nsgo-dev/nsgo) | Apache-2.0 | v0.5

跨平台原生 UI 引擎，用 Go 写逻辑，每个平台用自己的原生视图绘制。设计移植自 Rust 的 [NSH](https://nsh.dev/)，为不想写 Rust/TSX 的团队准备。

- **原生视图** — AppKit/UIKit/Android Views/Direct2D/GTK 4/DOM；文本、输入法、滚动、菜单、无障碍都是平台自己的，Liquid Glass 这类独有能力由其他平台模仿
- **细粒度更新** — 组件只执行一次，signal/memo 只更新读取它的部分，没有虚拟 DOM，也没有每帧 view 函数
- **布局与样式** — flexbox、grid、CSS 风格样式、Tailwind class、主题、动画（跟随平台帧时钟）
- **组件库** — `base` 提供无样式组件（按钮到百万行 DataTable、图表、流程图、代码编辑器、富文本、终端），`ui` 提供完整外观
- **平台覆盖** — macOS、iOS/App Clips、tvOS、watchOS、Android、Windows、Linux、Web；HarmonyOS 与各小程序实验性支持
- **工具链** — `nsgo init/dev/doctor/build/test`，单台 Mac + Xcode 交叉编译全部目标；热重载与 DevTools
- **测试** — `nsgotest` 按用户方式点按、输入、读取屏幕内容，可无头也可在各平台真实窗口运行
- **体积** — 官方基准：counter 应用桌面端约 8 MB，启动与内存优于自绘框架（数据由项目自测）

## 快速开始

```sh
brew install nsgo-dev/tap/nsgo        # 或 curl -fsSL https://nsgo.dev/install.sh | sh
nsgo init -module example.com/hello hello
cd hello && nsgo dev                  # -target web, ios_simulator, android ...
nsgo doctor                          # 本机可构建哪些目标
```

```go
func Root(cx *core.Scope) core.Node {
	count := core.NewSignal(cx, 0)
	return core.View{Style: core.Style{Padding: core.All(24), Gap: 12}, Children: []core.Node{
		core.Text{TestID: "presses", ContentFunc: func() string {
			return fmt.Sprintf("Pressed %d times", count.Get())
		}},
		ui.Button{Text: "Press me", OnPress: func() {
			count.Update(func(n int) int { return n + 1 })
		}},
	}}
}

func main() { nsgo.Run(Root) }
```

> **注意**：仍处于早期，API 不稳定；生态小；原生视图意味着各平台存在细微差异，需要分别验证。Linux 要求 GTK 4.14+，Android 上 Go 程序通过管道与 Java 运行时通信。

---

# GOUI

> [Official](https://golang-gui.github.io/) | [GitHub](https://github.com/golang-gui/goui) | MIT | v0.8

纯 Go 的声明式桌面 GUI 框架，`CGO_ENABLED=0` 即可构建，不需要 GCC。

- **无 cgo** — 原生 API 在运行时动态绑定；无需 C/C++ 工具链即可交叉编译
- **原生渲染** — Direct2D/DirectWrite（Windows）、Core Text（macOS）、Pango/Cairo（Linux），另有 OpenGL 与软件光栅后端
- **分层设计** — `ui` 声明式视图、`gui` 控件/布局/绘制/事件、`platform` 原生窗口与输入
- **局部更新** — `ui.Build` 自动追踪 `State.Get()` 依赖，只重建受影响的子树
- **控件** — 按钮、输入框（含 IME）、列表、树、表格、标签页、菜单、对话框、Toast、SVG 图标、动画
- **工程化** — 内置 8 种语言与明暗主题，AI 友好的语义快照 + `gui/dev` 调试适配器，CPU 帧/资源诊断
- **体积** — 官方历史测量：最小应用约 6 MB，Linux PSS 约 29 MB、RSS 约 59 MB

```sh
go get github.com/golang-gui/goui@latest
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o hello-goui .
```

> **注意**：`v0.x`，API 仍在演进；桌面为当前重点，Android/iOS 处于开发中；Linux 当前需要 X11（Wayland 会话走 XWayland）。

---

# go-gui

> [Official](https://go-gui.com) | [GitHub](https://github.com/go-gui-org/go-gui) | [Wiki](https://github.com/go-gui-org/go-gui/wiki) | MIT | v0.101

纯 Go 的 CGO-free GUI 框架，桌面端用原生 GPU 加速，浏览器端输出 WebGL/WASM。

- **自绘 + 原生 GPU** — macOS 用 Metal（cgo-free），Linux/Windows 用 OpenGL，Web 用 WebGL；无 GPU 时自动 CPU 光栅
- **混合立即模式** — 每帧从 view 函数重建视图，保留控件树处理布局与状态，无虚拟 DOM、无 diff
- **控件丰富** — 50+ 控件：表格（CSV/XLSX/PDF 导出）、树、虚拟列表、Markdown/RTF/SVG 渲染、DataGrid 行头与冻结列
- **图形能力** — 自定义 fragment shader（兼容 Shadertoy 的 `iTime/iResolution`）、`PixelSurface` 实时像素流、3D 变换与翻转面板
- **生态拆分** — `go-glyph` 文本排版、`go-charts` 图表、`go-edit` 代码编辑器、`go-term` 内嵌终端、`go-map`
- **开发体验** — 无头测试与渲染、布局检查、像素级回归测试、时间旅行调试

```sh
go get github.com/go-gui-org/go-gui
```

> 需要 Go 1.26+；macOS 仅支持 Apple Silicon。

---

# Viva

> [Official](https://vivaui.dev/) | [GitHub](https://github.com/vivaui/viva) | Apache-2.0 | v0.6

Go-first 的 GPU 原生桌面框架：直接使用平台窗口与 GPU API（Cocoa + Metal、Win32 + Direct3D 11、XCB + Vulkan），无 WebView、无内置浏览器引擎。需要 Web 内容时可选择性托管系统 WebView。

- **保留模式场景图** — 稳定的节点身份与细粒度矩形更新，事件驱动、空闲时零重绘
- **高性能输入与文本** — 原生 IME（macOS NSTextInputClient、Windows、Linux IBus/Fcitx）、CoreText 排版、GPU 合成文本纹理
- **原生集成** — 菜单栏、状态栏图标、托盘弹窗、Dock 徽标、通知、剪贴板、文件拖放、系统密钥存储、防休眠、单实例
- **无障碍** — 独立的语义树映射到 NSAccessibility、Windows UIA、Linux AT-SPI 与浏览器 ARIA
- **组件目录** — shadcn 组件目录的静态类型 Go 翻译（表单、浮层、菜单、日历、图表），无运行时样式解析
- **发布** — `viva build` / `viva package` / `viva feed`，含 Ed25519 签名的增量更新源
- **目标** — 桌面 + Web(WASM)；移动端明确不在范围内

## 快速开始

```sh
brew install vivaui/tap/viva
viva doctor          # 检查本机目标能力
viva init hello
cd hello && viva dev .   # 热重载，保存即刷新且保留状态
```

> **注意**：Windows/Linux 后端仍标注实验性；macOS 通过 cgo 访问 Cocoa/Metal，Linux 需要 X11 + Pango/Cairo，GPU 加速需 Vulkan 驱动（无驱动时走 CPU 光栅）。

---

# TUI (终端界面)

Go 在终端富文本界面领域非常强大，以下框架适合 CLI 工具的可视化。

## Bubbletea + Tview

[bubbletea](https://github.com/charmbracelet/bubbletea) — Elm 架构的 TUI 框架（Model/Update/View），配套 [bubbles](https://github.com/charmbracelet/bubbles) 组件与 [lipgloss](https://github.com/charmbracelet/lipgloss) 样式。
[tview](https://github.com/rivo/tview) — 基于 [tcell](https://github.com/gdamore/tcell) 的控件式 TUI（表格、表单、树、布局），API 更接近传统 GUI。

## go-tui

> [Official](https://go-tui.dev/) | [GitHub](https://github.com/grindlemire/go-tui) | MIT

声明式 TUI 框架：用 `.gsx` 模板（HTML 风格标签 + Tailwind 风格 class）描述界面，`tui generate` 编译成可读可调试的普通 Go 源码；运行时用纯 Go flexbox 布局 + 双缓冲字符网格做差分重绘。

- 泛型 `State[T]` 自动重渲染、批量更新；结构体组件带键盘/鼠标处理、watcher、refs、`{children...}` 插槽
- 模态框（焦点陷阱）、鼠标悬停、滚动容器、焦点循环
- 提供语言服务器、格式化工具与 VS Code 语法高亮；仅依赖 `golang.org/x/{sys,tools}`
- Pre-1.0，API 仍可能变化

```sh
go install github.com/grindlemire/go-tui/cmd/tui@latest

tui generate counter.gsx   # 生成 *_gsx.go
go run .
```

```go
templ (c *counter) Render() {
    <div class="flex-col items-center justify-center h-full gap-1">
        <span class="font-bold text-cyan">{fmt.Sprintf("Count: %d", c.count.Get())}</span>
        <span class="font-dim">+/- to change, q to quit</span>
    </div>
}
```

---

# Web-based GUI

使用 Web 技术构建界面，Go 负责业务逻辑。

## Wails

> [Official](https://wails.io/) | [GitHub](https://github.com/wailsapp/wails) | MIT | v3.1

将 Go 后端 + 前端框架结合，使用系统 WebView（WKWebView/WebView2/WebKitGTK），不打包浏览器。

### 快速开始

```sh
# 安装 wails3 CLI（v3 已发布正式版）
go install github.com/wailsapp/wails/v3/cmd/wails3@latest

# 可选：安装向导，检查依赖并配置签名/跨平台构建
wails3 setup

# 初始化项目（-t 模板：vanilla / vue / react / svelte / ios）
wails3 init -n myapp -t vue

# 开发（前端热重载）
cd myapp && wails3 dev

# 构建 / 打包
wails3 build
wails3 package
```

> 优点：前端开发者友好，可直接使用 Vue/React/Svelte；Go 方法通过自动生成的绑定暴露给前端（`wails3 generate bindings`）。v3 用 Task 作为构建系统，产物在 `bin/`。

## go-flutter (Flutter+Go)

> [GitHub](https://github.com/go-flutter-desktop/go-flutter) | BSD-3-Clause

用 Flutter 渲染界面、Go 处理逻辑：通过 [hover](https://github.com/go-flutter-desktop/hover) 把 Flutter 引擎嵌入 Go 应用（GLFW 窗口），支持手动热重载（终端按 `r`）。

```sh
go install github.com/go-flutter-desktop/hover@latest

# 在已有的 Flutter 工程目录内
hover init github.com/you/myapp   # 生成 go/ 目录与入口代码
hover run                         # 启动并附加热重载
hover build linux                 # 或 darwin / windows，产物在 go/build/outputs/
```

> 需要 C 编译器与 GLFW 依赖（Linux: `libgl1-mesa-dev xorg-dev`）；跨平台构建需要 Docker。项目定位 alpha，长期维护有限，新项目更建议 Wails 或纯 Go 方案。
