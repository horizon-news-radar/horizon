<div align="center">
<h1>🌅 Horizon</h1>

<p><strong>Enjoy the News itself. Leave others to Horizon</strong></p>

📡 Your own AI-powered news radar. Generates daily briefings in English & Chinese. | 构建你专属的 AI 新闻雷达

</div>

## Screenshots

<table>
<tr>
<td width="50%">
<p align="center"><strong>Ranked Daily Briefing</strong></p>
<img src="docs/assets/overview_en.png" alt="Daily Overview" />
</td>
<td width="50%">
<p align="center"><strong>Context, Summary & Discussion</strong></p>
<img src="docs/assets/one_news_en.png" alt="News Detail" />
</td>
</tr>
</table>

<details>
<summary><strong>More Screenshots</strong></summary>
<br>
<table>
<tr>
<td width="50%" valign="top">
<p align="center"><strong>Terminal Output</strong></p>
<img src="docs/assets/terminal_log.png" alt="Terminal Output" />
</td>
<td width="50%" valign="top">
<p align="center"><strong>Feishu Notification</strong></p>
<img src="docs/assets/feishu_en.png" alt="Feishu Notification" />
</td>
</tr>
<tr>
<td width="50%" valign="top">
<p align="center"><strong>Email Delivery</strong></p>
<img src="docs/assets/email.png" alt="Email Delivery" />
</td>
<td width="50%" valign="top">
<p align="center"><strong>WeChat Delivery</strong></p>
<img src="docs/assets/wechat.jpg" alt="Horizon briefing header, overview, and details in WeChat" />
</td>
</tr>
</table>
</details>

## What's New

<!-- whats-new:start -->
- **v2.0.0: Custom Profiles**
<!-- whats-new:end -->

## Why Horizon?

Good reads are scattered across feeds, forums, and timelines, while your attention is finite. Horizon collects, filters, and deduplicates them, then brings the worthwhile ones to you with context and community discussion.

Your taste shapes both what you read and what you want out of it. Breaking news calls for "why it matters"; an engineering deep dive calls for "what I can use." Horizon's **Processing Profiles** give each kind of content its own scoring rubric and output structure, so your daily briefing reads like it was handpicked for you.

- **📡 Bring Your Sources Together** — Follow RSS, Hacker News, Reddit, Telegram, X, GitHub, financial news, and more in one place.
- **🎯 Decide What's Worth Reading** — Define custom 0–10 rubrics with profiles, set individual score cutoffs, and merge repeated coverage per profile.
- **🧩 Give Every Read the Right Treatment** — Customize summaries, background, solutions, or takeaways with plain Markdown prompts and JSON block definitions.
- **💬 Go Beyond the Headline** — Pull in past-briefing context (`history_search`), web background, and community discussion where they add clarity.
- **⚖️ Make Room for All Your Interests** — Cap total digest length and per-category or per-profile quotas so one noisy topic doesn't crowd out the rest.
- **📬 Read Where You Already Are** — Generate multilingual Markdown briefings, publish to GitHub Pages, or push to email, WeChat, and webhooks.

### One Briefing, Different Ways to Read

A profile is a reusable set of editorial rules: **what belongs, what's worth keeping, and what to write.**

| What you follow | Built-in profile | What you get |
|---|---|---|
| Technology news | `tech-news` | Concrete events and background, with past coverage, impact, and community discussion when useful |
| Engineering deep dives | `tech-blog` | Problem background, solution, and transferable takeaways |
| Financial news | `finance-news` | Market/company summary and background, with direct impact when useful |
| AI creator material | `ai-creator` | Summary, with timely hooks and content angles when useful |
| Flight simulation | `flightsim-news` | Releases and background, with what it means for simmers and community discussion |

Pin a profile to a source, pass a candidate list, or let AI choose automatically. Want your own criteria? Copy a profile folder and edit Markdown—no Python changes required.

## How It Works

![Horizon architecture: ten sources feed a profile-driven pipeline with history and web search tools, delivering to Markdown, Pages, email, WeChat, and webhooks.](docs/assets/architecture.svg)

**Profiles define editorial treatment; `config.json` holds your personal preferences.** Each collected item routes to one profile, goes through scoring, threshold filtering, topic deduplication, and quota balancing, and is then enriched into localized blocks grouped by profile. Run the full pipeline via the CLI, or invoke individual stages from an AI assistant via MCP.

### Supported Sources

| Source | What it fetches | Comments |
|--------|----------------|----------|
| **Hacker News** | Top stories by score | Yes (top N comments) |
| **RSS / Atom** | Any RSS or Atom feed (with optional full-text extraction) | — |
| **Reddit** | Subreddits + user posts | Yes (top N comments) |
| **Telegram** | Public channel messages | — |
| **Twitter / X** | User timelines (Apify or Playwright); keyword searches (Apify only) | Top N replies (Apify only) |
| **GitHub** | User events, repo releases & Trending | — |
| **OpenBB** | Financial company news by watchlist/provider | — |
| **GDELT** | News matching a search query | — |
| **Google News** | News search via RSS | — |

### Delivery Channels

| Channel | What it does |
|---------|--------------|
| **Markdown Archive** | Writes localized daily briefings to `data/summaries/` |
| **GitHub Pages Daily Site** | Copies generated Markdown into `docs/` so GitHub Pages publishes a daily-updated briefing site |
| **Email Subscription** | Sends briefings to subscribers and handles subscribe/unsubscribe mail via SMTP/IMAP |
| **Webhook Notification** | Pushes success or failure cards to Feishu/Lark, DingTalk, Slack, Discord, or custom endpoints |
| **WeChat Notification** | Delivers briefings through iLink Bot after QR login and an initial message from you (WeChat reply limits apply) |

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Horizon-Windows-x64.exe](../../releases) | Run installer → launch Horizon |
| **Linux x64** | [Horizon-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [Horizon-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

## Usage

Run with `uv run horizon [OPTIONS]`.

| Option | Default | Description |
|--------|---------|-------------|
| `--hours N` | `24` | Fetch from last N hours |
| `-d`, `--data-dir PATH` | `data` | State directory (summaries, subscribers, and default `<data-dir>/config.json`) |
| `-c`, `--config PATH` | `<data-dir>/config.json` | Config file path (without changing the state directory) |
| `-l`, `--log-level LEVEL` | `WARNING` | Logging level (`DEBUG`/`INFO`/`WARNING`/`ERROR`/`CRITICAL`) |

Generated briefings are saved to `data/summaries/` (or `<data-dir>/summaries/`). See Configuration Paths for custom path setups. To schedule automated runs with GitHub Actions, configure and rename `.github/workflows/daily-summary.yml.disabled` to `daily-summary.yml`.

<details>
<summary><strong>Manual Configuration & Balanced Digest Example</strong></summary>

Minimal `data/config.json`:

```jsonc
{
  "ai": {
    "provider": "openai",
    "model": "gpt-5.6-sol",
    "api_key_env": "OPENAI_API_KEY"
  },
  "sources": {
    "rss": [
      {
        "name": "Simon Willison",
        "url": "https://simonwillison.net/atom/everything/",
        "profile": "tech-news"
      }
    ]
  },
  "processing": {
    "profiles_dir": "profiles",
    "default_profile": "tech-news",
    "profile_settings": {
      "tech-news": {
        "threshold": 7.0,
        "topic_dedup": true
      }
    }
  }
}
```

- `api_key_env` is the **name** of an environment variable, not the secret itself. Put the real key in `.env` (e.g. `OPENAI_API_KEY=sk-your-key`). For Gemini, set `"provider": "gemini"`, `"model": "gemini-2.0-flash"`, and `"api_key_env": "GOOGLE_API_KEY"`.
- Any string in `data/config.json` can reference environment variables via `${VAR_NAME}` (useful for `ai.base_url`, private RSS URLs, webhook endpoints, or custom headers).
- Set `"profile"` on a source to use it directly, omit it (or set `"auto"`) to match against all profiles, or pass an array like `["tech-news", "finance-news"]` to match among selected candidates.

**Balanced digest quotas (optional):** cap total items and prevent a single high-volume category or profile from dominating the briefing (applied after profile filtering and before enrichment):

```jsonc
{
  "digest": {
    "max_items": 20,
    "category_groups": {
      "ai": {
        "limit": 5,
        "categories": ["ai-news", "ai-tools", "machine-learning"]
      },
      "finance": {
        "limit": 5,
        "categories": ["finance", "business", "equities"]
      }
    },
    "default_group": "other",
    "default_group_limit": 3
  }
}
```

For the full reference, see the Configuration Guide.

</details>

## License

MIT
