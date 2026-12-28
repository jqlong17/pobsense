# Changelog

## [0.1.15] - 2026-12-28

### Fixed & Improved
- **15s Single-Pass Live Dictation**: Raised `skip_vad` live dictation single-pass decode cap and incremental checkpoint threshold from `7.0s` / `11.5s` to `15.0s` (`240,000` samples, strictly within CoreML bucket 256), shifting the valley-cut search window to `[12.0s, 15.0s]` to eliminate mid-sentence splits and stray periods between `6.5–12.0s`.
- **Pre-ASR Acoustic Silence Gate**: Added `is_dictation_near_silence_pcm16_16k_wav` (checking peak, full-segment RMS, max 20ms-frame RMS, and active-frame ratio) to block pure silence, trailing silence, and fan-hiss hallucinations before invoking CoreML SenseVoice (fail-open on non-PCM/abnormal inputs to avoid dropping speech).
- **Dictation Overlap Stitching & 1-Char CJK Dedup**: Added `stitch_dictation_overlap_text` and mirrored improvements in Swift `stitchOverlapText`, adding 1-char CJK cross-punctuation overlap deduplication and stray leading/trailing punctuation cleanup while keeping meeting-minutes stitching semantics intact.
- **Longest-First Lexicon Matching**: Updated `apply_lexicon_corrections` to match error terms sorted by descending character length (preserving original order for ties) so shorter rules no longer truncate longer phrases.
- **Foundation from `v0.1.14`**: Retains the `16 kHz / 32 kbps` wideband audio archive, local-dip multi-speaker splitter (with zero/`NaN` embedding and inverted-bound guards), and `5s` context smoothing cap.

### Artifacts
- `PobSense-0.1.15-arm64.dmg` (`249,780,896` bytes / `239 MB`, offline models built in, Apple Developer ID notarized & stapled, Notary ID `8327ac38-5a2b-4c92-9847-c2f82c1bf187`)
- SHA-256: `a1e4158d3ba2aa12346dcc4959ba9dc9c18e025c5ffb465f0fc1b3461bff32e4`

## [0.1.14] - 2026-12-28

### Added & Improved
- **Real-Time Battery Transcription & One-Click Flush**: Enabled real-time on-device ASR on MacBook battery by default (`battery_deferred_capture = false`), removed the 200-segment batch cap for continuous multi-batch auto-drain, fixed the `max_segment_rowid()` done-cursor for live timeline updates, and added an accurate battery-deferred banner with one-click **Flush** (`POST /api/flush`) in the Web Console.
- **Native macOS `⌘V` Edit Menu & Paste Button in License Window**: Installed standard `NSApp.mainMenu` (`⌘V`/`⌘C`/`⌘X`/`⌘A`) across all 5 locales plus an explicit **Paste** button, automatic input focus, and whitespace/newline normalization in the Pro License window.
- **2D Voiceprint Space Filter & Free 5-Speaker Soft Cap**: Opened Speaker Diarization & 2D Voiceprint Space to Free Forever users (up to 5 confirmed speakers, preserving existing speakers after trial expiry), and added relevant-only speaker filtering (`All Prototypes ↔ Relevant Only`), isotropic auto-fit zoom, and a responsive `.vp-toolbar` across all 5 locales.
- **65 Built-In Lexicon Rules & AI Voice Lexicon Calibration**: Bundled `pobsense_core` (22 rules) and `ai_dev_common` (43 rules) with pack/rule toggles that never count against custom lexicon quotas, paired with single-input AI Voice Calibration in the Web Console and `pobsense lexicon {prompt,list,upsert,delete,calibrate,samples}` CLI.
- **Wideband `16 kHz / 32 kbps` Audio Archive & Speaker Splitting Upgrade**: Fixed CoreAudio silent `12 kHz` downsampling by upgrading `.m4a` archiving to `aac@16000 -b 32000 -c 1` (within the existing `400 MiB` 7-day rolling quota), upgraded the local-dip multi-speaker splitter (`1.5s` window / `0.5s` step, laughter/burst veto, `MAX_SPLIT_PARTS = 3` for `>= 10s` segments, zero/NaN embedding guard), and unified `MAX_CONTEXT_SMOOTH_MS = 5_000` to prevent long segments from being overwritten by adjacent speakers.
- **Lower-Latency Dictation & Capture Polish**: Added incremental prefix commit for Right-`⌘` dictation, second-tap Right-`⌥` cancel for screenshot overlay, per-request CoreML `autoreleasepool` drain, and Web Console viewport/optical-spacing fixes.

### Artifacts
- `PobSense-0.1.14-arm64.dmg` (`249,859,662` bytes / `239 MB`, offline models built in, Apple Developer ID notarized & stapled, Notary ID `814abde2-4c2d-419d-88f0-8b969ca3adc6`)
- SHA-256: `6ee18bbced7a2d721c720988390a4f8088cd9eb8e5052733062f8462ecff1c3e`

## [0.1.13] - 2026-12-25

### Changed
- **精修右 Command 实时转写跟随浮窗**：字幕字号收紧为 macOS 原生 `13pt Regular`（行高 `18pt`），浮窗宽度与高度整体缩减约 50%（`240–380 × 52–70 pt`），波形条与顶栏信息更轻盈克制。
- **抓拍画面与离线 OCR（实验）全面升级**：
  - 时间轴转写行升级为 `72×44px` 圆角实景缩略图卡片与鼠标悬停 `360px` 清晰预览，并补齐 5 语种「实验」标识与说明；
  - Vision OCR 自动跳过顶部 `3.8%` 窗口红绿灯/标题栏区域并过滤图标噪声，新增「带画面 (N)」筛选胶囊且支持顶部搜索画面 OCR 文字；
  - Safari 纸面会议纪要自动嵌入该时段关键抓拍画面（2 列画廊 + 右侧大纲目录）；
  - 自动变帧差分阈值提升至 `6.5%` 并增加 `12 秒` 冷却期，避免同句重复抓拍。

### Artifacts
- `PobSense-0.1.13-arm64.dmg`（`249,776,972` 字节 / `239 MB`，全内置离线模型，Apple Developer ID 公证盖章，Notary ID `9217f00b-e1d9-493d-b2f9-d2aa4fa6ca9a`）
- SHA-256: `772621f556bf8ad5e5a6545fa6f2db4c4e752dff97fd9bb067377412d6a9431d`

## [Unreleased]

- **Updated Pricing & Entitlement Model (Freemium + `$9` Early-Bird Pro)**:
  - **Free Forever (`$0`)**: Unlimited offline 5-language caret-follow voice typing (`Right ⌘`), one-key screenshots (`Right ⌥`), **recent 3-day** meeting timeline with basic markers, Copy for AI, local MCP writeback (`pobsense_save_meeting_minutes`), and a basic local lexicon (up to **20 entries**)
  - **Smooth Post-Trial Downgrade**: First launch includes a **7-day full Pro trial**; after expiry the app smoothly downgrades to Free Forever with no lockout and no deleted history (background CoreML voiceprint embedding runs only in Trial/Pro to save CPU and battery on Free)
  - **Pro Early Bird — `$9` One-Time** (later `$19` standard · no subscriptions): Unlocks 2D Voiceprint Space & Speaker Diarization (mute nearby coworker, global rename sync), unlimited history & full search, professional exports (Rich Text for Feishu, PNG long image, PDF), and unlimited lexicon & inline annotations

## v0.1.12 (2026-12-25)

- **Apple Developer ID Signed & Notarized DMG**: `239 MB` all-in-one offline edition (`SHA-256: f7e9547dc4217ce19e09efa9630cc2435ec22d34e3f9224ef5b2a1c4bd30b723`, Notary ID `a4dd91d0-6a03-4526-adfe-15ff0f4493d3`)
- **Meeting Window / Screen Capture + Offline Apple Vision OCR + Zero-Vision-Token MCP**:
  - Added Timeline **Capture Frame** toolbar picker powered by macOS ScreenCaptureKit with concurrent 320px live thumbnails, strict wallpaper/backstop/ghost-window filtering, 64×36 `VisualDiffGrid` auto-change watch, per-sentence frame binding & lightbox preview, offline Apple Vision OCR, and `pobsense_visual_frames` MCP tool with Free-tier 3-day history gating
- **Product-Grade Speaker Diarization Upgrade**:
  - Added bounded-inertia EMA prototype merging (`MAX_PROTOTYPE_EMA_WEIGHT = 32`) so high-sample-count voiceprints adapt smoothly across mic/room switches
  - Added `AudioTrack::Mic`-only owner clear-lead matching with nearby-colleague veto (`>= 0.56`) and Day-1 zero-colleague runner floor (strictly isolated from `system` track)
- **Speakers & Meeting Minutes UX Overhaul**:
  - Count-sorted Speakers directory (descending by active-scope dots) with inline `Assign` / `Rename` row actions
  - Bidirectional speaker selection synced to the right transcript feed while suppressing the global `Latest` indicator
  - 4-layer 192-d CAM++ acoustic recommendation chips in the Assign modal with real similarity scores and double-click confirm
  - Offline `<1ms` pinyin/homophone/fuzzy-syllable live search (`POST /api/pinyin`) across all confirmed speakers & meeting minutes participants
- **Region Screenshot Red-Rectangle Annotation**:
  - Added **Box (`R`)** and **Undo (`⌘Z` / `Delete`)** controls to the `Right ⌥` screenshot bar for multi-box `#EB2929` annotations composited at full native Retina resolution
- **macOS System-Language Auto-Sync**:
  - Opening Timeline now automatically follows the resolved macOS system language (or Menu Bar `Interface Language` setting) on both cold and warm launches

## v0.1.11 (2026-12-24)

- **All-in-One Offline Edition (`239 MB`)**: Bundled SenseVoice ASR, Silero VAD, and CAM++ speaker voiceprint models directly inside `PobSense.app` for zero-download first run
- **Audio & Voiceprint Hardening**: Adaptive noise floor and soft normalization for low-gain headsets (e.g. EarPods), automatic owner voiceprint seeding from Right-⌘ dictation, multi-monitor screenshot overlay, Dock Quit fix, transient mechanical noise filtering, and top-level Menu Bar onboarding & diagnostics

## v0.1.3 (2026-12-23)

- **Apple Developer ID Signed & Notarized DMG**: `3.76 MB` (`SHA-256: 69ee74606e4447a1793e937ecc6c3801f1b53381d7597248037c97a98cc287e8`, Notary ID `58a8dc9b-4433-4f19-8ce6-15f60438059e`)
- **Live Meeting Copilot Preset (`会议进行中`) in Timeline → Copy for AI**:
  - Streamlined Copy-for-AI prompt presets to 4 high-leverage modes across all 5 locales (**Live Meeting**, **Meeting Notes**, **Extract Ideas**, **Index Only**; removed redundant `Summary` preset) with a crisp single-row layout and automatic live recommendation whenever recording is active or an unclosed `meeting_start` marker exists today
  - **Open-Ended Incremental Cursor & Anti-Bleed Anchor**: Emits open-ended lower-bound queries (`s.start_ms >= <anchor_ms>`) + incremental cursor template (`s.start_ms > <last_seen_ms>`, zero hardcoded `end_ms` / `BETWEEN`), prioritizing brushed range start → latest unclosed `meeting_start` marker → 15 minutes ago so earlier ended meetings never bleed in
  - **Built-in Live Copilot Prompt & Post-Meeting Writeback**: Drives Claude / Cursor / Antigravity / Codex to track new speech every 60–90s, surface aligned conclusions, spot logical gaps, suggest 2–3 ready-to-ask follow-up questions, and save structured minutes via `pobsense_save_meeting_minutes` (or CLI fallback) when you say "meeting over"
  - **Feature Video Walkthrough**: [中文演示 (1080p MP4)](https://dl.pobbot.com/pobsense/media/v013-feat6-zh.mp4) · [English Walkthrough (1080p MP4)](https://dl.pobbot.com/pobsense/media/v013-feat6-en.mp4)
- **MCP `pobsense_timeline` Incremental Fetching**:
  - Extended `pobsense_timeline` with optional `start_ms` (inclusive `>=`), `after_ms` (strict `>`), and `limit` parameters, returning cleaned segments (excluding echo bleed, folded backups, and muted voices) plus `cursor.last_seen_ms`

## v0.1.2 (2026-12-23)

- **Apple Developer ID Signed & Notarized DMG**: `3.74 MB` (`SHA-256: f04d1950b14a681d715f3ac19e5da84ace5004a61934e2cea110e204c1d58a3b`, Notary ID `fa1824b0-ae6a-4718-a5e6-1c096e76f038`)
- **One-Time Online Tracked Invite Code Redemption (`POBS-INV-XXXX-XXXX`)**:
  - Direct/DMG builds now support one-time online invite codes (`POBS-INV-...`) that redeem **once** against `https://pobbot.com/api/invite/redeem` upon activation, then persist locally in Keychain and run **100% offline forever after** (deactivation clears local storage with zero external requests)
  - Full backward compatibility with existing zero-network offline VIP invite codes (`POBS-VIP-...`) and paid Creem license keys; strictly isolated from Mac App Store builds (`#if !POBSENSE_MAS`)

## v0.1.1 (2026-12-23)

- **Apple Developer ID Signed & Notarized DMG**: `3.73 MB` (`SHA-256: cb7c3782e455902bdc4b05c813d4c0f895d9af92569e13e6874c4cf81b6a2c86`, Notary ID `02a85110-b0fd-4404-b260-8700505b203a`)
- **Safari-Paper v2.0 Full Web Console Redesign**:
  - **Meeting Minutes Desk**: De-noised inline `@mention` links (calm dotted ink-blue underline with hover tint), floating paper sheet directly on the `#ededf0` desk (removed double-boxed outer frame), numbered `01` topic chips, lead-phrase bolding on long bullets, compact `2×2` monochrome hairline SVG action grid, and a live right-rail **Outline (TOC) + TODO Progress** companion with scroll-spy
  - **Timeline, Speakers & Lexicon Tabs**: Unified `1520px` centered width parity across all 4 tabs, single-CTA focus scarcity with native macOS floating-white `.seg-ctrl.seg-soft` segmented controls, non-wrapping 2D Voiceprint legend, pixel-aligned Lexicon headers, and calm `.btn-danger-ghost` row delete actions
- **Unified Safari-Paper Modals & Zero-Flash Tab Routing**:
  - Replaced all 9 native `window.prompt` / `window.confirm` browser alerts with a unified `#spDialogMask` modal (supports `Enter`/`Esc` and 1-click existing-member replacement pills on person rename)
  - Added synchronous `<head>` `data-boot-tab` routing lock so reloading `?tab=minutes` / `?tab=speakers` / `?tab=lexicon` paints with **0-frame flash**
- **Copy-for-AI Pure-Index Fix & Independent Per-Preset Prompts**:
  - Fixed `Index Only` (`纯索引`) and `Summary` (`通用整理`) presets leaking meeting-minutes or MCP/CLI writeback instructions — only `Meeting Notes` attaches MCP/CLI writeback; `Index Only` emits strictly the time-slice index & read-only SQL command
  - Added independent per-preset prompt persistence (`localStorage`) with per-tab **Reset default**, fixed preset-switch popover dismissal, and added 5-locale × 4-preset automated regression tests
- **macOS Native Menu Bar Redesign**:
  - Replaced the 22-row flat text dropdown with a Safari-Paper live status header card (emerald/gray dot, monospaced tabular runtime & audio source), native monochrome macOS SF Symbols on every action, and 3 clean submenus (**Voice & Dictation**, **Appearance & Preferences**, **Permissions & Guide**)

## v0.1.0 (2026-12-23)

- **Apple Developer ID Signed & Notarized DMG**: `3.72 MB` (`SHA-256: fd4aacd3471a0c02033d0242726912f537bbd92a99e7933086a27c6703496f50`, Notary ID `b5510f85-3610-4844-8e78-760a658af299`)
- **On-Device ASR Self-Evolution & Audio Pipeline Upgrade**:
  - Pure-English bilingual Whisper routing preserves pure-EN utterances without Chinese hallucination
  - `>= 4.0s` sparse CTC `3.0s` sub-window rescue recovers soft/fragmented speech in long segments
  - ASCII word-boundary & mixed-case lexicon matching in `lexicon.toml` (prevents substring false replacements while supporting exact-case brand/acronym fixes)
  - Excluded-speaker prototype deduplication reduces redundant `Guest-N` creation from muted background voices
  - 10s VAD segment cap and builtin-mic far-field dual `p90/p50` RMS gating improve segmentation accuracy in open offices
- **Meeting Minutes Roster Auto-Sync & Clickable `@mention` UI**:
  - Automatically syncs meeting participants and `@owner` mentions into the unified speaker directory with `has_voiceprint` status flags
  - Adds directory-only badges and clickable `@mention` filter chips in the Safari-Paper Web Console
  - Adds `pobsense minutes save` and `pobsense minutes list` CLI commands for local scripting and agent automation
- **Local Web Console Security Hardening**:
  - Loopback `Host` header validation (prevents DNS-rebinding attacks), constant-time auth token comparison, and bounded JSON request body limits on the local Web HTTP server
- **Isolated Data Directory & `v0.1.0` Milestone Parity**:
  - Custom `--data-dir` runs automatically isolate from iCloud shared `lexicon.toml` sync; unified version `0.1.0` across Rust CLI, daemon, Swift app bundle, DMG, and auto-updater manifest

## v0.0.9 (2026-12-22)

- **Apple Developer ID Signed & Notarized DMG**: `3.67 MB` (`SHA-256: c221b5053decd1ba64c0f7c0183cbf55e99adbac433311bf96a58260a07fb8ef`)
- **Rock-Solid Standalone First Launch**: Fixed standalone DMG double-click exit on `/dev/null` stdin, ensured canonical `~/.pobsense` data storage, automatic bundled daemon startup, and non-blocking Keychain initialization with `0600` local fallback
- **30-Second Quick-Start Onboarding & Verified CoreML Model Download**: Added 5-locale Safari-Paper 3-step onboarding window (live permission lights, one-time SHA-256 & Tar-Slip verified ~208 MB CoreML offline model download from `dl.pobbot.com` with 0 bytes uploaded thereafter, and an interactive Right `⌘` First-Win test box; zero popups for existing users)
- **Direct Checkout Routing & Version Parity**: Unified version `0.0.9` across CLI, daemon, and app bundle

## v0.0.8 (2026-12-22)

- **Apple Developer ID Signed & Notarized DMG**: `3.58 MB` (`SHA-256: 4f7739a30e582eb74f07775afeab4c2e140d84d454572a96240825bbd136b8da`)
- **Secure Built-In Auto-Updater (Direct DMG)**: Checks `https://dl.pobbot.com/pobsense/latest.json` silently on launch & every 24h (plus manual **Check for Updates…** in the menu bar), verifies SHA-256 + Apple Notarization (`spctl`) + `TeamIdentifier=T626DDUR47` before atomic swap & restart
- **Day 5–7 Personal Trial Value Recap Banner**: Displays your own local audio hours, transcripts, meetings, and voiceprint count during the final 3 days of the 7-day trial with a calm 1-click upgrade link
- **Web Console UI Polish**: Fixed `.topbar` `z-index` layering so the top-right **More** menu never clips behind the timeline card

## v0.0.7 (2026-12-22)

- **Apple Developer ID Signed & Notarized DMG**: `3.47 MB` (`SHA-256: 236ee31c6ca6a828555987dc1622b1c0cc2a64e37a41bee69406faeda619cefb`)
- **AI Meeting Minutes Loop (Safari Paper Desk + Local MCP Writeback)**: 1-click **Copy for AI** now defaults to a structured Meeting Minutes preset with MCP writeback instructions (`pobsense_save_meeting_minutes`) and tagged meeting boundaries; Claude / Cursor / local Agents write structured minutes straight back into PobSense's **Minutes** tab (summary, participants, clickable audio-jump range, topic-grouped conclusions, checkable `@owner` + due-date Todos, links, and risk notes)
- **1-Click Share & Global Person Rename**: Copy Markdown, copy **Rich Text** (paste cleanly into Feishu / Lark / Notion with formatting preserved), generate a high-res share PNG card, export `.md`, or print PDF via `@media print`. Clicking any participant or `@owner` to rename (or setting your own real name) atomically syncs across all historical minutes and speaker voiceprint profiles
- **Zoomable 24h Timeline & Meeting Tagging Toolbar**: Cursor-centered mousewheel zoom down to 20-minute views (adaptive 1-minute bars), Select/Pan tools, resizable canvas (`120–440px`), bidirectional timeline ↔ transcript click sync, and top tagging toolbar (Meeting Start / Meeting End / Meeting Range + custom point & colored range markers written into SQLite, MCP, and Copy for AI)
- **Full-App Safari Paper UI & Cross-Tab Instant Search**: Unified cool-gray desk + crisp white paper hierarchy, hairline monochrome icons, viewport-locked independent panes, and top search bar highlighting matches across Timeline, Speakers, Lexicon, and Meeting Minutes

## v0.0.6 (2026-12-22)

- **Apple Developer ID Signed & Notarized DMG**: `3.36 MB` (`SHA-256: 48b9a57becba7c16181d62fe9e7d253cf6ffc1c19fb3a79a756202f8d49c6ef7`)
- **Caret-Follow Live Caption HUD (New Default)**: Hold Right `⌘` to display a dark charcoal frosted capsule (`NSVisualEffectView` + mint waveform bars + `100% CoreML Local` badge) `14 pt` directly above your active text cursor or mouse pointer
- **Ultra-Fast On-Device Streaming Preview**: `220 ms` first-token / `280 ms` periodic CoreML streaming captions with adaptive width (`340–560 pt`), 1–2 line auto-expansion, smooth tail scrolling, zero focus steal (`.nonactivatingPanel`), zero flicker on release, and `180 ms` soft fade-out
- **Switchable Dual HUD Styles**: Toggle anytime between the new **Caret-Follow Live Caption** and classic **Minimal Bottom Pill** directly from the menu bar (fully localized in 5 languages)

## v0.0.5 (2026-12-21)

- **Apple Developer ID Signed & Notarized DMG**: `3.29 MB` (`SHA-256: 0cd38d35c4511551d912fa12d388afa648f5f668bc8649d94f03d93ad334baf9`)
- **2D Voiceprint Space & `>= 1.8s` Real-Time Diarization**: Multi-device speaker prototypes, 1-person-1-star canvas, sentence-centered match & Top-3 candidate inspection
- **1-Click Anonymous Mute for Nearby Voices**: Hide chatty open-office background speakers across timeline, Copy for AI, and local read-only MCP without naming them
- **Highlight-to-Fix Lexicon (`lexicon.toml`)**: Fix misheard terms inline and retroactively patch today's transcript
- **5-Language Native UI & Web Console**: Full `zh-Hans`, `zh-Hant`, `en`, `ja`, `ko` localization with zero untranslated leaks
- **Offline License Activation**: 7-day full Pro free trial (no account/card) and keyless offline Pro activation for up to 3 personal Macs
