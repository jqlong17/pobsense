# Security Policy

## Local-First Privacy Architecture

**PobSense** is engineered from the ground up so your audio never leaves your Mac:

- **Zero Audio Uploads & All-in-One Offline Models**: Microphone capture, system audio capture, CoreML speech recognition, 192-D speaker voiceprints, Apple Vision OCR, and local read-only MCP queries execute 100% on-device on Apple Silicon with all models bundled inside `PobSense.app`.
- **Hardened Local Web Console**: The on-demand local console binds strictly to `127.0.0.1` with loopback `Host` header validation (anti-DNS-rebinding), constant-time token comparison, and bounded JSON request body limits.
- **Code Signing & Apple Notarization**: Every official macOS `.dmg` release distributed through [GitHub Releases](https://github.com/jqlong17/pobsense/releases) and `https://dl.pobbot.com/pobsense/` is signed with our Apple Developer ID certificate (`T626DDUR47`), notarized by Apple, and stapled (`spctl -a -vv`).
- **SHA-256 Verification**: Every release publishes an exact SHA-256 checksum in both the GitHub Release notes and `https://dl.pobbot.com/pobsense/latest.json` (and the built-in Direct auto-updater verifies SHA-256 + `spctl` + Team ID before swapping).

Verify the latest downloaded DMG locally at any time:

```bash
shasum -a 256 PobSense-0.1.14-arm64.dmg
# Expected (v0.1.14): 6ee18bbced7a2d721c720988390a4f8088cd9eb8e5052733062f8462ecff1c3e
```

## Supported Versions

Security fixes are delivered to the latest release line:

| Version | Status |
| --- | --- |
| `0.1.14` (latest) | Supported |
| `< 0.1.14` | Unsupported (please upgrade to latest) |

## Reporting a Vulnerability

If you discover a security or privacy issue in PobSense, please report it privately instead of opening a public GitHub issue:

- **Email**: `support@pobbot.com` (subject prefix: `[SECURITY] PobSense`)
- **What to include**: macOS version, PobSense version, clear reproduction steps, and impact assessment.
- **Response SLA**: We acknowledge reports within **48 hours** and coordinate a fix and disclosure timeline with the reporter.
