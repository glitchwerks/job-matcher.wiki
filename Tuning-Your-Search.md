# Tuning Your Search

This page covers how to get the right volume and quality of listings from the ingest pipeline — reducing noise, increasing relevant results, and understanding the filters available to you.

---

## The Filtering Pipeline

Every listing passes through four gates before it reaches your feed:

```
API fetch → [1] Pre-filter → [2] Dedup → [3] Scrape → [4] Score → Feed (threshold filter)
```

| Gate | Where it's configured | What it does |
|---|---|---|
| **Pre-filter** | `config/config.json` | Drops listings by title keywords, salary, or contract type — before any LLM call |
| **Dedup** | Automatic | Skips listings already in the database |
| **Score** | LLM + your profile | Scores 0–10 based on fit |
| **Feed threshold** | `config/config.json` → `scoring.threshold` | Hides listings below your minimum score from the feed |

---

## `config/config.json` Reference

### Pre-filter

The pre-filter runs before scraping and scoring. Each filtered listing saves an LLM API call (~$0.001), so aggressive pre-filtering reduces cost as well as noise.

```json
"prefilter": {
  "title_include": ["engineer", "developer", "architect", "sre", "devops"],
  "title_exclude": ["junior", "intern", "lead", "manager", "director", "principal"],
  "require_contract_time": "full_time",
  "require_contract_type": "permanent"
}
```

| Field | Behavior | Notes |
|---|---|---|
| `title_include` | Listing title must contain **at least one** of these (case-insensitive substring) | Omit or set to `[]` to allow all titles |
| `title_exclude` | Listing title must contain **none** of these | Omit or set to `[]` to block nothing |
| `require_contract_time` | Must match exactly (Adzuna-only field) | Common values: `"full_time"`, `"part_time"`. Set to `null` to skip |
| `require_contract_type` | Must match exactly (Adzuna-only field) | Common values: `"permanent"`, `"contract"`. Set to `null` to skip |

**Important:** `title_include` and `title_exclude` use substring matching, not regex. `"engineer"` matches "Software Engineer", "Senior Engineer", "Data Engineer", etc.

---

### Score Threshold

```json
"scoring": {
  "threshold": 7.0
}
```

Listings scored below this value are stored in the database but hidden from the feed. They're not deleted — lower the threshold if you want to see more of them.

- `7.0` — only strong matches appear (recommended starting point)
- `6.0` — also shows acceptable matches with some gaps
- `5.0` — shows most listings; useful for exploring a new role type

---

### Salary Filter

```json
"search": {
  "salary_min": 120000
}
```

Listings with a **stated salary below** this value are dropped during pre-filtering. Listings with **no salary data** are always allowed through regardless of this setting. Set to `0` or omit to disable salary filtering.

Note: Only sources that return salary data are affected. Many sources don't return salary information.

---

### Adzuna Search Parameters

These fields only affect the Adzuna source:

```json
"search": {
  "country": "us",
  "what": "software engineer",
  "where": "coconut creek",
  "distance": 32,
  "max_days_old": 14,
  "results_per_page": 50,
  "max_pages": 5
}
```

| Field | Notes |
|---|---|
| `country` | Adzuna country code: `us`, `gb`, `au`, `ca`, etc. |
| `what` | Keyword query. Keep broad — pre-filter handles narrowing. Try `"software engineer OR developer"` for more volume |
| `where` | City or region. Leave empty for nationwide results |
| `distance` | Radius in km from `where`. Only applies if `where` is set |
| `max_days_old` | API-level date filter. `14` = last 2 weeks. Only Adzuna supports this natively |
| `results_per_page` | Max 50 (Adzuna API limit) |
| `max_pages` | Pages to fetch per run. `5 × 50 = 250` max listings |

---

## Getting More Results

**Too few listings after scoring?** Work through these in order:

### 1. Enable more sources

Go to **Settings → Job Sources** and enable additional sources. Several (Arbeitnow, Himalayas, RemoteOK, Remotive, The Muse) require no credentials. Each adds an independent pool of listings.

See [[Job Sources]] for what each one returns.

### 2. Broaden your title_include list

If `title_include` is narrow, valid listings get dropped before scoring. For a software engineering search, consider:

```json
"title_include": ["engineer", "developer", "architect", "sre", "devops", "programmer", "backend", "fullstack", "full stack", "platform"]
```

### 3. Loosen title_exclude

Review `title_exclude` — you may be blocking relevant listings. For example, `"lead"` blocks both "Lead Engineer" and "Technical Lead", which may be roles you'd consider.

### 4. Lower your score threshold

If listings are being scored but not appearing in the feed, lower `scoring.threshold` from `7.0` to `6.5` or `6.0`.

### 5. Check the date filter

If `max_days_old` is very low (e.g. `3`) and you're running ingest infrequently, you may miss valid listings that were posted before the cutoff. The `--hours` CLI flag overrides this for a single run:

```powershell
python ingest.py --hours 72   # fetch listings from the last 3 days
```

---

## Getting Less Noise

**Too many irrelevant listings?**

### 1. Tighten title_exclude

Add common noise patterns for your search:

```json
"title_exclude": ["junior", "intern", "manager", "director", "principal", "VP", "head of", "recruiter", "sales", "marketing"]
```

### 2. Add salary_min

If you're seeing low-paying roles, set `salary_min` to filter them out at the pre-filter stage (for sources that return salary data).

### 3. Raise your score threshold

Increase `scoring.threshold` to `7.5` or `8.0` to only see strong matches in the feed. Lower-scoring listings remain in the database — you can lower the threshold later to review them.

### 4. Use scoring_notes in your profile

The pre-filter can't catch semantic noise (e.g. a "Senior Engineer" role at a company you'd never work for). Add notes to `config/profile.json → scoring_notes` to teach the LLM what to flag as concerns.

---

## Running a Manual Ingest with Custom Settings

```powershell
# Fetch listings from the last 3 days only
python ingest.py --hours 72

# Re-score all existing listings without fetching new ones
python ingest.py --rescore

# Use a different profile (e.g. for a different job search)
python ingest.py --profile config/profile-sre.json
```
