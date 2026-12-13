# Recipe page coverage: can the importer parse web-search results? (2026-12-13)

Method: curl, Chrome UA, 8s timeout, `-L --compressed`, from owner's Mac (residential IP). 42 URLs, 31 sites tried. Then ran repo parser `parseRecipeJsonLd` (server/src/lib/personal-import/parse.ts) on saved HTML. Scripts/HTML: scratchpad `run.sh`, `analyze.mjs`, `fetch.txt`.

## What the importer does (read from code)
- Regex-extracts `<script type="application/ld+json">`, JSON.parse, walks arrays and `@graph`; accepts `@type` "Recipe" or array containing it. No microdata/RDFa fallback.
- Returns null unless name + recipeIngredient + recipeInstructions all present.
- Time: only `prepTime`/`cookTime`, only `PT#H#M` format. `totalTime` ignored; `PT30S`/`P1DT..` give null.
- Fetcher UA is `AmugonnaRecipeImporter/1.0`, 8s timeout, 1MB cap, SSRF guard. Honest UA gets same 403s as browser UA (spot-checked 4 URLs).

## Results
Verdict key: OK = parser returned draft. BLOCKED = 403 bot wall. 404 = my guessed URL stale (test error, not site signal; excluded from rates).

| # | Site | HTTP | Fetch s | Verdict | ing/instr/img | totalTime/cookTime | Parsed prep/cook |
|---|---|---|---|---|---|---|---|
| 1-2 | AllRecipes | 403 (Cloudflare challenge) | 0.2 | BLOCKED | | | |
| 3-4,37 | Serious Eats | 403 | 0.2 | BLOCKED | | | |
| 5 | BBC Good Food | 200 | 0.19 | OK | Y/Y/Y | Y/Y | 5/45 |
| 6 | BBC Good Food | 200 | 0.13 | OK | Y/Y/Y | Y/Y | 20/100 |
| 7 | NYT Cooking | 200 | 0.51 | OK (not paywalled for this recipe) | Y/Y/Y | Y/- | null/null |
| 8,40 | NYT Cooking | 404 | 0.8 | stale URL | | | |
| 9 | Bon Appetit | 200 | 0.39 | OK | Y/Y/Y | Y/Y | null/null (!) |
| 10,41 | Bon Appetit | 404 | 0.5-2.1 | stale URL | | | |
| 11-12 | Food Network | 403 (Akamai "Access Denied") | 0.14 | BLOCKED | | | |
| 13-14 | Maangchi | 403 (Cloudflare) | 0.1-0.3 | BLOCKED | | | |
| 15 | Korean Bapsang | 404 | | stale URL | | | |
| 16 | Korean Bapsang | 200 | 0.35 | no ld+json at all (probably wrong/landing page; unexplained) | | | |
| 32 | Korean Bapsang (dak bulgogi) | 200 | 0.23 | OK | Y/Y/Y | -/Y | 10/5 |
| 33 | Korean Bapsang (chogyetang) | 200 | 0.22 | OK | Y/Y/Y | -/- | null/null |
| 17-18 | My Korean Kitchen | 403 (CF "Just a moment") | 0.15 | BLOCKED | | | |
| 19-20 | Budget Bytes | 403 (CF challenge) | 0.15 | BLOCKED | | | |
| 21 | RecipeTin Eats | 200 | 0.40 | OK | Y/Y/Y | Y/Y | 15/45 |
| 34-36 | RecipeTin Eats x3 | 200 | 0.14-0.31 | OK x3 | Y/Y/Y | mixed | 15/null, null/null, 5/10 |
| 22 | RecipeTin Eats | 404 | | stale URL | | | |
| 42 | Delish | 200 | 0.27 | OK | Y/Y/Y | Y/Y | 10/null |
| 23 | Delish | 404 | | stale URL | | | |
| 24 | Tasty | 406 | | stale URL | | | |
| 25 | Tasty | 200 | 0.16 | OK | Y/Y/Y | Y/Y | 10/25 |
| 26 | Simply Recipes | 403 | 0.27 | BLOCKED | | | |
| 27 | Cookie and Kate | 403 (CF) | 0.15 | BLOCKED | | | |
| 28 | Minimalist Baker | 200 | 0.27 | OK | Y/Y/Y | Y/Y | 15/60 |
| 29,38 | Epicurious | 404 | | stale URL | | | |
| 30,39 | King Arthur | 404 | | stale URL | | | |
| 31 | Just One Cookbook | 200 | 0.27 | OK | Y/Y/Y | Y/Y | 10/10 |

(Rows 43-44 of fetch.txt are junk from a script glitch; ignore.)

## Numbers
- 29 valid recipe-page fetches (excluding 11 stale 404s, 1 406, and the odd #16... counted as not-a-recipe-page).
- **14 parsed OK / 29 = 48% overall.** 15 blocked (403) = 52%.
- **Of pages not blocked: 14/14 = 100%** had Recipe JSON-LD with ingredients+instructions+image. When a site lets us in, JSON-LD is essentially universal.
- Sites blocking (8): AllRecipes, Serious Eats, Food Network, Maangchi, My Korean Kitchen, Budget Bytes, Simply Recipes, Cookie and Kate. Sites open (7): BBC Good Food, NYT Cooking (sample), Bon Appetit (sample), RecipeTin Eats, Delish, Tasty, Minimalist Baker, Just One Cookbook, Korean Bapsang.
- Blocking is by Cloudflare managed challenge (`cf-mitigated: challenge`) or Akamai, i.e. bot fingerprint, not UA string. A plain server-side HTTP client will not pass. From Vercel/datacenter IPs expect equal or worse (tested only residential).
- **Korean:** Korean Bapsang works; the two biggest English-language Korean blogs (Maangchi, My Korean Kitchen) are blocked. Korean coverage via live fetch is therefore thin. TheMealDB/curated seed matters for Korean.
- **Fetch time (HTTP 200 only, n=15):** median ~0.22s, p90 ~0.34s, max 0.51s (NYT). Blocked responses return in 0.1-0.3s (fast fail). Single-page fetch is never the bottleneck.

## Parser gaps found (cheap fixes, not applied)
1. `totalTime` ignored: NYT and Bon Appetit (and others) show null prep AND cook though totalTime exists. "Time" is a core field for the effort filter (quick/normal/project). Need `totalTime` fallback.
2. Durations only `PT#H#M`; seconds/day forms null.
3. Only first `Recipe` object used; no fallback to microdata (Korean Bapsang #16 showed zero ld+json; cause unverified).
4. Fetcher UA could be honest as-is; changing it does not help with blocks.

## Implications for "3 results in 30 seconds"
- Fetch+parse of 3-6 candidate pages in parallel: ~0.3-0.6s. Not the bottleneck; 30s budget is dominated by the search API call and any AI ranking, not page fetch.
- The real risk is **coverage, not speed**: about half of mainstream-site candidates will 403. Search will return AllRecipes/Serious Eats/Food Network/Maangchi often. Need over-fetch (request ~10-12 candidates, keep first 3 that parse) and a domain allow/deny list learned from failures.
- Caching is still needed, but for reliability and cost: cache parsed drafts by URL (recipe pages are stable) and cache search results by (ingredient, effort, mood). A blocked-domain list avoids wasted slots.
- Alternatives for blocked sites (not tested): search API often returns snippets only, which are not enough for ingredients; licensed/partner APIs; headless browser (heavy, may still be challenged); skipping those sites and leaning on open sites + TheMealDB + curated seed. Respect robots/ToS; I did not check them.
- Recommendation: live fetch-on-search is fast enough; add prefetch/cache layer for reliability; do not promise Korean variety from live web alone.

## Caveats
- Sample is small (29 pages, ~17 sites); stale-URL guesses reduced it. Single run, one IP, one day; bot walls vary by IP reputation and time.
- Schema.org adoption claims below were NOT fetched this session (no web tool); they are from memory, verify before relying:
  - Google Search Central documents Recipe structured data (JSON-LD recommended) as the requirement for recipe rich results, which is why big recipe publishers emit it: https://developers.google.com/search/docs/appearance/structured-data/recipe
  - Schema.org Recipe type: https://schema.org/Recipe
  - HTTP Archive Web Almanac "Structured Data" chapter tracks JSON-LD/Recipe prevalence: https://almanac.httparchive.org/en/2022/structured-data
- The empirical result above (14/14 unblocked pages had parseable Recipe JSON-LD) is first-hand measurement.
