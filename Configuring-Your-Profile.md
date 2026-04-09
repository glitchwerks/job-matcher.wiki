# Configuring Your Profile

Your profile is the single most important lever for getting useful results from job_matcher. It tells the LLM who you are, what you want, and what to avoid — and is injected into every scoring prompt. The more specific and accurate it is, the better the scores.

---

## Field Reference

The profile is stored in `config/profile.json`. The table below covers every field.

| Field | Type | What it controls |
|---|---|---|
| `primary_skills` | Array of objects | Skills matched against job descriptions. Each object has `description` (string — the skill name), `years_active` (integer — years of experience), `active` (boolean — `true` if currently using, `false` if dormant). Active skills are weighted more heavily. |
| `education` | Array of objects | Educational background injected into the scoring prompt. Each object has `degree_type` (e.g. `"B.S."`), `degree_field` (area of study), `school` (institution name), `graduation_year` (four-digit year string). Helps the LLM avoid flagging degree requirements as concerns when you already qualify. |
| `anti_preferences` | Array of strings | Roles, environments, or conditions to avoid. The LLM flags these as concerns even if you have the skills. Write as natural-language rules, not keywords. |
| `seniority` | String | Your target seniority level (e.g. `"Senior / Staff"`). Used to flag mismatches. |
| `preferred_industries` | Array of strings | Industries to weight positively. Doesn't filter — provides context. Leave empty if no preference. |
| `scoring_notes` | Array of strings | Free-form instructions injected verbatim into the LLM scoring prompt. Use to encode nuances the other fields can't capture (compensation floors, work model preferences, company-size signals, etc.). |
| `location.center` | String | Geocodable origin for the geospatial filter, e.g. `"Miami, FL"`. Uses OpenStreetMap — no API key needed. |
| `location.radius_km` | Number | Hard-filter radius in km. Listings outside this distance are dropped before LLM scoring. |
| `location.geocode_fallback` | `"pass"` or `"discard"` | What to do when a listing's location cannot be geocoded. `"pass"` (default) lets it through; `"discard"` rejects it. |
| `location.notes` | String | Free-text injected into the LLM scoring prompt for location guidance. Auto-generated from `center` + `radius_km` if absent. |

> **Migrating from old flat fields?** The fields `location_center`, `location_radius_km`, and `location_geocode_fallback` are no longer read. Update your `config/profile.json` to use the nested `location` block.

---

## Editing via the Profile Page (Recommended)

The app has a built-in structured editor on the **Profile** page — accessible from the **profile** tab in the top navigation bar.

The editor is organized into seven sections:

| Section | What you configure |
|---|---|
| **Skills & Preferences** | Primary skills (one per row, add/remove with buttons), anti-preferences, seniority, preferred industries |
| **Education** | Degree type, field of study, school, and graduation year (one entry per row, add/remove with buttons) |
| **Location** | Center city, radius, geocode fallback (dropdown), and optional location notes |
| **Scoring Notes** | One note per row; add/remove with buttons |
| **Job Search** | Country code, search query, location query, distance, minimum salary, max days old |
| **Scoring** | Score threshold — listings below this score are excluded from the feed |
| **Pre-filter** | Title include/exclude patterns, contract time and type filters |

**How to use it:**

1. Open the **Profile** page.
2. Fill in or update the fields you want to change. For list fields (skills, anti-preferences, etc.), use the **+ Add** buttons to add rows and the **−** button to remove them.
3. Click **Save Profile** at the bottom of the page.
4. You'll see a confirmation notice at the top of the page when the save succeeds. Any validation errors (e.g. a non-numeric radius) are shown inline — the files are not touched until validation passes.

**When changes take effect:** profile and search configuration is applied on the next `ingest.py` run. The UI save does not trigger a re-ingest automatically.

---

## Editing `profile.json` Directly (Advanced)

For users who prefer version control, scripting, or bulk edits, you can edit `config/profile.json` directly in any text editor.

**First-time setup:**

```powershell
Copy-Item config\profile.example.json config\profile.json
```

The file is gitignored and never committed. Edit it, save, and run ingest to apply changes.

**Key things to get right:**

- The file must be valid JSON. Invalid JSON causes ingest to fail with a parse error.
- The `location` block must be nested (see Field Reference above). The old flat `location_*` fields are ignored.
- `scoring_notes` accepts either a string or an array of strings.
- `education` is optional. If present, each entry must have all four fields: `degree_type`, `degree_field`, `school`, `graduation_year`.

**Example `profile.json`:**

```json
{
  "primary_skills": [
    {"description": "Python", "years_active": 5, "active": true},
    {"description": "Go", "years_active": 2, "active": true},
    {"description": "SQL", "years_active": 6, "active": true},
    {"description": "Docker", "years_active": 3, "active": true},
    {"description": "Kubernetes", "years_active": 1, "active": true},
    {"description": "C++", "years_active": 4, "active": false}
  ],
  "education": [
    {
      "degree_type": "B.S.",
      "degree_field": "Computer Science",
      "school": "State University",
      "graduation_year": "2012"
    }
  ],
  "anti_preferences": [
    "no pure frontend roles (React / Vue / Angular only — no backend component)",
    "no QA or test engineer roles",
    "no junior or associate level positions"
  ],
  "seniority": "Senior / Staff",
  "preferred_industries": [
    "developer tooling and platforms",
    "AI and ML platforms",
    "data engineering and analytics",
    "fintech"
  ],
  "location": {
    "center": "Miami, FL",
    "radius_km": 80,
    "geocode_fallback": "pass",
    "notes": "Open to remote or on-site / hybrid in South Florida"
  },
  "scoring_notes": [
    "Senior-level roles are strongly preferred.",
    "Mid-level roles are acceptable but must be noted in concerns."
  ]
}
```

---

## Changes Take Effect on Next Ingest

After saving — whether via the UI or by editing the file directly — changes apply on the next run of `ingest.py`:

```powershell
# Apply to new listings only
python ingest.py

# Re-score all existing listings against the updated profile
python ingest.py --rescore
```

`--rescore` overwrites the score, matched/missing skills, concerns, and verdict for every listing already in the database. Your bookmark, dismiss, and applied statuses are preserved.

---

## Troubleshooting

**Scores are all too high (8–10 for everything)**
Your skill list may be too broad or your anti-preferences too vague. Add explicit `scoring_notes` describing what a mid or low score looks like for your situation.

**Scores are all too low (5 or below)**
Your skill list may be too narrow, or your seniority target doesn't match the roles in your feed. Try relaxing `anti_preferences` or adjusting the seniority field.

**A skill you know is showing as "missing"**
The term in your profile may not match the phrasing used in job descriptions. Add variants: `{"description": "TypeScript / JavaScript", "years_active": 3, "active": true}`.

**Concerns feel generic or unhelpful**
Add more specific `scoring_notes` to give the LLM clearer guidance on what counts as a real concern vs. a minor note.
