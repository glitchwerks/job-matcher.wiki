# Getting Started

This guide walks you through installing Job Matcher, configuring it for the first time, and running your first ingest.

---

## Prerequisites

- **Python 3.11 or newer**
- **[uv](https://github.com/astral-sh/uv)** — fast Python package manager (recommended). Install with: `pip install uv`
- **At least one LLM provider API key** — Anthropic, OpenAI, or Google Gemini. See [[LLM Provider Setup]] for how to get one.
- **Adzuna API credentials** (optional) — only needed if you want to use the Adzuna job source.

---

## Quick Start (Docker — Recommended)

**Prerequisites:** [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/)

1. Clone the repository:
   ```bash
   git clone https://github.com/cbeaulieu-gt/job-matcher-pr.git
   cd job-matcher-pr
   ```
2. Copy the environment file and edit your credentials:
   ```bash
   cp .env.prod.example .env.prod
   ```
3. Copy the config files:
   ```bash
   cp config/config.example.json config/config.json
   cp config/providers.example.json config/providers.json
   cp config/profile.example.json config/profile.json
   ```
4. Start the stack:
   ```bash
   docker compose -p job-matcher-pr-prod --env-file .env.prod -f docker-compose.prod.yml up -d --build
   ```
   The `--build` flag is needed on first run if you don't have GHCR pull access; later runs can drop it.
5. Open [http://localhost:5001](http://localhost:5001) in your browser.
6. Go to the **Settings** page to configure your LLM keys and enable job sources.

> For local development without Docker, continue to the next section.

### Remote Deployment (Linux VM)

For deploying to a remote Linux server, use `scripts/deploy-remote-linux.sh`. The script:

- Pushes compose files, scripts, config examples, and your live `.env.prod` / `.env.dev` to `/opt/job-matcher-pr/` on the remote
- chmod 600s the env files after install
- Pulls the latest image from GHCR and force-recreates containers

See `scripts/deploy-remote-linux.sh --help` for options. See [[Troubleshooting]] → Deployment Issues if the deploy fails.

---

## Local Development (without Docker)

> If you're running via Docker, skip to [Running Ingest on a Schedule](#running-ingest-on-a-schedule) below.

## 1. Clone the Repository

```powershell
git clone https://github.com/cbeaulieu-gt/job-matcher-pr.git
cd job-matcher-pr
```

---

## 2. Create a Virtual Environment

```powershell
uv venv
.venv\Scripts\Activate.ps1
```

---

## 3. Install Dependencies

```powershell
uv pip install -r requirements.txt
```

---

## 4. Copy the Config Files

Three config files need to be created from their examples. These files are gitignored and contain your personal settings and credentials — they are never committed to source control.

```powershell
Copy-Item config\config.example.json config\config.json
Copy-Item config\providers.example.json config\providers.json
Copy-Item config\profile.example.json config\profile.json
```

---

## 5. Start the Web UI

```powershell
python app.py
```

Then open the **Settings** page in your browser. This is where you configure everything — no manual JSON editing required for most setup.

---

## 6. Configure Your LLM Provider

Go to **Settings → LLM Providers** and enter your API key and model for at least one provider. See [[LLM Provider Setup]] for guidance on which provider to choose and where to get a key.

Click **Save**, then click **Validate Keys** to confirm the key works.

---

## 7. Enable Job Sources

Go to **Settings → Job Sources**. Several sources require no credentials and are auto-enabled by default — they'll run on your next ingest without any configuration:

- **Auto-enabled (no credentials):** Arbeitnow, Himalayas, Jobicy, RemoteOK, Remotive, The Muse

Sources that require credentials show a form in the Settings page — fill in the API key and click **Save** before enabling:

- **Credentials required:** Adzuna (App ID + App Key), JSearch (RapidAPI Key), Jooble (API Key), USAJobs (API Key + Email)

See [[Job Sources]] for a full breakdown of what each source returns and when to enable it.

---

## 8. Edit Your Profile

Open `config/profile.json` in a text editor and fill in your actual skills, preferences, and seniority. This file is injected directly into the LLM scoring prompt — the more accurate it is, the more useful your scores will be.

See [[Configuring Your Profile]] for a detailed guide.

---

## 9. Run Your First Ingest

```powershell
python ingest.py
```

The pipeline runs in five stages:

1. **Fetch** — pulls listings from all enabled sources
2. **Pre-filter** — drops listings that fail title, salary, or contract type checks
3. **Dedup** — skips listings already in the database
4. **Scrape** — fetches the full job description from the listing URL
5. **Score** — sends each description + your profile to the LLM and stores the structured result

A summary line is printed at the end:

```
Run complete: 120 fetched | 74 pre-filtered | 12 dupes skipped | 34 scored (0 failed) | ~42,000 tok | ~$0.0034
```

---

## 10. Review Your Feed

Open the web UI to see your scored listings, sorted by score. Use the filters at the top to narrow by score range, remote-only, or job title.

---

## Running Ingest on a Schedule

### Docker (built-in)

The Docker Compose stack includes an [Ofelia](https://github.com/mcuadros/ofelia) scheduler container that runs ingest automatically once per day. No extra configuration is needed — the schedule is defined in `docker-compose.prod.yml` via container labels:

```yaml
ofelia.job-exec.daily-ingest-prod.schedule: "@daily"
ofelia.job-exec.daily-ingest-prod.command: "python ingest.py --hours 25"
```

To run ingest manually inside the container:

```bash
docker compose -p job-matcher-pr-prod exec web python ingest.py
```

To check scheduler status:

```bash
docker compose -p job-matcher-pr-prod logs scheduler
```

### Local development

If running without Docker, trigger ingest manually:

```powershell
python ingest.py --hours 25
```

The `--hours 25` flag tells the client-side date filter to discard listings older than 25 hours, so each daily run only processes genuinely new listings.

---

## Next Steps

- [[Configuring Your Profile]] — get better scores by tuning your skills profile
- [[Tuning Your Search]] — reduce noise and increase result volume
- [[LLM Provider Setup]] — compare providers and manage costs
- [[Understanding Scores]] — learn how to interpret the scored results
- [[Troubleshooting]] — if something goes wrong
