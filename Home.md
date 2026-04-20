# Job Matcher

Job Matcher fetches listings from multiple job board APIs, scores each one against your skills profile using an LLM, and presents a ranked feed so you can focus on the roles most worth your time.

---

## What's New in v1.2.0

- **Real-time ingest log stream** — the web UI now tails ingest output live via Server-Sent Events, so you can watch the pipeline work without `docker logs`.
- **Deployment hardening** — `scripts/deploy-remote-linux.sh` is more robust for remote-VM updates, and the `deploy-prod` GHA now preflights the live `.env.prod` to catch schema drift before a broken deploy.

See the [v1.2.0 release notes](https://github.com/cbeaulieu-gt/job-matcher-pr/releases/tag/v1.2.0) for the full change list.

---

## Getting Started

New here? Start with the setup guide:

👉 **[[Getting Started]]** — install, configure, and run your first ingest in under 10 minutes

---

## User Guide

| Page | What it covers |
|---|---|
| [[Configuring Your Profile]] | Skills, seniority, anti-preferences, and scoring notes |
| [[Tuning Your Search]] | Pre-filters, score threshold, salary floor, and Adzuna search params |
| [[Understanding Scores]] | What the 0–10 score means and how to read a listing card |
| [[LLM Provider Setup]] | Anthropic, OpenAI, and Gemini — keys, models, and cost comparison |
| [[Job Sources]] | Every supported job board — coverage, filters, result volumes, and how to build your own |
| [[Plugin Development]] | How to add a new job source plugin — template, schema, testing |
| [[Troubleshooting]] | Common problems and how to fix them |
