# Social Feed

An Instagram-style social app: posts, likes, comments, profiles, direct
messages, and communities — with login/register, a persistent session,
photo uploads in posts and profile avatars, and a pure-white UI.

It also has a super-app style **SF Wallet**: send money between users,
receive via QR, simulated top-ups, and QR payments to other users —
protected by a 6-digit wallet PIN. All money is **demo money in IDR**:
top-ups are simulated and no real money ever moves.

Single service: **Node.js + Express + SQLite**, serving the JSON API and
the static single-page frontend. No build step.

## Run locally

Requires Node.js 22 (better-sqlite3 ships a prebuilt binary for Node 22;
Node 24 has no prebuild, so it would compile from source).

```bash
npm install
npm start
# open http://localhost:3000
```

The server listens on `PORT` (default `3000`) and creates
`data/social-feed.db` on first start. Uploads land in `uploads/`.

## Deploy on Render (free)

1. Push this repo to GitHub.
2. In Render: **New + → Web Service → Build and deploy from a GitHub
   repo**, pick the repo. (Or **New + → Blueprint** and point at
   `render.yaml` — same result.)
3. Render reads `render.yaml`: build `npm install`, start `npm start`,
   Node 22. No environment variables are required.
4. Open the service URL — the app is public immediately.

## Data & storage notes

- **SQLite on a free host is ephemeral.** Render's free instances have an
  ephemeral filesystem: the database file and uploaded photos can be lost
  on a restart or redeploy. That is fine for a demo, but not for real use.
- The later fix is a managed database: move the data layer to Postgres
  (Render offers a free Postgres tier) and uploads to object storage
  (e.g. Cloudflare R2 / S3). The API and frontend would not change —
  only `src/db.js` and the upload storage paths.

## API overview

Auth is a Bearer token (`Authorization: Bearer <token>`); only the
SHA-256 hash of the token is stored, with a 30-day expiry. Passwords are
hashed with bcryptjs. No endpoint returns a password hash or a raw token
except login/register.

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register (display name, email, password ≥ 8 chars) |
| POST | `/api/auth/login` | Log in (generic error for bad email or password) |
| POST | `/api/auth/logout` | Revoke the session |
| GET | `/api/auth/session` | Current user or 401 |
| GET | `/api/users` | People list (for starting DMs) |
| GET | `/api/users/:id` | Profile + post/community counts |
| PATCH | `/api/users/me` | Update display name / bio |
| POST | `/api/users/me/avatar` | Upload avatar (≤ 2 MB image) |
| GET | `/api/users/:id/posts` | A user's posts, newest first |
| GET | `/api/feed` | Main feed, newest first, cursor-paginated |
| POST | `/api/posts` | Create a post (text and/or photo, optional community) |
| DELETE | `/api/posts/:id/photo` | Remove a post's photo (owner only) |
| PUT / DELETE | `/api/posts/:id/like` | Like / unlike (idempotent) |
| GET / POST | `/api/posts/:id/comments` | Comments, oldest first |
| GET / POST | `/api/conversations` | Inbox / find-or-create a 1:1 conversation |
| GET / POST | `/api/conversations/:id/messages` | Thread (members only) |
| GET / POST | `/api/communities` | Browse/search / create (creator auto-joins) |
| POST / DELETE | `/api/communities/:id/join` | Join / leave |
| GET | `/api/communities/:id` | Community details |
| GET | `/api/communities/:id/posts` | Community feed, newest first |
| GET | `/api/wallet` | Wallet balance, PIN status, receive token (lazy-create) |
| GET | `/api/wallet/transactions` | History, newest first (`?filter=all/in/out/deposit`, cursor `?before=`) |
| POST | `/api/wallet/deposits` | Simulated top-up (Rp1.000–Rp5.000.000, demo methods) |
| POST | `/api/wallet/transfers` | Send to a user id or email (needs 6-digit PIN) |
| POST | `/api/wallet/pin` | Set / change the wallet PIN (6 digits, bcrypt-hashed) |
| GET | `/api/wallet/receive-qr` | Static receive payload (`SF-PAY:<token>`, open amount) |
| POST | `/api/wallet/payment-requests` | Fixed-amount request QR (single-use, 15-min expiry) |
| POST | `/api/wallet/resolve-qr` | Resolve an `SF-PAY:` payload before paying |
| POST | `/api/wallet/pay` | Pay a QR payload (fixed amount is authoritative) |

Wallet money is integer IDR only. Money-out endpoints require the wallet
PIN (5 wrong attempts lock the wallet for 15 minutes), use a conditional
debit inside one SQLite transaction, and honor `idempotencyKey` on
deposits, transfers, and payments. QR codes are rendered/scanned with the
vendored `qrcode-generator` and `jsQR` libraries in `public/vendor/` (no
CDN at runtime).

Uploads are validated server-side by MIME type **and** magic bytes, and
served at `/uploads/`.

## ChainlySSO profile sync (live demo)

The live demo at https://zmsg.my.id/social-feed/ syncs its profile with
[ChainlySSO](https://zmsg.my.id/chainlysso/), the shared identity for the
Chainly ecosystem (client: `/chainlyid/chainlysso.js`, same-origin
localStorage session `chainlysso.session.v1`):

- Display name, profile photo, and handle (derived from the account email)
  follow the ChainlySSO account across the profile page, sidebar, composer,
  own posts, and comments. Changes made in the ChainlySSO portal appear live
  in an open Social Feed tab via the `storage` event — no reload needed.
- Editing the display name or photo in Social Feed writes back through
  `ChainlySSO.updateProfile(...)`, so the portal and other Chainly demos see
  the same identity. Bio and cover remain Social-Feed-local.
- Signed out, Social Feed shows a guest state: browsing works, posting and
  profile editing are disabled until you sign in with ChainlySSO.
- The profile page shows a "Tersinkron dengan ChainlySSO" badge, last-synced
  time, a "Sinkronkan sekarang" (sync now) button, and a link to the portal.
  A pre-existing local profile can be imported into ChainlySSO when the SSO
  profile is still at its default.

Sync is same-browser only (static hosting, no backend session), like the rest
of the ChainlySSO demo ecosystem.

## Live demo updates (2026-12-20)

The static demo at https://zmsg.my.id/social-feed/ gained:

- **Verified badge**: blue check next to the display name everywhere,
  earned from ChainlySSO security state (TOTP 2FA enabled or a registered
  passkey), with a criteria checklist and "Minta verifikasi" flow in the
  profile. Seeded demo accounts show the badge too.
- **Short video upload**: MP4/WebM/MOV up to 50 MB / 3 minutes (60s
  recommended), preview with cover-frame capture, vertical 9:16 player
  with muted autoplay in viewport, tap play/pause, mute, fullscreen,
  view counts, and camera recording via MediaRecorder. Videos persist in
  IndexedDB in the same browser; deleting a post removes the blob.
- **24-hour stories**: create photo/video/text stories with background
  colors and stickers, full-screen viewer with segment progress, tap
  navigation, hold-to-pause, reply and like, viewer list, automatic
  expiry after 24 hours.
- **Live streaming (demo)**: go live with camera/mic (flip, mute, camera
  toggle), simulated audience viewers/comments/hearts, end-of-live
  summary, and save the replay as a short video post. Demo live sessions
  can be watched from the story row. There is no media server, so the
  broadcast is local preview plus simulated audience, not cross-device.
- **Threads-style UI**: white/black monochrome design, text-first feed
  with thread lines, repost action, "Mulai thread…" composer, Threads
  profile with Thread/Balasan/Media tabs, mobile bottom nav with center
  create button, and a persisted dark mode toggle.
