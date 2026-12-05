# 虎牙纯净版 Windows

Windows 10 / 11 x64 的独立桌面客户端。1.1.3 调整下播房间后返回浏览和切换直播卡片时的浮层、鼠标捕获与焦点处理。使用 WPF、WPF-UI 4.3.0、.NET 8 与 LibVLCSharp.WPF 3.10.2，安装包自带 x64 运行环境。Windows 发布仓库和更新源固定为 `foreverninght/huyafree-windows`，与 Android 分开维护。

本次在 MainWindow 显式同步视频控制浮层的显示与隐藏：结合页面可见性、加载、最小化及关闭状态处理，返回浏览时关闭下拉并释放其鼠标捕获、恢复浏览焦点；导航世代检查阻止迟到的焦点回调干扰当前页面。LibVLCSharp.WPF 3.10.2 的精确 IL 检查显示其前景窗口跟随 Loaded/Unloaded，页面折叠本身不会触发 Unloaded。1.1.2 物理导航基线另已复现：下播卡片返回浏览后旧浮层仍可见，首个直播卡片的原生命中落到旧浮层，未发起该直播请求；该次侧栏可用、调度心跳持续，故证据不应描述为全部界面或原生播放器死锁。LivePlayback 与 HuyaApi 服务保持原实现，继续复用同一播放器、视频宿主句柄和原生调用通道，暂停后继续仍接回当前直播。

桌面提供分类、收藏和最近观看、固定搜索、封面卡片、全屏控制浮层、迷你窗口和独立置顶。暂停断开旧连接，继续与“回到直播”重新解析公开直播，接回实时位置。浏览列表时保持播放，关闭窗口异步等待原生播放器停止与释放。搜索采用公开分类与有限分页列表匹配，并非全站完整索引；数字房间号或公开房间链接可直接打开。

## 更新与重启

用户明确点击“更新并重启”后，程序核对下载大小与 SHA-256，交接前再次校验；安装器确认就绪后，WPF 正常异步关闭并释放播放器，安装器有限等待对应旧进程退出，安装成功后重新启动。发现新版本或仅下载不会直接关闭程序。自动交接从 1.1.2 及以后版本的更新器起生效，1.1.2 升级到本次 1.1.3 使用这套交接流程；更旧的 1.1.1 更新器仍需手动正常关闭旧程序。便携版保留手动安装回退。

安装标识和每用户路径沿用既有版本。设置、收藏和历史位于 `%LocalAppData%\HuyaPure`，与 `%LocalAppData%\Programs\HuyaPure` 安装目录分离。

## 界面与组件参考

- [AllLive](https://github.com/xiaoyaocz/AllLive)：参考导航、卡片和播放控制分组、浮层闲置隐藏，没有直接复制 UWP 页面或定时抢焦点行为。
- [LLPlayer](https://github.com/umlx5h/LLPlayer)：参考主次操作和快捷键可发现性，没有引入字幕依赖。
- [WPF UI 4.3.0](https://github.com/lepoco/wpfui/tree/4.3.0)：实际使用 Fluent 窗口、标题栏、按钮、输入与主题。
- [LibVLCSharp.WPF VideoView](https://github.com/videolan/libvlcsharp/tree/3.x/src/LibVLCSharp.WPF)：使用原生视频宿主与独立控制浮层，模式切换复用播放器。

## 源码构建

需要 Windows、.NET 8 SDK 或兼容 SDK、NuGet 访问；生成安装包另需官方 Inno Setup 6.4+ / 7。源码不附带私钥、令牌或机器凭据。

```powershell
pwsh -File .\Build-Windows.ps1 -OutputRoot D:\build\HuyaPure-1.1.3 -Installer -InstallerCompiler "C:\Program Files (x86)\Inno Setup 7\ISCC.exe"
```

项目版本须为 `1.1.3`，启用 WPF；项目和锁文件对应 WPF-UI `4.3.0`、LibVLCSharp.WPF / LibVLCSharp `3.10.2`、VideoLAN.LibVLC.Windows `3.0.24`。脚本采用 locked-mode restore 和 self-contained win-x64 publish，不合并动态 DLL 或裁剪组件。完整 WPF/.NET 运行环境、LibVLC x64 DLL/插件和 licenses 须一并保留。

输出目录必须尚不存在，默认 `artifacts-1.1.3`；保留已有 artifacts*/release* 树。schema 2 的 BUILD-RECEIPT.json 记录源文件集合及哈希、运行目录逐文件哈希、平台，以及安装包名称、大小和哈希。源码包含项目/锁文件、XAML、图标、构建/安装/发布脚本及 tests 下完整工具代码和说明，包括 NativeProcess.cs。测试源码仅额外允许运行必需的 `tests/update-acceptance/freeze-manifest.json`；其余运行 JSON 不自动归档。排除 bin、obj、work、build、cache、runtime、output、results、旧产物、诊断克隆、私有数据、原始媒体和签名直播链接。

## 本次有限验收标准

1.1.3 发布前须完成下列有限验收，实际环境、覆盖、结果与边界由本次最终报告及所列证据记录。1.1.2 的计数和完整桌面结果均不作为本次通过依据。说明和源码在最终构建前冻结；最终构建后仅生成对应证据。

保留现有五套验收门槛，使用新的标签和目录；所有 UI/安装运行串行占用桌面。本次要求既有恢复回归、物理导航桌面 profile、离线更新、真实旧版安装升级与真实更新交接。

```powershell
$candidate = 'D:\build\HuyaPure-1.1.3'
$dllHash = (Get-FileHash "$candidate\publish\HuyaPure.dll" -Algorithm SHA256).Hash
pwsh -File .\tests\recovery-regression\Build-Harness.ps1 -CandidateDirectory "$candidate\publish" -Label final113-recovery
pwsh -File .\tests\recovery-regression\Run-Harness.ps1 -Label final113-recovery -Scenario full -TimeoutSeconds 360
pwsh -File .\tests\desktop-acceptance\Build-Harness.ps1 -CandidateDirectory "$candidate\publish" -Label final113-navigation -ExpectedSha256 $dllHash
pwsh -File .\tests\desktop-acceptance\Run-Harness.ps1 -Label final113-navigation -Profile navigation -TimeoutSeconds 600
```

`desktop` 的本次完成范围明确为 `navigation` profile：物理输入点击下播房间卡片，返回/侧栏导航，再点击直播 A 卡片，返回后点击不同直播 B 卡片，并按实际工具报告检查界面响应与播放结果。它不代表重跑旧 `full` profile 的全部搜索、窗口、模式、浮层、持久化和线路覆盖。最终报告须写明实际 profile、输入方式和完成情况；单纯反射调用打开房间不替代物理卡片导航证据。

离线更新套件显式传入同一候选的 CandidateDirectory、Installer、Metadata 和新 Label；元数据按实际安装包本地生成，`-PermitTemporaryCache` 仅创建并清理该次随机测试叶目录。套件使用内存 HTTP 响应，不访问 GitHub、不执行安装器。安装套件 Test-LocalInstall.ps1 使用本次候选、保留的 1.1.2 安装包、`-PreviousVersion 1.1.2` 和新 ReportDirectory，实际安装旧版并原位升级到 1.1.3，按收据检查全部文件、注册与快捷方式，再正常卸载。

自动交接套件先 Build-Harness，再按其 README 准备隔离安装、自有临时偏好和 ownership marker；传入本次真实 InstallerPath、ReceiptPath、SettingsPath、OwnershipToken 与新 ReportDirectory。验收检查真实安装器就绪、旧宿主异步释放退出、自然重启及偏好保留，核对内部运行报告和外部退出报告。虚拟较新元数据只用于通过版本门槛；实际同版本重装与重启不得写成真实较新版本升级。真实 1.1.2 到 1.1.3 升级由安装套件单独验证。各套件目录 README 说明准备、隔离、输出和清理；已有用户偏好与旧失败记录保留。

环境和覆盖边界以本次报告为准。单机通过不代表所有 Windows 版本、DPI、多屏、房间/CDN 或物理扬声器音质都已验证；原生音视频解码计数也不等于主观音质验收。

## 最终门槛、打包与发布

说明和源码在最终构建前冻结。最终报告须有版本 `1.1.3`、布尔值 `passed: true`、对应 `installerSha256` 和与收据中 HuyaPure.dll 匹配的 `productAssemblySha256`。`suites` 必须包含 `recovery`、`desktop`、`update`、`installer`、`updateHandoff`，每项 `passed` 与 `complete` 均为布尔值 `true`；桌面项按上述本次 navigation 范围如实完成，交接项来自真实安装与自然重启。任一必需套件失败则保留失败记录并先修复，没有跳过验证参数。

```powershell
pwsh -File .\publishing\Package-Windows.ps1 -CandidateDirectory D:\build\HuyaPure-1.1.3 -AssetDirectory D:\build\HuyaPure-1.1.3-assets -ValidationReport .\validation\release-1.1.3\final-checks.json
pwsh -File .\publishing\Publish-Windows.ps1 -AssetDirectory D:\build\HuyaPure-1.1.3-assets -ValidationReport .\validation\release-1.1.3\final-checks.json
```

AssetDirectory 必须独立且尚不存在。打包核对源码集合/哈希、完整运行目录、安装包与精确构建收据；source.zip 附带完整工具源码、收据和报告选择的同目录 `final-*.json` / `final-*.png` 证据，保留 source-staging，不附带私有运行目录。发布源码 ZIP 内的最终报告位于 `validation/final-checks.json`；本地发布归档使用 `validation/release-1.1.3/final-checks.json`。实际结论、环境与覆盖范围由该报告及所列证据决定，计划和其他版本记录均不替代它。

正式附件固定六项：Setup、便携 ZIP、完整对应源码 ZIP、windows-update.json、SHA256SUMS.txt 和 RELEASE-NOTES.md。发布固定到 `foreverninght/huyafree-windows`，本地预检成功后才读取既有凭据；README 和发布说明取自已验证 source.zip。既有 Release 与同名 tag 保留，不覆盖。上传草稿并核对六项回执，最后一次网络请求 PATCH 正式发布并设为 latest；成功后只写本地收据，不追加 latest 查询、资产下载或设备更新测试。

WPF-UI 使用 MIT；LibVLCSharp / LibVLCSharp.WPF 与 LibVLC 保持独立动态 LGPL 组件。完整许可及上游源码入口见 THIRD-PARTY-NOTICES.txt 与 licenses。安装包未作 Authenticode 签名，完整性以 SHA256SUMS.txt 为准。
