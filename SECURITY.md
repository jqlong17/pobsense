# Security Policy

## Local-First Privacy Architecture

**PobSense** is engineered from the ground up so your audio never leaves your Mac:

- **Zero Audio Uploads**: Microphone capture, system audio capture, CoreML speech recognition, 192-D speaker voiceprints, and local read-only MCP queries execute 100% on-device on Apple Silicon.
- **Code Signing & Apple Notarization**: Every official macOS `.dmg` release distributed through [GitHub Releases](https://github.com/jqlong17/pobsense/releases) and `https://dl.pobbot.com/pobsense/` is signed with our Apple Developer ID certificate, notarized by Apple, and stapled (`spctl -a -vv`).
- **SHA-256 Verification**: Every release publishes an exact SHA-256 checksum in both the GitHub Release notes and `https://dl.pobbot.com/pobsense/latest.json`.

Verify a downloaded DMG locally at any time:

```bash
shasum -a 256 PobSense-0.0.6-arm64.dmg
```

## Supported Versions

Security fixes are delivered to the latest release line:

| Version | Supported |
| --- | --- |
| `0.0.6` (latest) | :white_check_mark: |
| `< 0.0.6` | :x: (please upgrade to latest) |

## Reporting a Vulnerability

If you discover a security or privacy issue in PobSense, please report it privately instead of opening a public GitHub issue:

- **Email**: `support@pobbot.com` (subject prefix: `[SECURITY] PobSense`)
- **What to include**: macOS version, PobSense version, clear reproduction steps, and impact assessment.
- **Response SLA**: We acknowledge reports within **48 hours** and coordinate a fix and disclosure timeline with the reporter.
