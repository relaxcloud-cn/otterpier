<p align="center"><img src="images/mark.svg" width="96" alt="OtterPier"></p>
<h1 align="center">OtterPier 水獭码头</h1>
<p align="center">三款解决具体麻烦的小工具：备份、找文件、让电脑别睡。<br><a href="README.en.md">English</a> · <a href="https://www.otterpier.com/">官网</a> · <a href="https://otterpier.relaxcloud.cn/">国内站</a> · <a href="https://www.otterpier.com/downloads/">下载</a> · <a href="https://www.otterpier.com/guides/">使用指南</a></p>

| 你遇到的麻烦 | 用哪款 | 支持平台 | 免费能做什么 |
| --- | --- | --- | --- |
| 手机或电脑坏了，照片怎么办 | [归港 ArmoredVehicle](https://www.otterpier.com/armoredvehicle/) | Windows、macOS、Android | 定时备份到自己的 NAS 或服务器，不限容量 |
| 文件在哪块没插上的硬盘里 | [寻獭 OtterSeek](https://www.otterpier.com/otterseek/) | Windows、macOS | 离线搜文件名和路径，也能搜 PDF、Office 正文 |
| 合盖或锁屏后，任务停了 | [醒獭 OtterWake](https://www.otterpier.com/otterwake/) | macOS、Windows | Mac 合盖、Windows 锁屏后继续运行，低电量自动停止 |

macOS 版需要 Apple 芯片，Windows 版为 x64，Android 版需要 Android 10 或更高版本的 ARM64 手机。

## 归港：把照片和文件备份到自己的 NAS

![归港的增量备份界面](images/armoredvehicle.zh-CN.webp)

- 备份到 SMB、S3 兼容存储、SFTP、WebDAV、FTPS、FTP，群晖、威联通、绿联、飞牛和 TrueNAS 都可以通过 SMB 连接。
- 首次备份完成后，只传新增和修改过的文件。手机上误删的照片，备份里默认保留。
- 备份在目标里保持原来的文件夹结构，不装归港也能直接打开。

指南：[怎么通过 SMB 把 Android 手机照片备份到 NAS](https://www.otterpier.com/guides/android-backup-to-nas/)

## 寻獭：硬盘没接，也能查到文件在哪

![寻獭搜索离线硬盘](images/otterseek.zh-CN.webp)

- 每块硬盘接一次、索引一次，之后拔掉也能搜到文件名、所在硬盘和目录。
- 可以提前保存离线预览。打开原件仍需接回硬盘。

指南：[移动硬盘没接上，怎么查文件在哪块盘](https://www.otterpier.com/guides/search-offline-hard-drives/)

## 醒獭：合盖、锁屏，任务继续跑

![醒獭保持清醒](images/otterwake.zh-CN.webp)

- 编译、下载、命令行里的 AI 任务在 Mac 合盖或 Windows 锁屏后继续运行。
- 可以设定时限，电量过低或机器过热时自动恢复休眠。

指南：[用 Claude Code 或 Codex 跑长任务，怎么防止电脑休眠](https://www.otterpier.com/guides/claude-code-prevent-sleep/)

## 下载和安装

安装包只在[官网下载页](https://www.otterpier.com/downloads/)和[国内站下载页](https://otterpier.relaxcloud.cn/downloads/)提供，两处文件相同。国内打开官网较慢时请用国内站。官网下载页有 [SHA-256 校验值](https://www.otterpier.com/downloads/SHA256SUMS.txt)和[版本说明](https://www.otterpier.com/changelog/)。

目前 macOS 包尚未经过 Apple 公证，Windows 包尚未签名，首次打开时系统会提醒。Mac 上先双击一次，再到「系统设置 → 隐私与安全」点「仍要打开」；Windows 上点「更多信息 → 仍要运行」。Android 包已签名。

## 收费方式

基本功能免费，Pro 为可选付费，每款产品单独购买，有 45 天试用。免费与 Pro 的区别见[价格页](https://www.otterpier.com/pricing/)。

## 反馈

用中文或英文[提交 Issue](https://github.com/relaxcloud-cn/otterpier/issues) 都可以，也可以发邮件到 support@otterpier.com。请不要在 Issue 里贴密码、NAS 地址或含个人信息的日志。

> 本仓库只放产品说明和问题反馈，不含源代码。三款软件不是开源软件。© 2026 OtterPier
