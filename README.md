# Hyproxy 客户端下载

在 [Releases](https://github.com/HyproxyNet/Hyproxy-Releases/releases) 中选择版本，展开 **Assets**，下载与设备匹配的安装包。首个版本发布后即可下载。

| 系统 | 处理器架构 | 文件格式 |
| --- | --- | --- |
| Android | ARM64、ARMv7、x86_64、通用版 | APK |
| Windows | x64、ARM64 | EXE 安装版、ZIP 便携版 |
| macOS | Intel、Apple 芯片 | DMG |
| Linux | x64、ARM64 | DEB、RPM、AppImage |

文件名中的 `amd64` 对应 Intel 或 AMD 的 x86_64 处理器，`arm64` 对应 64 位 ARM 处理器。Android 用户如不确定设备架构，可选 `universal` 通用版。

## 校验下载文件

在同一版本的附件中下载以 `SHA256SUMS` 结尾的校验文件，将安装包的 SHA-256 与清单中同名文件的值进行比较。如果不一致，请重新下载。

- Windows PowerShell 使用 `Get-FileHash -Algorithm SHA256 "安装包文件名"`。
- macOS 使用 `shasum -a 256 "安装包文件名"`。
- Linux 使用 `sha256sum "安装包文件名"`。

本仓库用于分发安装包。客户端基于 FlClash 修改，版本对应的源代码获取方式见各版本发布说明。GitHub 自动生成的本仓库压缩包仅含下载说明。
