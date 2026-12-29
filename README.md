# GRUDGES — Voxel-Era Survival MMO (lead title)

**Product era: `voxel` only.** Grudges is the **main / lead game** for the voxel era (not a separate “nexus era” product — that brand is deferred). See `docs/PRODUCT_ERA_VOXEL.md`.

A sci-fi survival RPG set a century after The Way sealed the orbital elevators. Five factions claw for the surface. Build, fight, trade, climb, swim, and survive a 6.4 km² procedural world.

> *They called it Earth. We call it ours now. The difference is that we stayed.*

## Live

**Canonical host: [grudges.grudge-studio.com](https://grudges.grudge-studio.com)** (Vercel project `survival`).  
`survival.grudge-studio.com` **301-redirects** to the same path on `grudges.grudge-studio.com` (do not treat survival as a second product).

| URL | Role |
|---|---|
| [grudges.grudge-studio.com](https://grudges.grudge-studio.com) | **Canonical** — Lore Weaver, marketing, game launcher |
| [survival.grudge-studio.com](https://survival.grudge-studio.com) | Legacy alias → **301** → grudges |
| [grudges.grudge-studio.com/arpg-game/](https://grudges.grudge-studio.com/arpg-game/) | Playable game client |
| [spawn.co/@survival/grudges](https://www.spawn.co/@survival/grudges) | Grudges on Spawn: a parallel multiplayer world, linked from the home page (**Play on Spawn**). Not a second save: see [`docs/SPAWN_CONNECTION.md`](docs/SPAWN_CONNECTION.md) |
| [grudges.grudge-studio.com/lore.html](https://grudges.grudge-studio.com/lore.html) | Lore SSOT — five factions, surface atlas, tools hub (`artifacts/website/lore.html`, **not** arpg-game) |
| [grudges.grudge-studio.com/stats-guide.html](https://grudges.grudge-studio.com/stats-guide.html) | 8 Nexus attributes, 37 derived stats, perk tiers |
| [grudges.grudge-studio.com/main-panel](https://grudges.grudge-studio.com/main-panel) | Main Panel preview — stats allocate + voxel-era equipment (mirrors in-game C hub) |
| [grudges.grudge-studio.com/perks](https://grudges.grudge-studio.com/perks) | Milestone perks & upgrades (BIO…GRA) |
| [grudges.grudge-studio.com/crafting](https://grudges.grudge-studio.com/crafting) | Stations, recipes, tiers, enhancements |
| [grudges.grudge-studio.com/professions](https://grudges.grudge-studio.com/professions) | 7 professions, buildables, camp tiers, AI deploy notes |
| [grudges.grudge-studio.com/data/grudges-systems.json](https://grudges.grudge-studio.com/data/grudges-systems.json) | Static systems catalog (icons, perks, professions, crafting) |
| [grudges.grudge-studio.com/info.html](https://grudges.grudge-studio.com/info.html) | Combat, building, professions overview |
| [grudges.grudge-studio.com/admin/](https://grudges.grudge-studio.com/admin/) | Admin panel (prefabs, spawn rules, assets) |
| [grudges.grudge-studio.com/asset-studio/](https://grudges.grudge-studio.com/asset-studio/) | Asset browser & pipeline |
| `survival-api-production.up.railway.app/api` | API server (Railway — survival project) |
| `/api/systems*` (via grudges or Railway) | Systems catalog API — perks, professions, crafting, icons, explanations |
| `wss://survival-api-production.up.railway.app/api/realtime` | Co-op WebSocket (Railway, direct) |
| `assets.grudge-studio.com` | Asset CDN (Cloudflare R2) |

## The Game

**Grudges** is an open-world survival-RTS-MMO featuring:

- **Open World** — 6,400 m × 6,400 m procedural terrain with 9 biomes (DeepOcean, Ocean, ShallowSea, Beach, Grassland, Forest, Highland, Mountain, SnowPeak), 8 towns, 4 camps, 4 caves, 4 outposts. Custom biome shader (snow SSS, volumetric grass blades, forest scatter, desert warmth, IQ fog).
- **Five Factions** — Keepers of the Old Faith, Tech-Scavengers, Hollow Lords, The Network, The Forgotten. Each has territory, vendors, contracts, and standing enemies.
- **Township Building** — Modular building system (foundations, walls, doors, windows, stairs, roofs). Settlement tiers: Camp → Tribe → Village → Town → Stronghold.
- **7 Professions, 35 Branches** — Gathering, Hunting, Crafting, Township, Survival, Chemistry, Combat. 147 learnable skills.
- **8 Attributes (Nexus stat system)** — BIO…GRA names stay; product era is **voxel**. 37 derived stats, diminishing returns, 6 milestone perks per attribute.
- **Swimming & Climbing** — Stat-tied traversal. BIO increases oxygen capacity (+2s/level). ENT improves oxygen regen. KIN boosts swim/climb speed. GRA ≥ 3 unlocks wall-run burst. Stamina-gated climbing with forward raycast wall detection.
- **55+ Creatures** — humanoids, animals, mechs, surface threats (GLB packs), farm stock, aquatic. Biome-weighted spawn tables across 5 lore biomes (permafrost, glasslands, derelict-sprawl, anomaly-field, cinder-wastes).
- **Diablo-Style Loot** — 73 affixes across 8 tiers (Scrap → Legendary). Slot-aware rolling.
- **Modular Gear** — Visual equipment overlay system with per-drop colour tinting.
- **Action Combat** — Weapon-stance locomotion, animation-synced hit windows, 3-step combo chains, projectile system, dynamic crosshair.
- **21 Weapon Types** — Swords, axes, daggers, maces, bows, staves, guns, shields, spears, crossbows, scythes, wands, and more.
- **Co-op Multiplayer** — Room-based co-op via WebSocket (msgpack binary protocol, 20 Hz state broadcast, token-bucket rate limiting). Host/join with 6-character room codes.
- **15 NPC Roles** — Goal-stack AI with YUKA steering. Sentiment-driven faction reactions.
- **14 Deployable Entities** — Turrets, drones, mechs, beacons tied to CHR/ENT/GRA stat milestones.
- **Highland Rock Scatter** — Procedural boulder props (jittered dodecahedron) instanced per chunk in Highland/Mountain biomes.
- **Weather System** — Rain, fog, gloom cycling. Procedural sky with sun-direction fog warmth.

## Architecture

Monorepo (`pnpm workspace`) with 7 packages:

| Package | Purpose |
|---|---|
| `artifacts/website` | Marketing site (Vite + React + Tailwind + Framer Motion) |
| `artifacts/arpg-game` | Game client (Three.js + Rapier physics + React) |
| `artifacts/api-server` | API server (Express + Drizzle + PostgreSQL + WebSocket) |
| `artifacts/admin` | Admin panel (React + Vite) |
| `artifacts/asset-studio` | Asset browser & pipeline (React + Three.js) |
| `lib/game-systems` | Shared game logic (attributes, loot, combat, perks, deployables) |
| `lib/db` | Database schema (Drizzle ORM + PostgreSQL) |

## Stack

- **Frontend**: Vercel (`survival` project, auto-deploy from `main`)
- **Backend**: Railway (`zealous-love` project, Docker via `Dockerfile`)
- **Database**: PostgreSQL 17 on Railway (Drizzle ORM, 4 tables: accounts, characters, prefabs, spawn_rules)
- **Realtime**: WebSocket on Railway (`/api/realtime`, msgpack, origin-validated)
- **Assets**: Cloudflare R2 CDN (`assets.grudge-studio.com`)
- **Auth**: Puter.js (browser) → Grudge ID → account upsert (server)
- **DNS/CDN**: Cloudflare (grudge-studio.com) — wildcard CORS via regex matching
- **Tests**: Vitest

## API Routes

All routes live under `/api` on the Railway backend:

| Route | Method | Purpose |
|---|---|---|
| `/api/healthz` | GET | Health check |
| `/api/accounts/upsert` | POST | Get-or-create account by Grudge ID |
| `/api/accounts/:grudgeId` | GET | Read account |
| `/api/characters` | CRUD | Character management |
| `/api/savegame/:sessionId` | GET/POST/DELETE | Cloud save (R2-backed) |
| `/api/prefabs` | CRUD | Prefab registry (admin) |
| `/api/spawn-rules` | CRUD | Biome spawn rules (admin) |
| `/api/admin/*` | Various | Admin operations (requires ADMIN_TOKEN) |
| `/api/stats/*` | GET | Stat catalog |
| `/api/systems` | GET | Full Grudges systems catalog (perks, professions, crafting, icons, topology) |
| `/api/systems/overview` | GET | Product + canonical host + endpoint map + explanations |
| `/api/systems/perks` | GET | Milestone perks + icon paths |
| `/api/systems/professions` | GET | 7 professions + branches |
| `/api/systems/crafting` | GET | Stations, recipes, tiers |
| `/api/systems/icons` | GET | Icon pack conventions |
| `/api/assets/*` | GET | Asset catalog (R2 bridge) |
| `/api/realtime` | WebSocket | Co-op multiplayer (msgpack binary) |

## Quick Start

```bash
pnpm install

# Website
pnpm dev:website      # http://localhost:5170

# Game client
pnpm dev:game         # http://localhost:5171/arpg-game/

# API server (requires DATABASE_URL)
cp .env.example .env  # fill in values
pnpm dev:api          # http://localhost:5000

# Admin panel
pnpm dev:admin        # http://localhost:5172/admin/

# Run tests
pnpm test

# Typecheck all packages
pnpm run typecheck
```

## Production Deployment

### DNS (Cloudflare)

`grudge-studio.com` is managed in Cloudflare. All records have **proxy enabled** (orange cloud) unless noted.

| Record | Type | Target | Notes |
|---|---|---|---|
| `grudges` | CNAME | `cname.vercel-dns.com` | Primary game domain → Vercel |
| `survival` | CNAME | `cname.vercel-dns.com` | Alias → same Vercel project |
| `assets` | CNAME | `<r2-bucket>.r2.cloudflarestorage.com` | R2 public CDN (proxy ON) |
| `id` | CNAME | (Cloudflare Worker or Vercel) | Grudge ID auth worker |

Add both `grudges.grudge-studio.com` and `survival.grudge-studio.com` as custom domains inside the Vercel project dashboard → **Settings → Domains**.

### Frontend (Vercel)

**Project**: `survival` · **Repo**: `MolochDaGod/survival` (auto-deploy from `main`)

Build config (`vercel.json`):

- Build command: `pnpm run build`
- Output directory: `artifacts/website/dist/public`
- Sub-apps merged by `scripts/merge-outputs.mjs` after build: `arpg-game → /arpg-game/`, `admin → /admin/`, `asset-studio → /asset-studio/`

Vercel env vars (set in dashboard → Settings → Environment Variables):

| Variable | Value |
|---|---|
| `VITE_WS_URL` | `wss://survival-api-production.up.railway.app` |
| `VITE_GRUDGE_API_BASE` | `https://survival-api-production.up.railway.app` |
| `VITE_ASSET_CDN_URL` | `https://assets.grudge-studio.com/grudge-nexus` |

Deploy manually:

```bash
# Preview
pnpm deploy:preview

# Production (prebuilt — skips Vercel build minutes)
pnpm deploy:prod
```

Verify after deploy:

```bash
curl https://grudges.grudge-studio.com/arpg-game/ -I   # 200 OK
curl https://grudges.grudge-studio.com/api/healthz      # {"status":"ok"}
```

### Backend (Railway)

**Project**: `zealous-love` · **Service**: `api-server` · **Deployed via**: `Dockerfile`

Only `@workspace/api-server` + the linked Postgres addon live here. No other services.

```bash
railway login && railway link   # select zealous-love → api-server
railway up                      # deploys current HEAD via Dockerfile
```

Health check:

```bash
curl https://survival-api-production.up.railway.app/api/healthz
# → {"status":"ok"}
```

WebSocket test (browser console):

```js
new WebSocket('wss://survival-api-production.up.railway.app/api/realtime')
// fires onopen, then receives {type:"welcome"} JSON frame
```

See [`railway-env.md`](railway-env.md) for the complete env var reference.

### Database Schema

```bash
# Push Drizzle schema to production DB (use public proxy URL)
$env:DATABASE_URL="postgresql://postgres:xxx@zephyr.proxy.rlwy.net:41964/railway"
pnpm db:push
```

### Asset CDN (Cloudflare R2)

```bash
node scripts/sync-assets-to-r2.mjs --dry-run   # preview
node scripts/sync-assets-to-r2.mjs              # full sync to grudge-assets bucket
```

## Environment Variables

See [`.env.example`](.env.example) for the full list and [`railway-env.md`](railway-env.md) for production values.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `CORS_ORIGINS` | Wildcard-capable origin allowlist (e.g. `https://*.vercel.app`) |
| `ADMIN_TOKEN` | Admin route auth (hex, 48+ chars) |
| `CF_ACCOUNT_ID` | Cloudflare account (R2 S3 endpoint) |
| `OBJECT_STORAGE_KEY/SECRET` | R2 access credentials |
| `R2_BUCKET_ASSETS` | R2 bucket name (default: `grudge-assets`) |
| `VITE_WS_URL` | WebSocket URL for co-op (Vercel env, points to Railway) |
| `VITE_ASSET_CDN_URL` | CDN URL for game assets (Vercel env) |

## Credits

Created by **Racalvin The Pirate King** · [Grudge Studio](https://grudge-studio.com)
