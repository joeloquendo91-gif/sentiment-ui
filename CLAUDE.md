# CLAUDE.md — Sentiment UI

This file provides guidance for AI assistants working on the **Pulse** sentiment analysis platform.

---

## Project Overview

**Pulse** is a Next.js sentiment analysis and competitive intelligence platform for healthcare organizations (hospitals, dental practices, etc.). It combines web scraping, Claude AI analysis, and Supabase storage to deliver:

- Sentiment tracking across Yelp, Google, Reddit, Healthgrades, and more
- CSV upload for batch analysis and location-level deep dives
- Competitor intelligence with side-by-side sentiment comparison
- AI-generated strategic insights with platform-specific recommendations
- Interactive dashboards with thematic analysis and patient voice quotes

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 16.1.6 (App Router) |
| UI Library | React 19 |
| Styling | Tailwind v4 (PostCSS) + inline styles |
| Database | Supabase (PostgreSQL) |
| AI | Anthropic Claude API (`claude-sonnet-4-20250514`) |
| Charts | Recharts 3 |
| Scraping | Firecrawl (primary), Apify (fallback), Reddit native API |

---

## Repository Structure

```
sentiment-ui/
├── app/                          # Next.js App Router
│   ├── api/                      # Server-side API routes
│   │   ├── analyses/route.js     # GET all analyses
│   │   ├── analyze/route.js      # POST single URL, PUT batch URLs
│   │   ├── analyze-text/route.js # POST text/CSV analysis
│   │   ├── clients/route.js      # GET/POST clients
│   │   ├── competitors/route.js  # (stub — extend as needed)
│   │   └── insights/route.js     # GET/POST AI strategic insights
│   ├── clients/
│   │   ├── page.js               # Client list + create form
│   │   └── [id]/page.js          # Client detail: competitors, scraping, history
│   ├── dashboard/
│   │   └── page.js               # Main analytics dashboard
│   ├── upload/
│   │   └── page.js               # CSV upload + deep-dive analysis
│   ├── page.js                   # Homepage with mock analysis demo
│   ├── layout.js                 # Root layout, fonts
│   └── globals.css               # Tailwind import + CSS variables
├── lib/
│   └── supabase.js               # Supabase client (singleton)
├── public/                       # Static SVG assets
├── jsconfig.json                 # Path alias: @/ → ./
├── next.config.mjs               # Server action body limit (2 MB)
├── postcss.config.mjs            # Tailwind PostCSS plugin
└── eslint.config.mjs             # ESLint v9 flat config
```

---

## Development Workflow

### Local Development

```bash
npm install       # Install dependencies
npm run dev       # Start dev server (hot reload)
npm run build     # Production build
npm run start     # Start production server
npm run lint      # Run ESLint
```

### Required Environment Variables

These must be set in `.env.local` (never commit this file):

```
NEXT_PUBLIC_SUPABASE_URL=      # Supabase project URL
NEXT_PUBLIC_SUPABASE_ANON_KEY= # Supabase anon/public key
ANTHROPIC_API_KEY=             # Anthropic Claude API key
FIRECRAWL_API_KEY=             # Firecrawl scraping API key
APIFY_API_KEY=                 # (Optional) Apify fallback scraper
```

### No Testing Framework

There are currently no tests. When adding tests, use Jest + React Testing Library and add a `test` script to `package.json`.

---

## Routing

All routing is file-based via Next.js App Router.

| Route | File | Notes |
|-------|------|-------|
| `/` | `app/page.js` | Homepage demo |
| `/dashboard` | `app/dashboard/page.js` | Client analytics; reads `?client_id=X` |
| `/clients` | `app/clients/page.js` | Client CRUD |
| `/clients/[id]` | `app/clients/[id]/page.js` | Dynamic segment via `use(params)` |
| `/upload` | `app/upload/page.js` | CSV upload workflow |

Navigation uses plain `<a href="...">` tags (full page transitions — no client-side router Link component).

---

## API Routes

All routes live under `app/api/` and use Next.js Route Handlers.

### `POST /api/analyze`
Scrape a URL and analyze its sentiment via Claude.
```json
// Request
{ "url": "https://...", "project_name": "...", "client_id": "...", "competitor_id": "..." }
// Response
{ "success": true, ...analysisFields }
```

### `PUT /api/analyze`
Batch analyze multiple URLs (2-second delay between requests for rate limiting).
```json
{ "urls": ["https://..."], "project_name": "...", "client_id": "..." }
```

### `POST /api/analyze-text`
Analyze text directly (e.g., CSV rows, deep dives).
```json
{ "text": "...", "label": "...", "source": "csv_upload", "client_id": "...", "reviewCount": 150 }
```

### `GET /api/clients` / `POST /api/clients`
Fetch all clients or create a new one.

### `GET /api/analyses`
Fetch stored analyses (optionally filtered by `?client_id=X` or `?competitor_id=Y`).

### `GET /api/insights?client_id=X` / `POST /api/insights`
Fetch or generate AI strategic insights for a client.

---

## Database Schema (Supabase)

### `clients`
| Column | Type | Notes |
|--------|------|-------|
| id | uuid | Primary key |
| name | text | Client/organization name |
| location | text | Geographic location |
| industry | text | e.g., "dental", "hospital" |
| notes | text | Free-form notes |
| created_at | timestamp | Auto-set |

### `competitors`
| Column | Type | Notes |
|--------|------|-------|
| id | uuid | Primary key |
| client_id | uuid | FK → clients.id |
| name | text | Competitor name |
| location | text | |
| notes | text | |
| created_at | timestamp | |

### `analyses`
| Column | Type | Notes |
|--------|------|-------|
| id | uuid | Primary key |
| url | text | Scraped URL |
| source_type | text | "yelp", "google", "reddit", etc. |
| overall_sentiment | text | "positive", "negative", "mixed", "neutral" |
| sentiment_score | number | 0–100 |
| confidence | number | 0–1 |
| themes | JSON | Array of theme strings |
| sentiment_per_theme | JSON | `{ theme: sentiment }` |
| pain_points | JSON | Array of strings |
| praise_points | JSON | Array of strings |
| competitor_mentions | JSON | Array of strings |
| feature_requests | JSON | Array of strings |
| key_quote | text | Representative quote |
| summary | text | Analysis summary |
| raw_text | text | Scraped content |
| review_count | number | Reviews parsed |
| client_id | uuid | FK → clients.id |
| competitor_id | uuid | FK → competitors.id |
| project_name | text | Label for grouping |
| created_at | timestamp | |

### `insights`
| Column | Type | Notes |
|--------|------|-------|
| id | uuid | Primary key |
| client_id | uuid | FK → clients.id |
| executive_summary | text | AI-generated summary |
| recommendations | JSON | Array of recommendation objects |
| patient_prompts | JSON | Array of prompt strings |
| generated_at | timestamp | |

---

## Code Conventions

### Naming
- **camelCase** for variables, functions, filenames
- **PascalCase** for React components
- **SCREAMING_SNAKE_CASE** for top-level constants (e.g., `MOCK_RESULT`, `SENTIMENT_COLOR`)

### Styling System

All styling is done with **inline `style={{}}` objects**. Tailwind utility classes are **not** used inside components (only `globals.css` imports Tailwind).

Each page defines a shared color constant at the top:

```js
const C = {
  bg: "#fafaf9",            // Page background
  bgCard: "#ffffff",        // Card surface
  bgMuted: "#f4f4f2",       // Secondary surface
  border: "#e8e8e5",        // Default border
  borderStrong: "#d0d0cb",  // Emphasized border
  blue: "#2563eb",          // Primary action / link
  textPrimary: "#111110",   // Body text
  textSecondary: "#6b6b63", // Subdued text
  textDim: "#a8a89e",       // Placeholder / disabled
};
```

Sentiment colors used consistently:

```js
const sentimentColor = {
  positive: "#16a34a",  // Green
  negative: "#dc2626",  // Red
  mixed:    "#d97706",  // Amber
  neutral:  "#6b7280",  // Gray
};
```

### Component Architecture

- **All pages are self-contained.** Helper components are defined in the same file, not in a shared `components/` directory.
- Helper UI elements are defined as local functions (e.g., `function Card()`, `function SentimentBadge()`).
- **No prop drilling, no Context API, no global state.** Each page manages its own state with `useState` and `useEffect`.
- Pages are `'use client'` by default; API routes are server-only.

### Utility Patterns

Safe JSON parsing (used throughout):
```js
function safeJSON(str) {
  try { return JSON.parse(str); }
  catch { return []; }
}
```

Sorting frequency maps:
```js
Object.entries(freqMap).sort((a, b) => b[1] - a[1])
```

Parallel async requests:
```js
await Promise.all(items.map(item => fetch(...)))
```

Rate-limited batch processing (2s delay):
```js
await new Promise(r => setTimeout(r, 2000));
```

### API Route Patterns

- `POST` for single mutations, `PUT` for batch operations
- Standard response shapes:
  ```js
  // Success
  return NextResponse.json({ success: true, ...data });
  // Error
  return NextResponse.json({ error: "message" }, { status: 500 });
  ```
- All routes use `try/catch` with logged errors and appropriate HTTP status codes.

### Path Aliases

Use `@/` to reference files from the project root:
```js
import { supabase } from '@/lib/supabase';
```

---

## AI Integration (Claude)

The app uses `@anthropic-ai/sdk` with model `claude-sonnet-4-20250514`.

### Sentiment Analysis Prompt Pattern
- Send scraped/uploaded text to Claude
- Ask for structured JSON output with: `overall_sentiment`, `sentiment_score`, `themes`, `pain_points`, `praise_points`, `key_quote`, `summary`, etc.
- Parse the JSON response; store in Supabase `analyses` table

### Insights Prompt Pattern
- Aggregate multiple analyses for a client
- Send to Claude asking for: `executive_summary`, `recommendations[]`, `patient_prompts[]`
- Store in Supabase `insights` table

Always extract JSON from Claude responses using regex before `JSON.parse()` — Claude sometimes wraps output in markdown code blocks.

---

## Scraping Strategy

1. **Firecrawl** (primary) — Used for most URLs. Configured for markdown output and main content extraction.
2. **Reddit** — Direct JSON API (`{url}.json?limit=100`). Detected automatically when URL contains `reddit.com`.
3. **Apify** (optional fallback) — Activated if `APIFY_API_KEY` is set. Supports Yelp, Google Maps, and generic scrapers.

---

## Key Things to Avoid

- **Do not add a `components/` directory** for one-off components. Keep helper components in the same page file.
- **Do not use Tailwind utility classes** inside components — use inline styles that follow the `C` color system.
- **Do not introduce a state management library** (Redux, Zustand, etc.) unless the complexity genuinely requires it.
- **Do not commit `.env.local`** or any file containing API keys.
- **Do not skip the 2-second delay** in batch URL processing — it prevents rate-limiting by scrapers.
- **Do not modify `next.config.mjs` server action body size** below `2mb` — large CSV uploads require this.
- **Do not use `<Link>` from `next/link`** unless intentionally adopting client-side navigation; current pattern uses `<a>` tags.

---

## Adding New Features

### New Page
1. Create `app/<route>/page.js` with `'use client'` at the top
2. Define the color constant `C` following the existing palette
3. Use local `useState`/`useEffect` for data fetching
4. Define helper components inline in the same file

### New API Route
1. Create `app/api/<endpoint>/route.js`
2. Export named functions: `GET`, `POST`, `PUT`, `DELETE`
3. Use `supabase` from `@/lib/supabase`
4. Return `NextResponse.json(...)` with appropriate status codes

### New Database Table
1. Create the table in Supabase dashboard
2. Document columns in the **Database Schema** section above
3. Add corresponding API route(s) under `app/api/`

---

## Fonts

Fonts are loaded via `next/font/google` in `app/layout.js` and injected as CSS variables:

| Variable | Font |
|----------|------|
| `--font-geist-sans` | Geist (sans-serif) |
| `--font-geist-mono` | Geist Mono (monospace) |
| `--font-libre` | Libre Baskerville (serif, used for headings) |
