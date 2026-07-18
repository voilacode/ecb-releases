# ECB — Exam Cover Browser · Releases

Public release channel for **ECB (Exam Cover Browser)** — signed installers +
auto-update manifests only. **The source code lives in a separate private repo.**

## Download

👉 **Download page (for users):** https://voilacode.github.io/ecb-releases/

Or grab any version directly from the [Releases](https://github.com/voilacode/ecb-releases/releases) tab.

## Editions

| Edition | Includes |
|---|---|
| **Pro** | Compilers + speech/writing analysis + full proctoring |
| **Voice** | Speech/writing analysis + full proctoring (no compilers) |
| **Lite** | Proctoring & lockdown only (smallest) |

## Auto-update

The app checks this repo on launch via `electron-updater`. Each edition has its
own channel (`pro` / `voice` / `lite`), so a Pro install only receives Pro
updates. Nothing here is source code — just build artifacts.
