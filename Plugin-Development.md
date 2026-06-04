# Plugin Development

Job Matcher's job sources are self-contained plugins discovered automatically at startup. Adding a new job board API means dropping a folder into `plugins/sources/` — no changes to core code required.

---

## Overview

Each plugin lives in its own subdirectory under `plugins/sources/` and consists of exactly two files:

| File | Purpose |
|---|---|
| `source.json` | Metadata: display name, description, homepage URL, and any credential fields the source requires |
| `plugin.py` | Implementation: a single `JobSource` subclass with three required methods |

At startup, `job_sources/loader.py` scans `plugins/sources/`, validates each subdirectory, and registers every plugin it finds. Folders whose names begin with `_` (like `_template`) are skipped. The registered sources are then available to the ingestion pipeline and the Settings UI — no restarts or manual wiring needed after that first load.

---

## Quick Start

1. **Copy the template folder** to a new directory named after your source:

   ```powershell
   Copy-Item -Recurse plugins\sources\_template plugins\sources\<your_source>
   ```

   The folder name must match the `source_key` you set in `source.json`.

2. **Rename the class** inside `plugin.py` to something descriptive (e.g. `MySourceClient`). There must be exactly one `JobSource` subclass per `plugin.py`.

3. **Implement the three required methods** in `plugin.py`:
   - `fetch_page(page)` — fetch one page of raw listings from the source API
   - `total_pages()` — return the total number of pages available
   - `_normalise(raw)` — convert one raw listing dict to the canonical schema

   See the [Canonical Listing Schema](#canonical-listing-schema) section for the required and optional keys `_normalise()` should return. The public `normalise()` method is provided by the base class; it calls `_normalise()` and then fills in defaults for any optional keys you omit.

4. **Fill in `source.json`** with your source's metadata. Use `"fields": []` for a public API with no credentials. Add field objects for each credential required — see the [`source.json` Reference](#sourcejson-reference) below.

5. **Restart `ingest.py` or `app.py`.** The loader calls `ensure_plugins_registered()` on startup, which reads the plugin registry and writes any new source entries into `config/providers.json` with `enabled: false`.

6. **Enable the source** in Settings. Navigate to **Settings → Job Sources**, enter any required credentials, and toggle the source on. Keyless (public API) sources are auto-enabled and ready to run immediately.

---

## `source.json` Reference

### Top-level fields

| Field | Type | Description |
|---|---|---|
| `source_key` | string | Unique identifier. **Must match the plugin folder name.** Used as the registry key and stored on every listing. |
| `display_name` | string | Human-readable name shown in the Settings UI. |
| `description` | string | One-sentence description shown below the source name in Settings. |
| `home_url` | string | URL to the source's homepage. Shown as a link in Settings. |
| `fields` | array | Credential fields required by this source. Use an empty array for keyless sources. |

### `fields` entry structure

Each object in the `fields` array describes one credential input shown in the Settings UI.

| Key | Type | Description |
|---|---|---|
| `name` | string | Python key used to retrieve the value from the `credentials` dict passed to `__init__`. |
| `label` | string | Human-readable label shown next to the input in Settings. |
| `type` | string | `"text"` for plain text; `"password"` for masked input. |
| `required` | boolean | Whether the field must be filled before the source can be enabled. |

> **Note:** `settings_schema()` is **not** defined in `plugin.py`. The loader auto-generates it from `source.json` and injects it onto the class at load time. Any keys beyond the five top-level ones listed above are silently ignored during validation.

---

## Canonical Listing Schema

`_normalise()` returns a dict of canonical keys. The base class `normalise()` wrapper applies defaults for any optional keys you omit, so you only need to include the keys your source actually has data for.

### Required keys

Always return these six keys with a meaningful value:

| Key | Type | Description |
|---|---|---|
| `source` | `str` | Source identifier; must match `source_key`. |
| `source_id` | `str` | Unique listing ID from the source. |
| `title` | `str` | Job title. |
| `company` | `str` | Employer name. |
| `location` | `str` | Location string as returned by the source. |
| `redirect_url` | `str` | URL linking to the full job listing. |

### Optional keys

Include these only when your source has data for them. Any key you omit is automatically defaulted by `_apply_defaults()` before the listing reaches the ingestion pipeline — bracket access in `ingest.py` is always safe.

| Key | Type | Default | Description |
|---|---|---|---|
| `salary_min` | `float` or `None` | `None` | Lower salary bound in local currency. |
| `salary_max` | `float` or `None` | `None` | Upper salary bound in local currency. |
| `salary_period` | `str` or `None` | `None` | Pay period: `"annual"`, `"daily"`, `"hourly"`, or `None`. |
| `contract_type` | `str` or `None` | `None` | e.g. `"permanent"`, `"contract"`, or `None`. |
| `contract_time` | `str` or `None` | `None` | e.g. `"full_time"`, `"part_time"`, or `None`. |
| `description` | `str` or `None` | `None` | Short snippet or `None`. The pipeline scrapes the full job description later unless `skip_scrape` is `True`. |
| `created_at` | `str` or `None` | `None` | ISO 8601 string, e.g. `"2026-01-02T12:34:56Z"`. |
| `skip_scrape` | `bool` | `False` | Set `True` when the source URL is known to block scrapers (e.g. returns 403). The pipeline uses the API description directly. |
| `description_is_full` | `bool` | `False` | Set `True` alongside `skip_scrape` when the API provides complete job descriptions (not just snippets). Listings with this flag and descriptions >= 100 chars are classified as `"full"` in the main feed instead of `"snippet"`. |

---

## Keyless vs. Keyed Sources

**Keyless sources** (`"fields": []`) connect to a public API that requires no authentication. The loader auto-enables them in `providers.json` immediately — no action is needed in Settings after restart. Jobicy, Remotive, and Arbeitnow are examples of keyless sources.

**Keyed sources** (one or more entries in `"fields"`) require credentials — an API key, username/password, or similar. The loader adds them to `providers.json` with `"enabled": false`. The user must visit **Settings → Job Sources**, enter the credentials, and toggle the source on before it runs. Adzuna and Jooble are examples of keyed sources.

When to use each:

- Use keyless when the API is genuinely public and requires no sign-up.
- Use keyed whenever any credential is required, even a free-tier API key. This ensures credentials live in `config/providers.json` (which is gitignored) and are never hard-coded in source files.

---

## Utility Helpers

`job_sources/utils.py` provides two helpers that cover the most common normalisation tasks:

### `strip_html(html: str) -> str`

Strips HTML tags from a string using BeautifulSoup. Use this whenever the source returns HTML markup in its description field.

```python
from job_sources.utils import strip_html

description = strip_html(raw.get("jobDescription", "") or "")
```

### `parse_salary(raw: str) -> tuple[float | None, float | None]`

Parses a free-text salary string into a `(salary_min, salary_max)` tuple. Handles common formats like `"$80,000 - $120,000"`, `"100k"`, `"£50k-£70k"`. Returns `(None, None)` for empty or unparseable strings.

```python
from job_sources.utils import parse_salary

salary_min, salary_max = parse_salary(raw.get("salary", ""))
```

When a source provides structured salary fields (separate min/max numbers rather than a free-text string), skip `parse_salary` and map the fields directly — see the Jobicy example below.

---

## Tips

### Pagination

The default `pages()` iterator in `JobSource` calls `total_pages()` once, then calls `fetch_page(page)` for each page from 1 to `total_pages()`, stopping early if a page returns an empty list. Most sources can rely on this default and only need to implement `fetch_page()` and `total_pages()`.

Override `pages()` only if your source uses 0-based page numbering, needs a different stopping condition, or must manage cross-page state.

### Caching `total_pages()`

If determining the page count requires a network request (e.g. the first-page response includes a `total_results` field), cache the result to avoid a redundant request on every paginated call:

```python
def __init__(self, config, credentials=None):
    self._config = config
    self._total_pages = None

def total_pages(self) -> int:
    if self._total_pages is None:
        first = self._fetch_raw_page(1)
        total = first.get("total_results", 0)
        per_page = self._config.get("results_per_page", 10)
        self._total_pages = max(1, -(-total // per_page))  # ceiling division
    return self._total_pages
```

### Error handling in `fetch_page()`

Always return an empty list on error — never raise from `fetch_page()`. The pipeline treats an unhandled exception as an unrecoverable failure; returning `[]` lets it log a warning and continue with other sources.

```python
def fetch_page(self, page: int) -> list[dict]:
    try:
        resp = requests.get(self._url, params={...}, timeout=15)
    except requests.RequestException as exc:
        logger.warning("MySource request failed: %s", exc)
        return []
    if resp.status_code != 200:
        logger.warning("MySource returned HTTP %d", resp.status_code)
        return []
    return resp.json().get("results", [])
```

---

## Example: Jobicy Plugin

Jobicy is a good reference for a simple, keyless, single-page source. Here is its `source.json`:

```json
{
  "source_key": "jobicy",
  "display_name": "Jobicy",
  "description": "Remote job board with a free, unauthenticated API. Returns full job descriptions — no scraping needed. Good for remote software and data roles.",
  "home_url": "https://jobicy.com",
  "fields": []
}
```

`"fields": []` means no credentials are needed — the source is auto-enabled on first load.

The plugin itself (`plugin.py`) highlights a few common patterns:

**`__init__` reads source-specific config** from a namespaced key in `config.json`. This is optional but keeps Jobicy-specific settings (tag, geo, count) out of the top-level config namespace:

```python
def __init__(self, config: dict, credentials: dict | None = None) -> None:
    jobicy_cfg = config.get("jobicy") or {}
    self._tag = jobicy_cfg.get("tag", "software engineer")
    self._geo = jobicy_cfg.get("geo", "usa")
    self._count = max(1, min(int(jobicy_cfg.get("count", 50)), 100))
```

**`fetch_page` handles all error cases before returning results.** It catches network exceptions, non-200 responses, and invalid JSON — returning `[]` in each case:

```python
def fetch_page(self, page: int) -> list[dict]:
    try:
        response = requests.get(_JOBICY_URL, params={...}, timeout=15)
    except requests.RequestException as exc:
        logger.warning("Jobicy request failed: %s", exc)
        return []
    if response.status_code != 200:
        logger.warning("Jobicy returned HTTP %d; skipping", response.status_code)
        return []
    data = response.json()
    return [self.normalise(job) for job in data.get("jobs", [])]
```

Note that `fetch_page` calls `normalise()` inline and returns the normalised list directly. This is a valid pattern when the source is single-page.

**`total_pages` returns 1** because the Jobicy API has no pagination:

```python
def total_pages(self) -> int:
    return 1
```

**`_normalise` maps structured salary fields directly** rather than parsing a free-text string. When the source provides clean numeric min/max fields, use them directly and set `salary_period` explicitly. Optional keys with no data for this source (`contract_type`) are simply omitted — the base class fills in `None` automatically:

```python
def _normalise(self, raw: dict) -> dict:
    salary_min_raw = raw.get("annualSalaryMin")
    salary_max_raw = raw.get("annualSalaryMax")
    salary_period = "annual" if (salary_min_raw or salary_max_raw) else None

    return {
        "source": self.SOURCE,
        "source_id": str(raw.get("id", "")),
        "title": raw.get("jobTitle", "") or "",
        "company": raw.get("companyName", "") or "",
        "location": raw.get("jobGeo", "") or "",
        "salary_min": float(salary_min_raw) if salary_min_raw else None,
        "salary_max": float(salary_max_raw) if salary_max_raw else None,
        "salary_period": salary_period,
        "contract_time": raw.get("jobType", "") or "",
        "description": strip_html(raw.get("jobDescription", "") or ""),
        "redirect_url": raw.get("url", "") or "",
        "created_at": raw.get("pubDate", "") or "",
    }
```

`strip_html` is used on the description because Jobicy returns HTML markup in that field.

---

## Testing

### Schema validation

Run the existing schema test suite to verify your `source.json` is well-formed:

```powershell
pytest tests/test_source_json.py -v
```

This checks that all required top-level keys are present, that `source_key` matches the folder name, and that every entry in `fields` is well-formed.

### Unit tests for your plugin

Write a unit test file at `tests/test_job_sources_<source_key>.py`. Use `unittest.mock.patch` to avoid real network calls. At minimum, cover:

- **`normalise()`** — pass a representative raw dict and assert that all canonical keys are present with the correct types (call the public `normalise()` wrapper, which exercises `_normalise()` plus default-filling).
- **`fetch_page()` error handling** — mock a network exception and a non-200 response; assert both return `[]`.
- **`total_pages()`** — mock the API response and assert the correct page count is returned.

See `tests/test_job_sources_jobicy.py` in the main repo for a worked example.

---

## Further Reading

- **In-repo guide:** [`docs/PLUGIN_DEVELOPMENT.md`](https://github.com/glitchwerks/job-matcher/blob/main/docs/PLUGIN_DEVELOPMENT.md) — the canonical developer reference with full API docs and additional examples
- **Starter template:** [`plugins/sources/_template/`](https://github.com/glitchwerks/job-matcher/tree/main/plugins/sources/_template) — copy this folder to begin a new plugin
- **[[Job Sources]]** — coverage, filters, and result volumes for every built-in source
