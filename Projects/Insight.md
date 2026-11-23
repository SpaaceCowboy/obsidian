---
type: project
status: active
version: Midori Android v0.2.34 (code 45)
next: Build the real Worlds purchase screen and Google Play Billing verification (the showcase video is done); then the Android OAuth client and Gmail SMTP.
due:
repo: https://github.com/SpaaceCowboy/project-insight
local: C:\Users\shayan\Documents\ChatGPT\insight-android\project-insight
---
# Insight

Midori (formerly Insight), a tile-swapping puzzle game. Each colour moves in its own fixed direction, and you swap tiles until the board matches the target. 100-level Journey (the puzzles of the online account `Levels`, since v0.2.30), accounts, community puzzles, a puzzle creator, XP and social features.

## Parts

| Part | Where |
|---|---|
| Web level studio (creator, validation, publishing) | `Documents\ChatGPT\insight\project-insight` |
| Android app (Kotlin + Jetpack Compose) | `Documents\ChatGPT\insight-android\project-insight` |
| Online backend (TypeScript + PostgreSQL) | `server/` in the Android repo → runs on [[Insight Online]] |

- APK download: https://13.140.89.146/INSIGHT-online.apk?v=0.2.33
- Website: https://www.midoripuzzle.com on Vercel, deployed from the repo's `web` branch; it serves `/.well-known/assetlinks.json` so shared puzzle links (`/p/<code>`) open the app.
- Private test, no billing, not on the Play Store yet.
- Release notes: `DEPLOYMENT.md` in the Android repo.

## Tasks

- [ ] Check v0.2.18 gestures and haptics on a physical phone; this was not covered by release validation.
- [ ] Add the Android OAuth client in Google Cloud for package `com.insightpuzzle.app` and release SHA-1 `B9:1D:DA:64:02:61:F0:5F:E1:F3:89:90:AE:B7:F0:88:CE:A3:D2:D0`, then test the real Google account picker on a phone.
- [ ] Check v0.2.30 on a physical phone: the navigation bar stays hidden without a keyboard, no full-strength haptics, the three-pulse restart, and a shared link opening the puzzle.
- [ ] Configure Gmail SMTP and set `MAIL_DELIVERY_MODE=smtp` on [[Insight Online]] to enable password reset in the app.
- [x] Rebuild the Android app with the 206-level campaign (studio levels included) and run `testDebugUnitTest` on [[Insight VPS]]. Done in v0.2.20 (2026-11-01).

## Release verification

Run Android emulators on [[Insight VPS]] only, never on the local PC (user preference, 2026-10-26). Prefer the VPS build toolchain as well. Keep test fixtures separate from production and stop them after verification. Project AGENTS.md and DEPLOYMENT.md record the workflow.

## Log

- 2026-10-24: v0.2.8 sound and haptics · v0.2.9 social features · v0.2.10 navigation and reports
- 2026-10-25: v0.2.11 typography and raised buttons (APK only)
- 2026-10-25: v0.2.12 (code 23) published; signed upgrade preserved progress. Source: Android repo DEPLOYMENT.md. Physical-phone and haptic-strength checks remain outstanding.
- 2026-10-26: v0.2.13 (code 24) published with paged collections and layout refinements; fixed compact Rulebook layout and hidden-search accessibility. Verified signed upgrade preserving progress. Final build and tests ran on the VPS; physical-phone/haptic checks remain outstanding.
- 2026-10-26: v0.2.14 (code 25) published with draggable sheets, raised controls, 32-level Journey pages and updated audio/haptics. Fixed repeated-route navigation. VPS unit, preview, compact, online and signed-upgrade checks passed; physical-phone calibration remains outstanding.
- 2026-10-26: v0.2.15 (code 26) and matching backend deployed: raised board platforms, bounded tile dragging, responsive press feedback and 24-item discovery. Fixed consumed-down press cancellation and updated pagination fixtures. VPS unit, preview, compact, online and signed-upgrade tests passed; physical-phone checks remain outstanding.

- 2026-10-27: v0.2.16 (code 27) and matching backend deployed: creator resize memory and phase morphs, anchored puzzle code menus, seven-row bookmarks, media volume for effects and 20-character new usernames. VPS validation passed: 44 unit, 21 preview, four compact, six online tests and signed upgrade preserving progress. Updated publishing test to open the actual puzzle card. Physical-phone checks remain outstanding.

- 2026-10-27: v0.2.17 (code 28) and matching backend deployed: five UI languages, first-play guide, startup splash, adjusted audio, shared username validation, ten new puzzles per UTC day and 28-item bookmarks. Fixed two compile issues and aligned device tests with splash timing and outline-only swipe zones. VPS checks passed: 55 unit, 22 preview, four compact, six online tests and signed upgrade preserving progress. Physical-phone, Android 12+ splash appearance and native-speaker review remain outstanding.

- 2026-10-28: Midori v0.2.18 (code 29) and matching backend deployed; package, signing key and saved data retained. Added tap-through tips, single-touch transition handling, deeper controls, more achievements and list-based share-code search. Fixed profile level badges to agree with progress. VPS checks passed: 55 unit, 22 preview, four compact, six online, signed upgrade, 18 server unit and 20 integration tests. Physical-phone and native-speaker checks remain outstanding.
- 2026-10-31: Midori v0.2.19 (code 30) and matching backend deployed: tip text plates and shrink-to-fit lines, continuous player list, adaptive Journey pages, steady discovery cards on refresh, zen streaming ambience and an expanded username word list with 6→g. No migration. VPS checks passed: 61 Android unit tests, the guide/language device regression, signed v0.2.18→v0.2.19 upgrade, 18 server unit and 20 integration tests. Physical-phone checks and the full device suite remain outstanding.
- 2026-11-01: Web studio now mirrors the app's creator: Build → Target → Preview, app tiles/slots/platform, 185 ms swaps, 320 ms rewind, hold-to-reset, swipe back, resize memory, tips and target mini, plus a final name/append-only placement screen browsing all campaign levels. The Android exporter now ships the whole flat campaign (206 levels, studio levels included) instead of stopping at 200; assets, Kotlin achievements tests and server tests updated. Web `check-editor`, `check-react` and 18 server unit tests pass; Android Gradle tests and APK rebuild still need the VPS.
- 2026-11-01: Midori v0.2.20 (code 31) and the 206-level campaign asset deployed: six studio levels join Journey (200 → 206), the completion badge becomes "All 206 Journey Puzzles" with earned badges kept, the tips gained a target step, and the game/creator hide the system gesture handle (Android shows its one-time "Viewing full screen" prompt). VPS checks passed: 61 Android unit tests over all 206 solutions, signed v0.2.19→v0.2.20 upgrade keeping preferences, guide and gesture device regressions, 18 server unit and 20 integration tests. Public SHA-256 0509a319…afac304e0.
- 2026-11-01: Midori v0.2.21 (code 32) published, APK-only (backend untouched, service not restarted): username refusals move to one line under the username box, Login/Create account stays muted until the needed boxes are filled, a puzzle entered from outside a game lifts and settles its board, screens reserve the navigation bar's room while the gesture handle hides, and empty bookmark/follow/created lists lose their placeholder line. Build fix added the `ExperimentalLayoutApi` opt-in; two device tests now read the live screen instead of assuming old geometry. VPS checks passed: 63 unit tests, 22 preview, four compact 360x640/200% checks, signed v0.2.20→v0.2.21 upgrade with identical preferences. Public SHA-256 74ce9112…42174d634. Physical-phone checks remain outstanding.
- 2026-11-02: Midori v0.2.22–v0.2.24 (codes 33–35) published APK-only: glued slurs refused and a quieter chrome, two trial looks plus an alternative launcher icon, then a fix for Options crashing below API 31 and for the keyboard keeping the navigation handle. Backend untouched.
- 2026-11-02: Midori v0.2.25 (code 36) published APK-only: Home shows the campaign's solved total on Journey and Designed/Solved on Worlds for signed-in players, the trial looks leave Options, the alternative icon is applied when the app is left so the task survives, and Worlds keeps its keys under the keyboard. VPS checks passed: 63 unit tests, 22 preview, four compact 360x640/200% checks, an Android 8 icon switch that kept the process, and a signed v0.2.24→v0.2.25 upgrade with identical preferences. Public SHA-256 3ff61f37…e84de1eb9. Physical-phone checks remain outstanding.
- 2026-11-04: Midori v0.2.26 (code 37) and matching backend deployed: Google sign-in with a chosen username, email password reset (hidden until SMTP), and guest Journey progress moved into the first account. Server migration 011 adds `users.google_sub`; Web OAuth client ID is configured in app and server, but the Android OAuth client and real account-picker test remain. Email delivery is disabled, so the app correctly hides Forgot password. VPS checks passed: 63 Android unit tests, the 31-test device suite against an isolated fixture, 19 server unit and 26 integration tests. Public SHA-256 00ac99d7…1df83848.
- 2026-11-12: Midori v0.2.30 (code 41) and matching backend deployed. Journey replaced by the 100 puzzles of the online account `Levels`; migration 013 reset everyone's Journey progress (204 rows) and Journey badges (14), with XP, accounts and other badges kept; older APKs' progress imports are now ignored. Added share pictures with `https://www.midoripuzzle.com/p/<code>` links (verified App Links; `assetlinks.json` on the Vercel site from the `web` branch), a Worlds guide and first-time tips, a plush tile option, a dark alternative icon, smoother puzzle swaps, and nav-bar and haptics fixes. VPS checks passed: 79 unit tests, 34 preview and 34 online device tests; 38 server unit and 30 integration tests ran locally. Firebase release 27252lt740jpo. Public SHA-256 1b788607…0e8d3ca48e. Physical-phone checks remain outstanding.
- 2026-11-22: Midori v0.2.33 (code 44) and matching backend deployed (v0.2.31/v0.2.32 are in DEPLOYMENT.md; v0.2.32 made Worlds a purchase). Worlds without the purchase now plays a 14.5 s showcase loop (filmed on the user's Galaxy A17 from a local seeded server through a debug-only `showcase` build with an in-app gesture autopilot) with translated captions and a Purchase button; Worlds' player list shows every player; players without Worlds can open their own profile again (its puzzle list had answered 403 and bounced them to the preview); restart/Clear haptic 7 ms. Next was: Android OAuth client, Google picker test, Gmail SMTP. Firebase release 5vbr3fgepmfr0. Public SHA-256 cc23f82f…9d747a140.
- 2026-11-23: Midori v0.2.34 (code 45) published APK-only (was v0.2.33): the Worlds preview plays its showcase in a phone frame between a Back chevron and the button, re-recorded at 1080p60 as seven 2 s clips plus 4 s of Worlds pages (16 s loop), with captions on a theme-inverted plate that cut on each clip change; signed out the button reads "Log in and purchase". The recording seed now gives every puzzle its own shape. Firebase release 3kp8bp1d3gj70. Public SHA-256 f427a727…c23135c2. Test account without Worlds: PreviewCheck (password not stored here). On-device check of the final videos was still pending at release.
