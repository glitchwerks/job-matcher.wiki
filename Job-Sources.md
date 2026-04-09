# Job Sources

Job Matcher aggregates listings from multiple job board APIs. Each source has different coverage, filtering capabilities, and result volumes. This page explains how each one works so you know what to expect when you enable it.

---

## How Sources Work

When an ingest run executes, every **enabled** source is queried independently. Results are pooled, deduplicated, pre-filtered, scraped for full job descriptions, and then scored by your configured LLM against your profile.

Sources that require credentials (e.g. an API key) must be configured in **Settings → Job Sources** before they can be enabled. Sources with no required credentials are ready to enable immediately.

> **Note:** Sources that require no credentials (Arbeitnow, Himalayas, Jobicy, RemoteOK, Remotive, The Muse) are auto-enabled by default — they'll run on your next ingest even if you haven't touched the Settings page. You can disable any source from **Settings → Job Sources** if you don't want it.

---

## Source Reference

### Adzuna

| | |
|---|---|
| **Focus** | General job board — broad coverage across industries and locations |
| **Credentials required** | Yes — App ID + App Key (free tier available) |
| **Keywords** | Configurable via `what` in `config.json` |
| **Location** | Configurable via `where` + `distance` (km radius) in `config.json` |
| **Date filter** | ✅ API-level — only listings posted within `max_days_old` are returned |
| **Max results/run** | Up to `results_per_page × max_pages` (default: 50 × 5 = **250**) |
| **API docs** | [developer.adzuna.com](https://developer.adzuna.com) |

**When to enable:** Best for location-based searches. The only source that filters by date at the API level, so it never wastes LLM calls on old listings. Good starting point for general software roles.

---

### Arbeitnow

| | |
|---|---|
| **Focus** | European remote and relocation-friendly tech jobs |
| **Credentials required** | No |
| **Keywords** | ❌ Not supported — returns all listings |
| **Location** | ❌ Not supported |
| **Date filter** | ❌ Client-side only — all listings fetched, old ones filtered after |
| **Max results/run** | All available pages (no client-side cap) |
| **API docs** | [arbeitnow.com/api/job-board-api](https://www.arbeitnow.com/api/job-board-api) |

**When to enable:** Good if you're open to EU-based or relocation roles. No keyword filtering means you'll see all tech listings — the pre-filter step handles relevance.

---

### Himalayas

| | |
|---|---|
| **Focus** | Curated remote-first tech jobs globally |
| **Credentials required** | No |
| **Keywords** | ❌ Not supported — returns all listings |
| **Location** | ❌ Not supported |
| **Date filter** | ❌ Client-side only |
| **Max results/run** | All available pages (100 per page) |
| **API docs** | [himalayas.app/jobs/api](https://himalayas.app/jobs/api) |

**When to enable:** Good for high-quality remote roles with strong signal-to-noise. No keyword filtering, but the board itself is curated so results are generally relevant for software engineers.

---

### Jobicy

| | |
|---|---|
| **Focus** | Remote tech jobs globally |
| **Credentials required** | No |
| **Keywords** | ✅ Via `tag` param — defaults to `"software engineer"` |
| **Location** | ✅ Via `geo` param — defaults to `"usa"` |
| **Date filter** | ❌ Client-side only |
| **Max results/run** | Single page, max **100** listings |
| **API docs** | [jobicy.com/api/v2/remote-jobs](https://jobicy.com/api/v2/remote-jobs) |

**When to enable:** Good for US remote roles. Low volume (100 max) but keyword-targeted. Results are scoped to your search tag, reducing noise.

---

### Jooble

| | |
|---|---|
| **Focus** | Aggregator — pulls from hundreds of job boards worldwide |
| **Credentials required** | Yes — API key (free tier available) |
| **Keywords** | ✅ Configurable — defaults to `"software engineer"` |
| **Location** | ✅ Configurable — defaults to empty (global) |
| **Date filter** | ❌ Client-side only |
| **Max results/run** | Up to `results_per_page × max_pages` (default: 20 × 5 = **100**) |
| **API docs** | [jooble.org/api/about](https://jooble.org/api/about) |

**When to enable:** Broad aggregator coverage. Since it pulls from many boards, it often surfaces listings not available through other sources. Setting a location narrows results significantly; leaving it empty returns global results.

---

### JSearch (RapidAPI)

| | |
|---|---|
| **Focus** | Aggregator powered by Google for Jobs — broad coverage across industries and geographies |
| **Credentials required** | Yes — RapidAPI key (free tier: 200 requests/month) |
| **Keywords** | ✅ Configurable — defaults to `"software engineer"` |
| **Location** | ✅ Configurable — supports city/state/country and radius |
| **Date filter** | ✅ API-level — `date_posted` parameter filters by recency |
| **Remote filter** | ✅ API-level — `remote_jobs_only` parameter |
| **Max results/run** | Up to `results_per_page × max_pages` (default: 10 × 5 = **50**) |
| **API docs** | [rapidapi.com/letscrape-6bRBa3QguO5/api/jsearch](https://rapidapi.com/letscrape-6bRBa3QguO5/api/jsearch) |

**When to enable:** Best source for Google for Jobs coverage. Returns full job descriptions directly (no scraping needed), which means faster ingest and more reliable description text. The free tier (200 requests/month) is sufficient for daily runs. Good complement to Adzuna — JSearch often surfaces listings from company career pages that don't appear on traditional job boards.

---

### RemoteOK

| | |
|---|---|
| **Focus** | Remote-only tech jobs |
| **Credentials required** | No |
| **Keywords** | ❌ Not supported — returns entire listing feed |
| **Location** | ❌ Not applicable (remote-only board) |
| **Date filter** | ❌ Client-side only — listings are active for ~30 days by default |
| **Max results/run** | All current active listings (no cap) |
| **API docs** | [remoteok.com/api](https://remoteok.com/api) |

**When to enable:** Good if you're targeting remote roles. No filtering at the API level, but listings are inherently remote and typically no older than 30 days. High volume, low friction.

---

### Remotive

| | |
|---|---|
| **Focus** | Curated remote tech jobs |
| **Credentials required** | No |
| **Keywords** | ❌ Not supported |
| **Location** | ❌ Not applicable (remote-only board) |
| **Date filter** | ❌ Client-side only. Note: API responses are delayed 24h by design |
| **Max results/run** | Single page, max **100** listings (category: `software-dev`) |
| **API docs** | [remotive.com/api/remote-jobs](https://remotive.com/api/remote-jobs) |

**When to enable:** Good quality-to-noise ratio due to curation. Low volume (100 max) but focused on software roles. The 24-hour delay is intentional per Remotive's terms.

---

### The Muse

| | |
|---|---|
| **Focus** | US tech jobs with company culture context |
| **Credentials required** | No (API key optional, reduces rate limiting) |
| **Keywords** | ❌ Not supported |
| **Location** | ❌ Not supported |
| **Date filter** | ❌ Client-side only |
| **Max results/run** | All pages of the `"Software Engineer"` category (20 per page) |
| **API docs** | [themuse.com/api/public/jobs](https://www.themuse.com/api/public/jobs) |

**When to enable:** Good for US-based roles with detailed company profiles. No keyword or location filtering at the API level — the `"Software Engineer"` category covers a broad but relevant set of roles.

---

### USAJobs

| | |
|---|---|
| **Focus** | US federal government jobs only |
| **Credentials required** | Yes — API key + contact email (free, instant) |
| **Keywords** | ✅ Via `Keyword` param — defaults to `"software engineer"` |
| **Location** | ❌ Not configured (fetches nationwide) |
| **Date filter** | ❌ Client-side only. Listings auto-expire at their official close date |
| **Max results/run** | All available pages (25 per page) |
| **API docs** | [developer.usajobs.gov/API-Reference](https://developer.usajobs.gov/API-Reference) |

**When to enable:** Only relevant if you're interested in federal government positions. Results are exclusively US federal jobs — GS-scale, agency roles, cleared positions, etc.

---

## Summary Table

| Source | Credentials | Keyword filter | Location filter | Date filter | Max results/run |
|---|---|---|---|---|---|
| Adzuna | Required | ✅ | ✅ | ✅ API-level | ~250 |
| Arbeitnow | None | ❌ | ❌ | Client-side | Unlimited |
| Himalayas | None | ❌ | ❌ | Client-side | Unlimited |
| JSearch | Required | ✅ | ✅ | ✅ API-level | ~50 |
| Jobicy | None | ✅ | ✅ | Client-side | 100 |
| Jooble | Required | ✅ | ✅ | Client-side | ~100 |
| RemoteOK | None | ❌ | ❌ | Client-side | Unlimited |
| Remotive | None | ❌ | ❌ | Client-side | 100 |
| The Muse | None | ❌ | ❌ | Client-side | Unlimited |
| USAJobs | Required | ✅ | ❌ | Client-side | Unlimited |

---

## Why You Might See Fewer Results Than Expected

- **Keyword is too narrow** — sources like Adzuna, Jooble, and USAJobs filter by keyword at the API level. `"software engineer"` will miss roles titled "backend developer", "full stack engineer", etc.
- **Date filter is aggressive** — if `max_days_old` is set low (e.g. 3 days), most client-side-filtered sources will discard the majority of what they fetch.
- **Source is disabled** — only enabled sources run during ingest.
- **Pre-filter is too strict** — the title include/exclude lists in `config.json` can discard relevant listings before they reach the LLM.

---

## Creating Your Own Source

Job Matcher uses a plugin system for job sources. If you want to add a new job board API, see the plugin development guide:

- **Step-by-step guide:** [`docs/PLUGIN_DEVELOPMENT.md`](https://github.com/cbeaulieu-gt/job-matcher-pr/blob/main/docs/PLUGIN_DEVELOPMENT.md)
- **Starter template:** [`plugins/sources/_template/`](https://github.com/cbeaulieu-gt/job-matcher-pr/tree/main/plugins/sources/_template)

Each plugin is a self-contained folder under `plugins/sources/` with a `source.json` (metadata and credential schema) and `plugin.py` (implementation of the `JobSource` protocol). Drop in a new folder, restart the app, and the source appears in Settings automatically.
