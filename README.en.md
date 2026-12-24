<div align="center">

# PobSense
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-jqlong17-pobsense-f12a4867/badge.svg)](https://www.tensorblock.co/mcp/servers/github-jqlong17-pobsense-f12a4867)


**Local eyes & ears for any AI on Mac — 220ms caret-follow offline dictation, zoomable 24h timeline with meeting markers, AI Meeting Minutes MCP loop & 2D Voiceprint Space**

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
- **Tiny Native Footprint**: Apple-notarized DMG is **3.76 MB** (zero Electron). Idle RAM is **~60 MB**, and the CoreML inference worker auto-unloads to `0 MB` after 60s of inactivity.
- **No Subscription Lock-in, Full AI Minutes Loop**: Never lose AI meeting notes in chat threads — Claude, Cursor, or any local agent writes structured minutes right back into PobSense's local Safari Paper desk via MCP.

## Key Capabilities (`v0.1.3`)

### Live Meeting Copilot (`New in v0.1.3`)

Need a real-time AI copilot mid-meeting? PobSense automatically anchors onto your active unclosed **Meeting Start** marker — isolating earlier calls — and exports an **open-ended incremental cursor** (`s.start_ms >= anchor` & `s.start_ms > <last_seen_ms>`, zero closed `end_ms`) in one click. Your local agent (Claude / Cursor / Antigravity) polls new speech incrementally to surface aligned conclusions, spot hidden risks, and suggest ready-to-ask follow-up questions — then writes structured minutes with `@owner` action items straight back via MCP the moment you say "meeting over."

[![PobSense v0.1.3 Live Meeting Copilot Demo (Click to Play 1080p Video)](https://dl.pobbot.com/pobsense/media/v013-feat6-en.jpg)](https://dl.pobbot.com/pobsense/media/v013-feat6-en.mp4)

> Click the poster to watch the 21s 1080p walkthrough: [Live Meeting Copilot (MP4)](https://dl.pobbot.com/pobsense/media/v013-feat6-en.mp4) · [AI Minutes MCP Loop (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat3-en.mp4) · [Caret-Follow Dictation (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat1-en.mp4) · [Zoomable Timeline (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat2-en.mp4) · [2D Voiceprints & Mute (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat4-en.mp4) · [Lexicon Fix & Capture (MP4)](https://dl.pobbot.com/pobsense/media/v007-feat5-en.mp4)

1. **Live Meeting Copilot & AI Meeting Minutes Loop (Open-Ended Incremental Cursor + Safari Paper Desk + MCP Writeback)**
   - **New in `v0.1.3` — Live Meeting Copilot**: Copy for AI automatically recommends **Live Meeting** when recording or an unclosed `Meeting Start` marker is active, emitting dual-channel MCP (`pobsense_timeline` `start_ms`/`after_ms`) + read-only SQLite incremental cursors with anti-bleed anchoring and 1-click post-meeting minutes writeback;
   - 1-click **Copy for AI** defaults to the Meeting Minutes preset with MCP writeback instructions (`pobsense_save_meeting_minutes`) and meeting boundary tags; local agents (or `pobsense minutes save` CLI) write structured minutes straight back into PobSense's **Minutes** tab;
   - Export via Markdown, **Rich Text** (paste cleanly into Feishu / Lark / Notion), high-res Share PNG, or print-ready PDF;
   - **New in `v0.1.1` — Safari-Paper v2.0 Console & Redesigned macOS Menu Bar**: De-noised inline `@mentions`, compact `2×2` hairline SVG action grid + live Outline (TOC) & TODO progress bar, unified Safari-Paper modals replacing all native browser prompts (with 1-click member quick-pick), zero-flash `?tab=...` reload routing, pure-index Copy-for-AI isolation with independent per-preset prompts, and a crisp SF-Symbol macOS menu bar with a live status header card & compact submenus.
2. **Zoomable 24-Hour Timeline & Meeting Tagging Toolbar**
   - Cursor-centered mousewheel zoom down to 20-minute views (1-minute bars), Select/Pan tools, resizable canvas (`120–440px`), and bidirectional timeline ↔ transcript click sync;
   - Tag Meeting Start, Meeting End, or drag colored Meeting Range bands (plus custom tags) automatically persisted to SQLite, MCP, and Copy for AI.
3. **Hold Right `⌘` Caret-Follow Live Caption HUD + Tap Right `⌥` Retina Capture**
   - Hold Right `⌘` to float a frosted charcoal live-caption capsule (`100% CoreML Local`) `14 pt` above your text cursor (`220 ms` streaming preview, zero focus steal, 5 languages & mixed speech); tap Right `⌥` anytime for Retina screenshots, video, or GIFs.
4. **2D Voiceprint Space & 1-Click Anonymous Bystander Mute**
   - Local CAM++ speaker matching (`>= 1.8s`), plotted as "1 person = 1 star" in 2D space. Mute nearby open-office chatter in one click so it vanishes from your timeline and AI prompts, with **excluded-speaker prototype deduplication and builtin-mic far-field gating** to dramatically cut redundant `Guest-N` profiles.
5. **Upgraded On-Device ASR · Word-Boundary Shared Lexicon · Cross-Tab Instant Search**
   - **High-Accuracy Local ASR**: Pure-English bilingual routing (eliminating Chinese hallucinations on English clips), `3.0s` sub-window sparse speech rescue, 10s VAD segment cap, and ASCII word-boundary + mixed-case `lexicon.toml` rules;
   - Highlight misheard terms inline to save into shared `lexicon.toml` and retroactively fix today's log; unified search highlights matches across Timeline, Speakers, Lexicon, and Meeting Minutes.
6. **30-Second Quick-Start Onboarding · Hardened Local Console · Verified Auto-Updater**
   - 5-locale Safari-Paper 3-step onboarding (live permission indicators, one-time SHA-256 verified ~208 MB CoreML offline model download with 0 bytes uploaded thereafter, and interactive Right `⌘` First-Win test box);
   - **Hardened Local Console**: Loopback `Host` DNS-rebinding guard, constant-time auth token checks, and bounded JSON payloads, plus SHA-256 + Apple Notarization + Team ID verified 1-click updates.

## Download & Requirements

- **Requirements**: macOS 15+ · Apple Silicon (M1 / M2 / M3 / M4)
- **Website & Feature Video Demos**: https://pobbot.com/sense/
- **Direct Notarized DMG (`v0.1.3` · `3.76 MB`)**: https://dl.pobbot.com/pobsense/PobSense-latest-arm64.dmg (also available under [Releases](https://github.com/jqlong17/pobsense/releases/latest))
- **SHA-256**: `69ee74606e4447a1793e937ecc6c3801f1b53381d7597248037c97a98cc287e8`

## Free Forever & Pro Pricing

- **Free Forever (`$0`)**: Unlimited offline 5-language caret-follow voice typing (`Right ⌘`), one-key screenshots (`Right ⌥`), **recent 3-day** meeting timeline + basic markers + Copy for AI + local MCP writeback (`pobsense_save_meeting_minutes`), and a basic local lexicon (up to **20 entries**).
- **7-Day Full Pro Free Trial**: No account, no credit card required on first launch. After expiry it **smoothly downgrades to Free Forever** (no lockout, no deleted history; background CoreML voiceprint embedding runs only in Trial/Pro to save CPU and battery on Free).
- **PobSense Pro Early Bird**: **`$9` one-time** (later `$19` standard · no subscriptions) — unlocks 2D Voiceprint Space & Speaker Diarization (mute nearby coworker, global rename sync), unlimited history & full search, professional exports (Rich Text for Feishu, PNG long image, PDF), and unlimited lexicon & inline annotations. Supports up to **3 personal Macs**, includes 1 year of updates + perpetual use of your version, and a **14-day no-questions-asked refund**.

## Issues & Support

- Bug reports & feature requests: [GitHub Issues](https://github.com/jqlong17/pobsense/issues)
- License & support email: `support@pobbot.com`
