# 安课 Releases

- **安课助手 Pro（在线更新版）**：使用独立清单 `pro_latest.json` 与 `pro-*` 标签的 Release 更新；程序内点右上角「检查更新」或运行 `pro_updater.py --gui` 即可自动升级，不影响旧版 `安课.exe` 更新。

**安课**课程视频抓取工具（微信小程序被动抓包 + 合成 MP4）的公开更新源，只存放发布包与更新清单，不含源码。

- 下载：[Releases](../../releases) 最新版本，解压后运行 `安课.exe`（同目录 `AnKeUpdater.exe` 为在线更新程序）。
- 在线更新：双击 `AnKeUpdater.exe` 打开界面，或命令行 `AnKeUpdater.exe --check` / `AnKeUpdater.exe`。程序读取本库 `latest.json`，下载后校验 SHA256 再覆盖安装目录，并保留 `data/` 抓包数据。
- 更新清单：`latest.json`（版本 / 下载地址 / SHA256 / 大小 / 更新说明）。

### Pro v2.1.0（安课助手 Pro 独立更新线）
- 新增在线更新：界面右上角「检查更新」一键检测、下载、SHA256 与语法校验、自动备份回滚、保留 config.json / captcha_ai.json，安装后可一键安全重启生效
- 新增独立更新器 pro_updater.py 与「在线更新.bat」，不开主程序也能更新；更新通道使用 pro_latest.json 与 pro-v* 标签，不影响旧版安课 v1.x 更新源
- 修复看门狗验证码分支把 self._log 误写为 self.on_log(..., sig=...) 导致自动过验证码报 unexpected keyword argument 'sig' 的问题
- 启动脚本自动检测并安装缺失 Python 依赖（mitmproxy / websockets / pillow / numpy / imageio-ffmpeg），支持新电脑解压即用与一键创建桌面快捷方式
- 更新清单：`pro_latest.json`（与旧版 `latest.json` 隔离）
- SHA256: `4c5ccccd492d7fc47ee72714a87ed175d3e35ce6037038bab251d2820a52e358`

## 更新说明

### v1.0.8
- 内置 AI 验证码识别（OpenRouter 视觉模型 `deepseek/deepseek-v4.1-flash-1214`）：
  - 点选图形（「真人交互验证」：按上方图形顺序，在下方依次点选）→ 截图 → 视觉模型返回坐标 → CDP 逐点点选
  - 滑块 → numpy 边缘列投影找缺口 → 人类化轨迹拖动
  - 配置：`data/captcha_ai.json`（`key` / `base` / `model`），也可用环境变量 `CAPTCHA_AI_KEY` / `CAPTCHA_AI_BASE` / `CAPTCHA_AI_MODEL` 覆盖
  - 提示词带截图真实像素尺寸，模型返回坐标按图尺寸裁剪
  - 弹窗文本自动提炼成题目 hint（只取含「验证/图形/点选/依次」等字样的行）
- 看门狗 `_resume_worker`：自动恢复播放前先查验证码，有就处理完直接返回
- 修复（v1.0.7 起）：冻结版 exe 子进程派发——点「开始抓包」不再弹第二个窗口；`mitmdump` 端口/addon 生效；「合成 MP4」走 `build_mp4`
- 提示：CDP 链路依赖 First（`First-main/main.py`，端口 62000）；用前先起 First 并重新打开一次小程序
- SHA256: `bc889ef4618e6a89b4037227058599fba7e571d13d9886c0fb81fec60620e05b`

### v1.0.7
- 新增 `captcha_solver.py`：播放时弹「滑动 / 点选」验证码的自动处理
  - 链路：CDP 探测弹窗 → 截图 → 识别 → 人类化轨迹拖动 / 点选 → 复核是否通过
  - 滑块：缺口边缘列投影自动定位（只用 numpy + Pillow，不依赖 cv2）
  - 点选：接 OpenAI 兼容视觉模型（`CAPTCHA_AI_KEY` / `CAPTCHA_AI_BASE` / `CAPTCHA_AI_MODEL`）；没配 key 时退回 ddddocr
  - 看门狗 `_resume_worker` 在自动恢复播放前先查验证码，有就处理完直接返回
  - 可单独调：`python captcha_solver.py --probe`（只看不点）/ `CAPTCHA_DRY=1`（只算不点）
- 版本号 v1.0.5 → v1.0.6，发布包同步更新
- SHA256: `38591f667e50cdbdb90e44d590fb900a92746f0b8bfb385b3c04377931676bc4`

### v1.0.6
- 新增 `captcha_solver.py`：播放时弹「滑动 / 点选」验证码的自动处理
  - 链路：CDP 探测弹窗 → 截图 → 识别 → 人类化轨迹拖动 / 点选 → 复核是否通过
  - 滑块：缺口边缘列投影自动定位（只用 numpy + Pillow，不依赖 cv2）
  - 点选：接 OpenAI 兼容视觉模型（`CAPTCHA_AI_KEY` / `CAPTCHA_AI_BASE` / `CAPTCHA_AI_MODEL`）；没配 key 时退回 ddddocr
  - 看门狗 `_resume_worker` 在自动恢复播放前先查验证码，有就处理完直接返回
  - 可单独调：`python captcha_solver.py --probe`（只看不点）/ `CAPTCHA_DRY=1`（只算不点）
- 版本号 v1.0.5 → v1.0.6，发布包同步更新
- SHA256: `f34bbf3be56edbe97da56359eb38678b049cb7a9cbcd62e0bd91a37cd3adef4b`

### v1.0.5
- 安课课程视频抓取工具 v1.0.5（AnKe 抓取 GUI + 合成 MP4 + 自动恢复播放 + 托盘）。
- `AnKeUpdater.exe` 在线更新器：检查更新、强制更新、校验 SHA256、更新后自动重启。
- 发布包内置 mitmproxy、imageio-ffmpeg、tkinter 等运行时，解压即用。
- SHA256: `fc9fd3f6c7ff21f223ea266f957d47f62d0b6ab4405e390e4e008d4b963b7c74`
