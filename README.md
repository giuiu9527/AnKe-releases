# 安课 Releases

**安课**课程视频抓取工具（微信小程序被动抓包 + 合成 MP4）的公开更新源，只存放发布包与更新清单，不含源码。

- 下载：[Releases](../../releases) 最新版本，解压后运行 `安课.exe`（同目录 `AnKeUpdater.exe` 为在线更新程序）。
- 在线更新：双击 `AnKeUpdater.exe`，或命令行 `AnKeUpdater.exe --check` / `AnKeUpdater.exe`。程序启动时与手动检查都会读取本库 `latest.json`，下载后校验 SHA256 再覆盖安装目录，并保留 `data/` 抓包数据。
- 更新清单：`latest.json`（版本 / 下载地址 / SHA256 / 大小 / 更新说明）。

## 更新说明

### v1.0.5
- 安课课程视频抓取工具首个发布版（AnKe 抓取 GUI + 合成 MP4 + 自动恢复播放 + 托盘）。
- 附带 `AnKeUpdater.exe` 在线更新器：支持检查更新、强制更新、校验 SHA256、更新后自动重启。
- 发布包内置 mitmproxy、imageio-ffmpeg、tkinter 等运行时，解压即用。
- SHA256: `1aec870869bd02ec1d4a286284c872150a23b874bac77a6711adab91f00b99a7`