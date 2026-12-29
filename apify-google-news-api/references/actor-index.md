# Actor index: Google News API

The primary Actor for this skill, plus the news and search Actors worth chaining when a task needs more than headlines. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Google News | Search news for one or more queries and get structured articles | `johnvc/GoogleNewsAPI` | community | Pay per page (about 10 articles per page) plus a per-run setup fee. Inputs: `q` or `queries` (at least one), `location`, `gl`, `hl`, `lr`, `google_domain`, `safe`, `nfpr`, `filter`, `max_pages`. One dataset item per page; flatten `news_results` for per-article rows. |

## Chain with other news and search Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Discussion threads and forum chatter on the same topic | `johnvc/google-forums-search-api` | Pairs headlines with community sentiment. |
| How AI answers summarize the topic | `johnvc/Google-AI-Overview-API` | Feed the same `q` in to compare AI framing with press coverage. |
| General web results beyond news | `johnvc/DuckDuckGoSEOScraper` | Same query, full-web SERP instead of the news vertical. |
| Company financials behind a business story | `johnvc/google-finance-api` | Look up tickers named in `news_results` titles. |

## How to extend

1. Search candidates: `apify actors search "google news" --json --limit 20`
2. Fetch the input schema: `apify actors info "johnvc/GoogleNewsAPI" --input --json`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
