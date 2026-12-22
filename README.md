<div align="center">

# PobSense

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
- **极轻原生体积**：Apple Developer ID 签名公证 DMG 仅 **3.67 MB**（零 Electron）；空闲常驻约 **60 MB** 内存，CoreML 推理进程停用 60 秒自动退出释放。
- **反月费绑架**：不锁死云端黑盒，也不把 AI 纪要散落在聊天框里——本地 Claude / Cursor / Agent 总结完后通过 MCP 自动写回你的本地纸面会议纪要库。

## 核心能力（`v0.0.9`）

1. **AI 会议纪要闭环（Safari 纸面阅读桌 + MCP 自动回写 + 飞书一键分享）**
   - 时间轴一键 **「复制给 AI」**（默认首推「会议纪要」预设，自动携带 MCP 回写指令与会议起止边界），Claude / Cursor / 本地 Agent 总结后直接经 MCP（`pobsense_save_meeting_minutes`）写回 PobSense「会议纪要」Tab；
   - 结构化呈现摘要、参会人、点击直达原声的时间范围、按议题分组的结论与可勾选 `@负责人` Todo；支持复制 Markdown、**复制富文本直贴飞书保格式**、生成高清分享长图 PNG 与印刷级 PDF 打印；
   - **人名全站联动**：在纪要里点任意参会人或 `@负责人` 改名，自动同步更新全部历史纪要与说话人声纹档案。
2. **24 小时可缩放时间轴 & 会议打点 / 划区间打标**
   - 滚轮以光标为中心缩放至 20 分钟（自适应 1 分钟柱状精度），支持「点选 / 平移」双工具、可调画布高度与时间轴 ↔ 转写流双向精准定位；
   - 顶部标签栏支持一键打「会议开始」「会议结束」「会议区间」或自定义单点/拖拽彩色区间带，自动写入 SQLite、MCP 与 AI 复制上下文。
3. **右 `⌘` 光标正上方实时离线听写浮窗 + 右 `⌥` Retina 截屏**
   - 按住右 `⌘` 说话时，光标正上方 `14 pt` 浮现深炭黑磨砂胶囊（`100% CoreML Local`），`220 ms` 端侧流式实时出字、零抢焦点，支持 5 语种与中英混说；轻按右 `⌥` 随时 Retina 截屏 / 录屏 / 录 GIF。
4. **2D 声纹坐标空间 + 一键匿名屏蔽旁座同事声音**
   - `>= 1.8s` 短句本地 CAM++ 实时认人，2D 画布「1 个人 = 1 颗星」居中展示；开放办公区碰到旁座杂音可一键匿名屏蔽，时间轴与 AI 复制彻底隐身。
5. **划词纠错词表映射 & 全站四 Tab 即时搜索高亮**
   - 转写正文划词一键纠错入共享 `lexicon.toml` 并自动回刷当日历史；顶栏搜索打通「时间轴 / 说话人 / 词表 / 会议纪要」并自动黄色高亮定位。
6. **30 秒纸面首启引导 · 端侧模型 SHA-256 校验下载 · 内建安全自动更新（`v0.0.9` 新强化）**
   - 修复首次从 DMG 拖入 `/Applications` 独立双击启动问题，自动拉起内置守护进程并规范数据目录至 `~/.pobsense`；
   - 5 语种 Safari-Paper 3 步首启引导窗（麦克风/系统音频/辅助功能实时状态灯、首次一键 SHA-256 校验下载 ~208 MB CoreML 离线模型，此后 0 字节联网、内置右 `⌘` 试说首胜框）；Direct 版同时内建 SHA-256 + Apple 公证 + Team ID 三重校验一键升级。

## 下载与安装

- **系统要求**：macOS 15+ · Apple Silicon（M1 / M2 / M3 / M4）
- **官网与完整视频演示**：https://pobbot.com/sense/?lang=zh-Hans
- **公证 DMG 直链（`v0.0.9` · `3.67 MB`）**：https://dl.pobbot.com/pobsense/PobSense-latest-arm64.dmg（亦可从右侧 [Releases](https://github.com/jqlong17/pobsense/releases/latest) 下载）
- **SHA-256**：`c221b5053decd1ba64c0f7c0183cbf55e99adbac433311bf96a58260a07fb8ef`

## 免费试用与授权说明

- **7 天全功能 Pro 免费试用**：免注册账号、免绑卡，安装打开即用；
- **到期平滑降级免费版**：保留每日 50 次中英短听写 + 区域截屏 + 浏览当日时间轴；
- **PobSense Pro 早鸟一次性买断**：含税一口价 **$19**（正价 $29，无月费），最多支持 **3 台个人 Mac**，含 1 年更新 + 当前版本永久使用，**14 天无理由全额退款**。

## 反馈与支持

- 遇到任何 Bug 或有功能建议，欢迎直接在本仓库提 [Issues](https://github.com/jqlong17/pobsense/issues)；
- 授权与售后支持：`support@pobbot.com`
