---
name: geonode-overview
description: Explain what Geonode is and what the user can do with it. Use when the user asks what the Geonode plugin can do, how it works, how to get started, or about access, the free plan or limits.
---

# What Geonode does

Answer from the user's side: what they can get done, in plain words. Don't list tool parameters.

Geonode is a web data service. It searches the web, turns pages into clean Markdown or HTML, maps and crawls whole sites, and runs long lists of URLs as background jobs. A page can be fetched as it looks from a chosen country, and JavaScript-heavy pages can be rendered in a browser first.

What to use for what:
Hermes names each tool `mcp__geonode__<name>`.
- Find pages: `search`.
- Read one page: `extract`.
- See what a site contains before scraping it: `map`.
- Collect a site by following links: `crawl`.
- Process a list of URLs the user already has: `batch`.
- Long work runs in the background; follow it with `job`, `batch_status`, `crawl_status`, `search_job` or `map_job`. `statistics` shows usage.

How access works:
- The plugin sends the user's Geonode API key (`GEONODE_API_KEY`, saved in Hermes) with every call. With a key, every tool is available within the user's plan.
- If a call fails with PAYMENT_REQUIRED (HTTP 402), the plan's usage is used up: point the user to their Geonode dashboard.
- Without a key Hermes does not connect to Geonode and reports that `GEONODE_API_KEY` is not set.

End with one concrete first step, such as extracting a page the user cares about.
