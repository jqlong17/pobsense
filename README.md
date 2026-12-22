<div align="center">

# PobSense

**给任何 AI 装上的 Mac 本地感官外设：离线五语种听写 · 24h 本地听觉时间轴 · 2D 声纹空间 · 本地只读 MCP**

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
- **极轻原生体积**：Apple Developer ID 签名公证 DMG 仅 **3.36 MB**（零 Electron）；空闲常驻约 **60 MB** 内存，CoreML 推理进程停用 60 秒自动退出释放。
- **反月费绑架**：不内置云端 LLM 纪要，直接把干净上下文交给你的 Claude / ChatGPT / Cursor / DeepSeek。

## 核心能力（`v0.0.6`）

1. **右 `⌘` 光标正上方实时离线字幕浮窗 + 右 `⌥` Retina 截屏**
   - 按住右 `⌘` 说话时，当前输入光标正上方 `14 pt` 浮现深炭黑磨砂胶囊（`100% CoreML Local`），首次 `220 ms` / 周期 `280 ms` 端侧实时流式出字、全程零抢焦点，松手无闪烁直接落字并 `180 ms` 柔和淡出；支持 **中文 / 英文 / 粤语 / 日语 / 韩语** 及双语混说，菜单栏可一键切换回「极简底部微条」样式；
   - 轻按右 `⌥` 随时进行 Retina 区域截屏 / 录屏 / 录 GIF（可与说话并发）。
2. **24 小时本地听觉时间轴 & 一键「复制给 AI」**
   - 语音密度 + 声学强度双曲线，点击任意时间戳即刻原声回放（内置防自回采租约）；
   - 拖选任意会议片段，一键 **「复制给 AI（索引 + 提示词，省 Token）」** 或全文 Markdown，亦内置标准**本地只读 MCP Server**（隐私域可控）。
3. **实时说话人识别 & 2D 声纹坐标空间**
   - `>= 1.8s` 短句本地 CAM++ 实时认人，2D 画布「1 个人 = 1 颗星」居中展示；点击任意句子以该句为中心显示实线归属与 Top-3 候选相似度。
4. **开放办公救星：一键匿名屏蔽旁座同事声音**
   - 无需知道邻座同事姓名，一键建立匿名屏蔽声纹（`屏蔽声音 #1/#2…`），时间轴、复制给 AI、MCP 全轨默认静默隐藏，随时可一键恢复。
5. **划词纠错 & 共享词表映射**
   - 在转写正文直接划词一键纠错入 `lexicon.toml`（iCloud 共享）并自动回填当天同类误识别词。

## 下载与安装

- **系统要求**：macOS 15+ · Apple Silicon（M1 / M2 / M3 / M4）
- **官网与完整视频演示**：https://pobbot.com/sense/?lang=zh-Hans
- **公证 DMG 直链（`v0.0.6` · `3.36 MB`）**：https://dl.pobbot.com/pobsense/PobSense-latest-arm64.dmg（亦可从右侧 [Releases](https://github.com/jqlong17/pobsense/releases) 下载）
- **SHA-256**：`48b9a57becba7c16181d62fe9e7d253cf6ffc1c19fb3a79a756202f8d49c6ef7`

## 免费试用与授权说明

- **7 天全功能 Pro 免费试用**：免注册账号、免绑卡，安装打开即用；
- **到期平滑降级免费版**：保留每日 50 次中英短听写 + 区域截屏 + 浏览当日时间轴；
- **PobSense Pro 早鸟一次性买断**：含税一口价 **$19**（正价 $29，无月费），最多支持 **3 台个人 Mac**，含 1 年更新 + 当前版本永久使用，**14 天无理由全额退款**。

## 反馈与支持

- 遇到任何 Bug 或有功能建议，欢迎直接在本仓库提 [Issues](https://github.com/jqlong17/pobsense/issues)；
- 授权与售后支持：`support@pobbot.com`
