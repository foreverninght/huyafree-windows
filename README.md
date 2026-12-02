# 虎牙纯净版 Windows

Windows 10 / 11 x64 的独立桌面客户端。首版 1.0.0 使用 WinForms、.NET 8 与动态链接 LibVLC；安装包自带运行环境。正式安装包、便携包、对应源码、更新元数据及校验文件通过本仓库 Releases 提供。Windows 仓库与 Android 仓库分开维护。

桌面界面包含固定导航、搜索、分类、封面直播列表、收藏和最近观看。播放区提供画质与 CDN 选择、音量、静音、回到直播、全屏、可独立切换的置顶和迷你播放器。暂停释放旧连接；继续重新解析当前公开直播流。浏览列表时保持现有播放。

搜索基于公开分类与最多三页直播列表匹配，属于有限结果搜索；精确房间号或公开房间链接可以直接打开。仅访问公开直播，无账号登录或付费内容功能。

## 源码构建

需要 Windows、.NET 8 SDK 或兼容 SDK、NuGet 访问；生成安装包另需官方 Inno Setup 6.4+ / 7。源码没有私钥、令牌或机器凭据。

```powershell
pwsh -File .\Build-Windows.ps1 -OutputRoot D:\build\HuyaPure-1.0.0 -Installer -InstallerCompiler "C:\Program Files (x86)\Inno Setup 7\ISCC.exe"
```

脚本要求输出目录不存在，避免覆盖已有成品。锁定依赖文件由源码附带；构建输出为 self-contained win-x64，应用入口 HuyaPure.exe。LibVLC 的完整 x64 插件目录须保留，不要只复制单个 EXE。安装器为每用户安装、固定 AppId，无服务、自启动或管理员权限要求。

主要文件：Huya.Desktop/MainForm.cs 为桌面布局；Services/HuyaApi.cs 为公开数据和每次直播地址解析；Services/LivePlayback.cs 为后台串行原生播放生命周期；Services/DesktopUpdates.cs 为独立 Windows 更新渠道；installer/Huya.iss 为标准安装程序。

用户状态位于 `%LocalAppData%\HuyaPure\settings.json`，安装目录默认为 `%LocalAppData%\Programs\HuyaPure`。收藏和设置使用临时文件原子替换；读取损坏设置时先保留恢复副本。关闭窗体会异步等候原生播放停止与释放完成。

## 有限验证

```powershell
.\HuyaPure.exe --self-test --report D:\checks\local.json
.\HuyaPure.exe --preview D:\checks\home.png
.\HuyaPure.exe --smoke 660000 --report D:\checks\playback.json
```

诊断模式使用独立临时偏好目录，跳过每日自动更新。自测验证输入与收藏持久化。预览模式访问真实公开列表，生成首页截图后退出。真实播放 smoke 用流畅档，检查实际音视频解码计数、暂停停止、继续重新解析，以及迷你置顶/恢复不重连；这是单个公开房间的有限检查，不代表所有主播、CDN、显卡、网络或实际扬声器音质均已覆盖。测试代码不输出直播签名 URL。发布后不重复检查更新、下载附件或运行设备更新测试。

## 发布

`publishing/Publish-Windows.ps1` 使用本机 Git credential helper 中既有 foreverninght 凭据，不打印或写出令牌。仅允许 `foreverninght/huyafree-windows`；先检查本地安装包与元数据哈希，上传草稿附件并核对，最后一次请求正式发布并设为 latest。正式发布成功后立即结束，不拉取 latest 或下载复验。不覆盖既有正式版本。

完整应用源码见匹配版本的 source.zip；上游动态链接组件版本、许可与源码入口见 THIRD-PARTY-NOTICES.txt 和 licenses 目录。首版未进行 Windows Authenticode 代码签名，发布附件使用 SHA-256 校验。
