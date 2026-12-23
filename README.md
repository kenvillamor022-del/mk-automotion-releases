# Mk Automotion Releases

Official compiled releases and static Facebook OAuth callback pages for **Mk Automotion** (Windows Desktop & Android Mobile).

## Latest Release — `v1.0.31`
- **Windows Installer:** `Mk-Automotion-Setup-1.0.31.exe`
- **Android APK:** `Mk-Automotion-Mobile.apk`
- **Releases Page:** https://github.com/kenvillamor022-del/mk-automotion-releases/releases/latest

## Highlights in `v1.0.31`
- **`NewPipeExtractor v0.26.5` Native HD/4K YouTube Engine (Android):** Pure Java extractor (zero Python / zero `yt-dlp` / zero cookies) with automatic HD/4K upgrade & FFmpeg merge
- **In-App Browser Login — Auto-Cookies (PC & Mobile):**
  - **Windows PC:** Launches your real installed Google Chrome / Edge browser (no Google security block) and auto-saves cookies via local CDP as soon as sign-in completes
  - **Android Mobile:** Built-in WebView with `X-Requested-With` header stripped (`androidx.webkit`), Firefox Mobile UA default for YouTube + live `UA: FF / Chrome` toggle, and login auto-detection
- **One-Click `Check All Cookies Now`:** Live probe detects Alive vs Expired cookies before uploading (`Settings → Download & Cookies`)
- **Custom Thumbnail / Video Cover (Per Page):** Facebook Auto Frame, Source HD Thumbnail, or Custom Image Cover upload
- **Cookies Included in Backup / Restore:** `Export Backup (.json)` and `Restore Backup` now carry all saved cookie files
- **FB Page Auto-Shield:** Auto-pauses a page on `#368` / temporary spam block (`4h–24h`) with Telegram alert & 1-click resume
- **Auto-Clean Caption:** Strips creator URLs, `@mentions`, and Subscribe/Follow spam while keeping your page hashtags intact
- **Optional Pre-Upload HD / 2K / 4K Render (Per Page):** `Off` (default), `1080p`, `2K`, or `4K` render with hardware GPU auto-detection on PC
- Includes all `v1.0.30` features: multi-device Android crash fixes, Direct YouTube InnerTube backup, per-cookie Expired/Cooldown/Active status & delete controls, bulk multi-file cookies upload, and Business Manager posting

## Static Endpoints
- `latest.json` — In-app update metadata
- `connect-callback.html` — Cross-device & Same-Device Facebook OAuth callback helper
- `privacy.html` — Privacy Policy
- `data-deletion.html` — User Data Deletion Instructions
