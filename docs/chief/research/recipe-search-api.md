# Recipe web-search API options (researched 2026-12-13)

Question: which web search API can a small public Node/Express-on-Vercel app use to find real recipe pages for queries like "chicken quick dinner recipe", at ~100 users, ~5 searches/user/day, with caching, no paid subscription (free tier or pay-per-use with hard cap).

Load: 100 x 5 x 30 = 15,000 searches/month worst case. With caching (assume 30-50% hit) ~7,500-10,500 upstream calls/month. Unverified assumption: cache hit rate. "Show me others" may add calls.

## Comparison

| Option | Free quota | Price beyond | Restrict to sites | Cache/display ToS | Signup |
|---|---|---|---|---|---|
| Google Custom Search JSON API | n/a: closed to new customers | n/a | n/a | n/a | Closed |
| Bing Search API | n/a: retired | n/a | n/a | n/a | Gone |
| Brave Search | $5 credit/month (~1,000 searches); no standalone free plan | $5 / 1,000 | Goggles (listed on pricing page); `site:` operator unverified | No caching without custom plan | Credit card required |
| Tavily | 1,000 credits/month | $0.008/credit (PAYG) | `include_domains` (max 300), `restrict` mode | Unverified (ToS not read) | No card for free plan |
| Exa | $10 credit/month (up to 2,500 Lite searches) | $4/1k (lite/instant), $7/1k (auto/fast) | `includeDomains`, wildcards, path prefixes (up to 1,200) | Unverified (ToS not read) | No payment method for free |
| Serper.dev | 2,500 free queries at signup | $50 prepaid = 50k credits ($1/1k); credits expire in 6 months | Google `site:` in query (unverified on page) | Unverified (ToS not read) | No card for free queries |
| Kagi Search API | none stated | $12 / 1,000 | Unverified | Unverified | Pay-per-use, prepay + spending cap |
| SearXNG self-host | free software | hosting cost | engine-level `site:` (unverified) | n/a (upstream engines' terms) | Not workable on Vercel (needs Valkey + stable server; upstream blocks) |
| Claude API web search tool | none | $10 / 1,000 searches + tokens | `allowed_domains` | Must show citations to source when displaying outputs | Anthropic API key |
| Recipe-specific search API | none found | | | | Not found; not exhaustively searched (unverified) |

## Findings by source

### Google Custom Search JSON API: dead end
- "Closed to new customers"; existing customers must migrate by January 1, 2027. Suggested alternative is Vertex AI Search (up to 50 domains). Free tier was 100 queries/day, then $5/1k. https://developers.google.com/custom-search/v1/overview
- Vertex AI Search not researched (unverified fit; likely cloud-billing setup).

### Bing: dead end
- Retired August 11, 2025; no new signups. Replacement is "Grounding with Bing Search" inside Azure AI Agents (not a raw search API). https://learn.microsoft.com/en-us/lifecycle/announcements/bing-search-api-retirement

### Brave Search API
- Search plan $5/1,000 requests, $5 free credit/month, 50 QPS; includes Goggles and schema-enriched results; card required to prevent abuse; prepaid credits, not subscription. https://brave.com/search/api/
- Page header also says "up to $20 in free calls every month" while plans list $5; page does not explain. https://brave.com/search/api/
- ToS: may not "store, cache, or create a database of Search Results" except transient storage needed to operate the app (Sec 4(b)(i)). Attribution optional ("POWERED BY BRAVE") per ToS Sec 5(d). https://api-dashboard.search.brave.com/documentation/resources/terms-of-service
  - Pricing page says storing results needs a custom plan. https://brave.com/search/api/
  - Implication: result caching, central to cost control here, conflicts with ToS. Caching only the final parsed recipe from the source site (not Brave's results) may be defensible; unverified, legal judgement.
- Free standalone plan removed Feb 12, 2026; replaced with $5 monthly credit; one secondary source says credit requires public attribution of Brave (unverified). https://agentdeals.dev/vendor/brave-search-api , https://www.implicator.ai/brave-drops-free-search-api-tier-puts-all-developers-on-metered-billing/ (secondary)
- Spend cap: secondary source suggests dashboard has a usage limit (unverified). https://byoklist.com/guides/brave-search-api-key (secondary)

### Tavily
- Researcher plan: 1,000 credits/month, no card; PAYG $0.008/credit. https://tavily.com/pricing
- Basic search = 1 credit, advanced = 2. https://docs.tavily.com/documentation/api-credits
- `include_domains` (max 300; default mode `restrict`, or `prefer`), `max_results` 0-20 (default 10). https://docs.tavily.com/documentation/api-reference/endpoint/search
- PAYG cost beyond free: $8/1k basic searches.
- Caching ToS not read.

### Exa
- Starter: $10 credit (up to 2,500 Lite searches), resets monthly on the 1st, no payment method needed. https://exa.ai/pricing
- /search lite/instant $4/1k; auto/fast $7/1k; each base price covers 10 results. https://exa.ai/pricing
- `includeDomains` up to 1,200 entries, hostnames, path prefixes, wildcard subdomains. https://exa.ai/docs/reference/search
- Neural search suits "spicy pork korean recipe" style queries (unverified claim on quality; test).
- Caching ToS not read.
- Hard cap is built in: free balance with no card means it just stops.

### Serper.dev
- 2,500 free queries on signup, no card. https://serper.dev/
- Prepaid: $50 = 50k credits ($1/1k); no subscription; credits valid 6 months; queries stop at zero balance (natural hard cap). https://serper.dev/pricing (fetched via https://serper.dev/#pricing)
- It returns Google results (`site:` filtering is a Google feature; not confirmed on Serper page). Terms not read; legal standing of third-party Google SERP resale is unverified.

### Kagi
- Search API $12/1,000, pay-per-use, prepay and spending cap available, invoiced at $100 or month-end. https://kagi.com/api/pricing , https://help.kagi.com/kagi/api/overview.html
- No free credit stated; most expensive per query of the paid options. Access terms/invite status unverified.

### SearXNG self-host
- Bot limiter needs a Valkey database and correct X-Forwarded-For; upstream engines may CAPTCHA/block instances. Docs say nothing about Vercel. https://docs.searxng.org/admin/searx.limiter.html
- Needs a separate always-on host; contradicts "no new hosting". Rejected.

### Claude API web search tool
- Viable technically: `allowed_domains` supported, `max_uses` caps searches per turn. https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool
- $10 per 1,000 searches plus standard token cost (results count as input tokens); failed searches not billed. Same page.
- When displaying outputs to end users, citations to source must be included. Same page.
- Returns encrypted content to pass back, citations of up to 150 chars; it is built for answering, not returning a clean list of URLs. You'd also pay tokens. Costliest per useful search, but it can search and rank in one call (the vision's "AI only to search/rank").

## Cost estimate at 100 users (monthly)

Scenarios: low = 7,500 upstream calls (50% cache hit on 15k); high = 15,000 (no caching). Excludes any LLM ranking cost.

| Option | 7,500/mo | 15,000/mo |
|---|---|---|
| Exa Lite ($4/1k, $10 free/mo) | ~$20 | ~$50 |
| Brave ($5/1k, $5 credit) | ~$32 | ~$70 |
| Tavily (1k free, $8/1k) | ~$52 | ~$112 |
| Serper ($1/1k, prepay $50 per 50k, 6 mo) | ~$7.50 | ~$15 |
| Kagi ($12/1k) | ~$90 | ~$180 |
| Claude web search ($10/1k + tokens) | ~$75+ | ~$150+ |

Realistic early traffic: 100 signups will not all search daily; expect a small fraction of the above. At ~1,000-2,500 calls/month, Exa free ($10/mo) or Tavily/Brave free credit cover it at $0. (Estimate, not measured.)

## Ranking

1. **Exa**: free credit with no card, resets monthly, built-in hard cap (balance runs out), domain include lists (could whitelist known recipe sites that publish schema.org Recipe), Lite $4/1k. Free covers prototype and early users. Verify ToS on caching before relying on it.
2. **Serper**: cheapest at scale ($1/1k) and prepaid so capped, but resells Google results (ToS/legal unverified). Good fallback if volume grows.
3. **Tavily**: easy `include_domains`, 1,000 free/month, no card; PAYG ($8/1k) gets expensive.
4. **Brave**: good results but ToS forbids caching, card required, no free plan; poor fit with the caching plan.
5. **Claude web search**: simplest if the app already calls Claude, but $10/1k plus tokens; use only if ranking and searching is wanted in one call.
Rejected: Google CSE and Bing (closed), Kagi (cost), SearXNG (hosting).

## Recommendation / next checks
- Prototype on Exa free with `includeDomains` limited to a curated list of recipe sites; test the two sample queries for quality.
- Read Exa ToS for caching/display rights before launch (not verified here).
- Add per-user daily search cap and result cache (by normalized query) on the server regardless of vendor.
- Related open items: research/recipe-page-coverage.md, research/recipe-display-rights.md.
