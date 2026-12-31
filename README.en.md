# SUEE Sky 7 · Official downloads

[中文说明](README.md) · [Gitee releases](https://gitee.com/linywkb/suee-sky7-firmware/releases) · [GitHub releases](https://github.com/liny875/SUEE-Sky7-Firmware/releases)

Sky 7 is a USB desktop display for lyrics, animated wallpapers and PC performance data. SUEE HUB for Windows lets you preview each layout, apply it to the display and adjust brightness and orientation.

## SUEE HUB v0.9.24 · Windows 10/11 x64

Look for `hub-v0.9.24` on [Gitee](https://gitee.com/linywkb/suee-sky7-firmware/releases). If the files are missing, use [GitHub](https://github.com/liny875/SUEE-Sky7-Firmware/releases/tag/hub-v0.9.24). Download **SUEE-HUB-v0.9.24-windows-x64.zip** and `SHA256SUMS.txt`. Skip the generated source archives. This desktop release requires no flashing. No public firmware or recovery package is available yet.

1. Check the ZIP with PowerShell's `Get-FileHash -Algorithm SHA256` and compare it with the checksum file. Extract everything to a new writable folder with 650 MB free. Run `SUEE HUB.exe`. On first launch, approve the 108 MiB component download from PyPI or follow the offline instructions in the package. No separate Python installation is needed.
2. Connect Sky 7 with a USB data cable. Open SUEE HUB, connect the device, preview a layout and apply it.
3. Open the version and downloads menu to check public releases manually. HUB never installs them automatically. To roll back, quit the new version from the tray and restart the old copy. Back up `%LOCALAPPDATA%\SUEE HUB` before upgrading.

Online lyrics lookup may send the song ID, title and artist to the music provider. Never interchange 8 MiB and 16 MiB firmware.

[AI prompts and a sample clock page (Chinese)](AI-PROMPTS.md) are available for customization. A JSON page needs no firmware changes. Only run Python extensions you trust, as they run with your user permissions. Community builds should identify their authors and compatible hardware. Project source code is currently unavailable here.
