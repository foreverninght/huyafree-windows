# 虎牙纯净版 Windows

Windows 10 / 11 x64 的独立桌面客户端。1.1.1 修复暂停后房间下播仍重连及切房受阻的问题，沿用 1.1.0 引入的 WPF + WPF-UI 4.3.0 Fluent UI、.NET 8 与 LibVLCSharp.WPF 3.10.2 动态播放器；安装包自带 x64 运行环境。Windows 的发布仓库和更新源为 `foreverninght/huyafree-windows`，与 Android 分开维护。

修复已通过开发阶段有限回归；该证据对应开发候选，最终发布候选的完整有限回归结果与安装包哈希见对应源码中的 `validation/final-checks.json` 及其列出的证据。旧 1.1.0 最终候选未执行运行验收，已有开发诊断不代表该发布整体通过。

桌面围绕浏览与播放组织：侧栏分类、收藏、最近观看，固定搜索和封面卡片；主要播放操作集中显示，画质、线路和窗口操作保持清晰层级。全屏使用独立覆盖在视频之上的控制浮层，鼠标和键盘进入统一命令入口。全屏、迷你和普通窗口之间恢复原有窗口状态；迷你模式与独立置顶沿用当前播放器。暂停断开旧连接，继续和“回到直播”重新解析当前公开直播，接回实时位置。浏览列表时保持现有播放，原生播放、停止和释放异步串行执行。1.1.1 重点识别房间下播状态，处理暂停后继续/回到直播的重试意图及取消，并限制恢复等待，保持房间切换期间的状态一致性；这些修复不代表原生播放器发生硬死锁后可强制恢复。

搜索采用公开分类与有限分页列表匹配，结果并非全站完整索引；精确房间号或公开房间链接可以直接打开。软件访问公开直播数据与内容，没有账号登录或付费内容功能。

## 界面与交互参考

- [AllLive 桌面布局及播放器](https://github.com/xiaoyaocz/AllLive)：导航与封面卡片分层、播放控制浮层、画质/线路分组及闲置隐藏规则；未直接复制其UWP页面代码，也未照搬其定时抢焦点行为。
- [LLPlayer](https://github.com/umlx5h/LLPlayer)：参考桌面播放器的主次操作和快捷键可发现性；未引入其代码或字幕依赖。
- [WPF UI 4.3.0](https://github.com/lepoco/wpfui/tree/4.3.0)：实际采用其Fluent窗口、标题栏、按钮、文本输入与主题，保持Windows缩放与键盘焦点反馈。
- [LibVLCSharp.WPF VideoView](https://github.com/videolan/libvlcsharp/tree/3.x/src/LibVLCSharp.WPF)：实际采用官方原生视频宿主和独立ForegroundWindow浮层，避免普通WPF控件被原生视频盖住；模式切换复用同一播放对象和宿主。

## 源码构建

需要 Windows、.NET 8 SDK 或兼容 SDK、NuGet 访问；生成安装包另需官方 Inno Setup 6.4+ / 7。源码不附带私钥、令牌或机器凭据。

```powershell
pwsh -File .\Build-Windows.ps1 -OutputRoot D:\build\HuyaPure-1.1.1 -Installer -InstallerCompiler "C:\Program Files (x86)\Inno Setup 7\ISCC.exe"
```

构建前项目版本须为 `1.1.1`，启用 WPF，依赖与锁文件须对应 WPF-UI `4.3.0`、LibVLCSharp.WPF / LibVLCSharp `3.10.2` 和 VideoLAN.LibVLC.Windows `3.0.24`。脚本使用 locked-mode restore 和 self-contained win-x64 publish，保留独立动态 DLL，不裁剪或合并组件。应用入口为 HuyaPure.exe，完整 LibVLC x64 DLL 和插件目录、WPF 运行环境及 licenses 须一并保留。

输出目录必须尚不存在；默认新目录为 `artifacts-1.1.1`，旧 `artifacts` 和 `release` 目录及其子目录保留。生成安装包时沿用原 AppId 和每用户安装路径，支持已有版本升级，无服务、自启动或管理员权限要求。安装器只等待用户正常关闭程序，不强制终止播放器。

构建生成 schema 2 的 BUILD-RECEIPT.json，记录版本、自包含平台、源文件集合及哈希、运行目录逐文件哈希，以及安装包名称、大小和哈希。输入包括完整应用源码、项目/依赖锁/XAML/图标等资源、构建与发布脚本、说明、许可，以及 tests/recovery-regression 下独立回归工具的项目、C#、PowerShell 和说明。上述输入须在最终构建前冻结；生成最终收据后修改任一输入或文件集合会使打包校验失败。应用源码保留完整目录；测试树仅收录代码/项目/脚本/说明及构建配置，排除 bin、obj、work、build、cache、runtime、output、results、旧 artifacts/release 和版本控制缓存，不打包诊断克隆、私有运行数据、缓存、原始媒体或带签名的直播链接。

公开数据与流解析、异步串行原生播放、独立 Windows 更新分别由应用的 Services 代码维护。用户状态位于 `%LocalAppData%\HuyaPure\settings.json`，安装目录默认为 `%LocalAppData%\Programs\HuyaPure`；收藏、历史和设置与安装目录分离。关闭窗口异步等待原生播放停止并释放。

## 有限验证与打包契约

独立回归工具位于 tests/recovery-regression，驱动真实产品 MainWindow 与 LivePlayback；HTTP 固定响应与实际公开直播音视频证据分别记录。旧 1.1.0 在下播响应下仍重复请求、保持播放意图和忙碌状态，故障已由基线运行复现；该次窗口正常关闭，未证明原生播放器硬死锁。

开发阶段有限回归已有以下证据，均按报告中的产品 DLL SHA-256 区分候选：

- 开发候选 `06ccfa940a49…` 的固定响应阶段通过下播、404/410、异常页面与 HTTP 500 的有界重试、恢复期间新选房间、取消过期请求和快速切房检查；其组合运行随后因测试驱动未唤醒自动隐藏的播放按钮而失败，该失败记录保留，不计为整轮通过。
- 更新测试驱动后，开发候选 `09121c45841d…` 的 live 场景完整通过并正常退出，监视器未超时。覆盖恢复中转入实际直播、实际播放暂停后用同房间下播响应验证继续结束重连、终态重选同房间、下播房间后切回实际直播、重新解析继续直播和异步关闭释放。实际公开下播房间 52333 被识别为未开播；公开直播房间 660000 的多个阶段录得视频/音频解码计数及原生 HWND 挂载。下播转换使用固定响应，不冒充主播实际发生下播。

上述开发结果不替代最终候选报告。最终候选的完整有限回归结果以源码内 `validation/final-checks.json` 及其证据为准，并与构建收据、产品 DLL 和安装包哈希绑定。安装器仅核对编译产物及文件完整性，未作实际安装/升级实测；本次实际运行主机为 Windows 10 Pro 10.0.19045 x64；Windows 10/11 全配置、其他房间/CDN、混合 DPI 多屏及完整键鼠交互未全面覆盖。解码计数证明原生音视频解码，不代表物理扬声器音质验收。

说明和源码在最终产品构建前冻结，最终构建后不为文案重复重编产品。最终候选执行同一完整有限回归后仅写验证证据，严格通过后再打包和发布。

父构建流程生成 `validation/final-checks.json`，最小契约为：

```json
{
  "version": "1.1.1",
  "passed": true,
  "installerSha256": "对应候选安装包的64字符小写SHA-256"
}
```

仅在有限验证实际成功后填写布尔值 `passed: true`；1.1.1 的打包和发布没有跳过运行验证参数。打包脚本要求该总报告与版本、安装包哈希一致，不要求旧 WinForms 特定检查项。报告所在目录的 `final-*.json` / `final-*.png` 可作为额外证据：默认仅附带本次 BUILD-RECEIPT 生成之后写入的文件，避免混入旧版本记录；也可在总报告加入可选 `evidenceFiles` 文件名数组显式指定，例如 `["final-home.png", "final-playback.json"]`。这些证据不构成硬编码的旧诊断模式门槛。

```powershell
pwsh -File .\publishing\Package-Windows.ps1 -CandidateDirectory D:\build\HuyaPure-1.1.1 -AssetDirectory D:\build\HuyaPure-1.1.1-assets
```

AssetDirectory 须为另一个尚不存在的新目录；可用 `-ValidationReport` 显式指定总报告。打包前完整核对构建版本、源文件集合/哈希、运行目录与安装包收据。生成安装包、便携 ZIP、对应完整 source.zip、windows-update.json、SHA256SUMS.txt 和发布说明；source.zip 包含构建收据与有限验证记录，不包含旧产物。保留本次 source-staging 快照。

## 发布

发布脚本只面向 `foreverninght/huyafree-windows`。先在本地核对版本、更新元数据、SHA-256、源码 ZIP 内的构建收据和总验证报告，以及便携 ZIP 逐文件清单；仓库 README 与发布说明取自该已验证源码快照。校验完成后才读取本机既有 Git credential helper 凭据，不打印或写出令牌。

```powershell
pwsh -File .\publishing\Publish-Windows.ps1 -AssetDirectory D:\build\HuyaPure-1.1.1-assets -ValidationReport .\validation\final-checks.json
```

上传草稿附件并核对回执，最后一次网络请求 PATCH 将本版本正式发布并设为 latest。正式发布成功后立即结束，仅写本地发布收据；不再查询 latest、下载附件或运行更新测试。既有正式版本和同名 tag 均保留，不覆盖。

匹配版本的 source.zip 提供完整应用源码和重建材料。第三方动态组件许可与上游源码见 THIRD-PARTY-NOTICES.txt 和 licenses：WPF-UI 使用 MIT；LibVLCSharp / LibVLCSharp.WPF 与 LibVLC 保持动态 LGPL 组件及其原有目录和许可。当前脚本生成未做 Authenticode 签名的安装包，文件完整性以 SHA256SUMS.txt 为准。
