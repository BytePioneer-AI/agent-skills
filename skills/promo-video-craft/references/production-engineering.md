# 音画工程、渲染管线与环境避坑手册

> 在第 3–4 步（搭工程、配音、合成音轨、60fps 渲染、FFmpeg 封装与排查环境问题）时查阅本文件。

## 1. 推荐工程结构与单一真相源

每个视频建立独立工程目录（不覆盖旧工程），共享底层工具与 `node_modules`（可用软链复用大型 Remotion + Chromium 依赖，避免每个工程重复安装几百 MB）：

```text
<video-project>/
├── src/
│   ├── timeline.ts       # 单一真相源：FPS、总帧数、每场起止、字幕与音效 cue 点
│   ├── cues.ts           # 导出 cues.json 的轻量脚本
│   ├── Root.tsx          # Remotion 根入口（含 FilmSub 子帧组合）
│   └── scenes/           # 本条全新的场景组件（严禁照搬旧片骨架）
├── audio/
│   ├── script.json       # 口播文本、音色与英文导演提示词
│   ├── vo_raw.wav        # 原始 TTS 输出
│   ├── vo_48k.wav        # 标准化 48kHz 单声道口播
│   ├── cues.json         # 由 timeline.ts 导出的音频触发点
│   ├── soundtrack.py     # 纯 numpy 作曲 + Foley + 闪避 + 混音脚本
│   └── mix_master.wav    # EBU R128 -14.0 LUFS 最终立体声母带
└── scripts/
    ├── render.mjs        # 支持 --picture-only / --mux-only / --reuse-sub 断点续跑
    └── check_sync.py     # 校验画面 cue 与音频能量峰的时间差（≤ 2ms）
```

**为什么必须单一真相源**：如果在 React 里手写帧号、又在 Python 音频脚本里手写秒数，改一次节奏就会导致鼓点和切场全面错位。把所有时间节点收敛在 `timeline.ts`，脚本自动生成 `cues.json` 喂给 `soundtrack.py`，改一处全链路同步。

### 物理时间引擎基座（`src/lib.ts` 标准原语）
高质量动效与“僵硬线性滑动”的分水岭在于底层时间数学。每个项目应内置统一的物理时间模块：
- **浮点子帧时间 `useT()`**：把 `useCurrentFrame()` 映射为带快门偏移的连续浮点帧，并用 `Math.max(0, ...)` 防第 0 帧子采样下溢为负值。
- **牛顿迭代贝塞尔 `bezier(x1, y1, x2, y2)`**：内置快出慢停的 Apple 减速曲线 `cubic-bezier(0.16, 1, 0.3, 1)` 与对称镜头推拉 `cubic-bezier(0.65, 0, 0.35, 1)`。
- **解析阻尼弹簧 `spring(t, {stiffness, damping, mass})`**：默认临界阻尼（`damping = 2 * sqrt(k * m)`），杜绝廉价橡皮糖回弹。
- **切点强制对齐 BPM 整拍**：所有主场景切点统一校准到背景节拍的整拍（如 120 BPM 下对齐 `0.5s` 整数倍），不要盲从草稿里落在拍子缝隙上的零散秒数。

---

## 2. 单人自然中文配音与波形对齐

### 生成规范
- **优先自然神经网络 TTS**（如 Gemini Flash TTS `v1beta`）：
  - 用英文编写清晰的导演提示词（语气、节奏、停顿感、开发者对话感），最后一行以 `Say the following:` 衔接中文逐字稿。
  - 男声常用清爽明快音色（如 `Puck`），女声常用利落知性音色（如 `Kore`），按视频气质选 1 个主讲人，**不要在 <30s 短片里硬拼双人对话**，也不要使用机械感强的传统朗读引擎。
- **切分对齐与多 Take 择优铁律（实测波形 > 模型估算）**：
  - 音频理解模型给出的逐句时间戳常存在 `100–350ms` 飘移。
  - 拿到 `vo_48k.wav` 后，先转 48kHz 单声道并做峰值归一化（如 `-1.5 dBFS`），再用短窗 RMS 能量检测找出真实静音谷值区间，必要时进一步测出**关键实词的起音时刻（word-onset，如英文品牌名或列举词）**反填回 `timeline.ts`——**让画面切场与弹入服从真实说话呼吸，而不是逼人声去迁就死板帧号**。
  - 遇到中英混读易错词时，一次生成 `3–4` 个 Take 并验听择优，**优先选用无需变速（`atempo=1.0`）就自然合拍的 Take**；后期若只微调其中一句文案，可单句重录后无损拼接并平移后续时间轴，不必整篇重录。
- **多 Agent 音频外包规格书（`scripts/task_audio.md`）**：
  - 导演模型把配乐与拟音外包给执行模型时，不要只写“配一段科技感 BGM”，应写成简洁明确的任务书：指明动态读取 `cues.json` 与 `vo_48k.wav`、主调与和弦进行、按 `scenes` 区分前奏/主段/尾声编曲、每种 Foley 拟音（如 `pop / suck / land / slam / lock / deal / ding / star`）的频段与时长、人声侧链压低 dB 数及 R128 验收指标，一次到位减少返工。

---

## 3. 纯 `numpy` 合成配乐、音效与响度定标

很多轻量 Python 虚拟环境装有 `numpy` 和 `imageio-ffmpeg`，但**没有安装 `scipy`**。音频合成脚本默认只依赖标准库 + `numpy` + `ffmpeg`，可移植性最好：

- **节拍底乐**：112–120 BPM 脉冲感极简电子/Lo-Fi/打击乐织体（踢鼓正弦扫频、噪音包络 Hi-hat、温和低通 Bass、柔和和弦铺底），避免花哨主旋律与人声抢频段。
- **动作拟音（Foley）**：按 `cues.json` 精确落点合成——机械键盘敲击、轻快 UI 点击、拖拽/吸附音效、卡片滑入气声、警告低音提示、结尾 Star 清脆和弦。
- **人声优先闪避（Sidechain Ducking）**：根据口播 RMS 包络平滑压缩底乐音量 `9–10 dB`（快速起音 ~25ms、柔和释放 ~180ms），确保每个中文字都清澈贴耳。
- **两遍 EBU R128 响度归一化**：
  - 第一遍用 FFmpeg `loudnorm=I=-14:TP=-1.2:LRA=7:print_format=json` 测量 `measured_I / measured_TP / measured_LRA / measured_thresh`。
  - 第二遍代入实测参数做 `linear=true` 线性定标，输出目标严格落在 **`-14.0 ± 0.5 LUFS`**、真峰值 **`≤ -1.2 dBTP`**（48kHz 立体声 WAV）。

---

## 4. 60fps 真运动模糊（`FilmSub` + `tmix`）与独立封装

### 为什么做子帧运动模糊
直接 60fps 渲染高速位移和甩镜时，每帧都是 0° 快门硬边，人眼会觉得生硬、发飘。通过时间超采样模拟电影摄影机 240° 快门，流畅度会产生质变：

1. 在 Remotion 中注册子帧合成（如 `FilmSub`），帧率设为 `60 * SUB`（常规 `SUB=5` 或 `6`），所有动画按连续时间 `t = useT()` 计算。
2. **极速大位移片段局部升至 `24×` 防同心阶梯环（Banding）**：当画面存在极速光圈缩放、全屏洪水擦除或高速滚轮（单帧位移达 `60–100px` 以上）时，仅用 `6×` 子采样会出现肉眼可见的 `10–20px` 同心阶梯环或双影频闪；对这类高动态区间单独用 `SUB=24` 渲染并拼接回主片，即可获得彻底平滑的胶片快门拖影。
3. 无声渲染子帧中间片，像素格式用 `yuv444p`（保留色度边缘锐度）且开启低 CRF（如 `--crf 12`）。
4. 用 FFmpeg 的 `tmix=frames=<SUB>:weights=...` + `select='not(mod(n\,<SUB>))'`（配合 `setpts=N/60/TB`）把连续 `SUB` 个子帧按快门权重混合成 1 帧 60fps 成品画面。

### 独立封装避坑（真色彩矩阵转换 + 零漂移）
**不要让 Remotion 直接把 MP3/WAV 混进最终 MP4**：Remotion/Chromium 内置音频管线容易引入约 2–3 帧（~40ms）的 AAC priming 偏移；同时 Remotion/swscale 输出的中间片往往是 **full-range BT.601 YUV**，如果最终封装只贴 `-color_primaries bt709` 元数据标签而不做像素级矩阵与色阶换算，深色暗位仍会发灰发飘。

始终**无声渲染画面 `picture.mp4`**，再独立运行 FFmpeg 做真正的 `bt601 pc → bt709 tv` 矩阵转换与封装：

```bash
"$FFMPEG" -y \
  -i picture.mp4 \
  -i audio/mix_master.wav \
  -map 0:v:0 -map 1:a:0 \
  -vf "scale=in_color_matrix=bt601:in_range=pc:out_color_matrix=bt709:out_range=tv,format=yuv420p" \
  -c:v libx264 -preset slow -crf 15 \
  -pix_fmt yuv420p \
  -color_primaries bt709 -color_trc bt709 -colorspace bt709 -color_range tv \
  -bsf:v h264_metadata=colour_primaries=1:transfer_characteristics=1:matrix_coefficients=1:video_full_range_flag=0 \
  -c:a aac -b:a 320k -ar 48000 -ac 2 \
  -movflags +faststart \
  -shortest \
  out/final.mp4
```

### 断点续跑设计（防限流 / 超时返工）
`render.mjs` 务必支持分段参数：
- `--picture-only`：只渲染无声画面 `picture.mp4`（含子帧 `tmix`）。
- `--reuse-sub`：保留已渲染的子帧中间文件，仅调整 `tmix` 或编码参数。
- `--mux-only`：跳过画面渲染，2 秒内重混 `picture.mp4` + `mix_master.wav`（改配音、调响度或 429 恢复时极省时间）。

---

## 5. 高频环境坑与排查速查表

| 常见故障现象 | 根因 | 标准解法 |
| --- | --- | --- |
| Remotion 报原生二进制签名错误，或非登录 Shell 找不到 `npm`/`node` | `PATH` 命中了桌面应用自带的签名 Node（如 Electron/ChatGPT 应用内置 Node）或未加载 nvm | 执行命令前显式把标准 Node（如 `$HOME/.nvm/versions/node/<ver>/bin`）置于 `PATH` 最前 |
| 终端提示 `ffmpeg: command not found` | macOS/容器未全局安装系统 `ffmpeg` | 使用项目虚拟环境内 `imageio-ffmpeg` 自带的二进制（如 `.venv/bin/ffmpeg` 或 `python -c "import imageio_ffmpeg; print(imageio_ffmpeg.get_ffmpeg_exe())"`） |
| 音频脚本报 `ModuleNotFoundError: No module named 'scipy'` | 轻量 venv 仅装了 `numpy` | 全部滤波、包络与合成改用纯 `numpy` 实现 |
| 调用 Gemini TTS SDK 报代理/SOCKS 连接异常（如缺 `socksio`） | Shell 同时存在大写 `ALL_PROXY` 和小写 `all_proxy` 两个 SOCKS 环境变量，仅清空大写仍会被 `httpx` 读取小写变量 | 调用 TTS 命令前用 `env -u ALL_PROXY -u all_proxy ...` **同时卸载大小写 SOCKS 变量**（保留同端口 `HTTP_PROXY`/`HTTPS_PROXY`） |
| 主力预览版 TTS 报 `429` 日配额耗尽 | 免费层部分预览版 TTS 每日请求额度较低（如 10 次/天） | 在同一 API Key 下平滑切换至同系可用 TTS 模型（如 `gemini-3.1-flash-tts-preview` / `gemini-2.5-flash-preview-tts`，复用相同音色名如 `Puck`）继续录制 |
| 局部改词或改某一场后全片重渲太慢 | 每次修改都重跑整片 `6×/24×` 渲染 | 渲染脚本按段缓存中间片并支持 `--reuse-sub` / `--mux-only`，仅重渲改动片段后无损拼接 |
| 密钥安全红线 | 调试时误打印 `.env` 或运行时 Token | **严禁**读取、回显、写入日志或把 `.env` / API Key / 运行时 Token 写进脚本或 Skill 文档 |
| 浏览器截图文字发虚或中文字体回退丑陋 | 设备缩放比默认 1× 或未声明系统字体栈 | 采图强制 `deviceScaleFactor: 2` 或 `3`；CSS 显式指定 `"PingFang SC", "SF Pro Display", "Hiragino Sans GB", sans-serif` 与 `"SF Mono", ui-monospace, monospace` |
| 隔离采图误杀用户正在用的服务 | 运行了全局重启/停止脚本或复用了默认数据目录 | 采图必须使用独立 `--port` 与 `/tmp/...` 独立数据目录，完成后仅关闭自己启动的 PID 并删除临时目录 |
