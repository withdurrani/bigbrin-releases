# bigbrin-releases

> Public distribution hub for signed & notarized macOS apps by [bigbrin](https://github.com/bigbrin).

This repository exists solely to host **release assets** (DMG files) for bigbrin apps. Source code lives in private repositories — only the signed, notarized binaries are distributed here.

---

## Available Apps

| App | Latest | Description | Download |
|---|---|---|---|
| **DiskSight** | v1.0 | Developer disk cleaner for macOS 26 Tahoe | [⬇ DiskSight-1.0.dmg](https://github.com/bigbrin/bigbrin-releases/releases/download/v1.0-disksight/DiskSight-1.0.dmg) |

---

## Installation

1. Download the `.dmg` for the app you want
2. Open the DMG and drag the app to your **Applications** folder
3. Eject the DMG
4. Launch the app from Applications

> All apps are signed with a **Developer ID Application** certificate and notarized by Apple. Gatekeeper will accept them without any security warnings.

---

## Release Tag Convention

Each release uses the format `v{version}-{appname}`:

```
v1.0-disksight     →  DiskSight 1.0
v1.1-disksight     →  DiskSight 1.1
v1.0-otherapp      →  OtherApp 1.0
```

This keeps each app's release history independent within the same repo.

---

## Verifying a Download (optional)

Every DMG can be verified with Apple's `spctl` tool after installation:

```bash
spctl --assess --type exec /Applications/DiskSight.app
# Expected output: /Applications/DiskSight.app: accepted
```

---

## Apps

### DiskSight

A native macOS 26 Tahoe tool that scans your Mac for developer disk clutter and safely moves it to Trash.

- Scans 31 categories: node_modules, Xcode Derived Data, Docker, iOS Simulators, npm/yarn/pnpm cache, Python venvs, Rust/Cargo, VS Code extensions, and more
- Smart recommendations engine — flags safe-to-delete items automatically
- Always moves to Trash (never hard-deletes) — fully recoverable
- Results stream in live during scanning
- Native Liquid Glass design for macOS 26 Tahoe
- Requires Full Disk Access (prompted on first launch)

**Requirements:** macOS 26 Tahoe or later · Apple Silicon & Intel · Free

[⬇ Download DiskSight 1.0](https://github.com/bigbrin/bigbrin-releases/releases/download/v1.0-disksight/DiskSight-1.0.dmg)

---

## Questions or Issues

If a download link is broken or you have a problem with an app, [open an issue](https://github.com/bigbrin/bigbrin-releases/issues).
