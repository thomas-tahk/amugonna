# Amugonna — Vision
_Shape round 1, 2026-10-25 · **round 2, 2026-12-13 (current; overrides older sections where they conflict)**_

## Shape round 2 — 2026-12-13 (current)
Owner tried the live personal build: works as remembered, but he wouldn't use it. Why:
- Listing the whole fridge/pantry is a chore nobody keeps comprehensive or current; auto-updates can't fix omissions.
- He wanted help **coming up with ideas and deciding faster**; pantry matching answers "what can I make with exactly this", not "what should I make tonight".
- Not enough variety.

**How he actually decides (lived):** opens the fridge, one ingredient stands out, checks whether he's in the mood for it, weighs effort/time against ingredients, energy, patience. What goes wrong varies meal to meal (nothing appeals / too many options / unsure what's there / repetitive).

**Intent (revised):** help decide what to cook tonight, fast, and surface fresh ideas, from one or two ingredients plus mood and effort, not a full inventory.

**Core loop:**
1. Pick what caught your eye: 1–2 ingredients (usually a protein). Proteins are never assumed.
2. Effort tonight: quick / normal / project.
3. Optional mood: comfort, light, spicy, Korean, something new.
4. See 3 real, sourced recipes; staples assumed (non-protein basics); each shows what you'd still need and time. "Show me others" for 3 more.
Full pantry list becomes optional (sharpens results), not required.

**Variety (decided 2026-12-13, no web search):** start from the 813 loaded recipes (TheMealDB + seed) plus a one-time Korean top-up; the pool grows as users add recipes (typed or paste-a-link) and opt in to share them. Recalls the platform plan: shared pool (seed + user-shared), personal library (own + saved), sharing opt-in, duplicate warning not block. Owner rejected live web search (2026-12-13) after research showed ~half of big sites block fetches and Korean coverage is thin.
**Recipe display:** the full recipe formatted in the app, with credit and a link to the original; owner does not want people leaving the app to cook. Recipes shared from links keep credit + link; a quick takedown path per source if a site asks (risk accepted: research/recipe-display-rights.md).
**AI:** no recipe invention. Not needed for the core loop now.
**Sign-in for others:** Sign in with Google + try-without-account mode (no email/domain needed; research/transactional-email.md). Chief's call 2026-12-13, owner may override.
**Audience:** public. Others must be able to use it so he can show it off and gather feedback → open signup (drop the personal email gate), a no-account try mode, feedback button, abuse limits (login rate limit, per-user search caps), password reset email.

**Mockup round 1 verdict (2026-12-13, #30):** layout A (one screen, tiles, picks update live). Changes: picks not limited to 3 (3 first, then deep-dive into all viable options); the flow must land on one chosen recipe. Look rejected: generic-AI palette, crude-simple elements, nothing from the subject (cooking, fridge, Korean food, 아무거나). "What caught your eye?" rejected; needs a snappier question.

**Shopping-list mockups verdict (2026-12-24, mockups/amugonna/32):** presentation of A liked (dinner first, then the list). Owner's problems with it, in his terms:
- Never assume a protein: not every dish has one. Entry must work from any ingredient, or none.
- Effort results are a mess; humans can't rate this many recipes, crowd voting is a can of worms.
- Spice results are nonsense.
- Local access matters: his city has a thin choice of Asian groceries, and a store that exists can still cost too much traffic/time/effort.
- One-step-at-a-time cooking hides the big picture; the whole recipe must be visible at once.
- Recipe pages are bare bones and don't help less experienced cooks. His ideas (not decisions): portions that rescale every amount, visuals for cuts/shapes, how-to help on demand, possibly AI-driven.

**Pantry capture (owner, 2026-12-24; reverses "full pantry list is optional, M3"):** AI should set up what the user has, before any shopping: barcode, photos, or a mix, without requiring manual entry for everything. Afterwards the contents update from each shopping trip (several entry methods) and each meal cooked in the app. He calls it one of the biggest hindrances to actually using the app; explore fully.

**Research results (2026-12-24):**
- Effort and heat: two AI readings of the same 40 recipes agreed on effort 40/40, heat 36/40 (rest one step apart), total time within 25% 40/40. Shows consistency, not accuracy; the old rule-based labels matched only 21/40. Only 3 of 40 were quick, so recipe top-ups should favour fast weeknight dishes.
- Pantry capture: [pantry-capture.md](research/pantry-capture.md). One confirm list behind photos, pasted orders, receipts, barcodes; have / low / out, not exact amounts. Photo accuracy still open, needs his real photos.
- Recipe help and local access: [recipe-help-and-availability.md](research/recipe-help-and-availability.md). Whole recipe in one view, amounts inside steps, tap-a-term help, scale by multiplier. No usable local stock data, so easy / special trip / can't get, set by the user, plus swaps.

**Done-gate (round 2):** On a weeknight, on my phone, I tap "chicken + quick" and within 30 seconds see 3 real, sourced recipes I'd actually make, and I cook one. A friend I send the link to can do the same without my help.

**Assumptions (research queue):**
- Web search API: researched (research/recipe-search-api.md); moot, web search rejected.
- Paste-a-link coverage: ~half of big sites block automated fetches; every unblocked page parsed; parser ignores totalTime (fix needed for effort filter). research/recipe-page-coverage.md
- Display rights: ingredients/title/time/link low risk; copying steps and photos is the grey part; owner accepts with credit + takedown path. research/recipe-display-rights.md
- Email: every provider needs an owned domain → use Google sign-in instead. research/transactional-email.md
- **Assumption:** 813 recipes + a Korean top-up give good enough picks for "1–2 ingredients + effort + mood" before users add many. Still open; test with the matcher report and his use.
- **Assumption:** "1–2 standout ingredients + effort + mood" gives better picks than full-pantry matching. Still open; only his use can test it.

## Intent (round 1, superseded by round 2)
Lower the inertia of "what do I make right now?" Look at what's in your fridge and pantry, see what you can cook from it. Nothing else.

## Current owner direction — 2026-11-01
- Personal local use first; finish the cooking flow and personal collection before hosting logistics. Final owner review and adjustments precede publication.
- Increase Korean recipe coverage and visibility, with Korean-name subtitles under main titles. No cuisine ranking boost. Brand subtitle: 아무거나. Full KR/EN interface later.
- Keep starter data while curating better source-specific versions; imported web recipes are private, reviewed copies with attribution. Separate recipe database/API is a distant stretch goal.
- Common allergen presets and custom exclusions matter now, especially strict milk/dairy avoidance. User-checked ingredient labels may clear uncertainty but never override an explicit exclusion.
- Personal URL/text imports, favorites and notes are next; editable preview and confirmation precede saves. AI assistance is optional and must not invent recipes.
- Shopping lists, photos, planning/history/sharing and older ideas remain later/stretch. Photos should propose foods/amounts for human correction and confirmation.
- No new hosting subscription or silently chosen sleeping backend. Deployment preparation can proceed; hosting choice/access remains open.

## Goals
- Personal use first (the owner), but anyone can sign up and use it.
- Pantry/fridge in → recipes you can make now out.
- Bonus: if you don't like your options, quick and fast ways to get the missing ingredients.

## Non-goals
- Macros, nutrition, health tracking. (Owner: "idgaf about macros.")
- Meal-planning calendar as the core. The 2025-12 roadmap made it core; owner's 2026-10-25 framing doesn't mention it. Treat as later or never.

## AI's role (decided 2026-10-25)
Two jobs only: (1) fridge/pantry photo → item list the user confirms; (2) mood re-rank ("something warm and quick") over recipes the matcher already found. AI never invents recipes. Matching stays algorithmic. Evidence: docs/chief/research/ai-and-procurement.md.

## (superseded) Open: AI's role
Undecided. Owner wants to see current state + where AI could have impact before deciding. → Research.

## Prerequisite before any AI
Real recipe data + fuzzy ingredient matching + free-text pantry items (audit: 21 recipes → 1 match for a normal pantry).

## Done-gate (round 1, superseded by round 2)
On my phone or my computer I put what's in my fridge and pantry into Amugonna, and within seconds of finishing I see recipes I can make with it, open one, and cook the meal from that screen.

(Previous draft, superseded: "I open Amugonna on my phone, tick off what's in my fridge, and within seconds see a meal I can make right now, and I cook it.")

## Assumptions
- **Assumption:** the existing auth, pantry CRUD, recipe CRUD and matching code still runs and is worth keeping.
  - **VERIFIED that it runs** (2026-10-25): all of it worked end-to-end over curl against a local Postgres; client and server build. See research/current-state.md sections 1-3. "Worth keeping" is still the owner's call; caveats: no migrations dir (deploy bug), no tests, no way to add new ingredients.
- **Assumption:** the bundled static recipe dataset is big and varied enough that a typical pantry matches real meals.
  - **REFUTED** (2026-10-25): 21 recipes / 40 ingredients, no normalization. An 8-item typical pantry returned 1 result (a 50% match); 14 items incl. staples returned 1 cookable-now. See research/current-state.md section 4.
- **Assumption:** pantry entry is the main friction point (typing items is tedious).
  - **STILL OPEN** (needs user observation). Audit only shows entry is search-and-add one item at a time with a 40-item catalog; the dataset size is a bigger blocker than entry today. See section 3.
- **Assumption:** "getting missing ingredients fast" can link out to a grocery/delivery service without building commerce.
  - **STILL OPEN** (not answerable from code). Only note: suggestions already return a structured missing-ingredients list per recipe to hang this on (section 5).
- **Assumption:** a hosting option exists that doesn't idle-pause (Render free tier sleeps).
  - **STILL OPEN.** Audit did not touch hosting; found that `render.yaml` runs `prisma migrate deploy` with no migrations present, so a fresh DB gets no schema. Live deployment unchecked (section 2).

## Owner answers, 2026-10-28
1. **Done-gate:** phone OR computer -> capture / share / update what's in the pantry and/or fridge -> find recipes that apply -> use a recipe to prepare the meal(s). Finding must be fast; cooking itself is not seconds. Pantry input must support **multiple methods over time** (tick list and free text now; photo later; maybe more). Done-gate above rewritten in this spirit.
2. **Recipes:** no paid monthly recipe APIs (no Spoonacular / Edamam subscriptions). Owner hoped for scraping / social media. Chief's position: bulk-scraping sites into a public app is legally risky, so the bundled base is free, license-clean sources (TheMealDB; Wikibooks Cookbook if feasible, with attribution). Social-media / URL recipes come later as a user's "bring your own" import (one user's own copy, not redistributed).
3. **Photo / scan recognition of food:** wanted, later milestone, not M1. Cost note: about $0.0003 per photo on Haiku 5.5.
4. **AI spend cap:** undecided. M1 uses no AI and no API keys.
5. **Getting missing ingredients:** nice to have, not core. At most a "copy missing items" button in M1.
6. **Import your own recipes (BYO):** later milestone, not M1.
7. **Existing code:** recycle what's usable, take it to the next level, polish where needed. Fix the known problems (no Prisma migrations, sync-docs postinstall rewriting docs with stale OpenAI text, no tests).
8. **Hosting:** undecided. Never a host or free tier that idle-pauses or sleeps. M1 doesn't deploy; runs locally and in CI; M1.md lists 2-3 non-pausing options with prices.

## Milestones (Plan, 2026-10-28)
- **M1 — Cook from my pantry** (this build): real recipe base, normalized + fuzzy matching, fast pantry entry on phone and desktop, "cook now" / "1 ingredient away", clean cook view, visual polish. Plan: docs/milestones/M1.md.
- **M2 — Deploy + dietary filters:** owner picks host; deploy with migrations; dietary/allergy filters over normalized ingredients; Wikibooks import if M1's corpus is thin.
- **M3 — Photo to pantry:** fridge/pantry photo -> confirm list (Haiku), behind the AI spend cap he sets.
- **M4 — Bring your own recipes:** URL import via schema.org JSON-LD, stored per user.
