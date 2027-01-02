> **Moved**: Future PobSense releases and docs are now maintained at [ruskalong/pobsense](https://github.com/ruskalong/pobsense). This repository is kept for legacy links only and will no longer receive updates.

<div align="center">

# PobSense
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-jqlong17-pobsense-f12a4867/badge.svg)](https://www.tensorblock.co/mcp/servers/github-jqlong17-pobsense-f12a4867)


**All-in-one local eyes & ears for any AI on Mac — built-in offline models, compact caret-follow dictation, Retina red-box screenshots, zoomable 24h timeline + OCR, Safari-Paper MCP minutes & 2D Voiceprint Space**

[English](./README.en.md) · [简体中文](./README.md) · [Website & Video Demo](https://pobbot.com/sense/) · [Download macOS DMG](https://pobbot.com/dl/pobsense) · [Free Android APK](https://github.com/jqlong17/pobsense/releases/tag/android-v0.2.0)

<br />

<a href="https://dl.pobbot.com/pobsense/media/demo-16x9-en.mp4?v=3">
  <img src="./assets/preview-en.jpg" alt="PobSense 60s Full Feature Video Demo (Click to Watch)" width="880" />
</a>

**Watch the 60s Full Product Film (5 Languages):**
[English](https://dl.pobbot.com/pobsense/media/demo-16x9-en.mp4?v=3) · [简体中文](https://dl.pobbot.com/pobsense/media/demo-16x9-zh.mp4?v=3) · [繁體中文](https://dl.pobbot.com/pobsense/media/demo-16x9-zhtw.mp4?v=3) · [日本語](https://dl.pobbot.com/pobsense/media/demo-16x9-ja.mp4?v=3) · [한국어](https://dl.pobbot.com/pobsense/media/demo-16x9-ko.mp4?v=3)

</div>

---

> **Note**: This repository is the official public release hub, issue tracker, and changelog for **PobSense** (native macOS app built with Rust + Swift + Apple CoreML).

## Why PobSense?

- **100% Offline, 0 Bytes Uploaded**: Dual-track audio capture, speech recognition, speaker voiceprint clustering, visual OCR, and MCP queries all execute locally on Apple Silicon — with zero recording bots entering your calls.
- **All-in-One Built-In Offline Models (`239 MB`)**: The Apple Developer ID signed & notarized DMG bundles SenseVoice ASR, Silero VAD, and CAM++ voiceprint models right inside `PobSense.app` for zero post-install downloads. Pure native footprint (zero Electron) with **~60 MB** idle RAM; the CoreML inference worker auto-unloads after 60s of inactivity.
- **No Subscription Lock-in, Full Local MCP Loop**: Never lose AI meeting summaries inside chat windows — Claude, Cursor, or any local agent writes structured, illustrated minutes directly back into PobSense's local Safari-Paper desk via MCP.

## Key Capabilities (`v0.1.15`)

### Live Meeting Copilot & Illustrated Paper Minutes

Need a real-time AI copilot mid-meeting? PobSense automatically anchors onto your active unclosed **Meeting Start** marker — isolating earlier calls — and exports an **open-ended incremental cursor** (`start_ms >= anchor` & `start_ms > <last_seen_ms>`, zero closed `end_ms`) in one click. Your local agent (Claude / Cursor / Antigravity) polls new speech incrementally to surface aligned conclusions, spot hidden risks, and suggest ready-to-ask follow-up questions — then writes structured minutes with `@owner` todos and captured slide thumbnails straight back via MCP when you wrap up.

[![PobSense Live Meeting Copilot Demo (Click to Play 1080p Video)](https://dl.pobbot.com/pobsense/media/v013-feat6-en.jpg)](https://dl.pobbot.com/pobsense/media/v013-feat6-en.mp4)

> Click the poster to watch 1080p feature walkthroughs: [Live Meeting Copilot (MP4)](https://dl.pobbot.com/pobsense/media/v013-feat6-en.mp4) · [AI Minutes MCP Loop (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat3-en.mp4) · [Caret-Follow Dictation (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat1-en.mp4) · [Zoomable Timeline (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat2-en.mp4) · [2D Voiceprints & Mute (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat4-en.mp4) · [Lexicon Fix & Capture (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat5-en.mp4)

1. **Refined Compact `13pt` Right-`⌘` Caret-Follow Dictation HUD + Right-`⌥` Retina Red-Box Capture**
   - **Compact Caret-Follow HUD**: Hold Right `⌘` to float a crisp native `13pt` frosted charcoal capsule (`240–380 × 52–70 pt`, ~50% smaller footprint with a calmer waveform and header) directly above your active text cursor (`220 ms` local CoreML streaming with incremental prefix commit across 5 languages & mixed speech, zero focus steal; switchable to the classic bottom pill anytime);
   - **Retina Red-Box Annotations**: Tap Right `⌥` on any display for Retina region screenshots, video, or GIFs (tap Right `⌥` again to cancel), with built-in **Box (`R`)** and **Undo (`⌘Z` / `Delete`)** `#EB2929` multi-box annotations composited at full native Retina resolution.
2. **Live Meeting Copilot & Illustrated Safari-Paper Meeting Minutes (Local MCP Loop)**
   - 1-click **Copy for AI** automatically recommends **Live Meeting** when recording or an unclosed `Meeting Start` marker is active, emitting dual-channel MCP (`pobsense_timeline` `start_ms`/`after_ms`) + read-only SQLite incremental cursors with anti-bleed anchoring;
   - Local agents (or `pobsense minutes save` CLI) write structured minutes back via `pobsense_save_meeting_minutes` into the Safari-Paper v2.0 desk — complete with de-noised `@mentions`, clickable audio-jump ranges, topic conclusions, checkable `@owner` todos, an **auto-matched 2-column captured slide gallery**, and a live right-rail Outline (TOC) & TODO progress companion;
   - Export via Markdown, **Rich Text** (paste cleanly into Feishu / Lark / Notion), high-res Share PNG, or print-ready PDF, with atomic global person rename sync.
3. **Zoomable 24-Hour Timeline + Visual Capture & Offline Apple Vision OCR (Beta)**
   - Cursor-centered mousewheel zoom down to 20-minute views (1-minute bars), Select/Pan tools, bidirectional timeline ↔ transcript sync, and 1-click Meeting Start / End / Range tagging persisted to SQLite, MCP, and Copy for AI;
   - **Visual Capture & Offline Apple Vision OCR (Beta)**: ScreenCaptureKit meeting-window capture renders `72×44px` rounded inline thumbnails with `360px` hover previews; offline Apple Vision OCR skips macOS window-chrome/traffic-light bars and filters icon noise; includes a **`Has Frames (N)`** filter pill, OCR full-text search, a `6.5%` diff threshold + `12s` auto-capture cooldown, and the zero-vision-token `pobsense_visual_frames` MCP tool;
   - **New in `v0.1.15` — 15s Single-Pass Dictation & Acoustic Silence Gate**: Raised `Right ⌘` live dictation single-pass decode and incremental checkpoint threshold to `15s` (eliminating mid-sentence cuts and stray periods between `6.5–12s`); added a pre-ASR acoustic silence gate (peak, RMS, and 20ms active-frame ratio) to block silent/fan-hiss hallucinations; upgraded overlap stitching with 1-char CJK cross-punctuation dedup and stray punctuation trimming; switched lexicon matching to longest-first order so shorter rules no longer truncate longer phrases.
   - **Real-Time Battery ASR & Wideband Archive**: Real-time transcription on MacBook battery is enabled by default with unlimited multi-batch auto-drain and 1-click **Flush** in the Web Console; audio archive upgraded to `16 kHz / 32 kbps` wideband AAC (still within the existing `400 MiB` 7-day rolling disk quota).
4. **Upgraded 2D Voiceprint Space & Speaker Diarization (Free Tier Includes Up to 5 Speakers)**
   - On-device 192-D CAM++ speaker matching plotted as "1 person = 1 star" in 2D space, featuring bounded-inertia EMA prototype adaptation, local-dip multi-speaker splitting (with laughter/burst veto), a `5s` context smoothing cap, and **relevant-only speaker filtering** with isotropic auto-fit zoom;
   - Count-sorted Speakers directory with inline `Assign` / `Rename`, bidirectional speaker ↔ transcript feed sync, 4-layer CAM++ Top-3 acoustic recommendation chips (with real similarity scores & double-click confirm), and 1-click anonymous bystander mute for open offices.
5. **Upgraded On-Device ASR · 65 Built-In Lexicon Rules & AI Voice Calibration · Offline Pinyin Search · System-Language Sync**
   - Bilingual pure-English routing, `3.0s` sparse speech rescue, adaptive low-gain headset normalization, and automatic owner voiceprint seeding from Right-`⌘` dictation;
   - Built-in `pobsense_core` + `ai_dev_common` (**65 public rules**, toggleable by pack or rule without counting against custom lexicon quota), **AI Voice Lexicon Calibration** (single-input Web panel + `pobsense lexicon` CLI), highlight-to-fix shared `lexicon.toml`, and sub-millisecond offline pinyin/homophone live search;
   - Full 5-locale UI (`en`, `zh-Hans`, `zh-Hant`, `ja`, `ko`) with automatic macOS system-language synchronization.
6. **Hardened Local Console & Triple-Verified Direct Auto-Updater**
   - Local Web Console binds strictly to `127.0.0.1` with loopback `Host` DNS-rebinding guard, constant-time auth checks, and bounded JSON payload limits; Direct builds verify `SHA-256` + Apple Notarization (`spctl`) + Team ID before atomic 1-click updates.

## Download & Requirements

### macOS Edition (`v0.1.15`)
- **Requirements**: macOS 15.0+ · Apple Silicon (M1 / M2 / M3 / M4)
- **Website & Feature Video Demos**: https://pobbot.com/sense/
- **Direct Notarized DMG (`v0.1.15` · `239 MB`, offline models built in)**: https://pobbot.com/dl/pobsense (also available under [GitHub Releases](https://github.com/jqlong17/pobsense/releases/latest) as `PobSense-0.1.15-arm64.dmg`)
- **SHA-256**: `a1e4158d3ba2aa12346dcc4959ba9dc9c18e025c5ffb465f0fc1b3461bff32e4`

### Android Free Offline Companion (`android-v0.2.0` · 100% Free)
- **Capabilities**: **All offline models pre-bundled for zero manual download**; 100% offline 5-language live transcription & **free external audio import** (`.m4a / .mp3 / .wav` & direct Share/Open from WeChat or Files), speaker diarization & interactive **2D Voiceprint Space**, full speaker management (create / rename / merge with backfill / mute / delete), one-tap meeting rename anywhere, instant 5-language UI switching & multilingual offline meeting summaries, and 5-minute idle model auto-unload — zero cloud uploads, works in Airplane Mode.
- **Requirements**: Android 7.0+ (API 24+) · `arm64-v8a` 64-bit devices (`>= 4 GB` RAM recommended)
- **Signed Release APK (`454.4 MB`, all offline models pre-bundled — install and use immediately)**: [PobSense-Android-v0.2.0-arm64.apk](https://github.com/jqlong17/pobsense/releases/download/android-v0.2.0/PobSense-Android-v0.2.0-arm64.apk) ([Release Notes](https://github.com/jqlong17/pobsense/releases/tag/android-v0.2.0))
- **SHA-256**: `cd6e296164935e469f474d4a0ca3fbef574a4f09f43e6d88d18e0c94a73e1647`

### Windows Edition (Coming Soon)
- Windows desktop edition is in the works — Star / Watch this repository to get notified on launch.

## Free Forever & Pro Pricing

- **Free Forever (`$0`)**: Unlimited offline 5-language caret-follow voice typing (`Right ⌘`), one-key Retina screenshots with red-box annotations (`Right ⌥`), **recent 3-day** meeting timeline + basic markers + Copy for AI + local MCP writeback (`pobsense_save_meeting_minutes`), **2D Voiceprint Space & Speaker Diarization (up to 5 confirmed speakers)**, and 65 built-in lexicon rules + up to **20 custom entries**.
- **7-Day Full Pro Free Trial**: No account, no credit card required on first launch. After expiry it **smoothly downgrades to Free Forever** (no lockout, no deleted history or existing speakers).
- **PobSense Pro Early Bird**: **`$9` one-time** (`$19` standard · no subscriptions) — unlocks unlimited speakers & 2D Voiceprint Space (mute nearby coworker, global rename sync), unlimited history & full search, professional exports (Rich Text for Feishu/Lark/Notion, PNG long image, PDF), and unlimited custom lexicon & inline annotations. Supports up to **3 personal Macs**, includes **perpetual free updates**, and a **14-day no-questions-asked refund**.

## Issues & Support

- Bug reports & feature requests: [GitHub Issues](https://github.com/jqlong17/pobsense/issues)
- License & support email: `support@pobbot.com`
