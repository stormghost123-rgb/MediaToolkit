# 短视频工具箱 MediaToolkit

Windows 一站式短视频工具：下载 · 直播录制 · 格式转换。  
界面简洁，支持 **GitHub 一键检查更新**。

[![Release](https://img.shields.io/github/v/release/stormghost123-rgb/MediaToolkit?style=flat-square)](https://github.com/stormghost123-rgb/MediaToolkit/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/stormghost123-rgb/MediaToolkit/total?style=flat-square)](https://github.com/stormghost123-rgb/MediaToolkit/releases)

---

## 下载

到 **Releases** 下载最新版：

**https://github.com/stormghost123-rgb/MediaToolkit/releases/latest**

| 文件 | 说明 |
|------|------|
| **MediaToolkit-Portable.zip** | 推荐。绿色便携包（含 ffmpeg），解压即用 |
| MediaToolkit-OneClick.zip / MediaToolkit.exe | 单文件版，体积更小，首次运行会自解压 |

> 系统要求：Windows 10 / 11 64 位。无需安装 .NET（自包含发布包）。

---

## 快速使用

1. 解压 `MediaToolkit-Portable.zip`
2. 双击 `MediaToolkit.exe`
3. 三个标签页：

| 页面 | 功能 |
|------|------|
| **下载** | 粘贴抖音 / B站 / 快手链接（支持多行批量），选画质后下载 |
| **直播** | 添加直播间链接，多路录制（建议本机已装 Python + streamget） |
| **转换** | 视频/音频转码、改分辨率、码率等（依赖 tools 内 ffmpeg） |

- 保存路径可改，程序会**记住**你上次的目录  
- 右上角 **检查更新** 可自动下载新版本并覆盖重启  

---

## 功能一览

- 抖音分享链接 / 短链解析，多画质、多线程下载  
- B站、快手基础解析下载  
- 直播多任务录制  
- 常见格式转换（MP4 / MKV / MP3 等）  
- 暗色界面，路径与线程数本地记忆  
- GitHub Releases 自动更新  

---

## 更新

1. 打开软件 → 右上角 **检查更新**  
2. 有新版本时按提示 **立即更新**（自动下载 → 关闭程序 → 覆盖 → 重启）  
3. 也可到 [Releases](https://github.com/stormghost123-rgb/MediaToolkit/releases) 手动下载  

启动后约 2 秒会静默检查更新（可在 `config/settings.json` 里关闭 `autoCheckUpdate`）。

---

## 常见问题

**Q：抖音解析失败？**  
重试一次；确认链接完整；网络需能访问抖音。

**Q：下载变慢 / 中途失败？**  
「线程」可试 **8**（快）或 **1**（稳）；失败后支持续传。

**Q：直播录不上？**  
需本机 Python，并安装：`pip install streamget`。录制依赖 `tools\ffmpeg.exe`。

**Q：检查更新失败？**  
需能访问 GitHub；也可到 Releases 页手动下最新包。

**Q：配置会丢吗？**  
自动更新会保留 `config` 与 `downloads`，不会清空你的设置和已下文件。

---

## 目录说明（便携包）

```
MediaToolkit/
├── MediaToolkit.exe     # 主程序
├── tools/
│   └── ffmpeg.exe       # 转换 / 录制用
├── config/              # 运行后生成：设置（保存路径等）
└── downloads/           # 默认下载目录
```

---

## 开发者

源码基于 **.NET 8 + WPF**。

```bat
git clone https://github.com/stormghost123-rgb/MediaToolkit.git
cd MediaToolkit
dotnet build -c Release
dotnet run --project src\MediaToolkit.App -c Release
```

打包（需自备 `tools\ffmpeg.exe`）：

```bat
pack.bat
```

发版到 GitHub（可选 [GitHub CLI](https://cli.github.com/)）：

```powershell
.\publish-release.ps1 -Version 1.0.2 -Notes "更新说明"
.\publish-release.ps1 -Version 1.0.2 -Push -Notes "更新说明"
```

更多说明见 [UPDATE.md](UPDATE.md)。

---

## 免责声明

本工具仅供学习与个人备份使用。请遵守各平台服务条款与相关法律法规，勿用于未授权的商业传播。下载内容版权归原作者所有。

---

## License

按仓库内 LICENSE 文件为准（若未添加可自行补充，例如 MIT）。
