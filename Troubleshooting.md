# Troubleshooting

This page covers common problems and how to fix them. If your issue isn't listed here, check the ingest log output first — most failures are logged with a reason code.

---

## Ingest Issues

### No listings appear after running ingest

Work through these checks:

1. **At least one job source is enabled** — go to **Settings → Job Sources** and confirm the toggle is on for at least one source.
2. **LLM provider key is valid** — go to **Settings → LLM Providers** and click **Validate Keys**. A red badge means the key failed.
3. **Score threshold isn't too high** — open `config/config.json` and check `scoring.threshold`. If it's `9.0`, almost nothing will appear. The default is `7.0`.
4. **Pre-filter isn't too strict** — check `prefilter.title_include` in `config/config.json`. If the list is very narrow, listings get dropped before scoring. Try adding more terms.
5. **Check the ingest log** — run `python ingest.py` in a terminal and read the output. A summary line like `120 fetched | 115 pre-filtered | 5 scored` means the pre-filter is too aggressive.

---

### "All listings are filtered" in the ingest summary

Your `title_include` list is excluding too much. Common culprits:

- `"engineer"` is missing and listings use `"developer"` or `"programmer"`
- `title_exclude` has broad patterns like `"lead"` that match unexpected titles

See [[Tuning Your Search]] for guidance on broadening your filters.

---

### Ingest runs but score fails for most listings

```
SCORE FAILED — listing skipped
```

This usually means:
- The LLM key is invalid or has no remaining credits
- The LLM provider is unreachable (network issue)
- The listing description was too short for the model to return a valid JSON response

Run `python ingest.py` in the terminal and look for provider error messages. Failed listings are stored with `seen=0` and retried on the next run.

---

### Scrape fallback warning

```
SCRAPE FALLBACK — scoring on snippet only
```

The full job description couldn't be fetched from the listing URL. The score is based on the 200–300 character snippet from the source API, which is less accurate.

This is normal for listings with broken links or sites that block scrapers. The listing is still scored and shown in the feed, but treat the score as approximate.

---

### Duplicate listings keep appearing

The dedup check is based on the listing's internal source ID. If the same job is posted on multiple boards, it will appear once per source. This is expected — each occurrence may have slightly different content.

If you're seeing the exact same listing appear twice, check if you have the same source enabled twice under different configurations. That shouldn't be possible via the UI, but verify in `config/providers.json`.

---

## Web UI Issues

### "403 Forbidden" when saving settings from another device on the network

Job Matcher uses an Origin-based CSRF guard. State-mutating requests (POST/PUT/PATCH/DELETE) are rejected unless the `Origin` or `Referer` header resolves to a private/LAN address (localhost, RFC 1918 ranges, link-local). Public IP origins are always blocked.

If you are accessing the UI from another device on your local network (e.g. your phone on the same Wi-Fi), the guard should allow it automatically — LAN addresses fall in the RFC 1918 private range (`192.168.x.x`, `10.x.x.x`, `172.16–31.x.x`). If requests are still rejected, confirm the browser is sending an `Origin` header that matches your machine's LAN IP. There is no configurable allowlist — the guard is implemented at the IP-privacy level.

---

### The feed is empty but the database has listings

Check the score threshold. Open **Settings → General** (or `config/config.json`) and look at `scoring.threshold`. Listings scored below this value are hidden from the feed, not deleted.

Lower the threshold temporarily to `5.0` to see all stored listings.

---

### Changes to profile.json don't seem to affect scores

Previously scored listings are **not** automatically re-scored when you edit `profile.json`. Run:

```powershell
python ingest.py --rescore
```

This re-evaluates every listing in the database against your updated profile.

---

### The Settings page shows a blank API key after saving

This is expected for password fields — the value is stored, but it's never echoed back to the browser for security. If you click **Validate Keys** and see a green badge, the key is present and working.

---

### The web UI isn't loading

1. Confirm `app.py` is running — open a terminal and run `python app.py`
2. Check the port — the app serves on port 5000 by default
3. If you're using Docker, check container status:
   ```bash
   docker compose -p job-matcher-pr-prod ps
   docker compose -p job-matcher-pr-prod logs web
   ```

---

## Provider / Key Issues

### "Invalid API key" on Validate Keys

- Double-check the key was copied completely — some dashboards truncate long keys in the UI
- Confirm the key hasn't been rotated or deleted in the provider's dashboard
- For Anthropic: confirm you've added billing credits — keys without credits return 401

### "Unknown model" on Validate Keys

The model ID you entered doesn't exist or has been deprecated. Go to **Settings → LLM Providers** and select from the autocomplete list, or check the provider's documentation for the current model IDs.

For Anthropic, current valid IDs include:
- `claude-haiku-4-5-20251001`
- `claude-sonnet-4-5`
- `claude-sonnet-4-6`
- `claude-opus-4-6`

See [[LLM Provider Setup]] for the full current list.

---

## Scheduled Ingest Issues (Docker)

### The scheduled ingest doesn't seem to run

Common causes:
- The Ofelia scheduler container isn't running — check with `docker compose -p job-matcher-pr-prod ps` and confirm the `scheduler` service is `Up`
- Docker socket permissions — Ofelia needs read access to `/var/run/docker.sock`. Check the scheduler logs: `docker compose -p job-matcher-pr-prod logs scheduler`
- The web container restarted — Ofelia re-discovers containers on the next poll cycle, so a brief gap after restart is normal

To trigger ingest manually and verify it works:

```bash
docker compose -p job-matcher-pr-prod exec web python ingest.py --hours 25
```

---

## Deployment Issues

### "Password authentication failed" after deploy

If containers crash-loop with psycopg2 auth errors but `PGPASSWORD=... psql ...` works from inside the db container, the likely cause is **URL-unsafe characters in `POSTGRES_PASSWORD`** breaking the `DATABASE_URL` URI.

The `web` container builds `postgresql://user:password@db:5432/...` from env vars. Characters like `!`, `@`, `?`, `/`, `#`, `:`, and `%` have special meaning in URIs and can silently corrupt the parsed password even when the raw string looks correct in `docker compose config` output.

**Fix:**

1. Choose a password using only URL-safe characters (alphanumerics plus `-` `_` `.` `~`), OR URL-encode the special characters.
2. Update the password in Postgres:
   ```bash
   docker compose -p job-matcher-pr-prod --env-file .env.prod -f docker-compose.prod.yml \
     exec db psql -U "$POSTGRES_USER" -d postgres \
     -c "ALTER USER <user> WITH PASSWORD '<new-url-safe-password>';"
   ```
3. Update `.env.prod` with the new `POSTGRES_PASSWORD`.
4. Force-recreate the web stack:
   ```bash
   docker compose -p job-matcher-pr-prod --env-file .env.prod -f docker-compose.prod.yml \
     up -d --force-recreate web scheduler
   ```

Note: `POSTGRES_PASSWORD` is only read by the postgres image on **first initialization** of the data volume. Changing the env-file value alone won't update an existing database — you must `ALTER USER` as shown above.

---

### `docker compose ps` returns an empty table

If running `docker compose ps` against a deployed stack returns nothing, you likely forgot the `--env-file` or `-f` flags. Compose silently returns empty results instead of erroring when required variables can't resolve.

Always include both flags with absolute paths (or run from the directory containing the compose file):

```bash
cd /opt/job-matcher-pr
docker compose -p job-matcher-pr-prod --env-file .env.prod -f docker-compose.prod.yml ps
```

---

### `deploy-prod` GitHub Action fails at preflight

The `deploy-prod` job runs a preflight `docker compose config` plus a `grep changeme_` check against the live `/opt/job-matcher-pr/.env.prod` on the server. It fails the workflow if:

- The live `.env.prod` is missing a field required by the updated `.env.prod.example` (schema drift)
- Any `changeme_*` placeholders remain unedited
- Compose interpolation can't resolve a variable

**Fix:** on your workstation, run `scripts/deploy-remote-linux.sh` to sync the live env file schema to match `.env.prod.example`, then re-run the failed workflow. The script will prompt before overwriting the live file.

---

## Getting More Help

If none of the above resolves your issue:

1. Run `python ingest.py` in a terminal and copy the full output
2. Check the database — connect to PostgreSQL (`docker compose -p job-matcher-pr-prod exec db psql -U $POSTGRES_USER jobmatcher_prod`) and look at rows where `seen=0` (score failed) or `score` is null
3. Open an issue at [github.com/cbeaulieu-gt/job-matcher-pr/issues](https://github.com/cbeaulieu-gt/job-matcher-pr/issues) with the ingest output and your `config/config.json` (with credentials removed)
