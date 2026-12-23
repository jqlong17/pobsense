<div align="center">

# PobSense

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
- **Tiny Native Footprint**: Apple-notarized DMG is **3.73 MB** (zero Electron). Idle RAM is **~60 MB**, and the CoreML inference worker auto-unloads to `0 MB` after 60s of inactivity.
- **No Subscription Lock-in, Full AI Minutes Loop**: Never lose AI meeting notes in chat threads — Claude, Cursor, or any local agent writes structured minutes right back into PobSense's local Safari Paper desk via MCP.

## Key Capabilities (`v0.1.1`)

1. **AI Meeting Minutes Loop (Safari Paper Desk + Local MCP Writeback + Roster & `@mention` Chips)**
   - 1-click **Copy for AI** defaults to the Meeting Minutes preset with MCP writeback instructions (`pobsense_save_meeting_minutes`) and meeting boundary tags; local agents (or `pobsense minutes save` CLI) write structured minutes straight back into PobSense's **Minutes** tab;
   - Export via Markdown, **Rich Text** (paste cleanly into Feishu / Lark / Notion), high-res Share PNG, or print-ready PDF;
   - **New in `v0.1.1` — Safari-Paper v2.0 Console & Redesigned macOS Menu Bar**: De-noised inline `@mentions`, compact `2×2` hairline SVG action grid + live Outline (TOC) & TODO progress bar, unified Safari-Paper modals replacing all native browser prompts (with 1-click member quick-pick), zero-flash `?tab=...` reload routing, pure-index Copy-for-AI isolation with independent per-preset prompts, and a crisp SF-Symbol macOS menu bar with a live status header card & compact submenus.
2. **Zoomable 24-Hour Timeline & Meeting Tagging Toolbar**
   - Cursor-centered mousewheel zoom down to 20-minute views (1-minute bars), Select/Pan tools, resizable canvas (`120–440px`), and bidirectional timeline ↔ transcript click sync;
   - Tag Meeting Start, Meeting End, or drag colored Meeting Range bands (plus custom tags) automatically persisted to SQLite, MCP, and Copy for AI.
3. **Hold Right `⌘` Caret-Follow Live Caption HUD + Tap Right `⌥` Retina Capture**
   - Hold Right `⌘` to float a frosted charcoal live-caption capsule (`100% CoreML Local`) `14 pt` above your text cursor (`220 ms` streaming preview, zero focus steal, 5 languages & mixed speech); tap Right `⌥` anytime for Retina screenshots, video, or GIFs.
4. **2D Voiceprint Space & 1-Click Anonymous Bystander Mute**
   - Local CAM++ speaker matching (`>= 1.8s`), plotted as "1 person = 1 star" in 2D space. Mute nearby open-office chatter in one click so it vanishes from your timeline and AI prompts; **`v0.1.0` adds excluded-speaker prototype deduplication and builtin-mic far-field gating** to dramatically cut redundant `Guest-N` profiles.
5. **Upgraded On-Device ASR · Word-Boundary Shared Lexicon · Cross-Tab Instant Search**
   - **New in `v0.1.0`**: Pure-English bilingual routing (eliminating Chinese hallucinations on English clips), `3.0s` sub-window sparse speech rescue, 10s VAD segment cap, and ASCII word-boundary + mixed-case `lexicon.toml` rules;
   - Highlight misheard terms inline to save into shared `lexicon.toml` and retroactively fix today's log; unified search highlights matches across Timeline, Speakers, Lexicon, and Meeting Minutes.
6. **30-Second Quick-Start Onboarding · Hardened Local Console · Verified Auto-Updater**
   - 5-locale Safari-Paper 3-step onboarding (live permission indicators, one-time SHA-256 verified ~208 MB CoreML offline model download with 0 bytes uploaded thereafter, and interactive Right `⌘` First-Win test box);
   - **New in `v0.1.0`**: Local Web console hardened with loopback `Host` DNS-rebinding guard, constant-time auth token checks, and bounded JSON payloads, plus SHA-256 + Apple Notarization + Team ID verified 1-click updates.

## Download & Requirements

- **Requirements**: macOS 15+ · Apple Silicon (M1 / M2 / M3 / M4)
- **Website & Feature Video Demos**: https://pobbot.com/sense/
- **Direct Notarized DMG (`v0.1.1` · `3.73 MB`)**: https://dl.pobbot.com/pobsense/PobSense-latest-arm64.dmg (also available under [Releases](https://github.com/jqlong17/pobsense/releases/latest))
- **SHA-256**: `cb7c3782e455902bdc4b05c813d4c0f895d9af92569e13e6874c4cf81b6a2c86`

## Trial & Pricing

- **7-Day Full Pro Free Trial**: No account, no credit card required.
- **Free Tier After Trial**: Keeps 50 short EN/ZH dictations per day + Retina screenshots + today's timeline.
- **PobSense Pro Early Bird**: **$19 one-time (tax included)** ($29 standard, no monthly fee) for up to **3 personal Macs**, 1 year of updates + perpetual use of your version, and a **14-day no-questions-asked refund**.

## Issues & Support

- Bug reports & feature requests: [GitHub Issues](https://github.com/jqlong17/pobsense/issues)
- License & support email: `support@pobbot.com`
