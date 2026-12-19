# BandBro — Architecture & Build Plan

> A shared songbook for bands and players: discover → fork → organize → share → perform (online or off).
> This file is the working map of the project — what exists, how it's wired, the decisions still
> open, and the task breakdown to get from scaffolding to v1.

> **Status: v1 is built and every task in §7 is ticked.** Schema, migrations and seed; the shared
> transpose/capo engine; the whole API surface; all eleven screens; offline PWA; the PDF export job;
> lineups (§D25) and proficiency (§D26); and the audit pass of §D27, which closed a cross-tenant
> write and several ways the app could lose a player's work silently. **§4 lists what is genuinely
> still missing** — read that rather than assuming from §7. The first item there is that **there are
> no backups** ([`docs/backup-and-restore.md`](docs/backup-and-restore.md)); it is the only failure
> in the app that cannot be undone afterwards.
>
> Verify locally with `bun test`, `bun run typecheck`, `bunx biome ci .` (CI fails on formatting, so
> run `bunx biome check --write` first) and `bun build ./src/frontend/index.html`.
>
> **Prisma in a sandboxed/offline env:** the Prisma CLI downloads its schema-engine from
> `binaries.prisma.sh`, which some sandboxes block for Node's fetch. If `prisma generate`/`migrate`
> fails with ECONNRESET, download the binary once with `curl` and point the CLI at it:
> `PRISMA_SCHEMA_ENGINE_BINARY=/path/to/schema-engine` (+ `NODE_EXTRA_CA_CERTS` for the proxy CA).

**Read alongside:**
- [`docs/BandBro-PRD.md`](docs/BandBro-PRD.md) — product scope, personas, fork model, roles, MoSCoW, phasing.
- [`docs/BandBro-Design-Briefs.md`](docs/BandBro-Design-Briefs.md) — per-screen design briefs.
- [`docs/backup-and-restore.md`](docs/backup-and-restore.md) — what is at risk, the options, and the restore steps.
- [`docs/offline-live-sync.md`](docs/offline-live-sync.md) — why band-internal Live sync needs a server (§D15).
- The nine designed screens (Claude Design exports): Home, Login, Library, Song View, ChordPro Editor,
  Live Mode, Playlist, Band Management, Preferences, plus the Design System sheet.

---

## 1. Tech stack

| Layer | Choice | Notes |
|---|---|---|
| Runtime | **Bun** | dev/build/test; `Bun.serve` is the HTTP server (`src/backend/index.ts`). |
| API | **Elysia** | `src/backend/api.ts`; service-per-file under `src/backend/services/`. |
| Type-safe client | **Eden Treaty** + `eden-tanstack-react-query` | End-to-end types from `Api` type → frontend. |
| Auth | **better-auth** + `organization` plugin | Email/password; orgs = bands. `src/backend/auth.ts`. |
| DB | **SQLite** via **Prisma 7** (`libsql` adapter) | Schema split across `prisma/models/*.prisma`. |
| Frontend | **React 19** + **TanStack Router** (file-based) + **TanStack Query** | SPA mounted at `/app`. |
| Editor | **CodeMirror** + `@chordbook/codemirror-lang-chordpro` | ChordPro source editing. |
| ChordPro | **custom parser** (`src/shared/chordpro.ts`) | Parse + transpose engine; no runtime ChordPro lib dependency. |
| PDF export | **`chordpro` CLI** (server-side) | Setlist PDFs, rendered from a generated ChordPro doc + config (§D8). |
| UI | **shadcn** (base-nova) + **Tailwind v4** + Tabler icons | Tokens in `src/frontend/index.css`. |
| Lint/format | **Biome** | `biome.json` (tabs, double quotes). |
| Deploy | **Railway** (RAILPACK) | `railway.json`. **Stopped since 2026-12-19**: no deployment, auto-deploy off; see README "Deployment" to bring it back. |

**Three entry surfaces** (`src/backend/index.ts`): `/` → marketing landing (`src/landing`), `/app/*` → the
React SPA (`src/frontend`), `/api/*` → Elysia. The SPA uses `/app` as router basepath.

---

## 2. Repo layout

```
src/
  backend/
    index.ts            Bun.serve — routes / → landing, /app → SPA, /api → Elysia
    api.ts              Elysia app + route definitions + response schemas (exports `Api` type)
    auth.ts             better-auth config + `auth`/`authOptional` Elysia macros
    prisma.ts           Prisma client singleton (PRISMA_LOG_QUERIES=1 traces statements)
    permissions.ts      Admin/Writer/Reader access control (§D6)
    watchdog.ts         exits on a sustained database failure so the restart policy fires (§D27)
    concurrencyGate.ts  bounded queue in front of the `chordpro` subprocess (§D17)
    services/           one file per operation (songs*, songbooks*, lineups, proficiency, …) —
                        take {user,…}; scope.ts holds requireWrite/requireAdmin (§D6)
  frontend/
    routes/             TanStack file-based routes (_auth/*, _protected/*, public: s.$code, join.$code, offline)
    components/         ChordSheet, CapoToggle, TransposeStepper, RoleBadge, OfflinePill, MetaChip,
                        SongEditor, SongPreview, + ui/ (shadcn primitives)
    contexts/           SessionContext, UserContext
    lib/                per-device state (theme, liveDisplay, livePlayed, offline), roles,
                        mutationError, useWakeLock, useSongNavigation, push (§D21)
    api.ts / auth.ts    Eden client + better-auth React client
    index.css           Design tokens (see §6)
  shared/               isomorphic, dependency-free, unit-tested: chordpro parse/transpose, notation
                        (§D11), chorusCollapse, songSearch, proficiency, datetime, pagination, …
  generated/            Prisma client + TanStack route tree (do not hand-edit)
  landing/              marketing page — static HTML + hand-written CSS, no React (§D18)
prisma/
  schema.prisma         generator + datasource only
  models/auth.prisma    better-auth models (User, Session, Account, Verification, Organization, Member, Invitation)
  models/songs.prisma    domain models (Song, Chart, Artist, Credit, Songbook, SongbookSong)
  models/bands.prisma    band invite links (BandInvite, BandInviteUse) — see §D13
  models/push.prisma     web push subscriptions (PushSubscription) — see §D21
  models/lineups.prisma  performing identities within a band (Lineup, LineupMember) — see §D25
  models/proficiency.prisma  who can play what (SongProficiency) — see §D26
  migrations/
```

### Commands

```bash
bun run dev          # dev server + tsr route watcher (NODE_ENV=development)
bun run prod         # production server
bun test             # tests
bun run db:create    # create a migration (--create-only)
bun run db:migrate   # apply migrations (deploy)
bun run db:push      # push schema without migration (prototyping)
bun run db:generate  # regenerate Prisma client
bun run auth:generate  # regenerate prisma/models/auth.prisma from better-auth config
bun run import:kytary <url|file.html> [-o dir]   # akordy.kytary.cz sheet → ChordPro
bun run push:keys [mailto:you@band.cz]           # mint a VAPID key pair for web push (§D21)
```

**Importers.** `src/shared/kytary.ts` converts an akordy.kytary.cz ("SmartChords") song page
into ChordPro by walking its `#sheet-content` markup (`div.scs-section[data-type]` → sections,
`span.scs-chord` → inline `[chords]`), rewriting European note names (`H`→`B`, `B`→`Bb` via
`notation.internationalChord`, §D11) so the §D5 engine reads them. The conversion is pure + unit-tested; `src/tools/importKytary.ts` is the
CLI wrapper (fetch or local file → stdout or `<slug>.cho`). Pages carry no key/capo/tempo, so
only `{title}`/`{artist}` are emitted (plus `{x_source}` for provenance).

In-app, the same converter backs **`POST /api/songs/import`** (`services/songsImport.ts`): it takes
`{url, organizationId}`, checks `requireWrite` **and** the URL's host against an allowlist *before*
fetching (the URL is user-supplied — the allowlist is the SSRF guard), then creates the song through
the normal `songsCreate` path so metadata/credits/tags are derived identically. Statuses: 400 bad
URL/host, 403 no write role, 404 missing page, 422 page holds no chord sheet, 502 fetch failed.
`ImportSongDialog`/`ImportSongButton` sit beside "New song" on Home + Library and navigate to
`/app/songs/$slug/edit` on success, so the importer's output lands in the editor for key/capo.

---

## 3. Domain model — concepts → schema

The PRD's mental model (§5) and how it maps onto the current Prisma schema:

| Concept (PRD) | Schema today | Status |
|---|---|---|
| **User** | `User` (better-auth) | ✅ |
| **Band (workspace)** | `Organization` + `Member` + `BandInvite` (org plugin) | ✅ roles configured in `permissions.ts` (§D6) |
| **Personal scope** ("one-man-band") | a hidden `Organization` with `metadata {personal:true}`, created on signup | ✅ §D1 |
| **Curated/public scope** | `Song.organizationId = null` / `Chart.organizationId = null` | ✅ convention exists |
| **Song** (title, artist, key, tempo, capo, tags + ChordPro) | `Song` (name, year) + `Chart` (content, key, capo, tempo, timeSignature) + `Credit`→`Artist` + `Tag`/`SongTag` | ✅ §D4 — denormalized from the ChordPro on write |
| **Chart** (an arrangement) | `Chart` (content, key, capo, forkedFromId) | ✅ |
| **Fork** | `Song.forkedFrom` + `Chart.forkedFrom` self-relations; `uniqueSongSlug` collision suffix | ✅ §D3 |
| **Lineup** (a name the band performs under) | `Lineup` + `LineupMember`; `Songbook.lineupId` | ✅ §D25 |
| **Playlist / Setlist** | `Songbook` (per lineup) + `SongbookSong` (order) | ✅ |
| **Proficiency** ("can I play this?") | `SongProficiency` (user × song × level) | ✅ §D26 |
| **Role** (Admin/Writer/Reader) | `Member.role: String`, mapped in `src/backend/permissions.ts` and enforced by `requireWrite`/`requireAdmin` | ✅ §D6 |
| **Member view preference** (capo/concert default) | `User.defaultChordView` (better-auth `additionalFields`) | ✅ §D2 — account-level, not per band |
| **Suggestion** (propose edit to non-writable song) | `Suggestion` (chart, proposedContent, proposer, status) | ✅ create + review + accept/reject (§D27) |
| **Invite** (join a band) | `BandInvite` + `BandInviteUse` (link/QR); legacy `Invitation` (email) | ✅ §D13 |

### Scope model (the load-bearing convention)

A song/chart's **scope** is derived from `organizationId`:
- `null` → **Curated** (read-only seeded library).
- a **personal** org id → **Personal** (one user).
- a **band** org id → **Band** (shared, role-gated).

`songsList`/`songsRead` already filter on `organizationId IS NULL OR member-of(org)`. Write paths
(`songsUpdate`, `songsDelete`, fork target) must additionally enforce the caller's **role** in that org.

**Scope is the band, never the lineup** (§D25). A lineup subdivides *setlists and the name on the
poster*; it is not a permission boundary and holds no roles of its own. One band = one library.

---

## 4. Current state — what's built, and what genuinely isn't

> This section was, for a long time, the most misleading page in the repo: it described
> the scaffolding of the very first commit ("`songsUpdate` → empty function", "no fork
> endpoint, no PDF export", "personal scope, roles, tags, suggestions: not modeled")
> long after every one of those had shipped. It is the first thing a new contributor or
> agent reads, so it is now written as claims you can check against a named file — and
> it should be rewritten again the moment it stops being true.

**Built.** The v1 surface in §7 is implemented end to end, and §§D1–D27 are the record of
*why* each piece is shaped the way it is. In one list, with where to look:

- **Auth & scope.** Email/password + the org plugin (`backend/auth.ts`), a hidden personal
  Organization per user (§D1), Admin/Writer/Reader mapped in `backend/permissions.ts`
  (§D6) and enforced by `requireWrite`/`requireAdmin` in `services/scope.ts` — the two
  files every write in the app passes through.
- **Songs.** `songsList` (scope + `q`/`artist`/`key`/`tag`/`lineupId` filters, paged),
  `songsRead`, `songsCreate` (metadata, credits, tags), `songsUpdate`, `songsDelete`
  (with an impact count first), `songsFork` (§D3) and `songsImport` (akordy.kytary.cz, §2).
- **Setlists.** `songbooks*` list/read/create/update/delete, `songbooksClone` (§D25) and
  the PDF export, which is a job with its own queue and worker (§D8, §D20).
- **Bands.** Invite links + QR (§D13), lineups (§D25), proficiency marks (§D26),
  per-band role reads (`bandMemberships.ts`), suggestions create → review → accept (§D27).
- **Stage.** Live mode with per-device display prefs and fit-to-screen (§D12), played
  marks (§D24), chorus recall (§D23), keyboard/pedal/swipe navigation and a screen wake
  lock (§D27), the public fan view with a split poll and expiring session codes (§D10,
  §D27).
- **Offline.** Root-scoped service worker, shell precache, per-setlist snapshots with LRU
  eviction, local search over downloaded sets, session snapshot (§D7, §D15).
- **Frontend.** All of F1–F11 in §7; the design-system sheet is at `/app/design` (behind
  the protected layout since §D27).

**Genuinely missing, in the order it is worth doing:**

1. **Backups. There are none** — see [`docs/backup-and-restore.md`](docs/backup-and-restore.md).
   Every band's library is one SQLite file on one Railway volume with no copy anywhere.
   This is the only loss in the app that cannot be undone afterwards.
2. **Arrangements in the UI.** The model already supports several `Chart`s per `Song`
   (which is what replaces forking inside your own band, §D25), but `songsCreate` makes
   exactly one and the Library renders `charts[0]`. Agreed shape: reuse
   `Chart.description` as the label, clear the "Imported from…" strings, expand the
   setlist add-flow into one row per arrangement.
3. **i18n.** There is none of any kind — no library, no catalogue, no locale context, and
   every string in every route and component is an English literal, for a Czech band
   (§D27). Dates and note names are locale-aware; nothing else is. A from-scratch job
   whose cost only grows.
4. **Code splitting.** Not possible in the current serving model — measured, see §D27.
   Would need a real build step and owning the asset layout §D7 depends on.
5. **Security headers on the HTML surfaces**, for the same shape of reason (§D27).
6. **Offline writes.** v1 is read-only offline by decision (§D7); no edit queue, no sync.
7. **A gig/date model.** Considered and dropped by the product owner; §D24's "same
   evening, or a new gig?" prompt is the visible cost of not having one.

---

## 5. Architecture decisions

Decisions that shape the data model and must be settled before/while building. **(R)** = recommendation;
several map to PRD §12 open questions.

### D1 — Personal scope = a personal Organization *(R: decided-by-default)*
The schema dropped per-row `userId` ownership in favor of `organizationId`. Cleanest path, and exactly
what PRD §4 implies ("a solo player is a workspace of one"): **auto-create a hidden personal Organization
on user signup** and treat it as the Personal scope. Reuses all org/membership/fork machinery; no second
ownership axis. → Task: signup hook + a flag (`Organization.metadata` or a `personal` boolean) to hide
personal orgs from the band switcher and forbid inviting members.

### D2 — Default chord view stored on User *(R)*
The Preferences screen shows a single account-level "Default chord view" (as-fingered / concert). Store
`defaultChordView` on **User** (global) rather than per-`Member`; per-song toggle stays client-side, and a
per-band override can be added later if needed (PRD §12 Q3). → Task: add column + expose via better-auth
`additionalFields` / an update endpoint.

### D3 — Fork granularity, slug uniqueness, provenance *(DECIDED — implemented)*
**Fork copies the Song + its chosen Chart into the target scope** (`songsFork`), keeping
`Song.forkedFromId` + `Chart.forkedFromId` for the "forked from Curated" provenance shown on the Song
View. On slug uniqueness I kept `Song.slug` **globally unique** but generate it with a **collision
suffix** (`uniqueSongSlug` → `house-of-the-rising-sun-2`). This avoids changing the global
`/app/songs/$slug` URL scheme to be scope-aware (the alternative, `@@unique([organizationId, slug])`,
forces scope into every song URL). Trade-off: forked titles can carry a numeric suffix in their slug —
acceptable for v1; revisit if/when songs need scope-qualified URLs.

### D4 — ChordPro is the source of truth; metadata is denormalized on write *(R)*
The `{title}{artist}{key}{capo}{tempo}{tags}` directives live in the chart `content`. Keep `content`
authoritative, but **parse on save** into denormalized columns (`key`, `capo`, `tempo`, `timeSignature`,
and tags) so Library can sort/filter without parsing every row. Add the missing columns; add a `Tag` model
+ `SongTag` join (tags describe the song, not the arrangement). The shared ChordPro parser extracts these on parse.

### D5 — Transpose & capo are pure client-side, in `src/shared` *(R)*
Transpose (key shift) and the capo→concert translation are the **same operation**: shift every chord by N
semitones. The designs ship a tiny, dependency-free engine (`shiftRoot`/`transposeChord`, sharp-spelling,
slash-chord aware). Port it to `src/shared/transpose.ts`, use it for
both controls, and derive the **concert view = transpose by `+capo`**. No API involved. One canonical
engine → identical results in Song View, Live mode, and PDF export.

**Source-level transpose (baking).** Views transpose the *render*; the editor can also transpose the
**source**. `src/shared/chordproSource.ts` (`transposeChordproSource`, unit-tested) rewrites every inline
`[chord]` plus the `{key}` directive in the ChordPro text — used by the editor toolbar's "Transpose source"
stepper so an imported song written in E/F#m/C#m/B becomes G/Am/Em/D for everyone, not just the current
viewer. `{capo}` is deliberately left alone (a capo is a physical position, not a property of the written
chords). Baked output is spelled for the **target key** (`keyAccidental` in `transpose.ts`: +3 from C gives
Eb/Ab/Bb, not D#/G#/A#); the view/PDF paths keep the sharps-only default. `chordproSource.ts` also owns the
`concertChordpro`/`stripCapoDirective` helpers the PDF export uses (moved out of `chordproPdf.ts`).

### D6 — Roles via better-auth access control *(needs config)*
Map the org plugin to the PRD's three roles. Define an access-control instance with **Admin / Writer /
Reader** (Admin = manage band+members+songs; Writer = CRUD songs + build playlists; Reader = read/
transpose/perform/offline/PDF) and enforce it in write services. PRD §12 Q1/Q6: confirm whether any Writer
can delete or Admin-only. → Task: `betterAuth` `ac`/`roles` config + a `requireRole(orgId, level)` guard
used by `songsUpdate`/`songsDelete`/fork/songbook writes.

### D7 — Offline PWA: root-scoped service worker + per-setlist snapshot, read-only in v1 *(implemented)*
Live mode must run with no signal, and the *installed* app must open with no signal. It now does. Three
pieces, each of which was individually broken before:
- **Scope.** Bun serves the SPA's content-hashed bundle from the **origin root** (`/chunk-<hash>.js`),
  not from under `/app` — so the original worker, scoped to `/app/`, could never see, let alone cache, the
  two files the app needs to start. The installed PWA cached the shell HTML and then opened to a blank
  page. The worker is now registered at **scope `/`** (`src/frontend/index.tsx`), which the server permits
  with `Service-Worker-Allowed: /` on `/app/sw.js`; the worker itself still ignores `/` (the marketing
  landing) and `/api/*`. Old `/app/`-scoped registrations are unregistered on first load.
- **Precache.** Hashed filenames mean there is no fixed list to precache, so on `install` the worker
  fetches the shell (`/app/`) and reads its `<script>`/`<link>` URLs back out of the markup —
  `extractShellAssets` in `src/shared/shellAssets.ts` (pure + unit-tested; it also normalizes the
  `/../../chunk-x.js` hrefs Bun emits, exactly as the browser does). Document and assets are cached as a
  pair, and every online `/app` navigation refreshes both together, so a rebuild can never leave cached
  HTML pointing at hashes that aren't in the cache. Assets are served **cache-first** (a content hash
  can't go stale); navigations are network-first, falling back to the cached shell for any `/app/*` URL.
  Because the worker imports from `src/shared`, it is **bundled at request time** by `serveSw()` in
  `src/backend/index.ts` (`Bun.build`, cached per process) rather than served as a static file.
- **The auth gate.** `_protected/layout` bounces to `/login` whenever there is no session, and the session
  is a network read — so offline the whole app bounced to a login form that also couldn't reach the server.
  `lib/sessionSnapshot.ts` persists the last known session/user and `__root.tsx` boots from it **when, and
  only when, the session read errored**; an explicit "no session" answer (sign-out, expiry) clears it. The
  snapshot is a **UI affordance, not authorization** — it grants nothing, and every API route still goes
  through the server's `auth` macros and role guards. It also **blanks the session token, IP and user
  agent** on the way in: the real credential is an httpOnly cookie the page can't read, nothing on the
  client reads the token, and copying a bearer credential into localStorage for no gain would be a
  straight security regression. With no signal and no snapshot, the layout sends the player to `/offline`
  instead of `/login`.

**What offline actually gives you.** `/app/offline` (route `src/frontend/routes/offline.tsx`, deliberately
*outside* `_protected`) is the shelf: every downloaded setlist with its title, song count and download age,
each openable straight into Live mode, each removable. The same list surfaces on Home under "Available
offline". Live mode reads the snapshot through `getOfflineSetlist` as react-query `initialData`, treats the
user as optional, and skips the fan-session sync when there's no network — a failed sync degrades silently
and never stalls the chart. "Share with fans" is disabled offline, since the fan view is served, not cached.
`OfflinePill` marks the offline state on Home and on the shelf.

**Store.** `lib/offline.ts` keeps per-setlist payloads in **localStorage** under
`bandbro:offline:setlist:<id>`, plus a `bandbro:offline:meta` index for the listing. Not IndexedDB: a
60-song set of ChordPro text is ~200 KB against a ~5 MB budget, and the reads must be **synchronous**
(Live mode's `initialData`, the setlist screen's `useState` seed). Exported API is unchanged except that
`downloadSetlist` now returns a boolean (a quota failure is reported rather than silently pretending), and
`listOfflineSetlists`/`useOfflineSetlists`/`OfflineSetlistMeta` are new. The listing is driven by the
payload keys, so it self-heals and picks up sets downloaded before the index existed.

**Manifest/install.** `start_url` and `scope` are both `/app/` (they were `/app` and `/app/`, which is not
in scope), and the icons are real committed PNGs served from `src/backend/index.ts` — the inline SVG data
URI is not reliably accepted for Android/Chrome installability. `src/tools/generateIcons.ts` regenerates
them (192/512 plus a 512 maskable with a safe-zone margin); `index.tsx` also adds an `apple-touch-icon`,
which iOS needs because it ignores the manifest's icons.

**Those PNGs have to actually decode, and for one deploy they didn't.** `generateIcons.ts` encodes the file
by hand, and wrote the IDAT with `Bun.deflateSync`, which returns a **raw DEFLATE** stream (RFC 1951) where
PNG specifies a **zlib** one (RFC 1950 — a 2-byte header and an Adler-32 trailer). Nothing local noticed:
chunk lengths and CRCs were all correct, and `file(1)` still answered "PNG image data, 192 x 192, 8-bit/color
RGB", because it only reads IHDR to say that. But no decoder could inflate them, so Chrome dropped all three
as unreadable, the manifest was left with no acceptable icon, and **Android stopped offering to install the
app** — a manifest that fails the icon check is not an installable app, and Chrome silently downgrades the
menu item to "Add to Home screen", i.e. a plain shortcut. The encoder now uses `node:zlib`'s `deflateSync`,
and `generateIcons.test.ts` inflates the committed files (and checks them against the manifest's `icons`),
which is the check that would have caught it. The symptom is worth recognising on sight: **"only offers a
shortcut" always means the installability criteria failed**, and Chrome's own answer is in DevTools →
Application → Manifest, or over CDP via `Page.getInstallabilityErrors` (`no-acceptable-icon` here) — never
guess at it from the manifest's contents.

**The landing page carries the manifest too**, so the bare domain is installable. `/` is the address a
visitor types (bandbro.app), and it is the marketing page (§D18), which had no manifest and no worker — so
Chrome offered a shortcut there no matter how healthy `/app` was. Its head now injects
`<link rel="manifest">` and registers the same `/app/sw.js` at scope `/`; the manifest's `start_url`/`scope`
stay `/app/`, so installing from the landing page lands in the app. Injected from a script rather than
written as a `<link>` for the §D18 reason — Bun's HTML bundler resolves link hrefs as modules at build time
and cannot resolve a runtime server route. The worker registration is what makes it work for a visitor who
has never opened `/app`: Chrome wants one covering the `start_url`, and scope `/` matches the app's own
registration exactly, so it is the same registration rather than a second one.

**Offline, server-backed controls are hidden, not disabled.** A greyed-out button on a stage is noise: it
says "this exists" and then refuses, and half a screen of them reads as breakage. Every control that needs
the server is removed from the DOM when `useOnline()` is false — create/edit/delete/fork/import, the
`chordpro` PDF export, "Share with fans", invites, role changes, the account-level preference write, and the
Library's search box (a server query). A screen whose actions all disappear says why in one line rather than
showing a blank, in the voice Home already uses ("You're offline — the library needs a connection."), and
those screens' queries drop to `retry: false` so the honest message arrives at once instead of after three
retries. `ImportSongButton` hides *itself* so no call site has to remember. Controls that run purely on the
device — transpose, capo view, display prefs, theme, prev/next, the offline search — always stay.

v1 stays **read-only offline** (no edit queue or sync — PRD §12 Q5), scoped per setlist. Web push shares the
worker but nothing else with this — see §D21.

### D8 — PDF export: server-side via the `chordpro` CLI *(DECIDED — implemented)*
The Playlist screen exports an ordered, one-song-per-page chord-sheet PDF with a render-mode choice
(as-fingered / concert / both; capo'd songs print twice under "both"). This is rendered **server-side by
the reference `chordpro` CLI** (`renderSetlistPdf` in `services/songbooksPdf.ts`, driven by the export
job of §D20):
- We build one ChordPro document for the whole setlist — songs joined by `{new_song}` so the CLI paginates
  one song per page and auto-generates a table of contents.
- For **concert** view we rewrite the source (transpose every `[chord]`/`{key}` by the capo amount and drop
  `{capo}`) with the shared §D5 engine, so the PDF matches the on-screen views. **both** emits a capo'd song
  twice (as-fingered, then a `(concert)` copy). See `src/shared/chordproPdf.ts` (unit-tested).
- **Layout** lives in `src/shared/chordproConfig.ts`, written to a temp JSON and passed as `--config`. It
  overrides the CLI defaults that don't suit a setlist: `papersize: a4`; `labels.width: 0` +
  `labels.comment: comment_italic` so section names ("Verse 1", "Riff") sit *above* their section as an
  italic comment instead of in a left margin that eats ~65pt of line width; `songbook.dual-pages: false`,
  since stock chordpro is duplex and starts every song on a right-hand page — which put a **blank filler page
  between most songs**; and `diagrams.show: false` (+ `kbdiagrams`), dropping the chord-shape strip along the
  bottom of each song, which also hands ~60pt of every page back to the chart.
- **Type** (`FONT_SIZE`/`SPACING`/`CHORD_COLOR` in `chordproConfig.ts`). The CLI's 12pt lyrics on 1.2 leading
  are book settings; a chart is read in glances off a stand, so lyrics drop to 11pt on 1.1 and **chords stay
  at 10pt** — they're what a player looks for, and they now sit slightly larger than the lyrics. Chords print
  **dark red** (`#8b1a1a`), the one colour in the document. Together with the reclaimed diagram strip and
  two columns, a 60-song setlist went 91 → 80 pages with **no song spanning a page turn**.
  Spell fonts through a *family* (`sans italic 11`), never a physical corefont name: `Helvetica-Oblique`
  is what the CLI's own default uses, but in a user config it resolves to nothing and the text silently
  comes out upright. `Helvetica-Narrow` is likewise a dead end — the CLI remaps corefonts onto the Free*
  Unicode faces (which is what renders Czech diacritics), and it lands on plain Arial, no narrower at all.
- **Capo** is appended to the printed song title ("Sen (capo 4)") via `formats.title.title`, expanded from
  the song's own `{capo}` — so concert copies, which have had that directive stripped, correctly show none.
  The tables of contents interpolate `%{title}` directly and so stay free of it.
- **Two columns on demand.** A song that doesn't fit one page is set in two columns (`{columns: 2}`, injected
  after its `{title}` so it's scoped to that song) rather than spilling over the page break.
  `needsTwoColumns` (in `chordproPdf.ts`) decides from an estimate of the rendered height — the CLI has no
  fit-to-page option, so we model its line heights (`LINE_HEIGHT` in `chordproConfig.ts`) over the parsed
  blocks. `PAGE_BODY_HEIGHT` is calibrated against the real CLI: a 720pt body fits an A4 page, 734pt doesn't.
  Two columns are used **only when they actually land the song on one page** and **only when no tab staff is
  wider than half the page** — chordpro reflows lyrics but renders verbatim (tab) lines as written, so a wide
  staff would be clipped at the column edge. Both guards are unit-tested.
- **Tables of contents.** Two, both at the front: *Table of Contents* (setlist order) then *Contents by
  Artist*; the stock third table is dropped. They stay at the front because the CLI can only emit
  them there — **don't** try to lift the by-artist pages to the back afterwards (we did, with `pdf-lib`, and
  reverted): a table's rows are link annotations pointing at page objects, so copying only those pages into
  another document leaves every link dangling. A single-song setlist gets no table at all (the CLI omits it).
  Both are set in **two columns**, which on a 60-song setlist is four pages of short lines down to two. A
  `contents` entry has **no `columns` key** — adding one changes nothing and the CLI does not complain, which
  is exactly how it wastes an afternoon. What it does have is `template`: each table is built as a
  *pseudo-song* parsed from a ChordPro template, so the column count is the ordinary `{columns}` directive
  inside it (`TOC_TEMPLATE` in `chordproConfig.ts`, written next to the setlist `.cho` by the render service —
  a `template` containing a `.` is resolved as a **sibling of the song file**). The template deliberately
  carries no `{title}`, which is what lets both tables share one file and keep their own `label`. Columns fill
  top-to-bottom before wrapping, so a table that already fit one page only gets narrower.
- ChordPro 6 renders Unicode out of the box (Czech diacritics confirmed), so no font config is needed.
  An optional `CHORDPRO_CONFIG` env points the CLI at a JSON config for custom layout/fonts; it is passed
  *after* ours, so a deployment can override any of the above.
- **Deploy:** the `chordpro` binary must be on the server. The `Dockerfile` is Ubuntu-based and installs
  the prebuilt `chordpro` apt package (Debian/`oven/bun` has no such package, so a CPAN build there is
  brittle — this avoids it), then copies the Bun binary from `oven/bun`. `railway.json` uses the
  `DOCKERFILE` builder. The endpoint returns **501** if the binary is missing, so the app still boots
  without it.
- A dependency-free fallback remains: the print route `/app/setlists/$id/print` renders the same content
  with `@media print` for the browser's print-to-PDF (no longer the primary path, kept for offline/no-CLI).

### D9 — Backend conventions (already established — keep)
One **service function per operation** in `src/backend/services/`, taking a plain args object
(`{ user, session, … }`); `api.ts` wires HTTP + declares **explicit `t.Object` response schemas** (these
drive Eden's client types — keep them tight). Frontend never imports services — only the Eden `api` proxy.

### D10 — Fan experience: public QR share + read-only live view *(implemented)*
The band shares a 5-character **session code** from the stage; fans open a public, no-auth Live view on
their own phones that auto-follows the current song. Implements the "Fan experience" Claude Design handoff.
- **Model.** `LiveSession` (`code` unique, `songbookId`, denormalized `organizationId`, `currentSongIndex`)
  in `prisma/models/songs.prisma`; the relation lives on `Songbook` so deleting a band cascades its sessions.
- **API (`services/liveSessions.ts`, group `/live`).** `POST /live` (auth, member-only) creates/reuses the
  active session for a setlist; `POST /live/:code/current` (auth) pushes the band's current index; **`GET
  /live/:code` is public/no-auth** and returns the resolved read-only setlist (chart `content` + meta) plus
  the current index — fans poll it (~4s). "Watching" is a lightweight **in-memory heartbeat** (per-`clientId`,
  15s window; single-instance, resets on restart) — no DB writes on the hot read path.
- **Frontend.** Public routes `s.index.tsx` (join-by-code landing) + `s.$code.tsx` (the fan live view, the
  immersive "Now Playing" direction 1c — full-screen lyrics + a subtle accent glow, with all controls in an
  expandable bottom drawer) sit **outside `_protected`/`_auth`** so they need no session. The drawer is the
  shadcn `Drawer` (`components/ui/drawer.tsx`, built on `vaul`) used as a **persistent, non-modal snap drawer**
  (peek → full). They render the warm paper/dark palette by overriding the theme CSS vars on the view root and
  on the drawer's portalled content (`lib/fanTheme.ts`), reusing the shared `ChordSheet`/`SongSheet` (extended
  with `hideChords` + `align`) and transpose engine — identical chord sheets to the band's Live mode. View
  prefs (chords/size/theme/transpose) are **per-device**, never broadcast.
- **Band entry points.** `ShareSheet` (always-dark, band-facing) + `ShareWithFansModal` are wired into Live
  mode ("Share with the room") and the setlist view (`showPrint`). `lib/useFanSession.ts` lazily creates the
  session on first share and syncs `currentSongIndex` as the band advances. QR via `qrcode-generator`.
- **URLs.** The design names `bandbro.live/s/<code>`; this single-app build serves the fan view at
  `/app/s/<code>` and encodes the **real reachable origin** in the QR/copy-link (`lib/fanSession.ts`) so codes
  actually scan. A production reverse-proxy can map `bandbro.live` → this app with no code change.

### D11 — Note names: international **stored**, European **read and written** *(implemented)*
What we persist and compute on is always the international convention (`B` = B natural, `Bb` = B-flat) — that's
what `transpose.ts` understands and what the kytary importer normalizes to. What a user sees and types is the
Central-European convention by default: `H` for B natural, `B` for anything sounding as B-flat. Both chord-level
mappers live in **`src/shared/notation.ts`** (`displayChord`/`displayKey` out, `internationalChord` in — the
former `kytary.normalizeChordConvention`, moved here); the ChordPro-text-level pair
(`displayChordproSource`/`internationalChordproSource` in `chordproSource.ts`) rewrites **only `[chords]` and the
`{key}` directive**, never lyrics/titles, via one `mapChordproChords` helper shared with the transpose rewrite.
All unit-tested.
- **Render:** `ChordSheet` prints `displayChord(...)`, so every chord sheet (Song View, Live, fan view, editor
  preview, print) shows `H`/`B`; each key-label site wraps its value in `displayKey`.
- **Editor:** `ChordProEditorScreen` keeps the pane text (`source`) in the display convention and derives the
  international `content` from it (`useMemo`) for the preview, metadata, transpose-bake and save. Conversion is
  strictly **at the boundary** — once on load, on each save — never per keystroke: a round trip on every
  keystroke would rewrite `Bb` back to `B` under the cursor and make typing flats impossible. A footer under the
  pane states the convention.
- **Round trip** is pitch-exact for `B`/`Bb`; `A#` comes back as the enharmonically equal `Bb`. The inherent
  ambiguity is that international-convention text *pasted* into the editor reads its `B` as B-flat — the price of
  the convention, hence the footer hint.
- **Only chords are mapped — `isChord` (notation.ts) is the gate.** Brackets also hold section markers
  (`[Bridge]`, `[Chorus]`) and notes to the player (`[Repeat this]`), and a note letter is an ordinary first
  letter of an English word. `isChord` matches a root (`A`–`H` + `#`/`b`) followed by a **closed** suffix
  alphabet (`m`/`mi`/`maj`/`sus`/`add`/`dim`/digits/…), so anything else is copied through byte-for-byte by
  `displayChord`/`internationalChord`, by `mapChordproChords` and by **`transposeChord`** (§D5 — same defect:
  the render path transposes every parsed segment, so `[Bridge]` used to become `[C#ridge]`, and a bake down a
  semitone wrote `[Bhorus]` into the DB). Chord *lists* in one bracket (`[Em, G#, Eb, Bb]`) are not chords
  either — no single root to map — so they are left alone rather than half-rewritten.
  `src/tools/repairSectionMarkers.ts` (`bun run repair:markers [--write]`) is the one-off repair for rows
  already damaged; it restores the shifted first letter from a dictionary of section words and reports, never
  guesses, the rest.
- The server-side PDF (`chordpro` CLI, §D8) renders raw source and stays international.
- Every entry point takes a `NoteConvention` argument (defaulting to `european`), so the per-user preference
  (a sibling of `defaultChordView`, §D2) is a matter of threading it down — deliberately not built yet.

### D12 — Live mode display prefs: per-device, with a measured fit-to-screen *(implemented)*
Live mode gets the fan view's kind of view controls — text size, line spacing, 1/2/3 columns, fit-to-screen and a
theme toggle — in a `DisplaySettings` panel above the control bar (`components/DisplaySettings.tsx`). These describe
a player's *physical setup* (an iPad on a stand vs. a phone on a mic clip), not the song, so they're stored per
device in localStorage (`lib/liveDisplay.ts`) and never broadcast to fans or bandmates.
- **`<ChordSheet>` gained `gap` and `columns`.** `gap` scales every vertical gap; `columns` lays the sheet out in
  CSS multicol with `break-inside: avoid` on each section, so a long song divides its height instead of scrolling
  (3 columns is a landscape-tablet setting; tabs still scroll if a staff is wider than a column).
- **Lines wrap only at word boundaries** (`wordGroups`). A segment is a run of lyrics under one chord, which matches
  neither end of a word — ChordPro puts chords mid-word (`My shallow h[Em]eart's`) and then runs several words to the
  next one — so with one flex item per segment a narrow column printed "My shallow h / eart's" and refused to break
  inside the long run after it. Each segment is now split at its internal spaces and the pieces whose boundary isn't
  whitespace are glued back into one flex item. A chord wider than its own word keeps overhanging the words after it
  (`width: 0` when the next part carries no chord), as it did when the whole run was one span.
- **The vertical rhythm is now proportional to `lyricSize`** rather than absolute px — the ratios reproduce the
  design's 34/12/9/6 exactly at the default 21px lyric (Song View, editor preview and print are unchanged), and the
  section label scales with it too. This is load-bearing for fit-to-screen: with fixed gaps, a song with a dozen
  sections carries hundreds of px that never shrink, and the fit bottoms out long before the song fits.
- **Fit-to-screen** (`lib/useFitScale.ts`) binary-searches the largest text scale whose content still fits the
  scroll container. Height isn't a smooth function of font size (text reflows), so there's no closed form: each
  candidate is committed as state and measured in a **layout** effect, which React re-runs before paint — the whole
  search resolves inside one frame, so the intermediate sizes are never visible. `resetKey` (song, gap, columns,
  view, transpose) restarts it; a `ResizeObserver` covers rotation and split view. `FIT_MIN` is a **legibility**
  floor, not a fitting one — a song with several tab staves won't fit an iPad at any readable size, and it's better
  to let that one scroll than to shrink it to 8px.
- **The lyric face gets heavier as it gets smaller** (`lyricWeight` in `ChordSheet`): 400 above 20px, 500
  from 15, 600 below that. IBM Plex Sans at 400 is a text weight — below ~16px its strokes thin out, which is
  exactly where fit-to-screen leaves a long song, and a stage is dim and at arm's length. 500/600 are real cut
  faces (`index.css`), not synthesised bold. This cannot confuse the fit search: the weight is a pure function
  of the *rendered* size, so every candidate the search commits is measured with the weight it will paint
  with, and the search only ever settles on a scale it measured as fitting. The steps are placed against the
  sizes that actually occur, so Song View (21px), the fan view (≥20px) and the design sheet are untouched.
- **The peek bar's buttons are all one size** (44px): prev/next used to be a size larger and set the bar's
  height for it. With the padding trimmed with them, the bar went ~68px to ~57px — all of it chart.
- **Live mode shows the song and nothing else above the peek bar.** The top bar and the song's own
  title/key/capo header are both gone (they cost two rows of chart to repeat what the peek bar already says);
  section captions are dropped too (`hideSectionLabels` on `ChordSheet` — on stage you are following a song
  you know, not navigating it). A §D23 **recall** keeps its label whatever that setting says, and prints it a
  little larger: it *is* the whole block, so hiding it would leave an empty chorus rule. Chord rows lost some
  leading globally (a chord is one short line of capitals with no descenders, and there are as many chord rows
  as lyric rows).

### D13 — Joining a band is a link, not an email *(implemented)*
This deployment has no mail transport, so better-auth's `inviteMember({email})` flow delivered nothing —
the Bands screen's invite box was dead UI. A band is now joined by following an unguessable **invite
link**: an admin holds up its QR at rehearsal, or pastes the URL (or reads out the code) over whatever
channel the band already uses.
- **Model** (`prisma/models/bands.prisma`). `BandInvite` (unique `code`, organization, granted `role`,
  `createdBy`, nullable `expiresAt`/`maxUses` = never/unlimited, `revokedAt`) + `BandInviteUse`
  (`@@unique([inviteId, userId])`) — the use rows are what make "who joined through this link?"
  answerable, and what stops a single-use link being spent twice by the same person re-opening it.
  The back-relations on `Organization`/`User` are hand-added to the otherwise generated `auth.prisma`.
- **Code** (`src/shared/bandInvite.ts`, unit-tested). Same unambiguous alphabet as the stage code
  (§D10) but **10 characters ≈ 50 bits**: a fan code only unlocks a read-only view of one gig, whereas
  an invite link is a bearer credential to a band's songbook. Validity (`inviteStatus` → active /
  revoked / expired / exhausted) is a pure function, so the redeem guard and the admin list's labels
  can't disagree; revoked deliberately outranks expired.
- **API** (`services/bandInvites.ts`, group `/bands`). Admin-only create/list/revoke plus a cancel for
  legacy email `Invitation` rows; `GET /bands/join/:code` is **public/no-auth** so the join page can
  say "Join The Wildcards as Writer" *before* asking anyone to sign in, and `POST /bands/join/:code`
  redeems (adds the `Member` row + a use, idempotent for an existing member, `410` for a dead link).
  The preview deliberately returns only band name + role + status — the caller holds nothing but a code.
- **Frontend.** `/app/join/$code` (+ `/app/join` for typing a code) sits outside `_protected`/`_auth`,
  like the fan routes. A visitor without a session is sent to login/register with a **`redirect` search
  param** (validated on the `_auth` layout, guarded by `safeRedirect` against off-site targets) and comes
  back to the join button; the protected-route guard passes the same param, so any bounced destination
  now survives the login. The Bands screen mints links (role · expiry · single/multi-use) and lists the
  outstanding ones with their joiners and a Revoke; legacy pending email invitations are shown, marked
  undeliverable, with Cancel only — nothing creates new ones.

### D14 — Setlist order is dragged; "where I left off" is per-device *(implemented)*
Reordering a set with up/down arrows is a click per position — wrong for the one screen a player edits
minutes before a gig. The setlist detail view now uses **dnd-kit** (`@dnd-kit/core` + `/sortable` +
`/modifiers`), the maintained standard for React drag-and-drop, with a grip handle on the left of each row.
- Listeners are bound to the **grip alone**, not the row, so the song title stays a link and a touch
  anywhere else still scrolls the page. `touch-none` on the grip is what makes a finger drag work at all —
  without it the browser claims the gesture for scrolling and the row never moves.
- The pointer sensor arms after 4px so a tap on the handle is still a tap; the keyboard sensor
  (`sortableKeyboardCoordinates`) keeps the same reorder reachable without a mouse. Drags are restricted
  to the vertical axis and to the list.
- The new order is applied **optimistically** — otherwise the dragged row snaps back for the length of the
  PUT + refetch — and dropped again as soon as the server's own order changes or the mutation fails.

**Offline the setlist screen drops the drag entirely.** Reordering is a PUT, so with no signal there is
nothing to drag *to*; rather than leave dead handles, the offline render has no `DndContext` at all and the
rows are plain rows (`SongRow` is presentational, wrapped by a `SortableSongRow` only when online — hooks
can't be conditional). Each row's remove ✕ becomes a **play** link into `/live/$id?song=N`, reusing §D15's
jump-to-song param, which turns the set into a skip-ahead list — the thing you actually want from this
screen at a gig. The screen itself is snapshot-backed like Live mode (`getOfflineSetlist` as `initialData`
+ `retry: false`); before that it sat on "Loading…" forever offline, and a set that isn't on the device now
fails fast into an honest panel pointing at `/offline`.

Per-device UI state generally lives in localStorage, next to the theme (`lib/theme.ts`) and the Live
display prefs (§D12): the Library's scope selection is now remembered the same way
(`useRememberedScope` in `lib/scopes.ts`), so coming back lands on the band you were browsing instead of
resetting to Curated. Deliberately **not** in the URL — it's "where I left off", not a shareable address —
and dropped once the org list confirms the user can no longer browse it (left the band, different account).

### D15 — Offline Live-mode sync: no peer channel in v1; local search instead *(implemented)*
Full analysis in [`docs/offline-live-sync.md`](docs/offline-live-sync.md). This is **band-internal** sync —
one player taps next, the others' Live mode follows — not the fan feature, though both ride the same
server-mediated mechanism (§D10), which is exactly why it dies with no internet.
- **Bluetooth is not reachable from a web app.** Web Bluetooth implements the GATT *central* role only, so
  two browsers can never see each other, and it is absent from Safari entirely. A platform limit, not an
  engineering one.
- **A shared network is necessary but not sufficient.** Bands are typically already on a local WiFi network
  for the mixer, so the devices *can* address each other — but a web page cannot open a listening socket,
  so with only phones on that network there is no server and no rendezvous point.
- **What would work:** run this single Bun process on a laptop joined to that network and everything works
  unchanged. Packaging it as a one-command "host tonight's gig" (start, print the LAN URL + a QR) is the
  right next step, deliberately not built on spec. WebRTC peers connect on a LAN with no ICE servers, but
  signalling has to go out of band — QR offer/answer, two scans per bandmate, plus a QR *decoder* we don't
  ship — so it stays a designed option.
- **What ships instead: local search** (`src/shared/songSearch.ts`, pure + unit-tested; UI on `/app/offline`).
  Titles, artists **and lyrics** across every downloaded set, with no signal, and a hit opens Live mode at
  that song (`/app/live/$id?song=N`). Two details make it work on real charts: lyrics are recovered through
  the shared ChordPro parser, so a phrase matches across a chord written mid-word (`A[G]mazing grace`) where
  a substring search over the source finds nothing; and both query and text are folded to unaccented
  lowercase, so `sen` finds `Šeň`. The fold keeps an index map back to the source, so a lyric snippet is cut
  from the original and keeps its diacritics. The corpus is built on demand from the stored payloads rather
  than kept as a second index — one source of truth can't go stale.


### D16 — Mobile chrome: a peek bar + drawer in Live mode, a sheet for the nav *(implemented)*
Both surfaces broke on a phone in the same way — a single flex row of controls that overflowed. Measured at
390px, Live mode's control row stretched the layout viewport to **642px**, pushing Next, the auto-scroll
controls and the display button off-screen and cutting off the chart itself. The fix in both places reuses
the pattern the fan view already performs (§D10): a persistent peek bar over a `vaul` bottom drawer
(`components/ui/drawer.tsx`). One interaction vocabulary, no new dependency.
- **Live mode** splits its controls by *when* a player touches them. **Mid-song** ones stay on the peek row
  within thumb reach: prev/next, auto-scroll on/off, and the song itself, whose button is the way into the
  set. **Between-song** settings go behind the gear, in the drawer: capo/concert, transpose, scroll speed, the
  `DisplaySettings` panel, sharing, and **Leave Live Mode** with the online/offline light beside it. That
  split is what keeps the row inside 390px. From `lg` up, capo is mirrored inline so a tablet or desktop loses
  nothing. The top bar is gone entirely (§D12): its status light, setlist name, position and exit ✕ were
  either duplicated on the peek bar or belonged in the drawer, and the row it held is now chart. The peek
  bar's own label became position · artist · **capo in the accent** over the title — capo being the one number
  there a player has to act on.
- **The drawer pairs its controls up from `sm`.** On a tablet in landscape (1024×768) or a phone on its
  side, height is the scarce axis and width is not: text size sits beside line spacing, transpose beside the
  scroll controls, and "Shorten repeated choruses" moves up between "Fit to screen" and the theme toggle —
  five rows of `DisplaySettings` down to three. Below `sm` every control keeps its own full-width row, which
  is what the phone layout was measured at (§D16). The chorus toggle is rendered twice, one copy per
  breakpoint, because it changes row rather than just width; the hidden copy is `display: none`, so it is out
  of the accessibility tree too.
- **The drawer's second tab is the setlist** — the current set in order, current song marked, each row
  tapping to it, with a search box over `searchSongs` (§D15) matching titles, artists *and* lyrics. It is
  built from the payload Live mode already holds, so it works from a downloaded snapshot, and tapping a row
  moves the index rather than navigating, so transpose, scroll position and auto-scroll all survive. It
  **opens centred on the song being played** — song 23 of 40 is otherwise three screens down, and the reason
  to open this panel mid-gig is "what's around where we are". Only on open: after that the scroll position is
  the player's, and re-centring under a search query would fight what they just typed. Done by setting the
  list's own `scrollTop` from the row's offset within it, not `scrollIntoView`, which is free to scroll
  ancestors — and this list sits inside a portalled drawer that has scrollable ones. Pure
  half in `lib/liveSetlist.ts` (unit-tested); UI in `components/LiveSetlistPanel.tsx`.
- **`AppNav`** keeps its desktop row unchanged and, below `md`, moves the sections into the same kind of
  bottom sheet behind a hamburger; the wordmark and theme toggle stay in the bar at every width, and the
  active section shows both as the bar's label and as the sheet's highlighted row. Two latent bugs surfaced
  while there: `to="/"` lacked `activeOptions.exact` so Home read as active everywhere, and the active
  colour never applied at all — `activeProps` and the base class are equal-specificity Tailwind colour
  utilities, so the base won. Link colours now live in `activeProps`/`inactiveProps`, never the base class.
- **Library rows** are a stacked card below `sm` and the five-column table from `sm` up. The fixed grid
  (~652px) sat inside `overflow-hidden`, so on a phone the Key, Capo, Open and Fork columns were silently
  clipped away — invisible *and* untappable, while every overflow check passed.

**Measuring this.** Test at a **fixed** narrow viewport (`newContext({ viewport: { width: 390, … } })`), not
Playwright's `devices["iPhone 13"]`: with `isMobile` emulation Chromium expands the layout viewport to fit
overflowing content, so `scrollWidth === innerWidth` passes at `innerWidth = 454` and the page looks fine
while being broken. Assert `innerWidth === 390` too, or skip the device descriptor.

### D17 — The deploy has to hold a slow request, migrate itself, and prove it booted *(implemented)*
Three separate production failures on Railway, all of them in the gap between "the code works" and
"the deployment works". Diagnosed from `railway logs --http` + `railway status --json`; the service
runs on **2 shared vCPU / 2 GB**, which is what turns each of these from theoretical into daily.

- **`Bun.serve`'s `idleTimeout` defaults to 10 seconds, and a request whose handler is still working
  counts as idle.** The server-side setlist PDF (§D8) takes tens of seconds there — ~3s for 60 songs on
  a dev laptop, several times that on two shared cores. So Bun dropped the socket at 10s, Railway's edge
  read the reset as an upstream failure and **retried the request twice more**, each retry spawning
  another full `chordpro` render, and finally answered **502 after 36s** — while all three renders went
  on to succeed, unread, in the background. That is the whole of "PDF export doesn't work in
  production": the renderer was never broken. `idleTimeout: 255` (Bun's maximum) in
  `src/backend/index.ts` is the fix; the PDF service caps itself well under it so we answer first.
- **Renders are now serialized behind a bounded queue** (`src/backend/concurrencyGate.ts`, unit-tested;
  1 running, 3 waiting, 503 beyond that) with a **120s kill-timeout** on the subprocess. `chordpro` is
  single-threaded Perl and CPU-bound, so concurrent renders starve Bun's event loop and make every
  request on the box look hung — and because a failed export is retried by both the user and the edge
  proxy, the pile-up is the normal case, not the rare one. The gate hands a freed slot *directly* to the
  next waiter rather than decrementing a counter, so a request arriving in between can't jump the queue
  and push `active` over the cap. The service logs `waitedMs`/`renderMs`: a render creeping towards the
  timeout is the early warning that exports are about to start failing again.
- **Migrations never ran on deploy.** The image's `CMD` was just `bun run src/backend/index.ts`, so the
  schema silently lagged the code: §D13's `band_invite`/`band_invite_use` tables did not exist in
  production for the entire life of that deploy and **every `/api/bands/:id/invites` request 500'd**.
  Start now runs `prisma migrate deploy` before `exec`ing the server (migrations can't run at build
  time — the SQLite file is on a volume that only exists at runtime), and a failure aborts the boot
  rather than serving against the wrong schema. That needs Prisma's **schema** engine (the query path
  doesn't — that's the libsql driver adapter), which `bun install --ignore-scripts` never downloaded:
  the Dockerfile fetches it at build time and points `PRISMA_SCHEMA_ENGINE_BINARY` at it, reading the
  commit out of the installed `@prisma/engines-version` so it can't drift from the lockfile. A
  `.dockerignore` was added at the same time so `docker build .` on a laptop reproduces the image
  instead of dropping the host's macOS `node_modules` on top of the Linux ones.
- **`GET /api/health`** (no auth) issues a `SELECT 1` and is wired to `railway.json`'s
  `healthcheckPath`, so a boot that can't reach `/data` — or a migration that fails — fails the deploy
  instead of taking traffic. Be clear about what this does *not* buy: Railway calls the healthcheck
  **only at deploy time** ("Railway does not monitor the healthcheck endpoint after the deployment has
  gone live"), and `restartPolicyType: ON_FAILURE` only reacts to the process *exiting*. Nothing on the
  platform can restart a container that wedges while alive — hence "it froze and needed a rebuild".
  Catching that needs external uptime monitoring or an in-process watchdog. The watchdog is built
  (`src/backend/watchdog.ts`, §D27); the external check is five minutes of console work and is
  written up in [`docs/backup-and-restore.md`](docs/backup-and-restore.md).

**The export is now a job, not a request** — see §D20. Capping the render at 120s under a 255s socket
timeout bought headroom without removing the ceiling; jobs remove it.

### D18 — The landing page is static, hand-written, and shares nothing with the SPA *(implemented)*
`/` is a marketing page (`src/landing/index.html` + `src/landing/styles.css`), not a React route. It
showcases what the app does — the songbook and forking, the ChordPro editor, the capo/concert pair, Live
mode, setlists + PDF, offline, the fan share, the kytary importer, `H`/`B` notation — and carries the
three ways in: **Continue to app** (`/app`), **Sign up** (`/app/register`), **Log in** (`/app/login`),
repeated in the top bar and the closing call.
- **No React, no Tailwind, no bundle.** This is the one surface a stranger loads cold, often on venue
  wifi, and it has to paint before the SPA bundle would have finished downloading. What script it does
  carry is a couple of inline handfuls of lines that must run before anything is fetched — the signed-in
  hint (§D22) and the manifest/worker injection that makes the bare domain installable (§D7). Bun bundles
  the linked stylesheet through the same HTML entry point, so it is still one build and one deploy. The design
  tokens are **copied** from `src/frontend/index.css` (§6) rather than shared — that duplication is the
  price of not pulling the SPA's stylesheet onto the landing page; keep the two palettes in step by hand.
- **Fonts are subset by hand.** Bun's CSS bundler inlines every `url()` as base64, so each fontsource
  import is paid for in the stylesheet: the page loads Space Grotesk (variable), IBM Plex Sans latin +
  latin-ext at 400/600, and IBM Plex Mono **latin only** (everything set in mono here is a chord, a key
  or a stage code, all ASCII). Only 400 and 600 exist, so a bare `<b>` is pinned to 600 rather than
  letting the browser synthesise a faux-bold 700.
- **Icon links must resolve at build time.** `<link rel="icon" href="/app/icon-192.png">` fails the Bun
  HTML build ("Could not resolve") even though the path is a live server route — the bundler resolves
  `link`/`script` hrefs as modules. Point it at the file (`../frontend/public/icon-192.png`) and let it
  be emitted as a hashed asset.
- Dark mode follows `prefers-color-scheme` only; there is no toggle, because there is no persisted
  preference to read without JS.

### D19 — The footer is everywhere except where a song is being played *(implemented)*
"Made with 🧡 by Coding Fingers" (→ codingfingers.cz) is one `SiteFooter` component
(`src/frontend/components/SiteFooter.tsx`) rendered by the app chrome, plus a hand-written twin in the
landing page's own markup (that surface ships no React — D18).
- **Where it renders:** the protected layout (so every authoring screen gets it), the `_auth` layout
  (login/register), the offline shelf and both join pages.
- **Where it deliberately does not:** Live mode, the print/PDF route and the fan view. Those are
  full-bleed performance surfaces where every row of pixels is chart; a credit line under a song being
  read off a stand at a gig is noise. The protected layout already had the `fullBleed` branch that
  returns a bare `<Outlet>` — the footer sits in the other branch, so Live mode and print stay exempt by
  construction rather than by a second list of paths to keep in sync.
- **Layout.** Each host became `flex min-h-dvh flex-col` with the content in a growing child, so the
  footer lands at the bottom of a short screen instead of halfway up it. The centred screens
  (login, register, join) traded their own `min-h-dvh` for `flex-1`, which is what keeps their cards
  centred in the space *above* the footer rather than pushing it off-screen.

### D20 — The setlist PDF is a job; the table is the queue *(implemented)*
§D17 raised the socket timeout so a render could finish, which stopped the 502s but left the export
bounded by a connection: a long enough setlist on a slow enough box still runs out. `POST
/api/songbooks/:id/pdf` now creates a `PdfExport` row and returns in ~50ms; the client polls
`GET /api/pdf-exports/:jobId` and downloads from `/download` when it says `done`. There is deliberately
**no synchronous variant left** — keeping one would just preserve the ceiling it was built to remove.
The dependency-free fallback is unchanged: `/app/setlists/$id/print` renders the same content for the
browser's own print-to-PDF, and needs neither the CLI nor a job.

- **No queue library, no broker, no second service.** A Railway volume can be attached to exactly one
  service and *"replicas cannot be used with volumes"* — so this app is single-instance by
  construction, and there is no second worker to coordinate with. The `PdfExport` table is the queue and
  an in-process drain loop is the whole scheduler. Redis (BullMQ) would mean another Railway service;
  Temporal would mean a cluster an order of magnitude larger than the one subprocess it orchestrates.
  Revisit if the DB ever moves to Postgres, which is what would make replicas — and a real broker —
  possible.
- **The render gate is per-process** (`renderGate` in `songbooksPdf.ts`), so "one `chordpro` at a time"
  is a property of the box rather than of a code path — which is what keeps a Perl render from starving
  Bun's event loop no matter how the render was asked for.
- **An identical in-flight request returns the same job.** This is what defuses the retry storm §D17
  traced: a user clicking Export three times, or a client retrying, converges on one render instead of
  three. The dedupe key is (setlist, mode, requester).
- **Access is re-checked at render time, not just at request time**, and the setlist is re-read then —
  songs may have been reordered or edited while the job waited, and a member removed from the band in
  between must not get a PDF out of it.
- **Artifacts live beside the database** (`/data/exports/<jobId>.pdf`), derived from `DATABASE_URL` so
  the two can't drift, with a `PDF_EXPORT_DIR` override. Not in the row: half a megabyte of PDF is not
  what SQLite is for. A 24h sweep drops rows and files together on boot.
- **A job left `running` can only be a crash.** Nothing resumes it, so the boot hook fails it with a
  reason rather than leaving a client polling a status that will never change.
- **The finished file is offered as a button, not auto-downloaded.** The download becomes available
  seconds after the click that asked for it, and a programmatic download that far from a user gesture is
  exactly what browsers block.

**Next: split the renderer into its own service** (design in the D17/D20 thread, not built). The app
builds the ChordPro document — `buildSetlistChordpro`/`chordproConfig` are already pure and in
`src/shared` — and POSTs `{doc, config}` to a stateless renderer over the private network, which returns
bytes. That buys CPU isolation and lets the app image drop Ubuntu + Perl entirely; it buys nothing about
timeouts, which this decision already settled. Two things would bite: the renderer must bind `::`, not
`0.0.0.0` (Railway's private network is IPv6-only in environments created before 16 Oct 2025, and
`0.0.0.0` is simply invisible there), and it needs its own `idleTimeout` — it would otherwise ship with
the same 10s default that caused §D17, on the one service where every request is slow by definition.

### D21 — A finished export is announced by the OS, because the tab can't be trusted to wait *(implemented)*
§D20 made the PDF a job, which removed the timeout ceiling but moved the problem to the client: something
has to notice the job finished. Two things were wrong with what did.

**The poll first — it was the actual bug.** TanStack Query defaults `refetchIntervalInBackground` to false,
so the interval is suspended the moment the window blurs and only resumes on refocus. The export polls for
minutes, and those are precisely the minutes the tab spends behind something else. Worse, the job id lived
in component state, so leaving the setlist or reloading orphaned a render that then completed on the server
with nobody holding the id. Both are fixed and neither needed push: the poll runs in the background, and
`lib/pdfExportJob.ts` remembers the id per device, keyed by setlist, dropping it when the job settles (and
when a remembered job 404s — swept after 24h, or a different account on this device — which would otherwise
leave the button spinning forever).

**Push is the layer above that, and it is not a workaround for the above.** Even with a background interval,
Chrome throttles a hidden tab's timers to roughly one a minute after five, then freezes the tab outright; iOS
suspends it. A phone in a pocket runs nothing at all. Push is delivered by the OS to the service worker, so
it arrives when our JavaScript isn't running — that is the whole of what it buys, and it is worth having for
a render measured in minutes.

- **`web-push` does the crypto, and it runs on Bun.** VAPID JWT signing (ES256) and RFC 8291 `aes128gcm`
  payload encryption both work under Bun's `node:crypto`, verified before committing to it. Hand-rolling
  either would be the wrong kind of clever. `contentEncoding` is set explicitly: the library's typings still
  describe the legacy `aesgcm` draft as the default.
- **Keys are configuration, and their absence is a supported state.** `VAPID_PUBLIC_KEY` /
  `VAPID_PRIVATE_KEY` / `VAPID_SUBJECT` (a `mailto:`/`https:` contact, required by the spec), minted with
  `bun run push:keys`. Unset — a fresh clone, a preview deploy — push is simply off: `GET /api/push/key`
  answers `null`, the Preferences section hides itself, and nothing else changes. Malformed keys are caught
  and disable push rather than throwing out of whichever request touched the module first. **Don't rotate
  casually**: a subscription is bound to the key that created it, so a new pair silently invalidates every
  existing one (the client detects this and re-subscribes; the stale server rows die on their next 403).
- **The subscription belongs to a device, not a session**, so `PushSubscription.endpoint` is unique and
  writes are upserts on it. A shared laptop signing into a second account *moves* the row — otherwise the
  first account keeps a live channel to a browser it no longer owns. Dead endpoints (404/410) are deleted on
  send, never retried; the client re-posts what it holds on every app start, which is what survives the
  silent endpoint rotation push services do.
- **Sending is best-effort and never awaited.** The job is already recorded as done before `notify()` fires;
  a slow or down push service must not hold the drain loop or change the outcome.
- **The worker shows a notification for every push, without exception.** The subscription is
  `userVisibleOnly`, and a browser that sees a push produce nothing shows its own "site updated in the
  background" message and eventually revokes the permission. Hence `parsePushPayload` in
  `src/shared/pushPayload.ts` (pure, unit-tested): total by construction, so an empty push (services may
  send one, and Chrome does) or a payload from a newer deploy than the installed worker still shows
  something. It also refuses any `url` that isn't a same-origin `/app` path — the worker opens that URL with
  no user gesture behind it.
- **A click focuses the app rather than reloading it.** The worker posts `bandbro-navigate` to an open
  window and focuses it; `client.navigate()` would reload the SPA and discard transpose state and scroll
  position. Only a browser with no app window open gets `openWindow`. Every push is also posted to open
  windows as `bandbro-push`, so a foreground tab refreshes immediately instead of waiting out its interval.
- **The notification carries the job id** (`/app/setlists/$id?export=<jobId>`), and `ExportPdfButton` adopts
  it. Push reaches *every* device on the account, so the tap often happens on the phone when the export was
  started on a laptop; without the id in the URL that device would show an idle Export button and the click
  would lead nowhere.
- **Opt-in lives in Preferences, behind a real click** — browsers only accept a permission prompt with a
  user gesture, and asking without one gets an origin permanently blocked. Each unavailable state names its
  own remedy rather than greying out a switch: **on iOS, web push requires the PWA to be installed to the
  home screen** (16.4+; in a Safari tab the API is simply absent), a denied permission can only be undone in
  the browser's site settings, and an unconfigured server needs keys. "Send a test" is there because every
  link in the chain — VAPID identity, push service, worker, OS — fails independently and silently.
- **Scope.** One notification, for one event: a setlist PDF settling. No notification model, no read state,
  no preference matrix. Push is a hint; the job row stays the truth and every flow works with it denied.
- **Untested on this machine:** the permission → subscribe → deliver round trip needs a real browser with a
  push service, and the box this was built on had neither Chrome nor a Playwright browser. The server side
  (key endpoint, auth, config gating, payload) is unit-tested and smoke-tested over HTTP; the browser half
  is typed and built but was not exercised. That is what the "Send a test" button is for.

### D22 — The account is an avatar, and the landing page knows you by a cookie hint *(implemented)*
Two gaps that turned out to be one problem: **Preferences had no link anywhere** — it isn't one of the
four nav sections, so the only way in was typing the URL — and the landing page greeted a signed-in
player with "Log in / Sign up", because it has no way to know better.

- **`UserAvatar`** (initials in an accent circle) is the account's presence in the chrome, in the bar at
  *every* width — not tucked into the mobile sheet, since the sheet answers "which section" and this
  answers "which account". Measured at 390px: wordmark · section · theme · avatar · hamburger still fit,
  `scrollWidth === innerWidth === 390` (the §D16 discipline), and the menu opens inside the viewport.
  Preferences draws the same component instead of its own `name.slice(0, 2)`, which read "TO" for "Tomas
  Bedrnik"; `initials` (in `src/shared`, unit-tested) takes the first and last word and keeps diacritics.
- **The avatar opens an account menu** — name + email, "Profile & preferences", and **Sign out**, which
  until now existed nowhere in the app. Signing out (`lib/signOut.ts`) is four undos, not one, and the
  order matters because only the server can clear an httpOnly cookie: drop this device's **push
  subscription** first (§D21 — it is bound to an account, and left behind this laptop keeps buzzing for
  someone who has walked away; best-effort, since a dead push service must not trap anyone in a session),
  then the server session, and *only if that succeeded* the **offline session snapshot** (§D7 keeps it
  through network errors, so an explicit sign-out is one of the few answers allowed to clear it) and the
  hint cookie above. A failed request leaves everything standing and relabels the item "Couldn't sign out
  — retry": clearing locally would show a signed-out UI that signs itself back in on reload. It finishes
  with a **full page load** of `/`, which is the only cheap way to guarantee the query cache and every
  context are gone before the next person uses the browser. Offline the item is hidden, not disabled (§D7).
- **The bounced destination now really does survive the login.** §D13 claimed it did; it didn't. The
  protected layout renders *once more* after its own `<Navigate>` has started, and by then `pathname` is
  `/login` — so the second render overwrote the parameter and every deep link arrived as
  `?redirect=/login`. The intended path is now held in a ref that is refreshed only while a session
  exists, which also gives the better answer when a session expires mid-visit: the page you were on
  rather than the one you first opened.
- **The landing (§D18) ships no JavaScript, and that stays true.** The real session cookie is httpOnly, so
  the page cannot read it, and asking the API would cost a round trip plus a visible flash of the wrong
  buttons on the one surface whose entire job is painting immediately. Instead the app writes
  `bandbro_hint` — **two initials, nothing else** (`lib/sessionHint.ts`, written from `__root.tsx`
  alongside the §D7 session snapshot and under the same rule: a network error is not an answer, only an
  explicit "no session" clears it). A ~10-line inline `<head>` script reads the cookie synchronously,
  before the body is parsed, and puts `.is-signed-in` on `<html>`.
- **It is a hint, not authorization** — readable by script by design, granting nothing, with every `/app`
  route still checking the real session server-side. Stale (signed out elsewhere, expired) just means
  "Go to app" lands on the login screen, exactly as a bookmark would.
- **The CSS only ever hides.** `html:not(.is-signed-in) .only-user` and `html.is-signed-in .only-anon`
  set `display: none`; the *visible* state is always the element's own display, never a value restored
  here. That is what lets one pair of classes sit on a flex-row wrapper, on a `.btn`, and on a run of
  inline text without any of them being redeclared — `display: revert` would have thrown away
  `.btn { display: inline-flex }`. Wrappers add `.cta-group { display: contents }` so they contribute no
  box to the flex row they sit in.
- Signed in, the three call-to-action sites collapse to what's actually useful: topbar → **Go to app** +
  avatar (→ Preferences), hero → drops "Sign up free" and the "Already in a band? Log in" note, closing
  CTA → one **Continue to app**. The avatar is a hand-written twin of the React component, in the
  landing's own markup and CSS — the §D19 arrangement, for the same reason.
- Verified in a real browser (headless Chromium): both landing states, the sign-out teardown, the account
  menu at 390px, and the full round trip — deep link while signed out → login → land on the page asked
  for.

### D23 — A repeated chorus is recalled, not reprinted — as an option, on both surfaces *(implemented)*
A chorus is usually a song's longest section and usually its most repeated, so it is the
single biggest thing standing between a chart and one page (PDF, §D8) or one screen (Live
mode, §D12). When the later choruses are *character-for-character* the one printed first,
printing them again buys nothing. So: print the first in full, and mark each identical
repeat with a one-line recall — its label, inside the same chorus rule.

- **It is a toggle, never the default**, because the trade is real and points the other way
  on paper: a recall three pages from the words it refers to is worse than the page it
  saved. On a screen you scroll back; at a music stand you turn pages. Hence off by
  default in both places, and hence the PDF export's mode picker became a **dialog** —
  a menu of items can express "pick one of three", not "pick one of three and also tick
  this" (`ExportPdfButton`, replacing `ExportPdfMenu`).
- **Two entry points for one rule** (`src/shared/chorusCollapse.ts`, unit-tested), because
  the surfaces consume different things: the screens go through `parseChordpro` → blocks →
  `<ChordSheet>` (`collapseChorusBlocks`, reached via `buildSongView({collapseChoruses})`),
  while the PDF hands **source text** to the `chordpro` CLI (`collapseChorusesInSource`,
  applied by `buildSetlistChordpro`). Both compare the same `chorusSignature` — the body's
  lines with trailing whitespace and blank lines dropped, and *nothing else* normalized, so
  a chorus that differs by one word is a different chorus and gets printed. The section
  **label is not part of the key**, so "Chorus 1"/"Chorus 2" still match; the recall keeps
  its own label.
- **Only explicitly marked choruses take part** (`{start_of_chorus}`/`{soc}`, which is what
  the kytary importer emits). A chart whose choruses are blank-line-separated paragraphs
  parses as `kind: "none"` and has nothing to match on, and collapsing *any* repeated block
  would start collapsing verses that only look alike.
- **The render tree gained a recall block** (`ChordBlock.recall`: a label, no lines) — and
  with it, `{chorus}` finally means the same thing on both paths. Our parser used to splice
  in a *copy* of the previous chorus while the reference CLI printed just the tag, so a
  chart authored with `{chorus}` came out long on screen and short on paper. It is now a
  recall in both.
- **The PDF writes `{comment_italic:}`, not `{chorus}`.** Core ChordPro, rendered in the
  very face §D8 already configures for section labels, and it does not depend on the CLI's
  `chorus.recall` defaults being what we think they are. `estimateSongHeight` had to learn
  to count comment lines at the same time: the block parser drops them, so a collapsed
  chorus would have estimated as *zero* height and quietly broken the two-column and
  page-fit decisions it exists to improve. The collapse runs **before** `laidOut`, which is
  what lets a shortened song stop needing a second column or a second page.
- **The Live-mode setting is per device** (`LiveDisplay.collapseChoruses`, localStorage —
  §D12), never broadcast to fans or bandmates, and part of `useFitScale`'s `resetKey`:
  removing whole sections changes the height, so the fit has to be searched again. Purely
  client-side, so it works from a downloaded snapshot with no signal.
- **The export setting is part of the job**, not just the request: a
  `PdfExport.collapseChoruses` column, re-read by the worker at render time — and added to
  the in-flight dedupe key of §D20, keyed on (setlist, mode, requester). Without that,
  exporting with the box unticked would silently hand back the earlier ticked render.
- Deliberately **not** applied to Song View, the editor preview or the fan view: those show
  a song as it is written.

### D24 — What's been played is a per-device mark, mostly made by a clock *(implemented)*
A set is rarely performed straight down the list — songs get skipped, pulled forward, or
played twice by request — and ten songs in, nobody can remember what's been done. Live mode
now carries a played mark per song: a checkbox on the right of every row in the setlist
panel, and the same control on the peek bar for the song on screen.

- **The mark is mostly automatic.** A song counts as played once it has been on screen for
  **60 seconds** (`AUTO_MARK_MS`) — long enough that you were performing it rather than
  passing through on the way to song 14. Nobody has a free hand to tick a box mid-song, so a
  feature that depended on it would simply not get used. The checkbox is there to correct
  the clock, both ways.
- **The timer is keyed on *this* song's mark, not on the set**, so ticking song 9 off in the
  panel doesn't restart the clock on the song being played; and it doesn't start at all
  until the resume prompt below is answered.
- **Per device, like everything else about a player's evening** (§D12, §D14). Not synced to
  bandmates: two players skipping a song for different reasons is normal, and a shared list
  would need a conflict story that a gig has no time for.
- **Keyed by chart, not by setlist row** (`playedKey`): editing a set rewrites its rows, and
  losing the evening's marks because someone added a song at the interval is worse than the
  one case it costs — the same chart twice in one set shares a mark.
- **Opening a set that still carries marks asks once**: same evening after a break (keep),
  or a new gig with the same set (clear). Deliberately not inferred from the timestamp — a
  band playing two sets an hour apart and a band opening last week's set look identical from
  here. Dismissing without choosing keeps them, the answer that throws nothing away.
- **Shown as a struck, faded row and nothing else** — no "Played" caption. The panel is read
  at a glance between songs, and a column of repeated words is what you'd have to read past.
  The **current** song is never dimmed even once marked (it gets marked while you're still
  playing it); only its checkbox says so.
- **Fitting the checkbox on a 390px peek bar cost the chevron and the artist.** Five 44px
  buttons plus the song left ~84px of title ("Wagon W…"). The drawer affordance chevron went
  (24px), gaps dropped to 4px, and the artist is now `sm`-and-up only — position and capo
  always fit, the artist is the line's luxury. Measured at 390: `scrollWidth === 390`, full
  titles.


### D25 — A band is the people and the library; a **lineup** is who's on the poster *(implemented)*
Three friends who play as "Duo Tomi Kohy" (Tomas+Martin), "Thomas Davidson" (Tomas+Dave) and
"Banda" (all three) had to fork every chart three times, because `Organization` was doing three
jobs at once: the membership/permission boundary, the song-library boundary (`Song.organizationId`),
and the performing identity that owns setlists. Those three groups differ only on the third and
partly the first; on the second they are identical. So the third is split out.

- **Model.** `Lineup` (name, `organizationId`, `isDefault`) + `LineupMember` in
  `prisma/models/lineups.prisma`; `Songbook` gains a non-null `lineupId`. The band keeps
  membership, roles, §D13 invite links and **one shared song library**.
- **`Songbook.organizationId` stays**, denormalized from `lineup.organizationId` — the same
  pattern `LiveSession` already uses. It is what every membership/role guard reads, so adding
  lineups left the entire authorization surface untouched, which is what you want in a change
  that also closes security holes. It cannot drift: the write paths derive it *from* the lineup
  and never accept it from the caller (`POST /songbooks` takes `lineupId`, not `organizationId`).
- **The default lineup's id is derived from its band's** (`dflt-<orgId>`, `defaultLineupId()`).
  That makes "ensure the default exists" a single idempotent upsert with no read-then-write race,
  lets the backfill migration compute the same ids in plain SQL, and makes the id addressable
  before the row exists — `requireLineupWrite` materialises it on a miss, since deriving an id the
  caller then can't use would make the derivation a lie. Created lazily on the read path rather
  than in a better-auth hook: a band can appear from the org plugin, the seed script or a
  migration, and one lazy upsert covers all three.
- **Cloning a setlist** (`POST /songbooks/:id/clone`) is the feature this started from. Within a
  band it copies **rows only** — both sets point at the same charts, so fixing a typo fixes it
  everywhere, which is what one shared library is *for*. Across bands it **forks** every chart
  that isn't usable in the target (§D3), because a reference would leave two bands silently
  editing one chart. Curated charts are referenced either way: read-only, so they cannot drift.
  The foreign-chart mapping runs for same-band clones too, so a setlist still holding a foreign
  chart from before these were validated doesn't spread it.
- **Genuine per-lineup arrangement differences need no forking at all.** A `Song` has many
  `Chart`s and `SongbookSong` references a *Chart*, so "Banda plays it in D because Dave sings
  it" is a second chart on the same song, labelled with `Chart.description`. Surfacing that in the
  UI (`songsCreate` still makes exactly one, the Library renders `charts[0]`) is the remaining
  work, and it is what replaces forking-within-your-own-band.
- **Invisible until needed.** A band whose only lineup is the default shows *no* lineup UI
  anywhere — one rule, `hasMultipleLineups` in `src/shared/lineups.ts`, rather than a condition
  repeated on six screens. Someone who only plays under one name never learns the concept exists.
- **Rejected: "friends + shared setlists".** A friend graph has no container, so every setlist
  needs its own ACL, "who can edit this song" becomes a graph walk, and better-auth's org plugin
  (invites, roles, the membership checks live/PDF/export all lean on) would have to be rebuilt.
  It also doesn't answer the actual question — *where does a song live?*
- **Rejected: clone-copies-charts plus a cross-band "push this edit too?" diff.** That is
  distributed version control — per-chart lineage, three-way merge, conflict UI — built to repair
  a divergence we would be choosing to create. With one library there is nothing to sync.
- **Three authorization holes closed on the way.** `songbooksCreate`/`songbooksUpdate` never
  validated `chartIds`, so a setlist could reference another band's chart — and
  `liveSessionPublicRead`, which has no auth, then served its full content. The `scope` query
  param in `songsList`/`songbooksList` was used as the *whole* filter, so a foreign org id
  enumerated that band's library. And `readableScopeWhere(undefined)` degenerated to "any org with
  any member", because Prisma reads `{some: {userId: undefined}}` as no condition at all.
- **Closing the first of those strands existing rows, which is what `repair:setlists` is for.**
  Add, remove and drag-reorder all persist by PUTing the *whole* chart-id array, rebuilt from the
  set's current contents — so on a setlist that already held a foreign chart, every one of them
  shipped the offending id back and was refused, including edits with nothing to do with it. The
  set was frozen, and silently: the API sets a status with no body by design, so the dragged row
  simply slid back. `src/tools/repairSetlistScope.ts` (`bun run repair:setlists`, dry by default,
  `--write` to apply) forks each foreign chart into the setlist's own band and repoints the row —
  the same resolution `songbooksClone` performs, which is why that path deliberately runs it for
  same-band clones too. Three things it gets right and a naive version wouldn't: **Curated charts
  are left alone** (read-only, so they cannot drift — forking them would explode the curated
  library into per-band copies); **forks are deduped on (chart, band)**, since ten setlists sharing
  one foreign chart would otherwise mint ten forked songs with ten collision-suffixed slugs; and
  the row is **deleted and recreated**, because `chartId` is half of `SongbookSong`'s primary key.
  The decision half is `src/tools/setlistScopePlan.ts` — pure and unit-tested, so the plan a dry
  run prints is provably the plan `--write` executes rather than a second implementation of the
  dedupe. It is a script and not a migration because a fork needs `uniqueSongSlug`'s collision loop
  against a globally unique column, `slugify`'s Unicode handling (a SQLite reimplementation would
  diverge on Czech titles), and client-generated cuids — none of which raw SQL can do, and none of
  which should run unattended with no preview. The refusal is also no longer silent: the setlist
  screen now names the cause when a write is rejected.

### D26 — What a lineup can play is derived from who's in it, not from separate libraries *(implemented)*
The reason three lineups of the same friends have three repertoires is not that they keep three
libraries — it is that **different people can play different things**. §D25 gives them one library;
this models the cause, so the setlist builder can derive the difference instead of it being
maintained by hand.

- **Model.** `SongProficiency(userId, songId, level)` with
  `ProficiencyLevel { UNKNOWN LEARNING FOLLOW PLAY }`. Attached to the **Song**, not the Chart:
  "I can play Wagon Wheel" is a fact about the song, and per-chart marks would fragment across a
  band's arrangements of it.
- **`UNKNOWN` is the absence of a row, and deliberately not "can't play".** A 200-song library
  would otherwise read as entirely unplayable on day one — a lie about songs nobody has been
  asked about — and the one genuinely useful signal (*someone is learning this*) would be lost in
  the noise. Setting a mark back to UNKNOWN deletes the row, so "never asked" and "no longer sure"
  can't look different while meaning the same thing.
- **Readiness is the weakest link, with unknowns reported beside it, never folded in**
  (`lineupReadiness` in `src/shared/proficiency.ts`, pure + unit-tested). One player still learning
  a song and one who simply hasn't been asked are different situations with different fixes —
  rehearse it, or go and ask — and a single collapsed score would hide whichever it ranked lower.
  Every player in the lineup is in the denominator, including those with no row, which is the only
  way the unknown count means anything.
- **A mark is never role-gated.** Anyone who can *read* a song can say whether they can play it,
  including a Reader: it is a fact about the player, not an edit to the song.
- **Readiness rides along on `songsList`** behind a `lineupId` query param, rather than sitting
  behind its own endpoint — every screen showing songs wants "can I play this?" beside them, and a
  second round-trip per screen buys nothing. `myLevel` and `readiness` are *always* present (the
  latter null without a lineup) so the Eden-derived client type stays one shape (§D9).
- **Where it shows.** The setlist's add-song search asks for the readiness of *that set's lineup*
  and sorts by it, which is what turns a search into a builder: the same library sorts differently
  for the duo and for the full band. The Library filters by your own mark — "what can't I play
  yet?" is the question one shared library can answer and three separate ones can't, and it lets a
  bandmate find the gaps and go learn them without waiting to be added to a set.
- **The risk is data entry, not modelling.** Three people × 200 songs is 600 marks nobody will sit
  down and fill in. Mitigations not yet built: seed marks from §D24's played history ("you've
  played this — can you play it?"), and bulk-marking from the Library list.


### D27 — An app on a stage must not lie, must not sleep, and must not be trusted to wait *(implemented)*

A read-only audit of the whole app after §D25/§D26 found no sloppiness — no TODOs, dense
"why" comments — but four recurring *shapes* of defect and one live security hole. This is
the record of that pass. It is one decision because the items share a premise: **the app is
read off a stand, at a gig, by someone who cannot debug it**, so a failure it hides is worse
than a feature it lacks.

**The hole, first.** `songsUpdate` checked `requireWrite` against the *song's* organization
and then updated whatever `chart.id` the client sent, unchecked. Every user has a personal
Organization they administer, and `GET /api/songs` returns every Curated chart's id to any
signed-in user — so one `PUT` rewrote any curated chart. That is worse than a permission
slip: `foreignChartIds` (`services/scope.ts`) deliberately lets setlists in every band hold
**references** to curated charts, on the stated grounds that they are read-only and cannot
drift. They could, and one rewrite would propagate to every band's setlist, every PDF and
the unauthenticated fan view. The chart is now resolved *through* the song.

**Failure must be visible.**
- An error that was neither `HttpError` nor a known Prisma error fell out of `api.ts`'s
  handler as `undefined`, which Elysia serializes as **200 with an empty body** — a genuine
  500 read as a successful write, caches invalidated, the UI navigated. `onError` now has a
  `set.status = 500` default.
- Sixteen of twenty-two mutation call sites swallowed failure entirely, including every one
  in the editor: a failed save silently discarded the edit. `lib/mutationError.ts` maps a
  status to a sentence and `components/ErrorNote.tsx` renders it (and renders nothing
  without an error), so the pattern is one import. Where a row has no space for a sentence —
  the Library's Fork button — the control itself carries it.
- There was no error boundary anywhere, so any render throw unmounted the app to a white
  screen with no way back. `components/AppError.tsx` is the router's `defaultErrorComponent`.
- `downloadSetlist` returns a boolean *"so a quota failure is visible rather than silently
  pretending the set is on the device"*, and the one call site where a user presses Download
  threw it away. That is the exact failure offline exists to prevent: download the sets the
  night before, the 19th fails, arrive at a venue with no signal to an empty Live mode. It
  is honoured now, and a quota failure evicts the least recently used set and retries.
- **Input has caps.** `api.ts` had 0 `maxLength`, 0 `maxItems` and 52 bare `t.String()`.
  Nothing stopped a 50 MB chart, which is then read back in full by `songbooksRead`,
  `liveSessionPublicRead`, the PDF loader and the offline snapshot. `chartIds` also flows
  into an `IN (…)` and a `createMany`, where SQLite has a hard parameter ceiling.

**The app must not state things that are false.** Preferences hardcoded `<RoleBadge role="Admin">`
for every band, so a Reader was told they could manage it — `services/bandMemberships.ts` and
`lib/roles.ts` now read the real role, and `canWriteIn` gates the controls (§G2). A Reader was
handed the full editor and lost the work to a silent 403. `{artist:}` and `{year:}` edits were
dropped on every save after creation. "Tip the band" was a `<button>` with no handler, in front
of a room. And **suggestions were a dead end**: the backend was finished and gated, the frontend
had one button and zero callers for list/accept/reject, so a Reader's suggestion was written to
the table and unreachable by any human, forever — while the UI promised it reached the band's
writers. Worse, accept wrote `content` without re-deriving `key`/`capo`/`tempo`, so the first
accepted suggestion silently corrupted the denormalized metadata of §D4. **That was fixed before
the reviewer UI was built**, which is the right order: a reviewer UI over a corrupting accept
just corrupts faster.

**A delete that cascades must say what it will take.** `Song → Chart → SongbookSong` means
deleting a song removes it from **every setlist in every band** that references the chart. Both
delete endpoints existed and nothing called them; they are wired now behind
`components/ConfirmDelete.tsx`, and `GET /songs/:slug/delete-impact` supplies the count — the
API answers with a status and no body by design (§D9), so the number needs its own endpoint
rather than being parsed out of an error.

**The stage owns the device.** There was no wake lock anywhere, in an app whose premise is a
phone on a music stand: both Live mode and the fan view let the screen sleep mid-song
(`lib/useWakeLock.ts`, re-acquired on `visibilitychange`). There was no keyboard handling and no
touch handling either, though the design brief asks for both — arrow keys and PageUp/PageDown are
free and are exactly what every Bluetooth page-turner pedal sends (`lib/useSongNavigation.ts`).

**A public code is a credential, and a credential has a lifetime.** Nothing in the codebase ever
wrote `active: false`, so every setlist ever shared stayed readable at a five-character code
forever, and last month's QR still said "Following live". Live sessions now expire (`SESSION_TTL_MS`)
and can be ended explicitly from the same place they were shared. Creating one and moving the room's
current song are *publishing* actions, so they need the write role, not mere membership.

**A feature's success must not be its own load.** `GET /live/:code` returned every song's complete
ChordPro on every poll — ~80–100 KB, every 4s per fan — and the band's own phone hit that same heavy
endpoint every 5s purely to display a watcher count. At 100 fans that is two shared vCPUs saturated
by a QR code working too well, on the box also serving the band. The poll is now `GET /live/:code/now`
(49 bytes measured), and the songs are fetched once. In the fan view itself: a returning-early effect
left `prevIndex` pinned, so a fan's transpose was yanked back to 0 every few seconds; and
`useFanSession` recorded `lastSynced` *before* the request, so one dropped packet on venue wifi meant
the room silently skipped that song for the rest of the set.

**Weight, and what could not be fixed.**
- `lineupsList` called `ensureDefaultLineup` in a sequential loop: measured at 32 statements per
  request for a user in four bands, now 5, with the membership invariant kept.
  `PRISMA_LOG_QUERIES=1` is how that was measured and stays for the next time.
- `songsList` had no `take` at all and the Library fired it per keystroke. Paged
  (`src/shared/pagination.ts`) and debounced; a full page says so rather than truncating silently.
- `/app/design` sat outside `_protected`, publicly enumerable; `shadcn` (a CLI with zero imports)
  shipped ~6.5 MB into the production image as a runtime dependency.
- **Code splitting is not achievable here, and that was measured, not assumed.** Production is
  served by `Bun.serve` bundling the HTML import on the fly, and its bundler has splitting off with
  no switch (no `ServeOptions` field, nothing under `[serve.static]`). Lazy-loading CodeMirror behind
  `React.lazy` left it inlined and made the main chunk 12 KB *larger* — 1,452,951 → 1,464,934 bytes.
  Getting the ~500 KB means a real `bun build --splitting` step and serving the output ourselves,
  which means owning the asset layout §D7's worker reads out of the shell. Its own piece of work.
- **Security headers, for the same shape of reason.** `nosniff`, `Referrer-Policy`, `X-Frame-Options`
  and HSTS (only when the request actually arrived over TLS — otherwise `bun run dev` locks a laptop
  out of `http://localhost:3000` for a year) now go on every response served from a *handler*, errors
  included. They cannot go on `/`, `/app` or `/app/*`: those are `HTMLBundle` routes with no hook, and
  `server.fetch()` does not re-enter routing, so there is no in-process way to wrap them. **No CSP
  ships at all** as a consequence — one covering only the JSON API protects nothing, and claiming a
  policy is worse than naming the gap.
- **Nothing could restart a wedged container.** §D17 wrote down that Railway calls the healthcheck
  only at deploy time and `ON_FAILURE` only reacts to the process exiting. `backend/watchdog.ts` runs
  the healthcheck's own `SELECT 1` every 30s and exits after five consecutive failures, so the restart
  policy has something to react to. A *hung* check counts as a failure rather than a wait, which is the
  whole point: a wedge does not reject, it never settles. One slow query under a `chordpro` render does
  not count — the run resets on any success.

**Dates belong to `Intl`** (`src/shared/datetime.ts`), replacing three hand-rolled English relative
formatters; `index.html` gained a `lang`; and `isChord` learned the Czech `zm`/`zv`, which had been
passing through untransposed.

**Two decisions deliberately left open, so they stay visible:**
- **Backups.** There are none, and this is the only unrecoverable failure in the app. The runbook is
  written — [`docs/backup-and-restore.md`](docs/backup-and-restore.md), with Litestream as the
  recommendation and the env-gating pattern §D21 already uses — and automating it was left to the
  owner, since it needs a bucket and credentials this repo should not hold.
- **i18n.** Not started, on purpose. It is a from-scratch job across every route and component, not a
  wiring job, and the cost only grows — so it is a decision to take deliberately rather than to drift
  into inside a hygiene batch.

---

## 6. Design system (for building the screens)

Tokens already in `src/frontend/index.css`; mirror the Claude Design exports exactly.

- **Accent (warm amber):** light `#c2711a`, dark `#e8a13a` (`--primary`). One accent only.
- **Surfaces:** light bg `#ffffff` / surface `#f5f7f9` / surface-2 `#eef1f5`; dark bg `#16181c` /
  `#1d2025` / `#23262c`. Ink/muted/border tokens per theme.
- **`--ok` `#3fae7a`** for the online/offline indicator dot.
- **Fonts:** Space Grotesk (`font-display` — titles, buttons, labels), IBM Plex Sans (`font-sans` — lyrics,
  body), IBM Plex Mono (`font-mono` — **chords**, meta, key/capo chips).
- **Light = desktop authoring; Dark = stage / Live mode.** Theme toggle is global.
- **The chord sheet is the hero** everywhere — chords (mono, accent) sit above lyrics; clean alignment,
  generous line-height. `ChordSheet` is the atomic component reused by Song View, editor preview, Live
  mode, and PDF.
- **The capo/concert toggle (`CapoToggle`) is one recognizable control** appearing identically on Song
  View, Live mode, and Preferences.

---

## 7. Task breakdown

Grouped by area, then sequenced into the PRD's phases at the end. Foundation tasks (DB, engine, roles)
unblock most screens — do them first.

### A. Data model & migrations
- [x] **A1.** Personal scope: signup hook to auto-create a personal `Organization`; mark/hide personal orgs (D1).
- [x] **A2.** Roles: configure better-auth access control with Admin/Writer/Reader; seed `owner`→Admin mapping (D6).
- [x] **A3.** Add `User.defaultChordView` (`asfingered` | `concert`) (D2).
- [x] **A4.** Song metadata: add `tempo`, `timeSignature` to `Chart`; add `Tag` + `SongTag` join (D4).
- [x] **A5.** Fork model: `Song.forkedFromId` added. Slug uniqueness deliberately stayed **global** with a collision suffix (`uniqueSongSlug`) rather than `@@unique([organizationId, slug])`, which would force scope into every song URL — see §D3.
- [x] **A6.** *(should-have)* `Suggestion` model (chartId, proposedContent, proposerId, status, timestamps).
- [x] **A7.** Seed script for the Curated library (the ~7 traditional songs shown in the Library design).

### B. Shared engine & utilities
- [x] **B1.** Port the transpose engine to `src/shared/transpose.ts` (chord shift, sharp-spelling, slash chords) (D5).
- [x] **B2.** ChordPro metadata parser: `content` → `{title,artist,key,capo,tempo,timeSig,tags,sections}` for denormalization + preview (D4).
- [x] **B3.** "Two views from one chart" helper: given `(content, capo, transposeSteps, view)` → rendered blocks for `ChordSheet`.

### C. APIs (Elysia services)
- [x] **C1.** `songsCreate` v2: accept full metadata + credits/artists (find-or-create Artist) + scope selector; derive slug per-scope.
- [x] **C2.** Implement `songsUpdate` + `songsDelete` with `requireRole` write guards (D6).
- [x] **C3.** `songsList` filters: `scope/orgId`, `q` (title/artist), `artist`, `key`, `tag` (powers Library search).
- [x] **C4.** **Fork** endpoint `POST /songs/:slug/fork` → copies Song+Chart into a writable target org, sets provenance (D3).
- [x] **C5.** Songbooks (playlists): implement list/read/create/update/delete + add/remove song + reorder (`order`).
- [x] **C6.** Preferences endpoint (or better-auth `additionalFields`) to read/update `defaultChordView`.
- [x] **C7.** *(should-have)* Suggestions: create / list / accept (apply to chart) / reject.
- [x] **C8.** Bands/members/invitations: wire better-auth org client calls (create band, invite by email/link, change role, switch active org) — mostly config + UI, little custom API.

### D. PWA / offline (D7)
- [x] **D1.** Web app manifest + PNG icons; root-scoped service worker, bundled by `serveSw()`.
- [x] **D2.** App-shell precache (shell HTML + the hashed bundle it names); every `/app/*` navigation falls back to it.
- [x] **D3.** "Download for offline" → per-setlist snapshot in localStorage; `/app/offline` shelf + "Available offline" on Home.
- [x] **D4.** Offline detection → `OfflinePill`; Live mode reads the snapshot with no network; session snapshot lets the installed app boot signed-in.
- [x] **D5.** Quota handling: a failed download is reported rather than pretended (§D27), the least recently used set is evicted and the download retried, and `offlineBytesUsed()` shows what the device is holding. No progress bar — a snapshot is one synchronous write, so there is nothing to show progress *of*.

### E. PDF export (D8)
- [x] **E1.** Print-styled route rendering a playlist in order (one song/page, page-break, capo/key header).
- [x] **E2.** Render-mode option: as-fingered / concert / both (capo'd song prints twice); reuse `ChordSheet` + transpose engine.

### F. Screens (each = TanStack route + components + the APIs above)

| # | Screen | Route(s) | Key pieces / reused components | Depends on |
|---|---|---|---|---|
| F1 | **Song View** (build first) | `/app/songs/$slug` | `ChordSheet`, `CapoToggle`, `TransposeStepper`, fork/edit/suggest actions, "forked from" provenance, "Open in Live mode" | B1–B3, C2/C4 |
| F2 | **ChordPro Editor** | `/app/songs/$slug/edit`, `/app/songs/new` | `SongEditor` (left) + `SongPreview`/`ChordSheet` (right), metadata fields, **Save-to scope selector** | B2, C1/C2 |
| F3 | **Capo behavior** | (on F1 + F4) | `CapoToggle` wired to B3; show active capo value; default from `defaultChordView` | B1/B3, C6 |
| F4 | **Live mode** (mobile/tablet-first) | `/app/live/$playlistId` | Big chord sheet, auto-scroll w/ speed, prev/next + swipe, transpose + capo toggle, `OfflinePill` | B3, C5, D-* |
| F5 | **Library / Browse** | `/app` or `/app/library` | Scope switcher (Curated · bands · Personal), search + filters, results list w/ Open/Fork | C3/C4 |
| F6 | **Playlist / Setlist** | `/app/setlists`, `/app/setlists/$id` | Ordered drag-reorder list, add-song search, **Download offline** + **Export PDF**, clone | C5, D-*, E-* |
| F7 | **Band Management** | `/app/bands`, `/app/join/$code` | Member list + `RoleBadge`, invite links + QR + outstanding-invite list (§D13), band switcher | A2, C8 |
| F8 | **Preferences** | `/app/preferences` | `CapoToggle` as default-view setting + worked example, theme toggle, account + memberships | A3, C6 |
| F9 | **Home / Dashboard** | `/app` (or `/app/home`) | "Up next" gig + setlist, jump-back-in, recent songs, your bands; Live-mode CTA | C3/C5, C8 |
| F10 | **Auth** | `/app/login`, `/app/register` | better-auth email/password; style to design (Login.dc.html) | — |
| F11 | **App shell / nav** | `_protected/layout` | Top bar (BandBro logo, section, theme toggle, account avatar → Preferences §D22) + mobile sheet nav (§D16), active-org context, route guards | A1/A2 |

### G. Cross-cutting
- [x] **G1.** Active-organization (scope) context provider in the frontend, synced to `session.activeOrganizationId`.
- [x] **G2.** Role-aware UI from the *real* per-band role (`bandMemberships.ts` → `lib/roles.ts`), not an assumed one — see §D27. Readers get "Suggest", and the suggestion now actually reaches a reviewer.
- [x] **G3.** Placeholder routes and the `addNumbers` demo are gone; every route in §F is a built screen.
- [x] **G4.** `src/shared/transpose.test.ts`, plus sixteen other pure-logic suites under `src/shared`. The two files guarding every write — `services/scope.ts` and `permissions.ts` — remain the thinnest-covered part of the app.

### Phasing (PRD §13)
- **Phase 1 — Songbook:** A1–A5, A7, B*, C1–C4, C6, F1–F3, F5, F7, F8, F10, F11, G1–G2.
- **Phase 2 — Organize & perform:** C5, D*, E*, F4, F6, F9.
- **Phase 3 — Collaborate:** A6, C7 (suggestions); per-member notes.
- **Phase 4 — Broaden:** public scope, community library, rights/licensing (out of v1).

---

## 8. Open product questions (PRD §12) blocking specific tasks

1. **Role set** Admin/Writer/Reader confirmed? → D6 / A2.
2. **Capo authoring convention** = played shapes + `{capo}` (recommended canonical). → B-/D4.
3. **Instrument preference granularity** simple capo/no-capo (assumed) vs full instrument list. → A3.
4. **PDF layout** header content + default render mode + whose view. → E*.
5. **Offline scope** per-playlist (assumed) vs "all band songs"; read-only (assumed). → D*.
6. **Delete policy** any Writer vs Admin-only. → D6 / C2.

Resolve these as you reach the dependent tasks; defaults above are the recommended answers.
