# Recipe display rights: what a public app may show from third-party recipe pages

Not legal advice. Researched 2026-12-13. Assumption tested: "a public app may show search-found recipes as title, image, time, ingredient list and a source link (not full instructions) without legal risk."

**Verdict:** Mostly holds, with edits. Title + time + ingredient list + prominent link: low risk. Images: low risk only as small thumbnails and only if hotlinked (not stored); medium if copied/stored. Instructions: do not show. "Without legal risk" is too strong: the residual risk is ToS/contract and takedown friction, not copyright in the ingredient list.

## 1. Copyrightability by element

| Element | Protected? | Source |
|---|---|---|
| Bare ingredient list | No | Copyright Office FAQ: "A mere listing of ingredients is not protected under copyright law." https://www.copyright.gov/help/faq/faq-protect.html ; 37 CFR 202.1(a) lists "mere listing of ingredients or contents" as not subject to copyright (https://www.law.cornell.edu/cfr/text/37/202.1; fetch summary only, verify wording) |
| Recipe/formula | Only if it has "substantial literary expression in the form of an explanation or directions", or as a collection (cookbook) | same FAQ |
| Instructions with expressive prose, headnotes, stories | Can be | same FAQ; 7th Cir. left room for recipes "laced" with musings/reminiscences: https://caselaw.findlaw.com/court/us-7th-circuit/1278644.html |
| Functional directions | Not (7th Cir.): ingredient list "cannot be original"; recipes are functional directions | Publications Int'l v. Meredith, 88 F.3d 473 (1996), summarized via https://www.lexology.com/library/detail.aspx?g=3741a5c0-f146-40ab-8f74-21427cd3b673 |
| "Recipes not protected" | 6th Cir. says so flatly | Lambing v. Godiva, 142 F.3d 434 (1998), same Lexology summary |
| Circuit split | 8th Cir. reportedly held a recipe copyrightable | same Lexology summary (secondary; unverified) |
| Photos | Yes, fully | Standard copyright; see Kelly/Perfect 10 below. Food-blog photos and text are copyrighted, recipes themselves generally not: https://ppc.land/recipe-bloggers-warn-googles-ai-recipes-risk-ruining-holiday-meals/ |
| Compilation/selection/arrangement of a site's recipes | Yes (thin) | FAQ above; Meredith (compilation covers manner/order only) |

Could not extract text of Copyright Office Circular 33 (PDF unreadable to the tool); the FAQ and CFR carry the same point.

Takeaway: title (short names are not copyrightable; not verified with a source here), total time (fact), and ingredient list (fact/functional) are the safest. Instructions and descriptions are the expressive parts. Samsung Food drew the same line, see section 5.

## 2. Images: hotlink vs copy

- Thumbnails stored on your server and served to users: Ninth Circuit held search-engine thumbnails fair use because transformative (different function: locating information); but full-size display was infringement. Kelly v. Arriba Soft, 336 F.3d 811 (9th Cir. 2003): https://www.wilmerhale.com/en/insights/publications/thumbnails-fair-use-and-hyperlinks-the-ninth-circuit-breaks-new-ground-in-kelly-v-arriba-soft-february-20-2002 ; Perfect 10 v. Google, 508 F.3d 1146 (9th Cir. 2007): https://www.dwt.com/insights/2007/05/9th-circuit-finds-google-not-liable-for-copyright
- Hotlinking/inline linking: under the "server test" (Perfect 10 v. Amazon, 9th Cir.), you display only what you host and transmit, so in-line linking is not direct infringement: https://www.bitlaw.com/source/cases/copyright/Perfect-10.html ; https://en.wikipedia.org/wiki/Perfect_10,_Inc._v._Amazon.com,_Inc.
- Server test is contested: S.D.N.Y. (Judge Rakoff, 2021) rejected it; Fifth Circuit reportedly declined to follow it (Lexology: https://www.lexology.com/library/detail.aspx?g=0bbcd73f-c2ab-48ab-a863-97963c8fd0c7). Not binding in most places; a US-wide public app can be sued anywhere.
- Contributory risk: Ninth Circuit said Google could be contributorily liable for linking to known infringing full-size images if it ignores notice (Perfect 10 v. Google link above). Relevant only if a source page itself pirates photos.
- Google's own recipe docs: images are the publisher's, must be crawlable; Google shows them in search results/Images under its own arrangements. https://developers.google.com/search/docs/appearance/structured-data/recipe
- Practical: hotlinking has no copyright-doctrine safe harbor everywhere, and can break or be blocked (referrer checks). Hotlink small, link every image to the source.

## 3. Caching and storage

- Server-side copy of a parsed page is reproduction. Fair-use footing is best when the use is transformative (search/index), small, and not a substitute (Kelly/Perfect 10 above; four factors summarized at https://www.copyright.gov/fair-use/ , "no fixed percentage or word count is guaranteed safe").
- Facts-only cache (title, URL, time, ingredient names, source name, image URL) is low risk: facts and functional list per section 1. Do not cache instructions or description text beyond the transient parse.
- No source located that squarely addresses a private per-user saved copy of a third-party recipe for a hosted app (as opposed to a local app). The app's existing private imports are the same activity as Paprika/Mela (user-initiated clip). Treat as medium: user-initiated, private, attributed, but the server holds a full copy. Mitigation: keep it private, never expose to other users, store source URL, delete on request.

## 4. robots.txt and ToS

- robots.txt is not access authorization (RFC 9309 per Google's Illyes): https://www.searchenginejournal.com/google-confirms-robots-txt-is-ineffective-against-unauthorized-access/523632/ . It is a norm, not law, but ignoring it is a bad-faith signal and aids ToS/trespass claims. Honor it.
- CFAA: scraping publicly accessible pages is not "unauthorized access" (hiQ v. LinkedIn, 9th Cir. 2022, preliminary injunction posture). Contract was the live risk: hiQ ended with a consent judgment on breach (https://usestring.ai/answers/hiq-v-linkedin-ruling ; https://mclaw.io/blog/data-scraping-after-hiq-v-linkedin--copyright-contract-and-computer-fraud-claims).
- Meta v. Bright Data (N.D. Cal. 2024): terms did not bind a logged-out scraper; district court only, no appeal: https://forage.ai/blog/web-scraping-lawsuits/ (secondary).
- Big-site ToS:
  - Dotdash Meredith (Allrecipes, Serious Eats, Simply Recipes): ToS reportedly prohibits "spiders, robots, scrapers, crawlers, data mining tools" with an exception for public search engines. Only seen via a mirror copy (https://www.magazinecafestore.com/pages/terms-of-services); Allrecipes' own page was not fetchable. Reported Cloudflare AI-crawler blocking and AI-bot robots.txt disallows (same search; secondary). Verify at allrecipes.com/terms-of-service.
  - Food Network / Discovery (now WBD): Visitor Agreement forbids framing, forbids reproducing materials beyond personal non-commercial display/printing without consent, allows hyperlinks that do not imply endorsement. No robot clause found. https://www.wbd.com/discovery-visitor-agreement/
- Implication: fetching pages yourself from these domains likely breaches their ToS for a commercial/public crawler. Using a search API that returns title/URL/snippet and (where available) schema.org data avoids your own crawling; fetch full pages only for permissive sources.

## 5. Comparable products

| Product | Behavior | Source |
|---|---|---|
| Samsung Food (Whisk) | Imports ingredients, deliberately NOT instructions; links to original (opens in-app browser) because creator earns ad revenue | Help center text via search summary (page itself returned 403 to fetch): https://support.samsungfood.com/hc/en-us/articles/18588391246740-Recipes-Made-Its-and-Review-FAQs |
| Mela | User-initiated import of full recipe + source URL + image, local-first | https://apps.apple.com/us/app/mela-recipe-manager/id1568924476 ; https://mela.recipes/fileformat/index.html |
| Pestle | User imports "ingredients and steps" from any site | https://apps.apple.com/us/app/pestle-recipe-manager/id1574776971 |
| Paprika | User clips recipes from web pages in a built-in browser (page body not readable) | https://www.paprikaapp.com/help/ios/ |
| Google | Structured data drives rich results showing image, times, ratings, ingredients; publisher opt-in via markup, with clicks sent to the source. AI Mode recipe synthesis drew publisher complaints (traffic drops 30-80% reported); Google responded by surfacing creator links more prominently | https://developers.google.com/search/docs/appearance/structured-data/recipe ; https://www.androidauthority.com/google-search-ai-mode-recipe-update-3683495/ |

Caveat: Mela/Pestle/Paprika are user-side tools (user clips; developer does not host a public catalog), so they are weaker precedent for a hosted discovery app. Samsung Food and Google are the closer analogues; Samsung Food's ingredients-only + link is the closest to this app's plan. I found no statement from any of these vendors about their legal reasoning (the lawyer claim is an unofficial forum post).

## 6. Recommended policy

| Item | Policy | Risk |
|---|---|---|
| Title | Show, link text goes to source | Low |
| Source name + domain + author if in markup | Show always, prominent | Low (and good faith) |
| Total time, yield | Show | Low (facts) |
| Ingredient list (names/amounts) | Show on result card; normalized/trimmed is better | Low (not copyrightable) |
| Link | Prominent "View full recipe at {site}" opening source in new tab; no framing/iframe; no implied endorsement | Low (framing forbidden by WBD ToS) |
| Thumbnail, hotlinked from source, small, linked to source | OK; remove if it 404s | Low-medium |
| Thumbnail copied/resized/stored by you | Avoid for now; Kelly/Perfect 10 fair use is Ninth Circuit-only and not guaranteed | Medium |
| Full-size photo | Do not show | High |
| Instructions text | Do not show or store (not even a paraphrase on shared surfaces) | High |
| Description/headnote/blog story | Do not show | High |
| AI paraphrase/synthesis of instructions | Do not (this is what drew Google criticism) | High |
| Server cache of search result facts (title, URL, times, ingredient strings, image URL) | OK, with TTL (e.g. 7-30 days) and re-fetch | Low |
| Server cache of full page HTML | Avoid; parse and discard | Medium |
| Private saved copy on user action (existing import) | Keep private, per-user, attributed, deletable; never shown to others or used as catalog | Medium |
| robots.txt | Honor for any page fetch; identify a clear User-Agent with contact URL | Low if honored |
| Crawling sites whose ToS ban bots (Dotdash Meredith) | Do not fetch pages directly; use search API metadata only, or skip those domains | Medium-high |
| Takedown | Publish a contact/DMCA address; remove on request quickly; keep a per-domain blocklist | Mitigation |

Residual unknowns for the owner/lawyer: (a) whether a US-wide public site is exposed to the non-Ninth-Circuit rejection of the server test; (b) ToS enforceability against a bot that never "agrees"; (c) any state-law (e.g., unfair competition) claims. Not researched.

## Sources not fully read
Allrecipes ToS (blocked), Food Network terms (footer only), Dotdash ToS (402), Copyright Office Circular 33 (PDF unreadable), Samsung Food help center (403). Facts from those rest on search summaries or mirrors, flagged above.
