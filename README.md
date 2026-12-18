# 虎牙纯净版 Windows 1.1.9

Windows 10 / 11 x64 独立桌面客户端。1.1.9 修复点击关闭窗口时的异常，保留异步停止和释放播放器；沿用 1.1.8 的弹幕断线修复、更新错误详情与有限现场诊断。尚未确认或解决用户 3060 笔记本长期卡顿、永久弹幕消失或远端 TLS 握手根因。使用 WPF、WPF-UI 4.3.0、.NET 8 与 LibVLCSharp.WPF 3.10.2，自包含 x64 运行环境；独立仓库 foreverninght/huyafree-windows。

## 花屏现场与兼容播放

设置与快捷键提供兼容播放（软件解码）及导出播放诊断。默认仍自动解码；切换对活动直播重新解析实时位置，暂停保持。诊断仅内存保留240条每5秒样本和128条限频事件，JSON最大512KiB，无持续磁盘日志；新增固定类别的解码/输出后端、晚帧、读流/音频、健康采样排队/读取/UI应用时序和弹幕网络/画布上下文，不记录地址、房间、聊天、设置内容或画面。遇卡顿或弹幕消失先导出再重连；兼容模式可能增加CPU负载。原 1.1.7 的短时检查、受控缺参考帧和旧版600秒同窗播放仅为历史基线，不是1.1.8或用户3060故障已解决的证明。

## 弹幕与播放

仅接收当前正在播放房间的真实公开弹幕，不提供聊天发送或账号登录。后台 WebSocket 使用受限队列，解析 Tars 命令 7 / 22，处理注册 ACK 与心跳；内容由当前播放状态及房间世代隔离。返回浏览、暂停、离线、最小化、关闭弹幕或切房时清空旧弹幕并断开旧连接，当前房间恢复 playing 后才接收和显示新消息。浏览列表时视频可保持播放，弹幕仍按上述可见性约定清理。

桌面面板提供以下设置，修改自动保存，支持恢复默认：

| 设置 | 范围 | 默认值 |
| --- | --- | --- |
| 不透明度 | 20%–100% | 80% |
| 屏幕区域 | 25% / 50% / 75% / 100% | 50% |
| 字号 | 18–40 | 24 |
| 速度 | 参考 8 字符穿越用时 4–14 秒 | 8 秒 |
| 密度 | 稀疏 2 条/秒、适中 4 条/秒、密集 8 条/秒，并采用不同最小间距 | 适中 |

同一渲染区域采用统一像素速度和严格轨道准入，防止长短消息追尾与重叠；防重叠始终启用。待显示消息最多等待 1 秒，仍无可用位置则丢弃，不靠无限积压补播。密度控制消息准入频率及间距，屏幕区域控制轨道覆盖，二者独立。区域至少保留一行；小窗口选择 25% 和大字号时，实际最小区域可能大于比例值。

面板中的独立样式 preview 随设置即时变化，用于观察文字、透明度、速度和密度；固定预览区域不冒充真实屏幕比例。实际播放画面的蓝色区域线随区域设置实时更新。D 切换弹幕，Esc 优先关闭弹幕面板，右键视频菜单提供入口。输入文字或操作设置控件时快捷键优先交给当前控件。实现采用统一速度和轨道间距设计，未宣称复刻虎牙官方的防碰撞算法。

桌面保留分类、收藏和最近观看、固定搜索、封面卡片、全屏控制浮层、迷你窗口与独立置顶。暂停断开旧播放连接，继续或“回到直播”重新解析直播并接回实时位置。关闭窗口异步等待原生播放器停止与释放。搜索采用公开分类与有限分页匹配，并非全站完整索引；数字房间号或公开房间链接可直接打开。

1.1.3 的浏览浮层同步、鼠标捕获与焦点修复继续保留；旧版本记录、旧成品和验收报告保留在各自目录，不作为 1.1.8 的通过证据。

## 音画校准

新增“音画校准”：默认 0 毫秒，范围 -2000～+2000 毫秒、步进 50 毫秒，即时生效且不重连，支持归零并自动保存；新播放输入重新应用保存值。声音抢先时向右延后音频，声音滞后时向左提前音频。这是手动校准，实际输出偏移由本次音画 fixture 证据记录，不代表已确认所有直播源问题的根因或提供自动同步。原缓存、时钟及丢帧参数保持沿用。

## 更新与重启

用户明确点击“更新并重启”后，程序核对下载大小与 SHA-256，交接前再次校验；安装器就绪后 WPF 正常异步关闭并释放播放器，安装器有限等待对应旧进程退出，安装成功后重新启动。发现新版本或仅下载不会直接关闭程序。1.1.8 的更新错误显示异常类型、HResult、底层原因和当前连接路径，脱敏地址；没有关闭证书验证、强制 TLS 版本或增设静默直连回退。用户1.1.5经代理 CONNECT 200 后仍出现 Schannel/TLS 失败或超时，多节点对照尚未确定根因；新版的错误诊断不会自行解除旧客户端的更新连接阻塞。本次真实安装升级基线为 1.1.7 到 1.1.8，结果以最终候选报告为准。

安装标识与每用户路径沿用既有版本。设置、收藏和历史位于 `%LocalAppData%\HuyaPure`，与 `%LocalAppData%\Programs\HuyaPure` 安装目录分离。

## 界面与组件参考

- [AllLive](https://github.com/xiaoyaocz/AllLive)：参考导航、卡片、播放控制分组和浮层闲置隐藏。
- [LLPlayer](https://github.com/umlx5h/LLPlayer)：参考主次操作和快捷键可发现性。
- [WPF UI 4.3.0](https://github.com/lepoco/wpfui/tree/4.3.0)：实际使用 Fluent 窗口、标题栏、按钮、输入与主题。
- [LibVLCSharp.WPF VideoView](https://github.com/videolan/libvlcsharp/tree/3.x/src/LibVLCSharp.WPF)：使用原生视频宿主与独立控制浮层，模式切换复用播放器。

## 源码构建与冻结

需要 Windows、.NET 8 SDK 或兼容 SDK、NuGet 访问；生成安装包另需官方 Inno Setup 6.4+ / 7。源码不附带私钥、令牌或机器凭据。

```powershell
pwsh -File .\Build-Windows.ps1 -OutputRoot D:\build\HuyaPure-1.1.8 -Installer -InstallerCompiler "C:\Program Files (x86)\Inno Setup 7\ISCC.exe"
```

项目版本须为 `1.1.8`，启用 WPF；项目与锁文件固定 WPF-UI `4.3.0`、LibVLCSharp.WPF / LibVLCSharp `3.10.2`、VideoLAN.LibVLC.Windows `3.0.24`。脚本采用 locked-mode restore 和 self-contained win-x64 publish，不合并动态 DLL 或裁剪组件；保留完整运行环境、原生插件与许可。

输出目录必须尚不存在，默认 `artifacts-1.1.8`；已有 artifacts*/release* 树保留。schema 2 的 BUILD-RECEIPT.json 记录完整源码集合及哈希、运行目录逐文件哈希、平台及安装包名称、大小和哈希。Huya.Desktop、测试工具及 `validation/release-1.1.8/*.ps1` 纳入收据；新增 update-network-diagnostics、danmaku-diagnostics、picture-diagnostics 及回放工具须完整保留，运行 JSON / PNG 仅在验收后按最终报告显式选择，不混入源码输入集合。

测试源码额外允许的 JSON 输入仍仅为 `tests/update-acceptance/freeze-manifest.json`。排除 bin、obj、work、build、cache、runtime、output、results、旧产物、私有数据、原始媒体和签名直播链接。应用和测试源码统一冻结后构建，运行报告随后写入新目录；构建收据保留真实原始输入，不为打包修改成另一套输入。脚本支持显式 CandidateDirectory、OutputDirectory 与隔离 RunId，可选择新路径并保留旧记录；不同 DLL 的运行证据不得混用。

## 本次有限验收标准

1.1.8 保留 recovery、desktop、update、installer、updateHandoff 五套全部完成并通过的严格门槛。各报告绑定同一个最终产品 DLL、安装器与源码收据；旧版计数和开发期结果不替代最终候选验收。所有 UI / 安装运行串行占用桌面，使用新标签、隔离目录和自有偏好。

```powershell
$candidate = 'D:\build\HuyaPure-1.1.8'
$dllHash = (Get-FileHash "$candidate\publish\HuyaPure.dll" -Algorithm SHA256).Hash
pwsh -File .\tests\recovery-regression\Build-Harness.ps1 -CandidateDirectory "$candidate\publish" -Label final118-recovery
pwsh -File .\tests\recovery-regression\Run-Harness.ps1 -Label final118-recovery -Scenario full -TimeoutSeconds 360
pwsh -File .\tests\recovery-regression\Check-Parser.ps1 -DllPath "$candidate\publish\HuyaPure.dll" -Report .\validation\release-1.1.8\final-parser.json
pwsh -File .\tests\desktop-acceptance\Build-Harness.ps1 -CandidateDirectory "$candidate\publish" -Label final118-danmaku -ExpectedSha256 $dllHash
pwsh -File .\tests\desktop-acceptance\Run-Harness.ps1 -Label final118-danmaku -Profile danmaku -TimeoutSeconds 600
```

恢复项保留 25 条现有解析用例及 full 恢复回归，均须针对本次 1.1.8 产品 DLL 重新验收。协议服务本轮已变更，旧 1.1.4 捕获报告不再适用；显式传入 research/danmaku-protocol-20261213-193159-new-source/report.json 与 live-receipt.json 的 fresh-source-linked 证据，逐一匹配生产 HuyaDanmaku.cs / TarsCodec.cs 及工具源码与最终 receipt.inputs。保留该源级运行实际版本1.1.7、job、完成时间和来源；它是独立源码实连，不是1.1.8产品DLL或窗口测试，来源改变或源码变化须重新采集。窗口集成真实聊天仍在本次 desktop danmaku profile 重新验证。

继续使用 `tests/danmaku-motion`，保留原 1.1.4 baseline 与本次 1.1.8 fixed 的对比，使用同一 instrumentation 仪器、环境和确定性负载，记录实际 CPU、分配、UI RenderingTime 回调节奏、碰撞、UI 忙碌期间动画及缓存诊断。报告须有布尔 passed/complete、baseline/fixed 原始 instrumentation 的路径和 SHA-256、完整 comparison 结果并绑定本次 DLL；样张和回调节奏不等同于监视器扫描输出或实际显示 FPS。聚合按报告实际数据记证，不填写推测数值。

桌面本次使用 `danmaku` profile，先运行完整原 navigation 序列：home_ready、cold_offline_card、offline_sidebar、live_a_card、live_a_back、live_b_card、live_b_back_and_stop；保留物理点击、原生命中、实际音视频解码及返回浏览浮层隐藏检查。随后依次执行六项新增检查：默认面板与真实弹幕、设置输入隔离、私有偏好重载/重置及 D 开关、三档独立预览压力、迷你/滚动/全屏与点击穿透、暂停/返回/切房的清理和停连。每项必须实际 started 后 passed，失败保留证据并终止后续。真实聊天证据必须来自窗口集成 socket 的消息增量与可见条目，合成预览压力分别报告三档密度；两类证据分别记录。该 profile 不代表旧 full profile 的全部 UI 覆盖。

离线更新套件显式传入同一候选的 CandidateDirectory、Installer、Metadata 和新 Label，使用内存 HTTP 响应，不访问 GitHub、不执行安装器。安装套件使用本次候选、保留的 1.1.7 安装包、`-PreviousVersion 1.1.7` 及新 ReportDirectory，实际安装旧版并原位升级到 1.1.8，按收据检查全部文件、注册与快捷方式，再正常卸载。

交接套件先 Build-Harness，按工具说明准备隔离安装、自有临时偏好与 ownership marker；`validation/release-1.1.8/Test-FinalHandoff.ps1` 使用独立 final118 路径及未来 patch 1.1.9 离线元数据，传入本次真实安装包与收据。验收检查安装器就绪、宿主异步释放退出、自然重启、偏好保留和自有资源清理；自有卸载目录最多额外只读复核5秒。实际是同版本重装与重启；真实 1.1.7 到 1.1.8 升级由安装套件单独证明。

实际环境、覆盖、计数和结论以本次最终报告及所列证据为准。单机结果不代表所有 Windows 版本、DPI、多屏、房间/CDN 或物理扬声器音质；音视频解码计数不等于主观音质验收。

## 最终门槛、打包与发布

冻结前检查、工具清单和逐项执行边界见 [1.1.8 验收手册](publishing/VALIDATION-1.1.8.md)。`New-SourceEvidence.ps1` 为当前源码模型与历史基线生成含原报告/源码/工具字节及 SHA-256 的独立封装，通过 `-SourceEvidenceReports` 最多选入8份；当前源匹配最终收据，历史源匹配原旧收据，均明确不计本次候选产品通过。`-AdditionalReports` 继续只接受精确候选 DLL 证据。

`validation/release-1.1.8/Assemble-FinalChecks.ps1` 保留五套原门槛，并附加桌面弹幕、fresh source-bound 协议和必需的 `-MotionReport`。本次回放 transition 完整报告必须经 `-AdditionalReports` 显式传入，布尔 passed/complete 为 true 且 productAssemblySha256 等于最终 DLL。源码模型29项及历史1.1.5五项分别按源哈希和旧收据归档，不填造本次DLL哈希，不替代产品UI或五套门槛；历史600秒和短chatcase同样不计1.1.8候选通过。最终schema5版本1.1.8，顶层及每套passed/complete均为布尔true，绑定installer、产品DLL和精确源码收据；任一必需项失败保留失败记录并先修复。

```powershell
pwsh -File .\publishing\Package-Windows.ps1 -CandidateDirectory D:\build\HuyaPure-1.1.8 -AssetDirectory D:\build\HuyaPure-1.1.8-assets -ValidationReport .\validation\release-1.1.8\final-checks.json
pwsh -File .\publishing\Publish-Windows.ps1 -AssetDirectory D:\build\HuyaPure-1.1.8-assets -ValidationReport .\validation\release-1.1.8\final-checks.json
```

AssetDirectory 必须独立且尚不存在。打包核对完整源码集合/哈希、运行目录、安装包及精确构建收据。source.zip 附带完整工具源码、收据和报告显式选择的同目录 `final-*.json` / `final-*.png`，保留 source-staging。归档内最终报告为 `validation/final-checks.json`，本地为 `validation/release-1.1.8/final-checks.json`；计划、旧版和开发期记录均不替代该报告。

正式附件固定六项：Setup、便携 ZIP、完整对应源码 ZIP、windows-update.json、SHA256SUMS.txt、RELEASE-NOTES.md。发布固定到 `foreverninght/huyafree-windows`，既有 Release 与同名 tag 保留；草稿上传核对六项回执后，最后一次网络请求 PATCH 正式发布并设为 latest。成功后仅写本地收据，不追加更新查询、资产下载或设备更新测试。

WPF-UI 使用 MIT；LibVLCSharp / LibVLCSharp.WPF 与 LibVLC 保持独立动态 LGPL 组件，许可及上游入口见 THIRD-PARTY-NOTICES.txt 与 licenses。安装包未作 Authenticode 签名，完整性以 SHA256SUMS.txt 为准。
