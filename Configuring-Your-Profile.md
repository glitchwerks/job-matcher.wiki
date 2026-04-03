# Configuring Your Profile

Your profile (`config/profile.json`) is the single most important lever for getting useful results. It is injected verbatim into every LLM scoring prompt, so the accuracy and specificity of what you write directly determines the quality of the scores you receive.

---

## Where the File Lives

```
config/profile.json
```

This file is gitignored and never committed. Copy it from the example if you haven't already:

```powershell
Copy-Item config\profile.example.json config\profile.json
```

Edit it with any text editor. Changes take effect on the next ingest run. Previously scored listings are **not** rescored automatically — run `python ingest.py --rescore` to re-evaluate existing listings against your updated profile.

---

## Fields Reference

### `primary_skills`

An array of strings, one per skill. Each entry should follow this format:

```
"<skill name>, <years>yr, <active|dormant>"
```

| Part | What it means |
|---|---|
| Skill name | The technology, language, or domain (e.g. `Python`, `Kubernetes`, `data pipelines`) |
| Years | How long you've worked with it |
| active / dormant | `active` = currently in use; `dormant` = used in the past but not recently |

**Example:**
```json
"primary_skills": [
  "Python, 5yr, active",
  "Go, 2yr, active",
  "SQL, 6yr, active",
  "Docker, 3yr, active",
  "Kubernetes, 1yr, active",
  "C++, 4yr, dormant"
]
```

**Tips:**
- Include skills you'd confidently interview on, even if dormant — the LLM will flag dormant skills as a note rather than a hard gap
- Be specific: `"distributed systems, 3yr, active"` is more useful than `"backend, 5yr, active"`
- You don't need an exhaustive list — focus on the skills that differentiate you

---

### `anti_preferences`

An array of strings describing roles, technologies, or conditions you want to **avoid**. The LLM will flag these as concerns in the score even if you technically have the skills.

**Example:**
```json
"anti_preferences": [
  "no pure frontend roles (React / Vue / Angular only — no backend component)",
  "no QA or test engineer roles",
  "no pure DevOps or sysadmin roles with no software development scope",
  "no junior or associate level positions"
]
```

**Tips:**
- Write these as natural language rules, not keywords. The LLM reads them as instructions.
- Be precise about what "no" means — `"no pure frontend"` is better than `"no frontend"` if you're open to full-stack roles

---

### `seniority`

A string describing your target seniority level. Used to flag mismatches between your expectations and the job's requirements.

**Example:**
```json
"seniority": "Senior / Staff"
```

Common values: `"Mid-level"`, `"Senior"`, `"Senior / Staff"`, `"Staff / Principal"`

---

### `preferred_industries`

An array of strings describing industries or domains you find interesting. Used to note industry fit — it doesn't filter out other industries, just provides context.

**Example:**
```json
"preferred_industries": [
  "developer tooling and platforms",
  "AI and ML platforms",
  "data engineering and analytics",
  "fintech"
]
```

Leave this empty (`[]`) if you don't have a strong preference.

---

### `location`

A nested object that controls the geospatial pre-filter and injects a location hint into the LLM scoring prompt. All sub-fields are optional.

| Sub-field | Type | Description |
|---|---|---|
| `center` | String | Geocodable string used as the filter origin, e.g. `"Miami, FL"`. Required for radius filtering. |
| `radius_km` | Number | Hard-filter radius in km. Listings outside this radius are dropped before LLM scoring. |
| `geocode_fallback` | `"pass"` or `"discard"` | What to do when a listing location cannot be geocoded. Defaults to `"pass"` (let it through). |
| `notes` | String | Free-text injected into the LLM scoring prompt. Auto-generated from `center` + `radius_km` when absent. |

**Example:**
```json
"location": {
  "center": "Miami, FL",
  "radius_km": 80,
  "geocode_fallback": "pass",
  "notes": "Open to remote or on-site / hybrid in South Florida"
}
```

> **Migrating from the old flat fields?** The fields `location_preference`, `location_center`, `location_radius_km`, and `location_geocode_fallback` are no longer read. Update your `config/profile.json` to use the nested `location` block shown above.

---

### `scoring_notes`

An array of freeform instructions that fine-tune how the LLM weights scores. This is a powerful field — use it to encode nuances that the other fields don't capture.

**Example:**
```json
"scoring_notes": [
  "Senior-level roles are strongly preferred. If two roles are otherwise equal, a Senior role should score 1-2 points higher than a Mid-level role.",
  "Mid-level roles are acceptable and should not be excluded, but must be noted in concerns.",
  "A Mid-level role with excellent technical fit can still score 7-8."
]
```

**Other things you might add:**
- Compensation expectations: `"Roles paying under $140k USD should be noted in concerns"`
- Work model: `"On-site roles in cities other than Miami should always appear as a concern"`
- Company size: `"Prefer startups to large enterprises; note enterprise-only roles"`
- Domain depth: `"Roles requiring deep ML research experience are not a good fit"`

---

## Applying Profile Changes

After editing `profile.json`, you have two options:

**Apply to new listings only** (next ingest run):
```powershell
python ingest.py
```

**Re-score all existing listings** (retroactively apply profile changes):
```powershell
python ingest.py --rescore
```

`--rescore` overwrites the score, matched/missing skills, concerns, and verdict for every listing in the database. Your bookmark, dismiss, and applied statuses are preserved.

---

## Common Problems

**Scores are all too high (8–10 for everything)**
Your skill list is too broad or your anti-preferences are too vague. Make `scoring_notes` more explicit about what a low or mid score looks like.

**Scores are all too low (5 or below)**
Your skill list may be too restrictive, or your seniority expectation is mismatched with the roles in your feed. Try loosening `anti_preferences` or lowering the seniority target.

**Missing skills are listed for things you know**
The skill name in your profile may not match the terminology used in job descriptions. Add variants: `"TypeScript / JavaScript, 3yr, active"`.

**Concerns feel generic or unhelpful**
Add more specific `scoring_notes` to guide the LLM on what you consider a real concern vs. a minor note.
