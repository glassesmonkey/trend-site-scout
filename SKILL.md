---
name: trend-site-scout
description: Scout active Google Trends search terms across multiple countries and evaluate whether they are suitable for tool-first SEO sites. Use when the user asks to find 24-hour active trends, discover new site ideas from trends, screen keywords for VAST potential, or produce a Markdown report of trend-based SEO opportunities.
---

# Trend Site Scout

## Purpose

Find currently active search trends, reject noise aggressively, and surface only trend terms that could become useful tool-first SEO pages. Optimize for practical site opportunities, not for news coverage or viral curiosity.

Default to a thin, evidence-led workflow: understand the trend, judge the user's search intent, decide whether a useful page/tool can satisfy that intent, and stop when the report is decision-ready.

## Defaults

- Countries: US, JP, DE, GB, BR, ID, FR, IT, AU.
- Time window: past 24 hours.
- Trend status: active only.
- Report language: Chinese, while preserving original keywords.
- Report path: `reports/trend-site-scout-YYYY-MM-DD.md`.
- Scoring: VAST, 0-2 per dimension, max 8. Read `references/vast-rubric.md` before scoring.
- Report format: use `assets/report-template.md` as the output contract.

## Data Collection

Use `trendspy` as the default source for trend keywords. Use the PyPI package `trendspy`, not `trendspy-lite`.

Recommended retrieval shape:

```python
from trendspy import Trends

proxy = {"http": "http://127.0.0.1:7890", "https": "http://127.0.0.1:7890"}

tr = Trends(language="en", request_delay=1, max_retries=2)
trends = tr.trending_now(geo="DE", language="de", hours=24, num_news=0)
active = [t for t in trends if not t.is_trend_finished]
```

If direct Google access times out or fails, retry the same `trendspy` request with `proxy=proxy`. If `trendspy` still fails, use another collection route only as a fallback: Google Trends page/network inspection, raw Trends RPC, browser automation, or search. Clearly note fallback data-source uncertainty in the report.

Process all active terms from each selected country. Do not cap the country list unless the user explicitly asks.

## Screening Workflow

1. Gather active terms per country.
2. Normalize each record to: country, keyword, search volume, growth, related terms, start time/status, source.
3. Do a fast reject pass for obvious non-site opportunities.
4. For unclear terms that might pass, do lightweight web confirmation from 1-3 sources. Confirm meaning and why people are searching, not every detail.
5. Score each plausible term with VAST.
6. Output a main candidate table, a watchlist table, and an appendix by country.

Do not over-invest in terms that fail the basic product test. If a term cannot plausibly become a generator, checker, calculator, database, tracker, comparison, simulator, template, or ranking page, reject it even if the traffic is high.

## Decision Rules

- Recommend only conservative candidates: VAST score 7-8 and no hard reject.
- Mark as watchlist: VAST score 5-6, or high potential with unresolved uncertainty.
- Reject: VAST score 0-4, any hard reject, or no credible tool-first page.

Hard reject examples:

- Pure sports match/result terms.
- Celebrity gossip, entertainment news, one-off breaking news, meme-only topics.
- Medical, legal, financial investment, privacy/security topics with high trust barriers.
- Simple facts that Google or an official page can fully answer.
- Topics that can only support articles, not tools.

## Reporting Standards

Keep the report useful for deciding what to build. Every recommended candidate needs:

- A plain-language explanation of the term.
- The search intent users likely have.
- A concrete page/tool shape.
- A concise reason it passes VAST.
- Any uncertainty or evidence gap.

Do not present raw trend volume as proof of opportunity. A high-volume keyword with weak search intent or no toolability should be rejected.
