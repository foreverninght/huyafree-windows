# 虎牙纯净版 Windows

Windows 10 / 11 x64 的独立桌面客户端。1.1.2 增加用户明确触发的“更新并重启”流程，使用 WPF、WPF-UI 4.3.0、.NET 8 与 LibVLCSharp.WPF 3.10.2；安装包自带 x64 运行环境。Windows 发布仓库和更新源固定为 `foreverninght/huyafree-windows`，与 Android 分开维护。

桌面提供分类、收藏和最近观看、固定搜索、封面卡片、全屏控制浮层、迷你窗口和独立置顶。暂停断开旧连接，继续与“回到直播”重新解析当前公开直播，接回实时位置；下播房间结束无意义重连，过期请求可取消，恢复等待有界。浏览列表时保持播放，关闭窗口异步等待原生播放器停止与释放。原生播放器硬死锁后的强制恢复不属于这些状态修复。

搜索采用公开分类与有限分页列表匹配，并非全站完整索引；数字房间号或公开房间链接可直接打开。应用访问公开直播，没有账号登录或付费内容功能。

## 更新与重启

已安装版本中，用户明确点击“更新并重启”后，程序核对下载大小与 SHA-256，交接前再次校验；安装器确认就绪后，WPF 正常异步关闭并释放播放器，安装器有限等待对应旧进程退出，安装成功后重新启动。发现新版本或仅下载不会直接关闭程序。握手、启动或退出等待失败时按实际状态提示，不以强制结束播放器代替正常释放。

**自动交接从 1.1.2 及以后版本的更新器起生效，用于后续升级。现有 1.1.1 升级到本次 1.1.2，仍需最后一次手动正常关闭旧版；1.1.1 更新器自身没有自动交接能力。** 便携版保留手动安装回退。

安装标识和每用户路径沿用既有版本。设置、收藏和历史位于 `%LocalAppData%\HuyaPure`，与 `%LocalAppData%\Programs\HuyaPure` 安装目录分离。

## 界面与组件参考

- [AllLive](https://github.com/xiaoyaocz/AllLive)：参考导航、卡片和播放控制分组、浮层闲置隐藏，没有直接复制 UWP 页面或定时抢焦点行为。
- [LLPlayer](https://github.com/umlx5h/LLPlayer)：参考主次操作和快捷键可发现性，没有引入字幕依赖。
- [WPF UI 4.3.0](https://github.com/lepoco/wpfui/tree/4.3.0)：实际使用 Fluent 窗口、标题栏、按钮、输入与主题。
- [LibVLCSharp.WPF VideoView](https://github.com/videolan/libvlcsharp/tree/3.x/src/LibVLCSharp.WPF)：使用原生视频宿主与独立控制浮层，模式切换复用播放器。

## 源码构建

需要 Windows、.NET 8 SDK 或兼容 SDK、NuGet 访问；生成安装包另需官方 Inno Setup 6.4+ / 7。源码不附带私钥、令牌或机器凭据。

```powershell
pwsh -File .\Build-Windows.ps1 -OutputRoot D:\build\HuyaPure-1.1.2 -Installer -InstallerCompiler "C:\Program Files (x86)\Inno Setup 7\ISCC.exe"
```

项目版本须为 `1.1.2`，启用 WPF；项目和锁文件对应 WPF-UI `4.3.0`、LibVLCSharp.WPF / LibVLCSharp `3.10.2`、VideoLAN.LibVLC.Windows `3.0.24`。脚本采用 locked-mode restore 和 self-contained win-x64 publish，不合并动态 DLL 或裁剪组件。完整 WPF/.NET 运行环境、LibVLC x64 DLL/插件和 licenses 须一并保留。

输出目录必须尚不存在，默认 `artifacts-1.1.2`；保留已有 artifacts*/release* 树。schema 2 的 BUILD-RECEIPT.json 记录源文件集合及哈希、运行目录逐文件哈希、平台，以及安装包名称、大小和哈希。源码包含项目/锁文件、XAML、图标、构建/安装/发布脚本及 tests 下完整工具代码和说明，包括 NativeProcess.cs。测试源码仅额外允许运行必需的 `tests/update-acceptance/freeze-manifest.json`；其余运行 JSON 不自动归档。排除 bin、obj、work、build、cache、runtime、output、results、旧产物、诊断克隆、私有数据、原始媒体和签名直播链接。

## 已执行验证与覆盖边界

文档冻结前，1.1.2 候选的离线更新 141/141 检查通过、退出码 0、DLL 前后哈希相同。该套件使用内存 HTTP 响应，不创建更新 UI、不执行安装器或访问 GitHub。桌面套件完整通过且原生进程监督确认正常退出、无超时：覆盖可见封面（至少三张）、分类/搜索、版本对话框、收藏/历史持久化、物理键鼠和焦点、窗口尺寸与模式、浮层隐藏/唤醒、实际线路、暂停后实时继续，以及两个不同公开直播房间的音视频解码。物理输入、路由事件和反射观察分别记录。

真实交接另有成功运行：实际播放后调用生产 CheckAsync，更新窗口收到路由点击，真实安装器就绪握手，旧宿主正常异步释放并退出；安装器完成后自然启动生产 EXE，文件按该次收据逐项匹配，版本为 1.1.2，收藏与音量保留，重启程序也正常关闭。该测试把独立宿主 apphost 放在隔离安装路径，保留原生产 DLL；更新元数据和 HTTP 响应在内存中注入，实际安装、进程交接及自然重启没有用替身取代。虚拟较新版本只用于通过当前版本门槛，实际执行的是同版本重装与重启，不能算作真实较新版本升级；旧版到新版升级由独立安装套件验证。早期交接失败和监督器退出确认失败的记录保留，不重新计为通过。

实际主机为 Windows 10 Pro 10.0.19045 x64、单台 1920×1080 显示器、96 DPI。Windows 11、其他 DPI/多屏、所有房间/CDN 和物理扬声器主观音质未全面覆盖。原生解码计数证明音视频解码，窗口尺寸变化不等于物理 DPI 切换。

上述候选结果不替代最终构建验收。最终发布依据仅为对应源码中的 `validation/release-1.1.2/final-checks.json` 及其中列出的证据，须绑定正式产品 DLL 和安装包哈希。旧 1.1.0 最终候选未作运行验收，其他版本的有限测试也不计入本次门槛。

## 运行验收工具

五套工具源码分别位于 tests/recovery-regression、tests/desktop-acceptance、tests/update-acceptance、tests/installer-acceptance 和 tests/update-handoff-acceptance；各目录 README 说明隔离、准备、输出和清理。使用新的标签和目录，所有 UI/安装运行串行占用桌面。构建宿主不会自动启动它，工具只编译自身；引用完整候选发布目录，保留精确运行时配置和依赖图，不修改正式产物。

恢复与桌面运行示例：

```powershell
$candidate = 'D:\build\HuyaPure-1.1.2'
$dllHash = (Get-FileHash "$candidate\publish\HuyaPure.dll" -Algorithm SHA256).Hash
pwsh -File .\tests\recovery-regression\Build-Harness.ps1 -CandidateDirectory "$candidate\publish" -Label final112-recovery
pwsh -File .\tests\recovery-regression\Run-Harness.ps1 -Label final112-recovery -Scenario full -TimeoutSeconds 360
pwsh -File .\tests\desktop-acceptance\Build-Harness.ps1 -CandidateDirectory "$candidate\publish" -Label final112-desktop -ExpectedSha256 $dllHash
pwsh -File .\tests\desktop-acceptance\Run-Harness.ps1 -Label final112-desktop -Profile full -TimeoutSeconds 600
```

离线更新套件需显式传入同一候选的 CandidateDirectory、Installer、Metadata 和新 Label；`-PermitTemporaryCache` 只允许创建并清理该次随机测试叶目录。元数据为本地生成，使用安装包实际名称、大小和哈希，不下载已发布附件。安装套件 Test-LocalInstall.ps1 接收 CandidateDirectory、PreviousInstaller、`-PreviousVersion 1.1.1` 和新 ReportDirectory，实际安装旧版、原位升级、按收据检查全部文件、注册与快捷方式，再正常卸载，不启动应用。

自动交接套件先 Build-Harness，再按其 README 准备隔离安装、该次自有临时偏好和 ownership marker，最后 Run-Harness；使用真实 InstallerPath、ReceiptPath、SettingsPath、OwnershipToken 和新 ReportDirectory。不得覆盖已有用户偏好；其自然重启不由 runner 手动启动。验收须同时核对内部运行报告和外部进程退出报告；只有编译成功、部分步骤或报告缺少退出码都不算通过。

## 最终门槛、打包与发布

说明和源码在最终构建前冻结；构建后验收只写证据，不为文案重复重编产品。最终报告须有版本 `1.1.2`、布尔值 `passed: true`、对应 `installerSha256` 和与收据中 HuyaPure.dll 匹配的 `productAssemblySha256`。`suites` 必须包含 `recovery`、`desktop`、`update`、`installer`、`updateHandoff`，每项 `passed` 与 `complete` 均为布尔值 `true`；交接项必须来自真实安装和自然重启。未覆盖环境单列，不要求所有 Windows/CDN/DPI。任一必需套件失败则不发布，没有跳过验证参数。

```powershell
pwsh -File .\publishing\Package-Windows.ps1 -CandidateDirectory D:\build\HuyaPure-1.1.2 -AssetDirectory D:\build\HuyaPure-1.1.2-assets -ValidationReport .\validation\release-1.1.2\final-checks.json
pwsh -File .\publishing\Publish-Windows.ps1 -AssetDirectory D:\build\HuyaPure-1.1.2-assets -ValidationReport .\validation\release-1.1.2\final-checks.json
```

AssetDirectory 必须独立且尚不存在。打包核对源码集合/哈希、完整运行目录、安装包与精确构建收据；source.zip 附带完整工具源码、收据和报告选择的同目录 `final-*.json` / `final-*.png` 证据，保留 source-staging，不附带私有运行目录。

正式附件固定六项：Setup、便携 ZIP、完整对应源码 ZIP、windows-update.json、SHA256SUMS.txt 和 RELEASE-NOTES.md。发布固定到 `foreverninght/huyafree-windows`，本地预检成功后才读取既有凭据；README 和发布说明取自已验证 source.zip。既有 Release 与同名 tag 保留，不覆盖。上传草稿并核对六项回执，最后一次网络请求 PATCH 正式发布并设为 latest；成功后只写本地收据，不追加 latest 查询、资产下载或设备更新测试。

WPF-UI 使用 MIT；LibVLCSharp / LibVLCSharp.WPF 与 LibVLC 保持独立动态 LGPL 组件。完整许可及上游源码入口见 THIRD-PARTY-NOTICES.txt 与 licenses。安装包未作 Authenticode 签名，完整性以 SHA256SUMS.txt 为准。
