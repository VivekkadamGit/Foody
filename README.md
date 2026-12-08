<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="public/brand/chakh-logo.svg">
    <img src="public/brand/chakh-logo-charcoal.svg" alt="Chakh" width="320">
  </picture>
</p>

<p align="center"><b>The honest food guide.</b> Real dishes, tasted and scored by local testers.</p>

<p align="center"><a href="https://chakh.in">chakh.in</a></p>

---

Chakh (चख, "taste it") is a food guide for Indian cities. Testers visit restaurants, taste
dishes and score them, and the site helps people find the best thing to eat: by city,
craving or occasion, in any wording ("top class food", "kuch meetha khana hai").

Surat, Vadodara and Ahmedabad are live; more cities can be added as "Coming soon".

## Features

**For visitors**
- **City guides:** restaurants and their dishes, ranked by score, with Must-try picks.
- **Search:** finds dishes by name, category, diet, taste or meal, with typo-tolerant matching. Broad searches show "City's Best", the top dish in each category.
- **AI search:** understands requests in any wording, Hinglish included. It only returns dishes that exist, and when nothing fits it says "We haven't tasted X in City yet" and suggests the closest dishes or other cities.
- **AI Suggest** (`/suggest`): one best-match dish for a request. Every fact shown comes from the database, and unscored dishes are labelled "Not rated yet".
- **On our list:** viral places the team plans to visit, shown apart from rated dishes.

**For the team** (`/admin`)
- **Dashboard:** what needs attention.
- **Dishes:** scores and search tags, edited in a side panel.
- **Restaurants, cities and the "On our list" queue.**
- **Team:** invite testers by email and change their roles.
- **Sign-in:** email and password, with password reset.
- **Directus CMS** (`/cms`): a second editing interface on the same database.

## Tech stack

| Area | Stack |
|---|---|
| App | Next.js 14 (App Router, Server Actions), React 18, TypeScript, Tailwind CSS |
| Data | Supabase: Postgres, Auth, Storage for dish photos |
| AI | Google Gemini (`lib/ai/gemini.ts`) |
| CMS | Directus 11 (`cms/`) |
| Tests | Vitest |
| Hosting | AWS: CloudFront, S3, a Lightsail container, Route 53 and ACM, all managed with Terraform |
| CI/CD | GitHub Actions |

## Getting started

Requirements: Node.js 20, and a Supabase project with the migrations applied.

```bash
npm install
cp .env.local.example .env.local   # then fill in the values below
npm run dev                        # http://localhost:3000
```

| Variable | What it's for |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase public (anon) key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only key for routes that need elevated access |
| `GEMINI_API_KEY` | AI search and AI Suggest |
| `AI_SEARCH` | Optional: `off` makes `/search` keyword-only |
| `NEXT_PUBLIC_ENABLE_AI_SUGGEST` | Optional: `true` shows AI Suggest in the navigation |
| `DATABASE_URL` | Supabase session pooler connection string, for running migrations |

## Commands

```bash
npm run dev      # development server
npm run build    # production build
npm test         # unit tests
npm run lint     # ESLint
```

Directus CMS, from `cms/` (reads `cms/.env`):

```bash
npm run bootstrap   # first time only
npm start           # http://localhost:8055
```

Database migrations are numbered SQL files in `supabase/migrations/`. Apply them in order:

```bash
psql "$DATABASE_URL" -f supabase/migrations/<file>.sql
```

## Project structure

```
app/
  (public)/        visitor pages: city guides, search, suggest, what's new
  admin/           team admin panel (protected by middleware.ts)
  actions/         Server Actions for admin changes
  api/             search, suggest and health-check routes
components/        UI, by area (home, search, admin, …)
lib/
  search/          keyword search, plus AI search in search/ai/
  suggest/         AI Suggest
  ai/              Gemini client
  supabase/        server and browser Supabase clients
  taxonomy.ts      the tag vocabulary: categories, diets, tastes, meals
supabase/migrations/   database schema
cms/               Directus
terraform/         AWS infrastructure
docs/              design specs and deployment guide
public/brand/      Chakh logos
```

## Deployment

The site runs on AWS, in an environment Terraform creates and removes on demand:

```
chakh.in → CloudFront ─┬─ /_next/static/*, /brand/*  → S3 (cached at edges in India)
                        └─ everything else           → Next.js on Lightsail (Sydney)
                                                         ├─ Supabase
                                                         └─ Gemini
```

```bash
terraform/up.sh     # create everything and deploy master
terraform/down.sh   # remove everything
```

Every push to `master` deploys automatically through `.github/workflows/deploy-aws.yml`. It runs the tests, builds the Docker image, uploads the static files to S3 and deploys the new container. The site stays up during the switchover. While the environment is down, the deploy is skipped.

The current setup is meant for development and costs about $8 a month. Before production, see "When to move off it" in the deployment guide.

More detail:
- [docs/deploy/aws.md](docs/deploy/aws.md): how it works, costs and region choice.
- [terraform/README.md](terraform/README.md): what Terraform creates and how to run it.

## More documentation

- [CLAUDE.md](CLAUDE.md): architecture and conventions in depth.
- [docs/superpowers/specs/](docs/superpowers/specs/): design documents, including search and AI search.
