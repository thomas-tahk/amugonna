# Recipe help for beginners, and ingredient availability

Researched 2026-12-24. UNVERIFIED = not checked against a primary source.

## Bottom line

**Recipe page** (in value order)
1. Show ingredient amounts inside each step.
2. Keep the whole recipe in one view, with a short overview and progress marks. No one-step-only screens.
3. Tap-a-term explainers for vague words, plus doneness cues.
4. Own simple diagrams for cuts and techniques; optional YouTube embed for motion.
5. Scale by multiplier (½×, 1×, 2×). Never invent a serving count.

**Availability:** no usable general source of local stock. Kroger has per-store stock for Kroger-owned stores only, with tight storage rules. Instacart hands off to its own pages. Use tiers plus the user's own marks plus substitutes.

## A1. What beginners stumble on

Best source: Buykx, PhD thesis, York 2013, observed cooking sessions. Small sample, not beginners only.
https://etheses.whiterose.ac.uk/id/eprint/5158/1/Lucy%20Buykx%20accepted%20thesis.pdf

- 242 problems logged; 160 came from recipe wording/content, 50 from cook knowledge/confidence, 32 from the interface.
- Content problems: confusing wording 34 ("chop" how fine?), info not where needed 33 (amounts, preheat), missing info 32 (pan size), interpreting instructions 28 (how do I know it has evaporated?), mismatch with real world 19, no adaptation to substitutions 14.
- Cooks do not read or act in order; they read ahead.
- Amounts written into steps were found clearer and easier.
- A structural overview was preferred and helped planning and parallel tasks.
- Pictures on steps were liked but did **not** reduce problems or errors. So: do not expect visuals alone to fix things.
- Swiping between steps with dirty hands frustrated cooks.

Other (UNVERIFIED, search summaries only):
- Voice-recipe users often ask for repeats and sometimes miss remaining steps: https://arxiv.org/pdf/2306.09992
- Self-described non-cooks cite measurements and unfamiliar language (page blocked automated access): https://openaccess.city.ac.uk/id/eprint/15445/1/CookWell%20Article%20-%20FINAL%20revision%20Nov%2013.pdf

### What existing apps offer (store listings / reviews, not tested)
- Paprika: scaling, cross off ingredients, highlight current step, screen stays on. https://apps.apple.com/us/app/paprika-recipe-manager-4/id1303222868
- Crouton: ingredient highlighting in steps, timers detected, scaling from step mode. https://apps.apple.com/us/app/crouton-recipe-manager/id1461650987
- Cooklang: markup that tags amounts and timers inside step text. https://cooklang.org/docs/spec/
- Tap-a-term explainers: no app example verified.

## A2. Technique visuals: what is legal

### YouTube embeds: allowed through the official player
- ToS permits showing videos via the embeddable player: https://www.youtube.com/static?template=terms
- `start` and `end` take whole seconds; start may land ~2 s early (keyframe). https://developers.google.com/youtube/player_parameters
- `rel=0` no longer turns off related videos; it limits them to the same channel. `modestbranding` does nothing.
- Player at least 200×200 (480×270 recommended for 16:9); nothing overlaid on it; send a Referer. https://developers.google.com/youtube/terms/required-minimum-functionality
- No blocking player features or ads, no separating audio, no downloading/caching video, no charging to watch. API data must be refreshed or deleted after 30 days. https://developers.google.com/youtube/terms/developer-policies
- Practical limits: a start time must be found by watching each video (manual curation, or AI-suggested then checked). Videos can be removed or have embedding disabled; keep a text fallback.

### Wikimedia Commons: thin for video
- Full-text video searches for julienne, dicing, mincing, searing, folding, chopping, simmering surfaced no usable technique clip (one unrelated food-demo hit). Not exhaustive.
- Stills exist, e.g. 43 members in https://commons.wikimedia.org/wiki/Category:Julienning
- Licence is per file (public domain, CC0, CC BY-SA seen). BY-SA needs credit and share-alike on adaptations; check each file page.
- Text reference (CC BY-SA): https://en.wikibooks.org/wiki/Cookbook:Dice

### Own diagrams (SVG/CSS): recommended default
- No third-party licence, small, consistent, works offline. Copy no one's artwork.
- AI may draft them; a human checks that the technique shown is right.

### How many techniques cover most recipes?
Own count, keyword match on `strInstructions` of 791 TheMealDB meals (free test key, https://www.themealdb.com/api.php), % of recipes mentioning:

| Term | % | Term | % |
|---|---|---|---|
| bake/roast/oven | 41 | chop | 23 |
| brown/sear | 40 | sauté/soften/sweat | 23 |
| boil | 39 | fold | 10 |
| fry | 37 | knead | 8 |
| simmer | 28 | grill | 7 |
| reduce/thicken | 26 | steam, mince, grate | 6 |
| slice | 26 | marinate, dice | 5 |
| whisk/beat | 24 | julienne | 1 |
| drain | 24 | | |

- About 15–20 explainers would cover the common verbs. Rough: share of recipes *fully* covered was not measured.
- Cuts are often named in the ingredient measure ("finely chopped"), not in steps, so cut figures are undercounts.
- 693/791 use "until": doneness cues are mostly already in the text and can be highlighted.
- 593/791 have a YouTube link (about 75%, not all).

## A3. Portion scaling

| Item | Pitfall | Handling |
|---|---|---|
| Herbs, spices, leavening, thickeners, liquids | May not scale proportionately; test to find amount | Flag "scale by taste / check" |
| Eggs | Fractions | Weigh beaten egg; large ≈ 50 g out of shell |
| Pan | Area and depth change | Compare pan area, pick nearest |
| Time | Not linear | Never auto-scale; show doneness cue, "check early" |
| Count items, spelled-out numbers | Odd results, or not parsed | Kitchen-friendly rounding; leave unparsed text unscaled and say so |

Sources:
- USDA-funded standardized-recipe manual (quantity cooking), non-proportional ingredients: https://portal.ct.gov/-/media/SDE/Nutrition/NSLP/Crediting/Measuring_Success_Standardized_Recipes_NFSMI.pdf (read via search summary)
- King Arthur: eggs, pan area, reduced bakes may need 5–50% less time; start checking at about half: https://www.kingarthurbaking.com/blog/2020/11/23/reducing-a-recipe
- "Use 1.5× salt/spice when doubling" style rules: UNVERIFIED (blogs only).

### Recipes with no serving count
Only 9 of 791 instruction texts contain anything like "serves N" or "makes N". So:
- Offer multipliers relative to "the recipe as written".
- Optionally "I have 2 eggs / 300 g chicken": scale from that ingredient.
- If AI estimates servings, label it "estimate", keep it editable, never present it as the recipe's own.
- Measures are free text; parsing needs a fallback to the original string.

## B1. Local stock data

### Kroger public API
- Products search with `filter.locationId` returns price, aisle, fulfilment flags and `stockLevel` (HIGH / LOW / TEMPORARILY_OUT_OF_STOCK; omitted when unavailable). "instore" means sold there, not in stock. 10,000 calls/day. https://developer.kroger.com/documentation/api-products/public/products/overview
- Locations API: Kroger-owned chains only; 1,600 calls/day per endpoint (search summary of https://developer.kroger.com/support/faq).
- Prohibited: comparing products/prices with other retailers; storing data derived from customer searches; altering product data; systematically gathering responses to build a database; storing customer location. https://developer.kroger.com/documentation/public/getting-started/acceptable-use
- Verdict: fine for an optional live "does my Kroger-family store carry it?" lookup. Not for building an availability table. Useless for independent or Asian markets.

### Instacart Developer Platform
- Creates shopping-list and recipe pages hosted on Instacart: https://docs.instacart.com/developer_platform_api/guide/tutorials/create_a_recipe_page
- Nearby-retailers endpoint (US/CA postcode) returns only key, name, logo. No stock. https://docs.instacart.com/developer_platform_api/api/retailers/get_nearby_retailers
- No endpoint for querying an ingredient's stock was found in the pages searched.
- Production key needs review and demo (about 30–40 days per docs, via search summary): https://docs.instacart.com/developer_platform_api/guide/concepts/launch_activities/approval_process
- Terms: no priced items from several retailers on one screen; access revocable any time. https://docs.instacart.com/developer_platform_api/guide/terms_and_policies/developer_terms
- Verdict: possible "shop this list" button; not an availability source.

## B2. Simple model that works

Per ingredient, a default tier:
1. Any supermarket
2. Bigger or specialty store
3. Asian (or other ethnic) market, or online

Per user, an override that always wins: **easy / special trip / can't get**.
- Covers effort and traffic too: "special trip" is the user's judgement, not ours.
- Ranking: "can't get" with no substitute hides or demotes; "special trip" adds a visible badge; missing items grouped by trip.
- Substitute shown inline, labelled as adaptation, never silently rewriting the recipe.
- Ask only when an ingredient first shows up, not in a setup survey.
- Tier defaults: AI may draft them for the ~500-item vocabulary; label as guesses. National guess, not local fact.
- A city with few Asian groceries is handled by the override, no location database needed.

### Existing apps
- No app found that combines per-user availability marks with substitutes.
- Reciport's listing claims location-based ingredient adaptation; UNVERIFIED, untested: https://play.google.com/store/apps/details?id=com.ivy.reciport&hl=en

## Still unverified
- Any study measuring beginners' understanding of cooking terms or knife cuts directly (none found).
- App features above: from listings/reviews, not hands-on.
- Kroger developer terms of service (only acceptable-use and products pages read); whether storing a user's own store choice is allowed; coverage near any given address.
- Full Instacart terms on caching (no explicit clause seen in a summarised fetch); current fees.
- YouTube branding guidelines; whether the recipes' linked videos allow embedding.
- Salt/spice scaling factors; authoritative home-scale guidance for doubling.
- TheMealDB rights for public display of its YouTube links and data (needs supporter key for public launch; check terms).
