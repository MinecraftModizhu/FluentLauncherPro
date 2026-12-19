# FluentLauncherPro

Minecraft 启动器，基于 [Xcube-Studio/Fluent-Launcher](https://github.com/Xcube-Studio/Fluent-Launcher) v2.3.9.0 二次开发。

- **版本**：2.6.0.0
- **维护者 / 署名**：MinecraftMuodizhu
- **技术栈**：WinUI 3 / Windows App SDK / C#；主程序框架依赖 .NET 9，安装界面 SetupUi 自包含，构建工具链使用 .NET 10 SDK
- **许可证**：MIT（上游版权 Xcube Studio 2022-2025，详见 `LICENSE`）

本压缩包是**可直接提交的干净源码树**：已剔除 `bin/`、`obj/`、`.git/`、发布产物、SDK 与安装包 payload 等约 893 MB 构建中间文件，保留全部 817 个源码、资源、本地化与项目文件。

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `FluentLauncher/` | 启动器主解决方案 `Natsurainko.FluentLauncher.sln` |
| `FluentLauncher/Natsurainko.FluentLauncher/` | 主程序：Views / ViewModels / Services / Assets / Xaml |
| `FluentLauncher/Natsurainko.FluentCore/` | 游戏核心库（原上游子模块，现内嵌） |
| `FluentLauncher/FluentLauncher.Infra.*` | 基础设施库：Settings / UI / Localization / ExtensionHost / WinUI / SourceGenerators |
| `FluentLauncher/README/`, `docs/` | 上游文档 |
| `installer/` | 自研安装器 `FluentLauncherSetup` 与 `FluentLauncherSetupUi` 源码 |
| `.gitignore` | 仓库根忽略规则（含随包二进制的例外声明） |

## 与上游源码树的差异（上传前请知悉）

1. **子模块已内嵌**：原仓库通过 `.gitmodules` 引用 5 个 `Xcube-Studio` 子模块。本包将这些目录的源码作为普通目录纳入，因此 `.gitmodules` 与子模块 `.git` 指针文件已移除。好处是 `git clone` 后无需 `--recurse-submodules` 且完整包含本地修改；代价是不能再用 `git submodule update` 跟随上游。若需恢复子模块机制，请自行 `git submodule add` 并重新生成 `.gitmodules`。
2. **未包含 `.github/workflows/`**：上游 CI 配置依赖其私有构建环境，保留会在推送后触发失败的工作流。需要 CI 时按自身环境重写。
3. **`FluentLauncher/.gitignore` 中 `*.resw` 忽略规则已注释**：7 个语言的本地化资源随包提供，保证克隆后可直接编译。改 XAML 文案时仍需同步修改 CSV 并运行 localizer（需 .NET 8 运行时），脚本见 `FluentLauncher/update-localization.ps1`。
4. **新增/修改模块**：`Services/Assistant`（OpenAI 兼容 API，密钥由用户自行填写，源码无硬编码凭据）、`Services/Nightly`（个性化体系：附魔背景、幻彩 RGB、粒子拖尾、命令面板、性能 HUD、实验工坊）、`Services/Launch/TerracottaOnlinePlayService.cs`、`Terracotta/`（陶瓦联机运行时）、`Views/Settings/NightlyLabPage` 等 25 个新增项与 69 个修改项均已包含。

## 构建前提

- Windows 10 22621 或更高版本，Visual Studio 2022 的「.NET 桌面开发」与「Windows 应用 SDK」工作负载
- .NET 10 SDK（命令行发布）、.NET 8 运行时（仅 localizer 需要）
- Windows App SDK 自包含模式；unpackaged 发布形态（`WindowsPackageType=None`）

主程序发布：

```bash
dotnet publish FluentLauncher/Natsurainko.FluentLauncher/Natsurainko.FluentLauncher.csproj \
  -c Release -r win-x64 -p:Platform=x64 -p:WindowsPackageType=None \
  -p:WindowsAppSDKSelfContained=true -p:ErrorOnDuplicatePublishOutputFiles=false \
  --self-contained false
```

安装界面发布（必须自包含，需在 .NET 9 运行时安装前运行）：

```bash
dotnet publish installer/FluentLauncherSetupUi/FluentLauncherSetupUi.csproj \
  -c Release -r win-x64 -p:Platform=x64 -p:WindowsPackageType=None \
  -p:WindowsAppSDKSelfContained=true -p:ErrorOnDuplicatePublishOutputFiles=false \
  --self-contained true
```

安装包生成属于发布流程：需先把 `app/`、`dotnet-runtime/`、`setupui/` 三个目录打成 `installer/payload.zip`，再发布 `installer/FluentLauncherSetup.csproj`。`payload.zip` 为构建产物，故不在源码包内。

版本号规则：`X.Y.Z.W`，功能更新 `Z+1`，修复更新 `W+1`，`X.Y.9.9` 后进位到 `X.(Y+1).0.0`。每次升版需同步 `Natsurainko.FluentLauncher.csproj`、三个 `Package-*.appxmanifest`、`installer/FluentLauncherSetup.csproj`、`installer/Program.cs`、`FluentLauncherSetupUi.csproj` 与 `MainWindow.xaml` 共 8 个文件。
