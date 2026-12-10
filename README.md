# The Sustainomics

The Sustainomics is a news and magazine site about sustainable markets, finance, economics, industries, tech and ESG. Readers get news articles, opinion pieces, magazine issues, podcasts and videos. Editors manage all content in the [EmDash](https://github.com/emdash-cms/emdash) CMS admin. The site is built with Astro and runs as a Node.js server with SQLite and local file storage.

## Features

- **News sections.** Markets, Finance, Economics, Industries, Tech and ESG, each with its own sub-topics. There are also category and tag archives.
- **Content types.** Posts, magazine issues, magazine articles, static pages, podcasts, videos and advertisements. Each is a CMS collection defined in `seed/seed.json`. Opinion pieces are posts in the `opinion` category.
- **Magazine issues.** Each issue has a cover and a PDF that readers can open in an in-page reader or a flipbook. PDFs are streamed inline with byte-range support (`/issue-pdf/[file]`), so large issues load progressively.
- **Video and podcasts.** Video pages with YouTube embeds and podcast pages with an audio player. A small EmDash plugin (`src/plugins/embeds`) adds a YouTube block to the editor.
- **Advertisements.** Ads are managed in the CMS and shown in set placements: sidebar, leaderboard, mid-page, homepage and article.
- **Search and RSS.** Full-text search over posts (`/search`) and an RSS feed (`/rss.xml`).
- **Newsletter page.** Describes the newsletters on offer. The sign-up forms aren't connected to a mailing service yet.
- **Info pages.** About, accessibility, advertise, careers, privacy policy, submit a tip and terms of service.
- **Editor tools.** The EmDash admin is at `/_emdash/admin`, and `/sign-in` redirects there. `/admin-tools/link-articles` is a checklist for assigning magazine articles to an issue, and needs an EmDash login. The audit log plugin records changes made in the admin.
- **Light, dark and system themes.**

## Tech stack

- [Astro 6](https://astro.build/) in server output mode with the `@astrojs/node` standalone adapter
- [EmDash](https://github.com/emdash-cms/emdash) CMS, with the audit log plugin
- SQLite (`better-sqlite3`) for content and local disk for uploads
- React 19 (Astro integration)
- pnpm 11, Node.js 22
- Docker (multi-stage build)

## Project structure

```
src/
  pages/                 Routes: home, sections, articles, magazine, podcast, video, search, RSS
  components/            Feeds, ad blocks, PDF reader, flipbook, podcast player, video widgets
  layouts/               Base and info-page layouts
  config/site-nav.ts     Section and sub-topic navigation
  plugins/embeds/        EmDash plugin that adds the YouTube embed block
  utils/                 Caching, reading time, site identity, YouTube helpers
seed/seed.json           CMS schema (collections, fields, taxonomies, menus) and starter content
scripts/                 Schema sync, media registration and magazine setup run at container start
uploads/                 Bundled media (magazine PDFs, covers, audio)
docs/                    Editor guide for the EmDash dashboard
Dockerfile               Production image
docker-entrypoint.sh     First-boot seeding and schema sync
docker-compose.yml       Run the production image locally
```

## Getting started

### Prerequisites

- Node.js 22
- pnpm 11

### Install and run

```bash
pnpm install
npx emdash dev
```

`npx emdash dev` runs migrations, applies the seed and generates collection types, then starts the Astro dev server. `pnpm dev` starts the Astro dev server on its own. The site runs at http://localhost:4321, and the CMS admin is at http://localhost:4321/_emdash/admin.

### Other scripts

| Command | What it does |
| --- | --- |
| `pnpm build` | Production build into `dist/` |
| `pnpm start` | Runs the built server (`dist/server/entry.mjs`) |
| `pnpm preview` | Astro preview of the build |
| `pnpm typecheck` | `astro check` |

### Run with Docker Compose

```bash
cp .env.example .env    # then set EMDASH_ENCRYPTION_KEY
ALLOW_FRESH_DATABASE=1 docker compose up --build   # first start only, seeds an empty volume
docker compose up -d                               # later starts
```

## Environment variables

`.env.example` lists the variables Docker Compose needs. Don't commit real values.

| Name | Purpose |
| --- | --- |
| `EMDASH_ENCRYPTION_KEY` | Encrypts CMS secrets at rest. Generate it once and keep it the same, because changing it makes existing encrypted data unreadable. |
| `EMDASH_SITE_URL` | Public URL of the site, with no trailing slash. |
| `ORIGIN` | Public URL used as Astro's `site` at build time, for RSS, canonical and OG URLs. Keep it the same as `EMDASH_SITE_URL`. |
| `DATABASE_URL` | SQLite database, for example `file:./data.db`. |
| `UPLOADS_DIR` | Directory for uploaded media. Defaults to `./uploads`. |
| `HOST` / `PORT` | Address and port the Node server listens on. |
| `NODE_ENV` | Set to `production` in the container. |
| `ALLOW_FRESH_DATABASE` | Leave at `0`. Set to `1` only for the first start on an empty data volume, so the entrypoint can create the database from the seed. |

## Deployment

- **Platform:** Railway, built from the `Dockerfile` (see `railway.toml`).
- **Branch:** every push to `main` deploys through GitHub Actions (`.github/workflows/deploy.yml`), and the workflow then smoke-tests the homepage.
- **Data:** SQLite and uploads live on a persistent volume mounted at `/data`. Only one replica can mount the volume.
- **First boot:** the container entrypoint refuses to create a missing production database unless `ALLOW_FRESH_DATABASE=1`. After the first successful start, set it back to `0` and create the admin account at `/_emdash/admin/setup`.

See `DEPLOYMENT.md` for the full steps.

## Contributing

See the [contributing guide](https://github.com/sudo-yogi/.github/blob/main/CONTRIBUTING.md).
