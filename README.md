> **仓库已迁移**：后续 PobSense 新版本与文档统一发布在 [ruskalong/pobsense](https://github.com/ruskalong/pobsense)（本仓库仅保留历史版本，不再更新）。

<div align="center">

# PobSense
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-jqlong17-pobsense-f12a4867/badge.svg)](https://www.tensorblock.co/mcp/servers/github-jqlong17-pobsense-f12a4867)


**给任何 AI 装上的 Mac 本地感官外设：全内置离线模型 · 离线听写与红框截屏 · 24h 时间轴与画面 OCR · Safari 纸面会议纪要 MCP 回写 · 2D 声纹空间**

[简体中文](./README.md) · [English](./README.en.md) · [官网与视频演示](https://pobbot.com/sense/?lang=zh-Hans) · [下载 macOS 公证版 DMG](https://pobbot.com/dl/pobsense) · [免费下载 Android APK](https://github.com/jqlong17/pobsense/releases/tag/android-v0.2.0)

<br />

<a href="https://dl.pobbot.com/pobsense/media/demo-16x9-zh.mp4?v=3">
  <img src="./assets/preview-zh.jpg" alt="PobSense 60 秒全功能演示视频（点击播放）" width="880" />
</a>

**点击封面观看 60 秒全功能演示（5 语种原生配音）：**
[简体中文](https://dl.pobbot.com/pobsense/media/demo-16x9-zh.mp4?v=3) · [繁體中文](https://dl.pobbot.com/pobsense/media/demo-16x9-zhtw.mp4?v=3) · [English](https://dl.pobbot.com/pobsense/media/demo-16x9-en.mp4?v=3) · [日本語](https://dl.pobbot.com/pobsense/media/demo-16x9-ja.mp4?v=3) · [한국어](https://dl.pobbot.com/pobsense/media/demo-16x9-ko.mp4?v=3)

</div>

---

> **说明**：本仓库为 **PobSense** 的官方公开发布与版本归档页（Issue 反馈、Apple 公证版 DMG 下载与更新日志）。PobSense 为 macOS 原生独立软件（Rust + Swift + Apple CoreML）。

## 为什么做 PobSense？

- **100% 本机离线，0 字节音频上传云端**：双轨音频采集、语音转写、说话人声纹聚类、画面 OCR 与 MCP 检索全部运行在 Apple Silicon 本地芯片上，无需机器人入会。
- **开箱即用全内置模型（`239 MB`）**：Apple Developer ID 签名公证 DMG 直接内置 SenseVoice ASR、Silero VAD 与 CAM++ 声纹离线模型，安装后零二次下载；纯原生架构（零 Electron），空闲常驻约 **60 MB** 内存，CoreML 推理进程停用 60 秒自动退出释放。
- **反月费绑架与本地 MCP 闭环**：不把 AI 会议纪要散落在聊天框里——本地 Claude / Cursor / Agent 总结完成后通过 MCP 自动写回你的本地 Safari 纸面会议纪要库，永久可检索、可导出。

## 核心能力（`v0.1.15`）

### 会议进行中实时副驾与图文纸面纪要

开会到一半也能让本地 AI 持续跟听：PobSense 自动锚定当前未闭合的「会议开始」打点，隔离上一场已结束会议；一键复制**开放式增量游标**（`start_ms >= anchor` 与 `start_ms > <last_seen_ms>`，无封闭 `end_ms`），让 Claude / Cursor / 本地 Agent 实时提炼结论、发现风险并给出追问建议；会后一句「会议结束了」，结构化纪要、`@负责人` 待办与该时段抓拍的关键会议画面自动归档进 Safari 纸面会议纪要库。

[![PobSense 会议进行中实时副驾演示（点击播放 1080p 有声视频）](https://dl.pobbot.com/pobsense/media/v013-feat6-zh.jpg)](https://dl.pobbot.com/pobsense/media/v013-feat6-zh.mp4)

> 点击封面观看 1080p 功能演示：[会议进行中实时副驾 (MP4)](https://dl.pobbot.com/pobsense/media/v013-feat6-zh.mp4) · [AI 会议纪要 MCP 闭环 (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat3-zh.mp4) · [光标跟随离线听写 (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat1-zh.mp4) · [24h 可缩放时间轴 (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat2-zh.mp4) · [2D 声纹与匿名屏蔽 (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat4-zh.mp4) · [划词纠错与截屏 (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat5-zh.mp4)

1. **精修右 `⌘` 光标跟随离线听写浮窗 + 右 `⌥` Retina 红框标注截屏**
   - **精修紧凑听写浮窗**：按住右 `⌘` 说话时，光标正上方浮现 macOS 原生 `13pt` 比例深炭黑磨砂胶囊（`240–380 × 52–70 pt`，面积较旧版缩减约 50%），`220 ms` 端侧 CoreML 流式出字、零抢焦点，支持增量前缀提交与 5 语种中英混说；可随时切换极简底部胶囊模式；
   - **Retina 截屏红框标注**：轻按右 `⌥` 随时进行多屏 Retina 区域截屏、录屏或录 GIF（再次轻按右 `⌥` 可直接取消），工具栏内置 **红框（`R`）** 与 **撤销（`⌘Z` / `Delete`）**，支持多框 `#EB2929` 标注并按原生 Retina 分辨率无损合成。
2. **会议进行中实时副驾 & 图文并茂的 Safari 纸面会议纪要（MCP 自动回写）**
   - 时间轴一键 **「复制给 AI」** 在录音中或存在未闭合「会议开始」打点时自动推荐 **「会议进行中」** 预设，输出双通道开放式增量查询（`pobsense_timeline` MCP `start_ms` / `after_ms` + 只读 SQLite 兜底）与防串会锚点；
   - 本地 Agent 总结后经 `pobsense_save_meeting_minutes`（或 `pobsense minutes save` CLI）自动写回「会议纪要」Tab，以 Safari-Paper v2.0 纸面排版呈现摘要、参会人、点击直达原声的时间区间、按议题分组的结论、可勾选 `@负责人` 待办，以及自动嵌入该时段关键抓拍画面的 **2 列图文画廊 + 右侧大纲（TOC）**；
   - 支持复制 Markdown、**复制富文本直贴飞书/Notion 保格式**、生成高清分享长图 PNG、印刷级 PDF，以及全站全局改名联动。
3. **24 小时可缩放时间轴 & 抓拍会议画面 + 离线 Vision OCR（实验）**
   - 滚轮以光标为中心缩放至 20 分钟（自适应 1 分钟柱状精度），支持「点选 / 平移」双工具、时间轴 ↔ 转写流双向精准定位，以及一键「会议开始」「会议结束」「会议区间」打标；
   - **抓拍画面与离线 OCR（实验）**：基于 ScreenCaptureKit 选取会议窗口抓拍，时间轴转写行内嵌 `72×44px` 圆角实景缩略图与悬停 `360px` 清晰预览；Apple Vision 离线 OCR 自动跳过窗口顶部红绿灯/标题栏并过滤图标噪声；新增 **「带画面 (N)」** 筛选胶囊并支持顶栏搜索画面 OCR 文字；自动变帧检测采用 `6.5%` 差分阈值 + `12 秒` 冷却期，并开放 `pobsense_visual_frames` 零视觉 Token MCP 工具。
   - **`v0.1.15` 实时听写防断句与静音门控**：`Right ⌘` 实时听写单次直转上限与增量分片阈值提升至 `15s`（消除连续短句在 `6.5–12s` 之间被强制切分导致的句中断裂与多余句号）；新增听写前声学静音门控（峰值 / RMS / 20ms 活跃帧占比）拦截纯静音与风扇底噪误幻觉；增强重叠缝合（新增跨标点 1 字重叠去重与多余标点清理）；词库纠错改为按错误词长度降序匹配，避免短规则截断长短语。
   - **电池实时转写与宽带归档**：默认支持电池模式下实时 ASR（无需等待插电）与无上限多批次自动排空，Web 控制台提供一键 **立即转写**；音频归档升级至 `16 kHz / 32 kbps` 宽带编码（仍在 `400 MiB` 7 天滚动磁盘配额内）。
4. **全面升级的 2D 声纹坐标空间 & 说话人分离（Free 版开放 5 位说话人）**
   - 本地 192 维 CAM++ 声纹识别与「1 个人 = 1 颗星」2D 空间分布；内置有界惯性 EMA 原型更新、局部谷值多人混音长段切分器（含笑声/突发音守卫）与 `5s` 上下文平滑上限；新增 **相关说话人过滤** 与等比自适应缩放；
   - 说话人目录按当前范围发言点数降序排列，支持行内快速认领/改名、说话人 ↔ 右侧转写流双向联动、认领弹窗 4 层 CAM++ Top-3 声学推荐（含实时相似度，双击确认），以及开放办公区一键匿名屏蔽旁座声音。
5. **端侧 ASR 增强 · 65 条内置词库与 AI 语音校准 · 离线拼音模糊搜索 · 系统语言自动同步**
   - 端侧识别支持纯英文双语智能路由、长句稀疏语音 `3.0s` 子窗口补救、耳麦低增益自适应降噪归一与右 `⌘` 自动播种机主声纹；
   - 内置 `pobsense_core` + `ai_dev_common` 共 **65 条公开词库规则**（支持词包开关与单条静音，不占自定义配额），配套 **AI 语音词库校准**（单输入框一键校准面板 + `pobsense lexicon` CLI）与转写正文划词一键纠错；内置 `<1ms` 离线拼音/同音/模糊音实时检索；
   - 5 语种（简体中文 / 繁體中文 / English / 日本語 / 한국어）完整本地化，打开时间轴自动跟随 macOS 系统语言或菜单栏设置。
6. **本地安全加固 · 三重校验自动更新**
   - 本地 Web 控制台严格绑定 `127.0.0.1`，内建 loopback `Host` 防 DNS Rebinding 校验、常量时间鉴权比对与有界请求体防护；Direct 版内建 `SHA-256` + Apple 公证（`spctl`）+ Team ID 三重校验一键升级。

## 下载与安装

### macOS 正式版（`v0.1.15`）
- **系统要求**：macOS 15.0+ · Apple Silicon（M1 / M2 / M3 / M4）
- **官网与完整视频演示**：https://pobbot.com/sense/?lang=zh-Hans
- **公证版 DMG 直链（`v0.1.15` · `239 MB` 全内置离线模型）**：https://pobbot.com/dl/pobsense （亦可从 [GitHub Releases](https://github.com/jqlong17/pobsense/releases/latest) 下载 `PobSense-0.1.15-arm64.dmg`）
- **SHA-256**：`a1e4158d3ba2aa12346dcc4959ba9dc9c18e025c5ffb465f0fc1b3461bff32e4`

### Android 免费离线伴侣版（`android-v0.2.0` · 100% 免费）
- **定位与能力**：**全离线模型随包内置，安装即用免手动下载**；支持 5 语种实时转写与**外部音频文件离线导入转写**（`.m4a / .mp3 / .wav` 及微信/文件分享打开）、说话人分离与 **2D 声纹相似度星图**、完整说话人管理（增/删/改/合并回填/静音）、会议标题随处一键重命名、5 语言界面即时切换与 5 语离线会议总结、5 分钟空闲自动卸载，飞行模式可用、0 字节上传云端。
- **系统要求**：Android 7.0+（API 24+）· `arm64-v8a` 64 位机型（建议 `>= 4 GB` 内存）
- **官方签名 APK 下载（`454.4 MB`，全离线模型随包内置，安装即用免手动下载）**：[PobSense-Android-v0.2.0-arm64.apk](https://github.com/jqlong17/pobsense/releases/download/android-v0.2.0/PobSense-Android-v0.2.0-arm64.apk)（[查看发布说明](https://github.com/jqlong17/pobsense/releases/tag/android-v0.2.0)）
- **SHA-256**：`cd6e296164935e469f474d4a0ca3fbef574a4f09f43e6d88d18e0c94a73e1647`

### Windows 版（即将推出）
- Windows 桌面端正在筹备中，欢迎 Star / Watch 本仓库第一时间获取发布通知。

## 免费版与 Pro 授权说明

- **永久免费版（`$0`）**：无限次离线 5 语种光标跟随语音听写（右 `⌘`）、一键 Retina 截图与红框标注（右 `⌥`）、**最近 3 天**会议时间轴 + 基础打点 + 复制给 AI + 本地 MCP 纪要回写（`pobsense_save_meeting_minutes`）、**2D 声纹空间与说话人分离（最多 5 位已确认说话人）**，以及 65 条内置公开词库 + 基础自定义词表（最多 **20 条**）；
- **7 天全功能 Pro 免费试用**：免注册账号、免绑卡，首次启动即享全部 Pro 能力；到期后**平滑降级为永久免费版**（不锁死、不删除历史数据与已有说话人）；
- **PobSense Pro 早鸟一次性买断**：**`$9`**（正价 `$19`，无月费订阅），解锁 **无限说话人与 2D 声纹空间**（一键匿名屏蔽旁座同事、全局重命名同步）、无限历史记录与全文检索、专业导出（飞书富文本、高清长图 PNG、PDF），以及无限自定义词表与行内标注。最多支持 **3 台个人 Mac**，含**永久免费更新**与 **14 天无理由全额退款**。

## 反馈与支持

- 遇到任何 Bug 或有功能建议，欢迎直接在本仓库提交 [Issues](https://github.com/jqlong17/pobsense/issues)；
- 授权与售后支持：`support@pobbot.com`
