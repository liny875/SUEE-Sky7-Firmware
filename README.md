# SUEE Sky 7  ·  官方下载中心

用一块桌面长屏显示正在播放的歌词、动态壁纸和电脑性能。通过 USB 连接 Sky 7，在 Windows 上用 SUEE HUB 选择画面、调整亮度和方向。

[Gitee 国内下载](https://gitee.com/linywkb/suee-sky7-firmware/releases)　·　[GitHub 备用下载](https://github.com/liny875/SUEE-Sky7-Firmware/releases)　·　[AI 开发提示词与页面示例](AI-PROMPTS.md)　·　[English](README.en.md)

## SUEE HUB v0.9.24 · Windows 10/11 x64

请在 [Gitee 发行页](https://gitee.com/linywkb/suee-sky7-firmware/releases) 找到 `hub-v0.9.24`。若未显示该版本或附件，请用 [GitHub 下载本版](https://github.com/liny875/SUEE-Sky7-Firmware/releases/tag/hub-v0.9.24)。选择 **SUEE-HUB-v0.9.24-windows-x64.zip** 和 `SHA256SUMS.txt`，不要下载平台自动生成的源码包。

本次仅更新桌面软件，无需刷机。暂无公开固件或恢复包。

## 第一次使用

1. 校验 ZIP 后，将全部文件解压到可写的新目录，预留 650 MB。运行 `SUEE HUB.exe`，首次确认后从 PyPI 下载约 108 MiB 组件，以后可离线启动。无需另装 Python。网络受限时可按包内说明准备离线组件。
2. 用支持数据传输的 USB 线接上 Sky 7，打开 HUB，点击「连接设备」。
3. 选择「天际歌词」「动态壁纸」「性能监控」或「扩展中心」。预览满意后点击「应用到 Sky 7」。
4. 在支持版本检查的 HUB 中，打开「更多选项 → 版本与下载」查看公开版本。检查不会自动安装。仅在需要新功能或发行说明要求时更新固件。

启用联网补词时，HUB 可能向对应音乐平台发送歌曲 ID、歌名和歌手。版本检查只读取两个平台的公开发行列表。

## 安全更新

- 更新 HUB 前请备份 `%LOCALAPPDATA%\SUEE HUB`，从托盘退出旧版并保留原目录。需要回退时，完全退出新版后从原目录启动旧版。

- 每个版本的说明会列出适用范围和升级步骤。8 MiB 与 16 MiB 固件不能混用。无法确认板型时，请先核对主板丝印或联系维护者。
- 下载后可在 PowerShell 运行 `Get-FileHash -Algorithm SHA256 -LiteralPath "文件路径"`，将结果与该版本的校验清单比对。结果不同请停止安装。
- 写入期间请保持 USB 供电，避免拔线、关机或休眠。升级中断后，请按该版本的恢复说明处理。

## 自己做一个页面

打开[AI 开发提示词](AI-PROMPTS.md)，复制「冰湖时钟」示例到「扩展中心 → AI 创作」，无需刷机即可试用。Python 扩展具有本机用户权限，请只运行审核过的代码。

欢迎自行开发固件、修改 HUB。社区版本请标明作者、版本和适配硬件。这个仓库提供官方成品与使用说明，暂不提供项目源码。
