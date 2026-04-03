# Understanding Scores

Each job listing in your feed has been evaluated by an LLM against your `config/profile.json`. This page explains what the score means, how it's calculated, and how to use it to triage your feed effectively.

---

## What Gets Scored

After a listing is fetched, pre-filtered, and de-duplicated, the full job description (scraped from the listing URL) is sent to your LLM along with your complete profile. The LLM returns a structured response with five fields:

| Field | Type | Description |
|---|---|---|
| `score` | 0–10 | Overall fit score |
| `matched_skills` | List | Skills from your profile that appear in the job description |
| `missing_skills` | List | Skills the job requires that are absent from your profile |
| `concerns` | List | Issues flagged based on your anti-preferences, location, seniority, or scoring notes |
| `verdict` | String | One-sentence summary of why the role scored as it did |

---

## The Score Scale

| Range | Meaning | What to expect |
|---|---|---|
| **9–10** | Exceptional match | Strong alignment across skills, seniority, location, and preferences. Very few concerns. |
| **7–8** | Good match | Solid fit with minor gaps or one notable concern. Worth applying to. |
| **5–6** | Moderate match | Meaningful gaps or multiple concerns. May be worth reviewing but not a priority. |
| **3–4** | Weak match | Significant misalignment — wrong stack, seniority, or role type. |
| **1–2** | Poor match | Almost no relevant overlap. Usually a pre-filter miss or scraping failure. |

The default feed threshold is `7.0`, so listings scored 6 and below are hidden unless you lower the threshold in `config/config.json`.

---

## Reading a Listing Card

Each card in the feed displays:

- **Score badge** — colour-coded: green (8–10), amber (5–7), red (below 5)
- **Matched skills** — green chips showing profile skills the job explicitly mentions
- **Missing skills** — red chips showing skills required by the job that aren't in your profile
- **Concerns** — amber chips flagging issues like seniority mismatch, location, or anti-preference violations
- **Verdict** — the LLM's one-sentence explanation
- **Model used** — which LLM provider and model scored this listing (visible in expanded view)

---

## What Raises the Score

The LLM weights these factors positively:

- **Skill overlap** — the more `primary_skills` that appear in the job description, the higher the base score
- **Recency** — `active` skills are weighted more than `dormant` ones
- **Seniority match** — a "Senior Engineer" role for a `"Senior / Staff"` profile scores higher than a "Mid-level" one
- **Industry match** — listing is in a `preferred_industries` domain
- **Location match** — role is remote or matches your `location.notes` / configured center

---

## What Lowers the Score

- **Missing required skills** — skills the job explicitly requires that aren't in your profile
- **Anti-preference violations** — any of your `anti_preferences` are triggered
- **Seniority mismatch** — role is junior, lead, or management when your profile says otherwise
- **Location mismatch** — on-site role in a city other than your preference
- **Scoring notes** — any specific instructions in `profile.json → scoring_notes` that penalise certain conditions

---

## Concerns vs. Missing Skills

These are distinct:

- **Missing skills** = the job requires something you don't have. A hard gap.
- **Concerns** = the job has something you've said you don't want, or a contextual flag (location, seniority, company type). Not necessarily a dealbreaker — review and judge yourself.

A listing can score 8/10 with two concerns if the overall fit is strong and the concerns are minor.

---

## Scrape Fallback Warning

If the full job description could not be scraped from the listing URL, the score is based on the short snippet (typically 200–300 characters) from the source API. These scores are less reliable — the LLM has much less information to work with. A `SCRAPE FALLBACK` note appears in the ingest log for these listings.

---

## Re-scoring Existing Listings

If you update your profile and want to re-evaluate listings already in the database:

```powershell
python ingest.py --rescore
```

This overwrites score, matched/missing skills, concerns, and verdict for all stored listings. It does **not** affect your bookmark, dismiss, or applied statuses.

Re-scoring is useful after:
- Updating `primary_skills` with new technologies
- Changing `anti_preferences` (e.g. you're now open to contract roles)
- Adding `scoring_notes` to fine-tune the weighting

---

## Cost of Scoring

The **Stats page** (`/stats`) shows cumulative token usage and estimated API cost broken down by day and model. A typical scoring run costs between $0.003–$0.01 for 30–50 listings with Claude Haiku or GPT-4o-mini. See [[LLM Provider Setup]] for a cost comparison.
