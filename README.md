# Principia

Principia 是一款面向个人科研与学术写作的桌面工作台，支持本地多智能体协作、LaTeX 论文与内嵌绘图、从零方向探索、实验管理、项目标书撰写、独立审稿（剥壳拆解与证据硬账核查）和科研周报。本仓库用于分发安装包和提供应用内更新。

## [下载最新版](https://github.com/YZK-mini/principia-releases/releases/latest)

只需下载与电脑对应的一个安装包。已安装的用户也可以在「设置中心 → 版本与自动更新」中检查更新。

| 系统 | 安装包文件名 | 安装方式 |
| --- | --- | --- |
| Windows 10 / 11 x64 | `Principia_<版本>_x64-setup.exe` | 运行安装程序 |
| macOS 11+ · Apple Silicon（M 系列） | `Principia_<版本>_arm64.dmg` | 打开镜像，将 Principia 拖入「应用程序」 |

Mac 用户可在「 → 关于本机」查看芯片或处理器。自 **v0.8.8** 起仅提供 **Apple Silicon（M 系列）** 安装包；Intel Mac 已停止提供新版本安装包，原有已安装版本可继续使用。

## 校验和更新

- 每个版本的 `SHA256SUMS.txt` 列出了安装包的 SHA-256。请在下载目录中核对同名文件的校验值。
- Windows 可在 PowerShell 运行 `Get-FileHash .\Principia_*_x64-setup.exe -Algorithm SHA256`；macOS 可在终端运行 `shasum -a 256 Principia_*_arm64.dmg`。
- Mac 版采用 ad-hoc 签名，尚未经过 Apple 公证。首次打开若受阻，请先确认来源和校验值一致，再到「系统设置 → 隐私与安全性」中允许打开，或对已确认可信的应用在终端执行 `xattr -cr /Applications/Principia.app`。替换旧版前请保存工作并退出应用。