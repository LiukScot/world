# iOS migration — architecture

## Before: the server version

Archived in `archive/`.

```
browser ──HTTP──> Bun.serve ──> Hono app ──> Drizzle ──> bun:sqlite ──> data/world.sqlite
                  (server)
```

## Now

```
┌──────────────── iOS app (Capacitor) ────────────────┐
│ WKWebView                                           │
│   React frontend                                    │
│     └─ apiFetch ──function call──> Hono app.fetch   │
│                                      └─ Drizzle     │
│                                          └─ sql.js  │
│                                              │      │
│ Capacitor plugins <──────────────────────────┘      │
│   Filesystem  → Library/world.sqlite                │
│   Share, LocalNotifications, Biometric, Health      │
└─────────────────────────────────────────────────────┘
```

Nothing listens on a port. The backend is a library the frontend
imports.

## What is reused, what changes

Measured on `main`: `backend/src` is 4,947 lines without tests,
`frontend/src` 11,177.

| Piece | Reuse | Change |
|-------|-------|--------|
| Routes, zod schemas, helpers | as is | none |
| Drizzle schema and queries | as is | driver import only |
| `backend/src/db.ts` migrations | logic as is | raw calls go through a small adapter (see below) |
| `backend/src/app.ts` | API part, now `api.ts` | the server part is archived |
| `backend/src/routes/auth.ts` | none | archived |
| `frontend/src` | as is | 5 `fetch` call sites, 4 file downloads, fonts |

## Backend inside the WebView

Hono is built on the web `Request`/`Response` API and runs in a
browser. `app.fetch(request)` is a plain function call.

A service worker would intercept `fetch` with no frontend change, but
WKWebView runs service workers only on App-Bound Domains, so the
frontend calls the app directly.

The frontend has one helper, `apiFetch` in `frontend/src/lib.ts`, plus
four direct `fetch` calls in `use-settings.ts` and
`use-money-settings.ts`. All five go through a transport that calls
`app.fetch`.

### One API, one entry

`backend/src/api.ts` mounts the routes on a Hono app. The only entry is
`backend/src/local-app.ts`: it opens sql.js, sets the single local
user and mounts the API. The server entry, `app.ts`, and the
server-only `env.ts` are archived in `archive/`.

## Database

### Why sql.js

Every query in the backend is synchronous: `.get()`, `.run()`,
`.all()`, `db.transaction(() => …)`. The driver decides how much of
the backend is rewritten.

| Option | API | Storage | Cost |
|--------|-----|---------|------|
| **sql.js** + `drizzle-orm/sql-js` | sync | in memory, saved to a file by us | driver import + adapter |
| Native plugin + `drizzle-orm/sqlite-proxy` | async | real SQLite file | every query site becomes `await`; sync transactions rewritten |
| Official SQLite WASM + OPFS | async (worker) | WebKit storage | as above; OPFS under `capacitor://` unconfirmed |

sql.js also runs in desktop Chromium, so the app build can be
developed and tested on Linux with Playwright. A native plugin runs
only on a device.

### Persistence

sql.js keeps the database in memory. After each request that writes,
the app exports the database bytes and writes them to
`Library/world.sqlite` through the Filesystem plugin, and answers the
request only after the write finishes.

The file is written whole. `Library/` is included in device backups
and is not subject to WebKit storage eviction, unlike IndexedDB.

Known ceiling: write cost grows with database size. Measured on the
phone, a full write takes roughly 17–20 ms per megabyte: 120 ms at
5.9 MB, 200 ms at 11.7 MB. The development database is 0.2 MB. Past
about 5 MB each save becomes noticeable; at that point move to the
native plugin and accept the async rewrite.

### Raw SQLite calls

`db.ts` and `money-backup-helpers.ts` call the `bun:sqlite` API
directly (`db.query(sql).get()`, `db.exec`, `db.transaction`). sql.js
names these differently. One adapter with those three methods, with a
`bun:sqlite` and a sql.js implementation, keeps both callers
unchanged.

### FTS5

The default sql.js build does not include FTS5, SQLite's full-text
search module. The schema no longer needs it: the four full-text
indexes were unused and are dropped by the migration at schema
version 19.

One limit remains. A database file created before version 19 still
contains the indexes, and SQLite cannot drop an FTS5 table without the
FTS5 module. sql.js therefore cannot open a server `world.sqlite`
directly. Data moves to the app through the JSON export, described
below.

## Authentication

The server uses a session cookie and argon2id through `Bun.password`.
Neither carries over:

- `Set-Cookie` is a forbidden header on a `Response` built in
  JavaScript, so the cookie never reaches the WebView.
- `Bun.password` does not exist outside Bun.

In the app there is one user and one device. A middleware replaces
`requireAuth` and sets the single local user on every request. The
app has no login screen. The phone's passcode and iOS file
encryption protect the data at rest; an optional Face ID lock on app
open adds a second gate (see `02-build-and-signing.md`).

The server login is archived in `archive/`.

## Frontend changes

- **Transport**: the five `fetch` call sites described above.
- **Downloads**: the four backup exports go through `saveFile` in
  `frontend/src/save-file.ts`. A browser gets an `<a download>`, which
  WKWebView ignores; the app writes the file with the Filesystem plugin
  and opens the share sheet.
- **Open in World**: `Info.plist` declares the app a PDF viewer.
  `SceneDelegate.swift` copies a shared PDF to `Caches/shared-pdf`;
  `takeSharedPdfs` in `frontend/src/shared-pdf.ts` reads and deletes it at
  launch, on return to the front and on the `world:shared-pdf` event, then opens the Money
  statement import.
- **Fonts**: `index.html` loads Manrope from Google Fonts. Offline
  this fails. The font files are bundled in `frontend/public/`.
- **Safe areas**: notch and home indicator need
  `viewport-fit=cover` and `env(safe-area-inset-*)` padding.
- **Security headers**: the CSP set in `app.ts` is an HTTP header and
  does not exist in the app. An equivalent `<meta>` CSP goes in the
  app build's `index.html`.

## Moving the existing data

Settings → Data exports and imports one JSON file for both realms
(`/api/v1/full-backup/json`). Export on the server, import in the app. The Health export covers diary, pain, CBT,
DBT and memorable days. Money transactions get new ids on import.

## Backup once the data is on the phone

The phone holds the only copy. Three layers:

1. Device backup (iCloud or computer) includes `Library/`.
2. The in-app JSON and Excel export, through the share sheet.
3. A daily upload of the whole database file to a WebDAV server.

Layer 2 must work before the server copy is retired.

### WebDAV

The upload is the sql.js export, so it carries every table, the WebDAV
settings included. The password is the exception: it is kept in the iOS
Keychain (`capacitor-secure-storage-plugin`) and never written to the
database.

Requests use the native HTTP plugin (`CapacitorHttp`). A `fetch` from the
web view would be refused twice: most WebDAV servers send no CORS headers,
and the page's CSP allows only its own origin.

iOS gives an app no reliable timer. The check runs when the app opens or
returns to the foreground: a backup is due 24 hours after the last success,
and a failure is retried at most once an hour. The automatic upload refuses
to replace a file already made that day, and a database's first automatic
upload refuses a folder that already has backups. A fresh install that backs
up before its restore therefore cannot overwrite the real backup, nor put an
empty database first in the restore list. "Back up now" skips both checks. After an upload, all but the
30 newest `world-YYYY-MM-DD.sqlite` files in the folder are deleted.

A restore downloads one file, opens it with sql.js to run the migrations,
saves it in place of `Library/world.sqlite` and reloads the page.
