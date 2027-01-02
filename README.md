# 安课 Releases

- **安课助手 Pro（在线更新版）**：使用独立清单 `pro_latest.json` 与 `pro-*` 标签的 Release 更新；程序内点右上角「检查更新」或运行 `pro_updater.py --gui` 即可自动升级，不影响旧版 `安课.exe` 更新。

- **安课助手 Pro（在线更新版）**：使用独立清单 `pro_latest.json` 与 `pro-*` 标签的 Release 更新；程序内点右上角「检查更新」或运行 `pro_updater.py --gui` 即可自动升级，不影响旧版 `安课.exe` 更新。

- **安课助手 Pro（在线更新版）**：使用独立清单 `pro_latest.json` 与 `pro-*` 标签的 Release 更新；程序内点右上角「检查更新」或运行 `pro_updater.py --gui` 即可自动升级，不影响旧版 `安课.exe` 更新。

- **安课助手 Pro（在线更新版）**：使用独立清单 `pro_latest.json` 与 `pro-*` 标签的 Release 更新；程序内点右上角「检查更新」或运行 `pro_updater.py --gui` 即可自动升级，不影响旧版 `安课.exe` 更新。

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

### Pro v2.1.1（安课助手 Pro 独立更新线）
- 修复验证码弹窗处于「连接已更新，请重新连接后继续」（无图板）时看门狗空转卡课的问题：自动识别并点击「重新连接」出新图后再过滑块/点选，连续重连设上限防狂点
- 抓包进程改由主程序独立托管：启动前自动清理残留的安课 run_mitmdump 孤儿进程，不再静默沿用外部进程，保证停止/退出/升级时干净释放端口与代理
- 支持 --autostart 参数启动即自动进入抓包托管；在线升级重启时若原本在抓包会自动恢复抓包托管；静默检查更新不再弹确认框
- 在线更新备份改为存放在各自目录 _update_backup（按毫秒+序号防冲突，最多保留最近 5 份），避免不同安装目录在临时目录串备份
- 发布脚本改为先推送 pro_latest.json 再创建 Release，使 pro-v* 标签精确指向包含本次清单的提交
- 更新清单：`pro_latest.json`（与旧版 `latest.json` 隔离）
- SHA256: `cfd9ec246ff020c1dde852f4d9636921a38db4a181e77a9a533c800e6d529e50`

### Pro v2.1.2（安课助手 Pro 独立更新线）
- 包含 v2.1.1 全部改进：验证码「重新连接」死循环自动恢复、抓包 mitmdump 独立托管、--autostart 自动抓包与升级重启自动恢复、更新备份按目录隔离限留 5 份
- 修复 PowerShell 查询进程命令行时管道默认 GBK 编码导致中文安装路径变成乱码、从而主进程按目录检测与残留 mitmdump 识别失效的问题：改用 WQL 服务端过滤 + 强制 UTF8 输出编码
- 发布脚本自动为本地克隆仓库补设 git 作者信息（仅仓库本地配置，沿用上次提交作者），避免新克隆发布库首次提交失败
- 更新清单：`pro_latest.json`（与旧版 `latest.json` 隔离）
- SHA256: `fb9f7f48840cbf49b33b040829a9977531fe70b50913d6f8aeab8017cdbfb9e3`

### Pro v2.2.0（安课助手 Pro 独立更新线）
- 新增「录制队列」：界面打开录制队列窗口，一键读取当前课程目录，勾选课时后按勾选顺序自动切课录制
- 看门狗支持按队列切课：currentLessonId 定位当前课时、播完自动判定、切课冷却与失败重试、队列进度回传界面
- 补全发布包：lesson_queue.py / get_video_list.py 一并打包；pro_updater 打包环境下按 exe 所在目录定位
- 更新清单：`pro_latest.json`（与旧版 `latest.json` 隔离）
- SHA256: `59e285a3407d2aa8a12fce920e24f7594e1a8f3106fd833a03ba9cfe16580d6d`

### Pro v2.3.0（安课助手 Pro 独立更新线）
- 支持 QQ 小程序：配合 First 新增的 QQNT WMPF 20143 偏移配置（addresses.20143.json）与多目标注入，Pro 的抓包 / 看门狗 / 录制队列 / 自动合成在 QQ 小程序上同样可用
- 版本号 v2.3.0（v2.2.0 + QQ 小程序支持），本地 version.json / dist / pro_latest.json / Release 资产 / README 全部同步
- 更新清单：`pro_latest.json`（与旧版 `latest.json` 隔离）
- SHA256: `ade1237acb4612664cd5453197fe1949823d8b3bb6ba3f123ac5e08cd32284cc`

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
