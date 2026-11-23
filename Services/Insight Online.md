---
type: service
server: "[[Insight VPS]]"
status: running
url: https://13.140.89.146
port:
deployed: 2026-11-22
repo: https://github.com/SpaaceCowboy/project-insight
---
# Insight Online

Backend for Midori (formerly Insight) (accounts, community puzzles), plus the public APK download at `/INSIGHT-online.apk`. Project: [[Insight]].
Server paths (from DEPLOYMENT.md): `/opt/insight-online` (backups in `/opt/insight-online/backups`), release stages `/opt/insight-release-*`, old APKs in `/root/insight-apk-rollbacks`.

## How to deploy / update

```sh

```

## Notes

- Google sign-in uses the Web OAuth client ID `23451949348-8sq17di0cd7qnubngpbae2l1m6c5v9vm.apps.googleusercontent.com` in `/opt/insight-online/.env` and in the app build. Google Cloud must also have an **Android OAuth client** for `com.insightpuzzle.app` and signing SHA-1 `B9:1D:DA:64:02:61:F0:5F:E1:F3:89:90:AE:B7:F0:88:CE:A3:D2:D0`.
- Password reset email is disabled: `MAIL_DELIVERY_MODE=disabled` in `/opt/insight-online/.env`. Set it to `smtp` and add `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `MAIL_FROM`, `SMTP_USER` and `SMTP_PASSWORD` (Gmail App Password) to enable the app's Forgot password flow.
- Run Android emulators on this VPS only; keep the isolated fixture and test database separate from production and stop them after verification.

## Log

- 2026-10-25: Added
- 2026-10-26: Published Android v0.2.13 at the existing APK URL. Backend, migration 010 and store-only feedback remain unchanged. Previous v0.2.12 APK retained under /root/insight-apk-rollbacks/INSIGHT-online-v0.2.12-before-paging.apk.
- 2026-10-26: Published Android v0.2.14; retained /root/insight-apk-rollbacks/INSIGHT-online-v0.2.13-before-sheets.apk. Backend remains healthy with 13 accounts, 126 puzzles and all 80 seed puzzles; migration 010 and stored feedback unchanged. VPS test processes stopped.
- 2026-10-26: Deployed 24-item discovery backend and Android v0.2.15. Encrypted backup restored successfully before rollout; previous runtime is /opt/insight-rollback-before-035 and previous APK is /root/insight-apk-rollbacks/INSIGHT-online-v0.2.14-before-platforms.apk. No migration; store-only feedback retained. Health verified with 13 accounts, 126 puzzles and all 80 seed puzzles; test processes stopped.

- 2026-10-27: Deployed username-validation backend and Android v0.2.16. Existing accounts preserved; no migration and feedback remains store-only. Encrypted backup insight-20261027T100417Z.dump.age restored before rollout, with a fresh backup immediately before deployment. Previous runtime: /opt/insight-rollback-before-036; previous APK: /root/insight-apk-rollbacks/INSIGHT-online-v0.2.15-before-creator-memory.apk. Public checksum and live health verified: 13 users, 127 puzzles, all 80 seed puzzles. VPS test processes stopped and isolated test database dropped.

- 2026-10-27: Deployed Android v0.2.17 and backend username validation, UTC daily publishing limit and optional 28-item grid pages. No migration; existing accounts and stored feedback preserved. Encrypted backup insight-20261027T184149Z.dump.age restored before rollout, then a fresh backup ran before deployment. Previous runtime: /opt/insight-rollback-before-037; previous APK: /root/insight-apk-rollbacks/INSIGHT-online-v0.2.16-before-languages.apk. Public checksum and live health verified with 13 users, 129 puzzles and all 80 seed puzzles. VPS test processes stopped; isolated test database dropped.

- 2026-10-28: Deployed Midori v0.2.18 with level badges and case-insensitive share-code list search. No migration; existing app identity/data and stored feedback preserved. Encrypted backup insight-20261028T125110Z.dump.age restored before rollout; fresh backup also ran before deployment. Previous runtime: /opt/insight-rollback-before-038; previous APK: /root/insight-apk-rollbacks/INSIGHT-online-v0.2.17-before-midori.apk. Public checksum and health verified with 14 users, 140 puzzles and all 80 seed puzzles. VPS tests stopped and isolated database dropped.
- 2026-10-31: Deployed Midori v0.2.19 (code 30) and expanded username-filter backend (word list + 6→g). No migration; existing accounts, app identity and stored feedback preserved. Encrypted backup insight-20261031T183029Z.dump.age ran before rollout. Previous runtime: /opt/insight-rollback-before-039; previous APK: /root/insight-apk-rollbacks/INSIGHT-online-v0.2.18-before-039.apk. Public SHA-256 183a0f11…63be200b and health verified with 15 users, 156 puzzles and all 80 seed puzzles. VPS emulator stopped and test database dropped.
- 2026-11-01: Deployed the 206-level campaign asset for Midori v0.2.20 (code 31): only `app/src/main/assets/levels.json` was replaced, so the server now validates levels 1–206; no migration or code module changed. Encrypted backup insight-20261101T093552Z.dump.age ran before rollout; previous asset kept at /opt/insight-rollback-before-040/levels.json and the previous APK at /root/insight-apk-rollbacks/INSIGHT-online-v0.2.19-before-040.apk. Public SHA-256 0509a319…afac304e0 and health verified with 16 users, 159 puzzles, 53 campaign rows, 250 XP rows and all 80 seed puzzles; content_claims stayed 364 because the six studio levels were already published community puzzles.
- 2026-11-01: Published the Midori v0.2.21 APK (code 32) at the same URL. APK-only: no backend module, migration, asset or restart, and the service has stayed up since the v0.2.20 rollout. Previous APK kept at /root/insight-apk-rollbacks/INSIGHT-online-v0.2.20-before-041.apk. Public SHA-256 74ce9112…42174d634 verified over HTTPS; /health ok. VPS checks: 63 unit tests, 22 preview device tests, four compact 360x640/200% checks, signed v0.2.20→v0.2.21 upgrade with identical `insight.xml`.
- 2026-11-02: Published Midori v0.2.22–v0.2.25 (codes 33–36) APK-only; no backend module, migration, asset or restart, and the service has stayed up since the v0.2.20 rollout. v0.2.25 kept the previous APK at /root/insight-apk-rollbacks/INSIGHT-online-v0.2.24-before-045.apk. Public SHA-256 3ff61f37…e84de1eb9 verified over HTTPS; /health ok. VPS checks for v0.2.25: 63 unit tests, 22 preview device tests, four compact checks, an Android 8 launcher-icon switch that kept the process, and a signed v0.2.24→v0.2.25 upgrade with identical `insight.xml`.
- 2026-11-04: Deployed the Google sign-in and password-recovery backend and published Midori v0.2.26 (code 37). Migration 011 adds `users.google_sub` and a pending-mail index; Google Web client ID is configured; `MAIL_DELIVERY_MODE=disabled` until Gmail SMTP is installed. Encrypted backup insight-20261103T212915Z.dump.age ran before rollout; counts stayed 20 users, 172 grids, 119 campaign rows and 340 XP rows. Previous APK: /root/insight-apk-rollbacks/INSIGHT-online-v0.2.25-before-046.apk. Public SHA-256 00ac99d7…1df83848 verified; /health and `/v1/capabilities` ok. VPS checks: 19 server unit, 26 integration, 63 Android unit and the 31-test device suite on an isolated fixture. Android OAuth client and real Google account-picker test remain.
- 2026-11-12: Deployed the 100-level Journey backend for Midori v0.2.30 (code 41): replaced `dist/campaign.js`, `dist/online.js` and `levels.json`, and migration 013 cleared `campaign_progress` (204 → 0) and the Journey badges (14 → 0); 22 users, 333 grids, 37 other badges and 490 XP rows unchanged. `/v1/progress/import` now ignores imports without `journey: 2` (older APKs). Encrypted backup insight-20261112T192241Z.dump.age ran first; previous files are in /opt/insight-rollback-before-051 and the previous APK is /root/insight-apk-rollbacks/INSIGHT-online-v0.2.29-before-051.apk. Public SHA-256 1b788607…0e8d3ca48e verified; /health ok. Stopped the v0.2.29 leftovers (API 33 emulator, fixture on port 38861).
- 2026-11-22: Deployed the v0.2.33 backend (only `dist/discovery.js` and `dist/online.js`; no migration): the player list includes players without puzzles, and your own puzzles, bookmarks, following and followers no longer need Worlds. Published Midori v0.2.33 (code 44). Encrypted backup insight-20261122T120120Z.dump.age ran first; previous modules in /opt/insight-rollback-before-055, previous APK /root/insight-apk-rollbacks/INSIGHT-online-v0.2.32-before-055.apk. 13 users, 172 grids, 504 XP rows unchanged; /health ok on the IP and api.midoripuzzle.com. Was deployed: 2026-11-12.
- 2026-11-23: Published Midori v0.2.34 (code 45) APK-only; backend unchanged. Previous APK /root/insight-apk-rollbacks/INSIGHT-online-v0.2.33-before-056.apk; public SHA-256 f427a727…c23135c2 verified. Registered a test account without Worlds, PreviewCheck. Firebase CLI sits in /opt/node/bin, which a non-interactive ssh PATH lacks: export it before distribute-apk.sh.
