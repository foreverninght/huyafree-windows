# 虎牙纯净版 Windows

Windows 10 / 11 x64 的独立桌面客户端。1.1.0 将桌面界面重做为 WPF + WPF-UI 4.3.0 的 Fluent UI，使用 .NET 8 与 LibVLCSharp.WPF 3.10.2 动态播放器；安装包自带 x64 运行环境。Windows 的发布仓库和更新源为 `foreverninght/huyafree-windows`，与 Android 分开维护。

桌面围绕浏览与播放组织：侧栏分类、收藏、最近观看，固定搜索和封面卡片；主要播放操作集中显示，画质、线路和窗口操作保持清晰层级。全屏使用独立覆盖在视频之上的控制浮层，鼠标和键盘进入统一命令入口。全屏、迷你和普通窗口之间恢复原有窗口状态；迷你模式与独立置顶沿用当前播放器。暂停断开旧连接，继续和“回到直播”重新解析当前公开直播，接回实时位置。浏览列表时保持现有播放，原生播放、停止和释放异步串行执行。

搜索采用公开分类与有限分页列表匹配，结果并非全站完整索引；精确房间号或公开房间链接可以直接打开。软件访问公开直播数据与内容，没有账号登录或付费内容功能。

## 界面与交互参考

- [AllLive 桌面布局及播放器](https://github.com/xiaoyaocz/AllLive)：导航与封面卡片分层、播放控制浮层、画质/线路分组及闲置隐藏规则；未直接复制其UWP页面代码，也未照搬其定时抢焦点行为。
- [LLPlayer](https://github.com/umlx5h/LLPlayer)：参考桌面播放器的主次操作和快捷键可发现性；未引入其代码或字幕依赖。
- [WPF UI 4.3.0](https://github.com/lepoco/wpfui/tree/4.3.0)：实际采用其Fluent窗口、标题栏、按钮、文本输入与主题，保持Windows缩放与键盘焦点反馈。
- [LibVLCSharp.WPF VideoView](https://github.com/videolan/libvlcsharp/tree/3.x/src/LibVLCSharp.WPF)：实际采用官方原生视频宿主和独立ForegroundWindow浮层，避免普通WPF控件被原生视频盖住；模式切换复用同一播放对象和宿主。

## 源码构建

需要 Windows、.NET 8 SDK 或兼容 SDK、NuGet 访问；生成安装包另需官方 Inno Setup 6.4+ / 7。源码不附带私钥、令牌或机器凭据。

```powershell
pwsh -File .\Build-Windows.ps1 -OutputRoot D:\build\HuyaPure-1.1.0 -Installer -InstallerCompiler "C:\Program Files (x86)\Inno Setup 7\ISCC.exe"
```

构建前项目版本须为 `1.1.0`，启用 WPF，依赖与锁文件须对应 WPF-UI `4.3.0`、LibVLCSharp.WPF / LibVLCSharp `3.10.2` 和 VideoLAN.LibVLC.Windows `3.0.24`。脚本使用 locked-mode restore 和 self-contained win-x64 publish，保留独立动态 DLL，不裁剪或合并组件。应用入口为 HuyaPure.exe，完整 LibVLC x64 DLL 和插件目录、WPF 运行环境及 licenses 须一并保留。

输出目录必须尚不存在；默认新目录为 `artifacts-1.1.0`，旧 `artifacts` 和 `release` 目录及其子目录保留。生成安装包时沿用原 AppId 和每用户安装路径，支持已有版本升级，无服务、自启动或管理员权限要求。安装器只等待用户正常关闭程序，不强制终止播放器。

构建生成 schema 2 的 BUILD-RECEIPT.json，记录版本、自包含平台、源文件集合及哈希、运行目录逐文件哈希，以及安装包名称、大小和哈希。输入包括完整应用源码、项目/依赖锁/XAML/图标等资源、构建与发布脚本、说明和许可；这些输入须在构建前定稿，构建后继续修改会使打包校验失败。源文件白名单采用目录边界而非扩展名筛选，排除 bin、obj、旧 artifacts/release 和版本控制缓存。

公开数据与流解析、异步串行原生播放、独立 Windows 更新分别由应用的 Services 代码维护。用户状态位于 `%LocalAppData%\HuyaPure\settings.json`，安装目录默认为 `%LocalAppData%\Programs\HuyaPure`；收藏、历史和设置与安装目录分离。关闭窗口异步等待原生播放停止并释放。

## 有限验证与打包契约

本次发布在停止后续测试后构建；最终候选的播放、键鼠和安装升级验收未执行，整套交互回归尚未完成。源码附带已有开发阶段诊断记录，其中有实际音视频解码、暂停后的实时续播及部分窗口和输入检查，也有中断或未通过的记录。这些记录不等同于最终候选整体验收通过。显示器相关记录来自单台 1920×1080 主显示器；其他房间、CDN、Windows 配置、混合 DPI 多屏和物理音频设备未作全面核对。

父构建流程生成 `validation/final-checks.json`，最小契约为：

```json
{
  "version": "1.1.0",
  "passed": true,
  "installerSha256": "对应候选安装包的64字符小写SHA-256"
}
```

仅在有限验证实际成功后填写 `passed: true`。打包脚本只要求该总报告与版本、安装包哈希一致，不要求旧 WinForms 特定检查项。报告所在目录的 `final-*.json` / `final-*.png` 可作为额外证据：默认仅附带本次 BUILD-RECEIPT 生成之后写入的文件，避免混入旧版本记录；也可在总报告加入可选 `evidenceFiles` 文件名数组显式指定，例如 `["final-home.png", "final-playback.json"]`。这些证据不构成硬编码的旧诊断模式门槛。

```powershell
pwsh -File .\publishing\Package-Windows.ps1 -CandidateDirectory D:\build\HuyaPure-1.1.0 -AssetDirectory D:\build\HuyaPure-1.1.0-assets
```

AssetDirectory 须为另一个尚不存在的新目录；可用 `-ValidationReport` 显式指定总报告。打包前完整核对构建版本、源文件集合/哈希、运行目录与安装包收据。生成安装包、便携 ZIP、对应完整 source.zip、windows-update.json、SHA256SUMS.txt 和发布说明；source.zip 包含构建收据与有限验证记录，不包含旧产物。保留本次 source-staging 快照。

## 发布

发布脚本只面向 `foreverninght/huyafree-windows`。先在本地核对版本、更新元数据、SHA-256、源码 ZIP 内的构建收据和总验证报告，以及便携 ZIP 逐文件清单；校验完成后才读取本机既有 Git credential helper 凭据，不打印或写出令牌。

```powershell
pwsh -File .\publishing\Publish-Windows.ps1 -AssetDirectory D:\build\HuyaPure-1.1.0-assets -ValidationReport .\validation\final-checks.json
```

上传草稿附件并核对回执，最后一次网络请求 PATCH 将本版本正式发布并设为 latest。正式发布成功后立即结束，仅写本地发布收据；不再查询 latest、下载附件或运行更新测试。既有正式版本和同名 tag 均保留，不覆盖。

匹配版本的 source.zip 提供完整应用源码和重建材料。第三方动态组件许可与上游源码见 THIRD-PARTY-NOTICES.txt 和 licenses：WPF-UI 使用 MIT；LibVLCSharp / LibVLCSharp.WPF 与 LibVLC 保持动态 LGPL 组件及其原有目录和许可。当前脚本生成未做 Authenticode 签名的安装包，文件完整性以 SHA256SUMS.txt 为准。
