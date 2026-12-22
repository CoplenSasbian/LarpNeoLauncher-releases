# LarpNeoLauncher Releases

本仓库仅托管 **LarpNeoLauncher** 的 Windows 下载文件（安装版和便携版），不包含启动器源代码、游戏核心或游戏本体。

## 下载 v1.4.5

- [Windows 安装版 · LarpNeoLauncher-1.4.5-Setup.exe](https://github.com/CoplenSasbian/LarpNeoLauncher-releases/releases/download/v1.4.5/LarpNeoLauncher-1.4.5-Setup.exe)（约 58.7 MiB）
- [Windows 便携版 · LarpNeoLauncher-1.4.5-portable-win-x64.zip](https://github.com/CoplenSasbian/LarpNeoLauncher-releases/releases/download/v1.4.5/LarpNeoLauncher-1.4.5-portable-win-x64.zip)（约 58.1 MiB）
- [SHA256SUMS.txt](https://github.com/CoplenSasbian/LarpNeoLauncher-releases/releases/download/v1.4.5/SHA256SUMS.txt)

| 文件 | SHA-256 |
| --- | --- |
| LarpNeoLauncher-1.4.5-Setup.exe | `b765b7ddf2c3205b82a850ea733e5e559b4370e9d8d13bd3e86e687bb2092562` |
| LarpNeoLauncher-1.4.5-portable-win-x64.zip | `06883cb4a9cce0a5831fda89d1b7586d006953e37530c3bc8851dbe60fb8964a` |

## 第一次运行

- 安装版无需管理员权限，默认安装到当前用户目录；便携版解压后运行 `LarpNeoLauncher.exe`。
- 分发包里只有启动器和 README，不包含游戏核心、运行库、存档或配置。
- 首次启动会自动打开 **初始设置向导**：选择官方 NVIDIA 或 AMD 核心包 → 下载核心 → 按显卡补齐运行库 → 选择包含 `game_scarlett_master.exe` 的游戏目录 → 完成并开始游戏。
- 运行核心下载或补运行库时需要联网；所有组件都从各自官方发布地址获取并校验 SHA-256。

## 校验下载

PowerShell：

```powershell
Get-FileHash .\LarpNeoLauncher-1.4.5-Setup.exe -Algorithm SHA256
Get-FileHash .\LarpNeoLauncher-1.4.5-portable-win-x64.zip -Algorithm SHA256
```

摘要应与上表或 Release 附带的 `SHA256SUMS.txt` 一致。若下载文件校验不符，请不要运行并重新下载。
