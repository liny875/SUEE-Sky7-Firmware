<h1 align="center">SUEE Sky 7</h1>

<p align="center">Synced lyrics, animated wallpapers and live PC stats on one wide USB display.</p>

<p align="center">
  <img alt="SUEE HUB v0.9.24" src="https://img.shields.io/badge/HUB-v0.9.24-87E8F2?style=flat-square&amp;labelColor=222B35">
  <img alt="Windows 10 / 11 x64" src="https://img.shields.io/badge/Windows-x64-87E8F2?style=flat-square&amp;labelColor=222B35">
  <img alt="LCD · 1920 × 462" src="https://img.shields.io/badge/LCD-1920_%C3%97_462-87E8F2?style=flat-square&amp;labelColor=222B35">
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> · <a href="#faq">FAQ</a> · <a href="AI-PROMPTS.md">Custom pages (中文)</a> · <a href="README.md">简体中文</a>
</p>

## Download SUEE HUB

**v0.9.24** · Windows 10 / 11 x64 · 46.4 MiB · No firmware update required

| Mirror | Package | Checksum |
| :--- | :--- | :--- |
| **Gitee** (China) | **[ZIP ↓](https://gitee.com/linywkb/suee-sky7-firmware/releases/download/hub-v0.9.24/SUEE-HUB-v0.9.24-windows-x64.zip)** | [SHA-256](https://gitee.com/linywkb/suee-sky7-firmware/releases/download/hub-v0.9.24/SHA256SUMS.txt) |
| GitHub | [ZIP ↓](https://github.com/liny875/SUEE-Sky7-Firmware/releases/download/hub-v0.9.24/SUEE-HUB-v0.9.24-windows-x64.zip) | [SHA-256](https://github.com/liny875/SUEE-Sky7-Firmware/releases/download/hub-v0.9.24/SHA256SUMS.txt) |

Get both files from the same row. For release notes and previous versions, visit [Gitee](https://gitee.com/linywkb/suee-sky7-firmware/releases) or [GitHub](https://github.com/liny875/SUEE-Sky7-Firmware/releases). Choose `SUEE-HUB-v0.9.24-windows-x64.zip` under `hub-v0.9.24`. The generated source archives contain no application.

> **Upgrading?** Quit HUB from the system tray, back up `%LOCALAPPDATA%\SUEE HUB` and keep the old program folder. Extract the new version separately.

## Quick start

1. **Verify the ZIP.** Open PowerShell in your download folder and run the command below. Compare the result with `SHA256SUMS.txt`, ignoring letter case. If they differ, stop and download the package again.

   ```powershell
   (Get-FileHash -Algorithm SHA256 -LiteralPath ".\SUEE-HUB-v0.9.24-windows-x64.zip").Hash
   ```

2. **Extract and launch.** Extract all files to a new writable folder with 650 MB free. Run `SUEE HUB.exe`. On first launch, approve the download of about 108 MiB of components from PyPI. You can then start offline. No separate Python installation is required.
3. **Connect the display.** Plug in Sky 7 with a USB data cable and select **连接设备** (Connect device).
4. **Apply a layout.** Choose a mode below and preview it on your PC. Adjust brightness and orientation. The display switches when you select **应用到 Sky 7** (Apply to Sky 7).

| What to display | Where to start in HUB |
| :--- | :--- |
| Synced lyrics | **天际歌词** · Choose a preset and toggle word highlighting. |
| Animated wallpaper | **动态壁纸** · Preview the crop on the wide display. |
| Live CPU and memory usage | **性能监控** · Try the Tokyo Night Rain theme. |
| A custom clock or dashboard | **扩展中心 → AI 创作** · Try the [clock example](AI-PROMPTS.md) in Chinese. |

## FAQ

**Where is the executable?**

Check that you downloaded the Windows ZIP above. Extract the entire archive and open the `SUEE HUB` folder. The executable is next to `使用说明.txt`.

**Can I set up HUB offline?**

On a connected computer, use the links in `components.json` to download all three original `.whl` files. Keep their names and put them in a `wheels` folder next to `SUEE HUB.exe`. Launch HUB and confirm setup. The package includes detailed instructions in `使用说明.txt`.

**How do I check for updates or roll back?**

Open **更多选项 → 版本与下载** (More options → Versions and downloads). A manual check reads the public Gitee and GitHub release lists. It never installs an update automatically. To roll back, quit the new version from the tray and run the old copy from its original folder.

**Do I need to flash Sky 7?**

This release updates the desktop app only. No public firmware or recovery package is available yet. Never mix 8 MiB and 16 MiB firmware. For future updates, check the board markings and release instructions first. Keep USB power connected and prevent shutdown or sleep during flashing. If interrupted, follow the recovery instructions for that release.

**What data can HUB and extensions access?**

Online lyrics lookup may send the song ID, title and artist to the music provider. Python extensions run with your user permissions. Review their code before running them. For display-only layouts, use JSON pages.

---

**Community projects** · See the [AI prompts and sample layouts](AI-PROMPTS.md) in Chinese. You can develop your own firmware or modify HUB. Identify the author, version and supported hardware of community builds. This repository provides official downloads and guides. Project source code is currently unavailable.
