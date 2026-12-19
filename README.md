# BandBro

A shared songbook for bands and players: find songs with lyrics + chords (ChordPro), fork them into a
band or personal library, transpose them, render the right chords **per player** (capo vs concert),
organize them into setlists, and perform them on stage — online or fully offline.

**Built with** Bun · Elysia · better-auth · Prisma (SQLite) · React 19 · TanStack Router/Query ·
chordsheetjs · Tailwind v4 / shadcn.

## Getting started

```bash
bun install
cp .env.example .env        # set DATABASE_URL, BETTER_AUTH_SECRET, BETTER_AUTH_URL
bun run db:migrate          # apply migrations
bun run dev                 # http://localhost:3000  (landing /, app /app, api /api)
```

## Deployment (stopped since 2026-12-19)

Production runs on Railway: project `bandbro`, environment `production`, one service `bandbro`
built from this repository's `Dockerfile` (`railway.json`), served at https://bandbro.app. The
SQLite database lives on the volume mounted at `/data`.

Nobody was using it, so the deployment was removed (`railway down`) and auto-deploy on push was
turned off. The service, its variables, the `bandbro.app` domain and the volume (and with it the
database) are all still there; only the volume storage is billed. Pushing to `main` deploys
nothing until auto-deploy is back on.

To bring it back:

1. In the Railway dashboard, open the `bandbro` service and click **Deploy**. `railway redeploy`
   doesn't work here because there is no deployment left to redeploy. Startup runs the migrations.
2. Turn auto-deploy back on in the service's settings, or with:

   ```bash
   railway api 'mutation($i: ServiceInstanceAutoDeployUpdateInput!) {
     serviceInstanceAutoDeployUpdate(input: $i) { enabled }
   }' --variables '{"i": {"enabled": true,
     "projectId": "0c8b102b-b3a0-4ae1-93f7-844efac231da",
     "environmentId": "2a41398c-6073-41f9-b58f-bbedc9a2b473",
     "serviceId": "fdb811f8-a428-434f-a117-fe08e0924f61"}}'
   ```

## Docs

- **[CLAUDE.md](CLAUDE.md)** — architecture, current state, decisions, and the full task breakdown. Start here.
- **[docs/BandBro-PRD.md](docs/BandBro-PRD.md)** — product requirements.
- **[docs/BandBro-Design-Briefs.md](docs/BandBro-Design-Briefs.md)** — per-screen design briefs.

See `package.json` for the full `db:*` / `auth:generate` script set.
