<div align="center">

# PobSense

**Local eyes & ears for any AI on Mac — 5-language offline dictation, 24h local audio timeline, 2D Voiceprint Space & local read-only MCP**

[English](./README.en.md) · [简体中文](./README.md) · [Website & Video Demo](https://pobbot.com/sense/) · [Download Notarized DMG](https://pobbot.com/dl/pobsense)

<br />

<a href="https://dl.pobbot.com/pobsense/media/demo-16x9-en.mp4?v=3">
  <img src="./assets/preview-en.jpg" alt="PobSense 60s Full Feature Video Demo (Click to Watch)" width="880" />
</a>

**▶ Watch the 60s Full Product Film (5 Languages):**
[English](https://dl.pobbot.com/pobsense/media/demo-16x9-en.mp4?v=3) · [简体中文](https://dl.pobbot.com/pobsense/media/demo-16x9-zh.mp4?v=3) · [繁體中文](https://dl.pobbot.com/pobsense/media/demo-16x9-zhtw.mp4?v=3) · [日本語](https://dl.pobbot.com/pobsense/media/demo-16x9-ja.mp4?v=3) · [한국어](https://dl.pobbot.com/pobsense/media/demo-16x9-ko.mp4?v=3)

</div>

---

> **Note**: This repository is the official public release hub, issue tracker, and changelog for **PobSense** (native macOS app built with Rust + Swift + Apple CoreML).

## Why PobSense?

- **100% Offline, 0 Bytes Uploaded**: Audio capture, speech recognition, speaker voiceprints, and MCP queries all run locally on Apple Silicon.
- **Tiny Native Footprint**: Apple-notarized DMG is **3.36 MB** (zero Electron). Idle RAM is **~60 MB**, and the CoreML inference worker auto-unloads to `0 MB` after 60s of inactivity.
- **No Subscription Lock-in**: No forced cloud LLM summaries — hand clean context straight to Claude, Cursor, ChatGPT, or your local agent.

## Key Capabilities (`v0.0.6`)

1. **Hold Right `⌘` Caret-Follow Live Caption HUD + Tap Right `⌥` Retina Capture**
   - Hold Right `⌘` to float a frosted charcoal live-caption capsule (`100% CoreML Local`) `14 pt` right above your text cursor with `220 ms` streaming preview, zero focus steal, flicker-free commit on release, and instant switching back to the classic Minimal Bottom Pill in the menu bar — across **English, Mandarin, Cantonese, Japanese, and Korean** (including mixed-language speech);
   - Concurrent Retina region screenshot, screen recording, and GIF capture on Right `⌥`.
2. **24-Hour Local Audio Timeline & 1-Click "Copy for AI"**
   - Speech density + acoustic energy curves with instant audio playback (protected against self-recapture loops);
   - Drag any meeting segment → 1-click **Copy for AI** (index + prompt) or clean Markdown, plus a built-in **local read-only MCP server**.
3. **Real-Time Speaker Diarization & 2D Voiceprint Space**
   - Local CAM++ speaker matching (`>= 1.8s` utterances), plotted cleanly as "1 person = 1 star" in 2D space. Click any line to inspect its match and Top-3 candidates.
4. **Open-Office Lifesaver: 1-Click Anonymous Mute for Nearby Voices**
   - Mute chatty desk neighbors without even naming them (`Muted Voice #1/#2…`) — automatically hidden from timeline, Copy for AI, and local MCP, reversible anytime.
5. **Highlight-to-Fix Shared Lexicon**
   - Highlight any misheard acronym or project name to save it to shared `lexicon.toml` and retroactively fix today's transcript.

## Download & Requirements

- **Requirements**: macOS 15+ · Apple Silicon (M1 / M2 / M3 / M4)
- **Website & 5-Language Video Demo**: https://pobbot.com/sense/
- **Direct Notarized DMG (`v0.0.6` · `3.36 MB`)**: https://dl.pobbot.com/pobsense/PobSense-latest-arm64.dmg (also available under [Releases](https://github.com/jqlong17/pobsense/releases))
- **SHA-256**: `48b9a57becba7c16181d62fe9e7d253cf6ffc1c19fb3a79a756202f8d49c6ef7`

## Trial & Pricing

- **7-Day Full Pro Free Trial**: No account, no credit card required.
- **Free Tier After Trial**: Keeps 50 short EN/ZH dictations per day + Retina screenshots + today's timeline.
- **PobSense Pro Early Bird**: **$19 one-time (tax included)** ($29 standard, no monthly fee) for up to **3 personal Macs**, 1 year of updates + perpetual use of your version, and a **14-day no-questions-asked refund**.

## Issues & Support

- Bug reports & feature requests: [GitHub Issues](https://github.com/jqlong17/pobsense/issues)
- License & support email: `support@pobbot.com`
