---
type: service
server: "[[TermSpace VPS]]"
status: running
url: https://termspace.dev
port: 3000
deployed: 2026-11-02
repo: https://github.com/boyInShadows/termSpace
---
# TermSpace

Web app and API of [[TermSpace]]. Blog is not deployed yet.

## How to deploy / update

Code lives in `/opt/termspace` (clone of branch v.3), config in `/opt/termspace/.env` (not in the vault).

```sh
cd /opt/termspace
git fetch origin && git reset --hard origin/v.3   # reset only after `git diff HEAD <pushed commit>` is empty (server may hold a local patch commit)
docker compose build api && docker compose build web   # one at a time; web-only changes need only `build web`. api image is shared by migrate, scheduler and the workers, so build api before `up`
docker compose up -d db redis migrate api web scheduler marketplace-source-worker
```

Images are slim since the Dockerfile rewrite (api ~0.7 GB, web/blog ~1.1 GB: production-only node_modules, `COPY --chown`). If `df -h /` shows more than ~80% used, run `docker builder prune -af` first (build cache only; the next build is slower). The API image has no `tsx`: grant roles with `docker compose exec api node apps/api/dist/scripts/manageMarketplaceRole.js grant --email … --role creator|moderator|administrator --actor ops:<id> --reason "…"`.

## Notes

- Compose services running: db, redis, api, web, scheduler, marketplace-source-worker, email-worker. Not running: blog.
- Caddy (`/etc/caddy/Caddyfile`) terminates TLS for termspace.dev (www redirects to apex) and proxies to 127.0.0.1:3000; real client IP taken from CF-Connecting-IP; `TRUST_PROXY=2`.
- Media is local storage, served at `/backend/media`.
- Google sign-in is enabled (2026-11-03) through the shared `/api/readers/google` endpoint; the root `.env` holds `GOOGLE_CLIENT_ID`, which compose passes to the API and inlines into the web build. Email delivery is not verified.

## Log

- 2026-11-01: Deployed v.3 at 49b2e50 (cb55e8b from GitHub plus unpushed commit applied as a patch); 35 migrations applied; public HTTPS checked through Cloudflare.
- 2026-11-01: Deployed v.3 at ee4eb2b (simplified creator listing editor, web image only, no migrations). Server checkout reset to origin/v.3, replacing the local patch commit 49b2e50 (identical tree to pushed 82a39f3). Disk hit 100% mid-build; fixed with `docker builder prune -af`. Site, /explore and the editor route return 200.
- 2026-11-01: Dockerfiles slimmed in commit 2c1c482 on v.3 (not yet deployed to the VPS at the time of writing): api 3.28 GB to 685 MB, web/blog 3.1 GB to 1.06 GB, workers share one api image.
- 2026-11-02: Deployed v.3 at 0166768: slim images (api 685 MB, web 1.06 GB) and plain link listings (migration 202611010003). Site, health and editor route return 200. Old images kept as termspace-web:prev and termspace-api:prev for rollback; the old 3.28 GB migrate, scheduler and worker images can be removed. Account termbuddy@termspace.dev registered, email verified by hand in the database; creator profile and listings not created yet.
- 2026-11-03: Deployed v.3 at 1b432be (inbox-driven signup/verification/reset, release review state; migrations 202611010003_reader_onboarding and 202611020001_release_review_state) and enabled Google sign-in. Added `GOOGLE_CLIENT_ID` to `/opt/termspace/.env` (backup `.env.bak-20261103-194513`), rebuilt only the web image so the public ID is inlined, recreated `api` and `web`. Verified: GSI button renders on `/account` with no console errors, `/api/readers/google` returns 401 `INVALID_GOOGLE_CREDENTIAL` for a bogus token (not 503 `GOOGLE_NOT_CONFIGURED`), site and health 200. Real Google account sign-in still needs the owner. Agent deploys use the `termspace_deploy` key now in `/root/.ssh/authorized_keys`.
- 2026-11-04: Google's own iframe button replaced with the site's secondary button (official G, "Continue with Google" / «ادامه با گوگل»); Google's iframe stays pinned invisibly over it, so the popup and credential flow are unchanged. Deployed v.3 at 985f1a2 (web image only). Verified in Chrome at 1280/320, light/dark, EN/FA: no console errors, and edge plus centre clicks open Google's popup.
- 2026-11-04: Navbar shows the `t|` brand mark in its dark tile instead of the text wordmark; the favicon is the modular block mark in the same tile (scaled 1.4x so the near-white shapes stay legible on light tabs). Deployed v.3 at 55942de (web image only). Verified at 1280/320, light/dark, English and Persian RTL, no console errors; `/icon.svg` matches the committed asset.
