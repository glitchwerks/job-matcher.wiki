# LLM Provider Setup

Job Matcher uses a large language model to score every listing against your profile. You can use any combination of Anthropic, OpenAI, or Google Gemini — each requires a separate API key.

---

## Supported Providers

| Provider | Default model | Cheapest model | Free tier |
|---|---|---|---|
| **Anthropic** | `claude-haiku-4-5-20251001` | `claude-haiku-4-5-20251001` | No (paid credits required) |
| **OpenAI** | `gpt-4o-mini` | `gpt-4o-mini` | No (paid credits required) |
| **Google Gemini** | `gemini-1.5-flash` | `gemini-1.5-flash` | Yes (generous free tier) |

---

## Getting an API Key

### Anthropic

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign in or create an account
3. Navigate to **API Keys** in the left sidebar
4. Click **Create Key**, give it a name, copy the value
5. Add billing credits under **Billing** — a minimum amount is required before the API activates

### OpenAI

1. Go to [platform.openai.com](https://platform.openai.com)
2. Sign in or create an account
3. Navigate to **API Keys** in the left sidebar
4. Click **Create new secret key**, copy the value
5. Add a payment method under **Billing** — usage is billed monthly

### Google Gemini

1. Go to [aistudio.google.com](https://aistudio.google.com)
2. Sign in with a Google account
3. Click **Get API key** → **Create API key**
4. Copy the generated key

Gemini has a free tier with rate limits (e.g. 15 requests/minute on Flash). For most ingest runs this is sufficient.

---

## Configuring Providers in Settings

Go to **Settings → LLM Providers** and enter your key and model for each provider you want to use.

1. Paste the API key into the **API Key** field
2. Enter or select a **Model ID** from the autocomplete list
3. Click **Save**
4. Click **Validate Keys** to test the key against the API — the status badge updates to ✅ or ❌

You only need to configure one provider. The others remain inactive until you add a key.

---

## Model Options

### Anthropic

| Model | Speed | Cost (per 1M tokens) | Best for |
|---|---|---|---|
| `claude-haiku-4-5-20251001` | Fast | ~$0.80 in / $4.00 out | Default — cheapest, accurate |
| `claude-sonnet-4-5` | Medium | ~$3.00 in / $15.00 out | Higher accuracy, slower |
| `claude-sonnet-4-6` | Medium | ~$3.00 in / $15.00 out | Latest Sonnet generation |
| `claude-opus-4-6` | Slow | ~$15.00 in / $75.00 out | Highest quality, most expensive |

### OpenAI

| Model | Speed | Cost (per 1M tokens) | Best for |
|---|---|---|---|
| `gpt-4o-mini` | Fast | ~$0.15 in / $0.60 out | Default — cheapest GPT option |
| `gpt-4o` | Medium | ~$2.50 in / $10.00 out | Higher quality analysis |

### Google Gemini

| Model | Speed | Cost (per 1M tokens) | Best for |
|---|---|---|---|
| `gemini-1.5-flash` | Fast | ~$0.075 in / $0.30 out | Default — cheapest overall |
| `gemini-1.5-pro` | Slower | ~$3.50 in / $10.50 out | Higher quality |

**Recommendation:** Start with `claude-haiku-4-5-20251001` or `gemini-1.5-flash`. Both score accurately at low cost. A typical run of 30–50 listings costs under $0.01.

---

## Provider Fallback Chain

If you configure multiple providers, Job Matcher will try them in order when one fails. You can control the order by dragging providers up or down in **Settings → LLM Providers**.

Fallback behaviour:
- **Authentication failure (401/403)** — the provider is removed from the chain for the rest of that run
- **Transient failure** — the current listing is skipped with that provider; the next listing will try again
- If all providers fail for a listing, it is stored in the database with `seen=0` and will be retried on the next ingest run

---

## Cost Tracking

The **Stats page** (`/stats`) shows cumulative token usage and estimated API cost broken down by day and model. Costs are calculated using the pricing table built into each provider. Actual costs may vary slightly — always check your provider's billing dashboard for authoritative figures.

---

## Using Environment Variables Instead of the UI

If you prefer not to store credentials in `config/providers.json`, you can pass keys via environment variables. The app reads these as a fallback when `providers.json` is absent or has empty keys:

```powershell
$env:ANTHROPIC_API_KEY = "sk-ant-..."
$env:OPENAI_API_KEY    = "sk-..."
$env:GOOGLE_API_KEY    = "AIza..."
python ingest.py
```

The env-var path does not support model selection or provider ordering — it uses the default model for each provider. The Settings UI and `config/providers.json` are the recommended approach for persistent configuration.
