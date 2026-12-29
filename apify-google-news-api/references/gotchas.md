# Gotchas: Google News API (johnvc/GoogleNewsAPI)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event. At the time of writing: a $0.002 one-time setup fee per run, plus $0.008 per page of results processed on the free tier (volume discounts bring the page fee to about $0.0078), plus negligible per-result and per-start fees. Confirm the live price on the Store card or with `apify actors info "johnvc/GoogleNewsAPI" --json` (look at `pricingInfo`).

Estimate before running: cost is about $0.002 + (number of queries times `max_pages` times the per-page price). One page is roughly 10 articles.

- 1 page (about 10 articles): about $0.01.
- 5 pages (about 50 articles): about $0.04.
- 10 pages (about 100 articles): about $0.08.
- 10 queries at 10 pages each (about 1,000 articles): about $0.80.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

`max_pages` caps the cost per query. `max_pages: 0` means "fetch all available pages", up to 30 per query (about $0.24 each); never send 0 unless the user explicitly wants everything and has confirmed the cost.

The setup fee is charged per run, so one 5-page run is cheaper than five 1-page runs for the same volume. Several searches can share a run too: put them in `queries` and the setup fee is charged once. Batch pages and queries into one run when the task allows.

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

- Send `q`, `queries`, or both. Each query is searched separately with the same settings, and its text is in `search_parameters.q` on every dataset item.
- Output is one dataset item per page of each query, not per article. Flatten `news_results` across items for a per-article table.
- Article fields seen in live runs: `position`, `title`, `link`, `source`, `snippet`, `date`. No article body, no author, no image URL.
- `date` is a relative string ("2 hours ago", "1 day ago"); convert to timestamps client-side using `search_timestamp` as the reference point.
- Dedupe on `link`; `position` restarts on every page.
- `filter: "1"` collapses duplicate coverage of the same story across outlets; leave at `"0"` when you want every outlet's version.
