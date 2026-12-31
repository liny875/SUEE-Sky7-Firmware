<h1 align="center">SUEE Sky 7</h1>

<p align="center">在桌面长屏上看同步歌词、动态壁纸和实时电脑性能。</p>

<p align="center">
  <img alt="SUEE HUB v0.9.24" src="https://img.shields.io/badge/HUB-v0.9.24-87E8F2?style=flat-square&amp;labelColor=222B35">
  <img alt="Windows 10 / 11 x64" src="https://img.shields.io/badge/Windows-x64-87E8F2?style=flat-square&amp;labelColor=222B35">
  <img alt="LCD · 1920 × 462" src="https://img.shields.io/badge/LCD-1920_%C3%97_462-87E8F2?style=flat-square&amp;labelColor=222B35">
</p>

<p align="center">
  <a href="#快速上手">快速上手</a>　·　<a href="#常见问题">常见问题</a>　·　<a href="AI-PROMPTS.md">自制页面</a>　·　<a href="README.en.md">English</a>
</p>

## 下载 SUEE HUB

**v0.9.24** · Windows 10/11 x64 · 46.4 MiB · 无需刷机

| 下载站 | 安装包 | 校验文件 |
| :--- | :--- | :--- |
| **Gitee** 国内推荐 | **[下载 ZIP ↓](https://gitee.com/linywkb/suee-sky7-firmware/releases/download/hub-v0.9.24/SUEE-HUB-v0.9.24-windows-x64.zip)** | [SHA-256](https://gitee.com/linywkb/suee-sky7-firmware/releases/download/hub-v0.9.24/SHA256SUMS.txt) |
| GitHub 备用 | [下载 ZIP ↓](https://github.com/liny875/SUEE-Sky7-Firmware/releases/download/hub-v0.9.24/SUEE-HUB-v0.9.24-windows-x64.zip) | [SHA-256](https://github.com/liny875/SUEE-Sky7-Firmware/releases/download/hub-v0.9.24/SHA256SUMS.txt) |

下载同一行的两个文件。也可在 [Gitee 发行版](https://gitee.com/linywkb/suee-sky7-firmware/releases) 或 [GitHub Releases](https://github.com/liny875/SUEE-Sky7-Firmware/releases) 查看历史版本。本版请选 `SUEE-HUB-v0.9.24-windows-x64.zip`。仓库的源码压缩包里没有安装程序。

> **从旧版升级？** 先从托盘退出 HUB，备份 `%LOCALAPPDATA%\SUEE HUB`，保留旧程序目录。新版请解压到新目录。

## 快速上手

1. **校验文件**　在下载目录打开 PowerShell，运行下面的命令。将结果与 `SHA256SUMS.txt` 对照，大小写不影响结果。若不一致，请停止安装并重新下载。

   ```powershell
   (Get-FileHash -Algorithm SHA256 -LiteralPath ".\SUEE-HUB-v0.9.24-windows-x64.zip").Hash
   ```

2. **解压并启动**　完整解压到可写的新文件夹，预留 650 MB。双击 `SUEE HUB.exe`，确认后将从 PyPI 下载约 108 MiB 组件。无需另装 Python，之后可以离线启动。
3. **连接长屏**　用支持数据传输的 USB 线接入 Sky 7，点击「连接设备」。
4. **应用画面**　选择下方任一模式，在电脑上预览，调整亮度和方向。满意后点击「应用到 Sky 7」，副屏才会切换。

| 想看什么 | 在 HUB 里选择 |
| :--- | :--- |
| 随音乐滚动的歌词 | **天际歌词**，选择歌词预设和逐字变色效果 |
| 桌面长屏上的动态背景 | **动态壁纸**，预览画面在长屏上的构图 |
| CPU、内存等实时数据 | **性能监控**，选择「东京夜雨」等主题 |
| 自己设计的时钟或仪表盘 | **扩展中心 → AI 创作**，试用[冰湖时钟示例](AI-PROMPTS.md) |

## 常见问题

**为什么解压后找不到 EXE？**

确认下载的是上表的 Windows 安装包。完整解压后打开 `SUEE HUB` 文件夹，程序与 `使用说明.txt` 在同一层。

**首次启动无法下载组件怎么办？**

在能联网的电脑上，按 `components.json` 里的链接下载三个原始 `.whl` 文件。保留文件名，放进与 `SUEE HUB.exe` 同级的 `wheels` 文件夹，再启动并确认。详细步骤见包内 `使用说明.txt`。

**怎样检查更新或退回旧版？**

在「更多选项 → 版本与下载」手动检查。HUB 只读取 Gitee 和 GitHub 的公开发行列表，不会自动安装。需要回退时，从托盘退出新版，再从保留的旧目录启动原程序。

**需要更新 Sky 7 固件吗？**

本版仅更新电脑软件，暂无公开固件或恢复包。8 MiB 与 16 MiB 主板的固件不能混用。将来如需升级，请先核对主板丝印和对应发行说明。写入时保持 USB 供电，避免拔线、关机或休眠。若中断，按该版本的恢复说明处理。

**哪些功能会使用我的数据？**

启用联网补词时，HUB 可能向对应音乐平台发送歌曲 ID、歌名和歌手。Python 扩展以当前用户权限运行，请先审核代码。只想改画面时，可以使用 JSON 页面。

---

**社区创作**　欢迎[用 AI 制作页面和扩展](AI-PROMPTS.md)，也欢迎自行开发固件或修改 HUB。社区作品请标明作者、版本和适配硬件。本仓库提供官方成品与说明，暂不提供项目源码。
