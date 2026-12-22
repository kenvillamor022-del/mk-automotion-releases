# Mk Automotion Releases

Official compiled releases and static Facebook OAuth callback pages for **Mk Automotion** (Windows Desktop & Android Mobile).

## Latest Release — `v1.0.30`
- **Windows Installer:** `Mk-Automotion-Setup-1.0.30.exe`
- **Android APK:** `Mk-Automotion-Mobile.apk`
- **Releases Page:** https://github.com/kenvillamor022-del/mk-automotion-releases/releases/latest

## Highlights in `v1.0.30`
- **Multi-Device Android Download Fix:** Resolved `ERROR: I/O operation on closed file.` and `HTTP Error 403: Forbidden / fragment 1 not found` (removed `--no-part` & `--concurrent-fragments 4`, added `--no-cache-dir`, `yt-dlp` update lock + auto-repair + `_NIGHTLY` channel, writable download folder fallback, and separated cookie vs no-cookie YouTube clients)
- **Direct YouTube InnerTube Backup Engine (PC & Mobile):** Pure native HTTP/OkHttp YouTube extractor (zero Python, zero `yt-dlp`, zero cookies) with optional FFmpeg HD merge
- **No More 1-Second Retry Burn:** Synchronized Android `tick()` lock & atomic upload slot reservation
- **Per-Cookie Status & Delete Controls (PC & Mobile):** Every uploaded cookie file now shows **Active**, **Cooldown**, or **Expired** status with reason, individual **Delete** button, filter pills, and 1-click **Delete Expired** cleanup
- Includes all `v1.0.29` features: bulk multi-file cookies upload, Business Manager System User posting, Same-Device HTTPS OAuth auto-return, Android+PC single uploaded video delete (or keep & skip), and title document parser

## Static Endpoints
- `latest.json` — In-app update metadata
- `connect-callback.html` — Cross-device & Same-Device Facebook OAuth callback helper
- `privacy.html` — Privacy Policy
- `data-deletion.html` — User Data Deletion Instructions
