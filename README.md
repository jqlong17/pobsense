<div align="center">

# PobSense
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-jqlong17-pobsense-f12a4867/badge.svg)](https://www.tensorblock.co/mcp/servers/github-jqlong17-pobsense-f12a4867)


**给任何 AI 装上的 Mac 本地感官外设：离线听写 · 24h 可缩放时间轴与会议打点 · AI 会议纪要 MCP 自动回写 · 2D 声纹空间**

[简体中文](./README.md) · [English](./README.en.md) · [官网与视频演示](https://pobbot.com/sense/?lang=zh-Hans) · [直接下载 macOS 公证版 DMG](https://pobbot.com/dl/pobsense)

<br />

<a href="https://dl.pobbot.com/pobsense/media/demo-16x9-zh.mp4?v=3">
  <img src="./assets/preview-zh.jpg" alt="PobSense 60 秒全功能旗舰演示视频（点击播放）" width="880" />
</a>

**▶ 点击封面观看 60 秒全功能演示（5 语种原生配音）：**
[简体中文](https://dl.pobbot.com/pobsense/media/demo-16x9-zh.mp4?v=3) · [繁體中文](https://dl.pobbot.com/pobsense/media/demo-16x9-zhtw.mp4?v=3) · [English](https://dl.pobbot.com/pobsense/media/demo-16x9-en.mp4?v=3) · [日本語](https://dl.pobbot.com/pobsense/media/demo-16x9-ja.mp4?v=3) · [한국어](https://dl.pobbot.com/pobsense/media/demo-16x9-ko.mp4?v=3)

</div>

---

> **说明**：本仓库为 **PobSense** 的官方公开发布与版本归档页（Issue 反馈、公证 DMG 下载与更新日志）。PobSense 客户端本体为原生商业独立软件（Rust + Swift + Apple CoreML）。

## 为什么做 PobSense？

- **100% 本机离线，0 字节音频上传云端**：录音、语音转写、说话人声纹聚类与 MCP 检索全部运行在 Apple Silicon 本地芯片上。
- **极轻原生体积**：Apple Developer ID 签名公证 DMG 仅 **3.76 MB**（零 Electron）；空闲常驻约 **60 MB** 内存，CoreML 推理进程停用 60 秒自动退出释放。
- **反月费绑架**：不锁死云端黑盒，也不把 AI 纪要散落在聊天框里——本地 Claude / Cursor / Agent 总结完后通过 MCP 自动写回你的本地纸面会议纪要库。

## 核心能力（`v0.1.3`）

### 会议进行中实时副驾（`v0.1.3` 全新上线）

开会到一半也能让本地 AI 持续跟听：PobSense 自动锚定当前未闭合的「会议开始」打点，彻底隔离上一场已结束会议；一键复制**开放式增量游标**（仅下界 `start_ms >= anchor` 与 `start_ms > <last_seen_ms>`，无封闭 `end_ms`），让 Claude / Cursor / Antigravity 实时提炼已对齐结论、发现风险漏洞并给出立刻可问的追问建议；会后一句「会议结束了」，结构化纪要与 `@负责人` 待办自动通过 MCP 写回「会议纪要」页。

[![PobSense v0.1.3 会议进行中实时副驾演示（点击播放 1080p 有声视频）](https://dl.pobbot.com/pobsense/media/v013-feat6-zh.jpg)](https://dl.pobbot.com/pobsense/media/v013-feat6-zh.mp4)

> 点击封面观看 21 秒 1080p 演示：[会议进行中实时副驾 (MP4)](https://dl.pobbot.com/pobsense/media/v013-feat6-zh.mp4) · [AI 会议纪要 MCP 闭环 (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat3-zh.mp4) · [光标跟随离线听写 (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat1-zh.mp4) · [24h 可缩放时间轴 (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat2-zh.mp4) · [2D 声纹与匿名屏蔽 (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat4-zh.mp4) · [划词纠错与截屏 (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat5-zh.mp4)

1. **会议进行中实时副驾 & AI 会议纪要闭环（开放式增量游标 + Safari 纸面阅读桌 + MCP 自动回写）**
   - **`v0.1.3` 会议进行中实时副驾**：时间轴一键 **「复制给 AI」** 在录音中或存在未闭合「会议开始」打点时自动推荐 **「会议进行中」** 预设，输出开放式增量查询（`pobsense_timeline` MCP `start_ms` / `after_ms` 通道 + 只读 SQLite 兜底）与防串会锚点，实时跟听输出结论与追问建议，会后一键转存会议纪要；
   - 时间轴一键 **「复制给 AI」**（默认首推「会议纪要」预设，自动携带 MCP 回写指令与会议起止边界），Claude / Cursor / 本地 Agent 总结后直接经 MCP（`pobsense_save_meeting_minutes`）或 `pobsense minutes save` CLI 写回「会议纪要」Tab；
   - 结构化呈现摘要、参会人、点击直达原声的时间范围、按议题分组的结论与可勾选 `@负责人` Todo；支持复制 Markdown、**复制富文本直贴飞书保格式**、生成高清分享长图 PNG 与印刷级 PDF 打印；
   - **`v0.1.1` Safari-Paper v2.0 纸面体验与原生菜单栏全面焕新**：会议纪要正文 `@人名` 极简去噪、右侧紧凑 `2×2` 细线图标网格 + 本文大纲（TOC）与 TODO 进度联动；全站清零浏览器原生弹窗并升级为统一纸面模态框（支持一键替换已有成员）；刷新 `?tab=...` 实现 0 帧零闪烁；修复「复制给 AI」纯索引模式误带会议纪要/MCP 提示词并支持 4 预设独立记忆；macOS 菜单栏同步升级为实时状态头卡 + 单色 SF Symbols + 智能子菜单折叠。
2. **24 小时可缩放时间轴 & 会议打点 / 划区间打标**
   - 滚轮以光标为中心缩放至 20 分钟（自适应 1 分钟柱状精度），支持「点选 / 平移」双工具、可调画布高度与时间轴 ↔ 转写流双向精准定位；
   - 顶部标签栏支持一键打「会议开始」「会议结束」「会议区间」或自定义单点/拖拽彩色区间带，自动写入 SQLite、MCP 与 AI 复制上下文。
3. **右 `⌘` 光标正上方实时离线听写浮窗 + 右 `⌥` Retina 截屏**
   - 按住右 `⌘` 说话时，光标正上方 `14 pt` 浮现深炭黑磨砂胶囊（`100% CoreML Local`），`220 ms` 端侧流式实时出字、零抢焦点，支持 5 语种与中英混说；轻按右 `⌥` 随时 Retina 截屏 / 录屏 / 录 GIF。
4. **2D 声纹坐标空间 + 一键匿名屏蔽旁座同事声音**
   - `>= 1.8s` 短句本地 CAM++ 实时认人，2D 画布「1 个人 = 1 颗星」居中展示；开放办公区碰到旁座杂音可一键匿名屏蔽，时间轴与 AI 复制彻底隐身，**内建屏蔽说话人声纹原型去重与内置麦远场门控**，显著减少冗余 `Guest-N` 误分。
5. **端侧 ASR 精度升级 · 划词纠错词表映射 · 全站四 Tab 即时搜索**
   - **端侧识别全面增强**：纯英文双语智能路由（消除英文片段中文幻觉）、长句稀疏语音 `3.0s` 子窗口补救、10 秒精细 VAD 切分，以及支持英文词边界与大小写精确匹配的 `lexicon.toml` 共享热词映射；
   - 转写正文划词一键纠错并自动回刷当日历史；顶栏搜索打通「时间轴 / 说话人 / 词表 / 会议纪要」并自动黄色高亮定位。
6. **30 秒纸面首启引导 · 本地控制台安全加固 · 内建安全自动更新**
   - 5 语种 Safari-Paper 3 步首启引导窗（麦克风/系统音频/辅助功能实时状态灯、首次一键 SHA-256 校验下载 ~208 MB CoreML 离线模型，此后 0 字节联网、内置右 `⌘` 试说首胜框）；
   - **本地安全加固**：本地 Web 控制台内建 loopback `Host` 防 DNS Rebinding 校验、常量时间鉴权比对与有界请求体防护；Direct 版内建 SHA-256 + Apple 公证 + Team ID 三重校验一键升级。

## 下载与安装

- **系统要求**：macOS 15+ · Apple Silicon（M1 / M2 / M3 / M4）
- **官网与完整视频演示**：https://pobbot.com/sense/?lang=zh-Hans
- **公证 DMG 直链（`v0.1.3` · `3.76 MB`）**：https://dl.pobbot.com/pobsense/PobSense-latest-arm64.dmg（亦可从右侧 [Releases](https://github.com/jqlong17/pobsense/releases/latest) 下载）
- **SHA-256**：`69ee74606e4447a1793e937ecc6c3801f1b53381d7597248037c97a98cc287e8`

## 免费版与 Pro 授权说明

- **永久免费版（`$0`）**：无限次离线 5 语种光标跟随语音听写（右 `⌘`）、一键截图（右 `⌥`）、**最近 3 天**会议时间轴 + 基础打点 + 复制给 AI + 本地 MCP 纪要回写（`pobsense_save_meeting_minutes`），以及基础本地词表（最多 **20 条**）；
- **7 天全功能 Pro 免费试用**：免注册账号、免绑卡，首次启动即享全部 Pro 能力；到期后**平滑降级为永久免费版**（不锁死、不删除历史数据；免费版自动停用后台 CoreML 声纹向量提取以节省 CPU 与电量）；
- **PobSense Pro 早鸟一次性买断**：**`$9`**（后续恢复正价 `$19`，无月费订阅），解锁 **2D 声纹空间与说话人分离**（一键匿名屏蔽旁座同事、全局重命名同步）、无限历史记录与全文检索、专业导出（飞书富文本、高清长图 PNG、PDF），以及无限词表与行内标注。最多支持 **3 台个人 Mac**，含 1 年更新 + 当前版本永久使用，**14 天无理由全额退款**。

## 反馈与支持

- 遇到任何 Bug 或有功能建议，欢迎直接在本仓库提 [Issues](https://github.com/jqlong17/pobsense/issues)；
- 授权与售后支持：`support@pobbot.com`
