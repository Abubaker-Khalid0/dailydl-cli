# Changelog

## 4.1.0 — 2026-12-28

- Update yt-dlp to 2026.12.12 and curl-cffi to 0.17.1 so Dailymotion extraction keeps working.
- Enable Chrome impersonation for provider requests; Dailymotion CDN now rejects clients without a browser TLS fingerprint.
- Require CPython 3.11 or newer, matching current yt-dlp support.
- Report curl-cffi in `--doctor`, and fail the check on Python older than 3.11.

## 4.0.0 — 2026-10-17

- Split the command-line application into a standalone installable project.
- Replace manual playlist parsing with maintained Dailymotion extraction through yt-dlp.
- Add strict URL/quality validation, machine-readable JSON, unique output directories, and functional subtitles.
- Enforce process-level deadlines and cancellation cleanup.
- Add offline regression tests, CI, dependency snapshot and build configuration.
