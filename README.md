# Hyproxy 客户端下载

在 [Releases](https://github.com/HyproxyNet/Hyproxy-Releases/releases) 中选择版本，展开 **Assets**，下载与设备匹配的安装包。

| 系统 | 处理器架构 | 文件格式 |
| --- | --- | --- |
| Android | ARM64、ARMv7、x86_64、通用版 | APK |
| Windows | x64、ARM64 | EXE 安装版、ZIP 便携版 |
| macOS | Intel、Apple 芯片 | DMG |
| Linux | x64、ARM64 | DEB、RPM、AppImage |

文件名中的 `amd64` 对应 Intel 或 AMD 的 x86_64 处理器，`arm64` 对应 64 位 ARM 处理器。Android 用户如不确定设备架构，可选 `universal` 通用版。

## 校验下载文件

展开该版本发布说明中的「安装包 SHA-256」，将下载文件的 SHA-256 与同名文件的值进行比较。如果不一致，请重新下载。

- Windows PowerShell 使用 `Get-FileHash -Algorithm SHA256 "安装包文件名"`。
- macOS 使用 `shasum -a 256 "安装包文件名"`。
- Linux 使用 `sha256sum "安装包文件名"`。

本仓库用于分发安装包。客户端基于 FlClash 修改。GitHub 自动生成的本仓库压缩包仅含下载说明。
