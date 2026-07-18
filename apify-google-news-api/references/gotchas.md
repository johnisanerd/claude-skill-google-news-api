# Gotchas: Google News API (johnvc/GoogleNewsAPI)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event. At the time of writing: a $0.02 one-time setup fee per run, plus about $0.01 per page of results processed on the free tier (volume discounts bring the page fee to about $0.0097), plus negligible per-result and per-start fees. Confirm the live price on the Store card or with `apify actors info "johnvc/GoogleNewsAPI" --json --user-agent apify-awesome-skills/apify-google-news-api 2>/dev/null` (look at `pricingInfo`).

Estimate before running: cost is about $0.02 + (`max_pages` times the per-page price). One page is roughly 10 articles.

- 1 page (about 10 articles): about $0.03.
- 5 pages (about 50 articles): about $0.07.
- 10 pages (about 100 articles): about $0.12.
- 100 pages (about 1,000 articles): about $1.02.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

`max_pages` is the hard cost cap. `max_pages: 0` means "fetch all available pages" and removes the cap entirely; never send 0 unless the user explicitly wants everything and has confirmed the open-ended cost.

The setup fee is charged per run, so one 5-page run is cheaper than five 1-page runs for the same volume. Batch pages into one run when the task allows.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Empty dataset | Query too narrow, or no Google News inventory for that topic or location | Broaden the query; drop the location; the setup fee is still charged. |
| Fewer than 10 articles on a page | Google returned fewer results | Expected; check `search_metadata.total_results` for what was available. |
| Results stop before `max_pages` | Google ran out of inventory | Expected; `search_metadata.pagination_limit_reached` is false when the Actor stopped early for lack of results. |
| Wrong-language results | `hl` regional variant sent, or `gl` and `google_domain` mismatch | Use base `hl` codes (`en`, not `en-gb`); align `gl` and `google_domain` with the target market. |
| Input rejected for `nfpr` or `filter` | Sent as integers | They are enum strings: pass `"0"` or `"1"`, not `0` or `1`. |
| Run charged but no articles | Blank search result | The setup fee applies to every run, including zero-result runs; page fees only apply to pages with results. |

## Actor-specific notes

- `q` is the only required input; one query per run, no batch input.
- Output is one dataset item per page, not per article. Flatten `news_results` across items for a per-article table.
- Article fields seen in live runs: `position`, `title`, `link`, `source`, `snippet`, `date`. No article body, no author, no image URL.
- `date` is a relative string ("2 hours ago", "1 day ago"); convert to timestamps client-side using `search_timestamp` as the reference point.
- Dedupe on `link`; `position` restarts on every page.
- `filter: "1"` collapses duplicate coverage of the same story across outlets; leave at `"0"` when you want every outlet's version.
