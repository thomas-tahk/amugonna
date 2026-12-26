# Pantry capture and upkeep — research
_2026-12-24. Primary sources unless marked; "UNVERIFIED" = not confirmed. AI pricing: see `ai-and-procurement.md`._

## Bottom line

No single capture method is complete. Combine them behind **one confirm screen**, and make upkeep tolerate being wrong.

Build order:
1. **Upkeep model (no AI):** states `have / low / out`, staples assumed, stale fresh items shown as "still got it?". After cooking: one screen, "Used up anything?", nothing pre-subtracted.
2. **Bulk import -> confirm list:** (a) several shelf photos for setup, (b) pasted online-order / e-receipt text for restocks.
3. **Paper receipt photo** (same pipeline).
4. **Barcode** (JS/WASM scanner; USDA first, Open Food Facts fallback). Useful for packaged goods only; lowest coverage of what recipes need.
- Skip: exact quantity subtraction, video.

**Must be tested on real photos/text before building step 2 or 3** (no published number covers this):
- Fridge, freezer, pantry shelves: recall and false-item rate; 1 vs 2–3 photos per shelf; cheap vs mid model.
- Asian-market items (non-English or transliterated labels, opaque bags, jars).
- 5–10 real receipts from local stores incl. one Asian market; 3 pasted online orders.
- Time to confirm/fix a list vs tapping it in by hand. If not clearly faster, drop the method.

## 1. Barcode

### Can a phone browser scan?
| Browser | Native `BarcodeDetector` |
|---|---|
| Android Chrome | Yes (83+) |
| iPhone Safari | No by default; behind a flag, and reported broken since iOS 18 |

- Compat data: https://github.com/mdn/browser-compat-data/blob/main/api/BarcodeDetector.json · API marked experimental, HTTPS only: https://developer.mozilla.org/en-US/docs/Web/API/Barcode_Detection_API
- WebKit bug still NEW (modified 2026-07): https://bugs.webkit.org/show_bug.cgi?id=281848
- So: yes, with a library. **`barcode-detector`** (MIT, ZXing-C++ WASM, same API as native): https://github.com/Sec-ant/barcode-detector · npm 3.2.6, registry modified 2026-12. Reader WASM ~415 KB compressed (measured on jsDelivr); lazy-load on the scan screen.
- Avoid `@zxing/library` (maintenance mode: https://github.com/zxing-js/library). Also current on npm, not evaluated: `html5-qrcode`, `@ericblade/quagga2`.
- Real-world scan reliability on iPhone with that library: UNVERIFIED; test.

### Product databases
| | USDA FoodData Central (Branded) | Open Food Facts (OFF) |
|---|---|---|
| Size | ~449k products (2024 figure) | 1,017,691 tagged US (API count, 2026-12-24) |
| Price | Free | Free |
| Limits | 1,000 req/h per IP, key required | 15 product reads/min per IP, 10 searches/min |
| Licence | CC0; credit requested | ODbL (database), CC BY-SA (images) |
| Bulk | Oct 2026 release, ~3 GB unzipped | CSV/JSONL dumps |
| Quality | Manufacturer/partner supplied | Volunteer supplied, no accuracy guarantee |

- USDA: https://fdc.nal.usda.gov/api-guide/ · https://fdc.nal.usda.gov/download-datasets/ · https://fdc.nal.usda.gov/docs/USDA%20Global%20BFPD%201-Pager%202024.pdf
- OFF: https://openfoodfacts.github.io/openfoodfacts-server/api/ · https://world.openfoodfacts.org/terms-of-use
- Size is not hit rate. No independent US coverage study found. Count includes sparse records (quality UNVERIFIED).
- OFF limit is per IP: proxied through our server, all users share 15/min. Call from the user's browser, or import a dump.
- OFF wants an identifying User-Agent with contact; use a project address.
- Commercial UPC APIs: not researched.

### ODbL: what it means here (legal reading UNVERIFIED, not legal advice)
Source: https://opendatacommons.org/licenses/odbl/1-0/
- **Attribution** whenever output from it is shown publicly (§4.3): a "Data from Open Food Facts" link.
- **Share-alike** (§4.4): a publicly used *derivative database* (OFF records merged, corrected, enriched) must be offered under ODbL, with the data or the alterations (§4.6).
- **Not triggered for** independent databases sitting alongside (§4.5a "collective"): recipes, accounts, pantries. App code is not a database.
- Practical rule: keep OFF rows in their own table, unmerged with USDA; be willing to publish that table and any barcode->ingredient fixes built from it. Skip OFF images.

### Product -> generic ingredient
1. Barcode -> USDA `brandedFoodCategory` + description, or OFF `categories_tags` (hierarchical; taxonomy: https://static.openfoodfacts.org/data/taxonomies/categories.json).
2. Hand-built map, category -> app ingredient; else fuzzy-match the product name.
3. User confirms once; remember barcode -> ingredient.
- Share of products this maps correctly: UNVERIFIED; measure on ~50 real barcodes.

### What barcodes cannot cover
- **Loose produce:** PLU sticker, often none scannable. PLU list: https://www.ifpsglobal.com/plu-codes (download terms UNVERIFIED).
- **Store-weighed meat/deli:** restricted-circulation "2" prefix codes, meaning set locally, not in public product DBs: https://www.gs1.org/docs/barcodes/GSCN-23-006-RCN.pdf
- **Asian imports:** coverage unmeasured. One KitchenPal review (Singapore) reports frequent misses on Asian products.
- Leftovers, home-frozen food, decanted staples: no code at all.

## 2. Photos of shelves
- **No measured study of vision LLMs on real cluttered fridges or pantries found.**
- Nearest: 17 models on multi-ingredient dish images (Nutrition5k): F1 about 0.63 at best, precision/recall ~0.6–0.7. Second view raised recall ~2–9%, later views ~1–3%; precision dipped slightly. https://pmc.ncbi.nlm.nih.gov/articles/PMC13092701/ (dishes, older models; not transferable as a number).
- Occlusion is a measured weak spot of multimodal models generally: https://arxiv.org/abs/2508.04059
- Anthropic states counting is approximate; small/poor images risk hallucination: https://platform.claude.com/docs/en/build-with-claude/vision
- Purpose-trained detectors score high on limited item sets (https://pmc.ncbi.nlm.nih.gov/articles/PMC11652515/); needs own training data, not worth it here.
- **Video vs photos:** no evidence found for video on groceries. Claude takes images, so video means extracting frames. Start with 2–3 overlapping still photos per area, door and drawers separate.
- Inference: a photo will miss what is hidden, so it may only **add** items, never mark unseen ones `out`.

## 3. Receipts and order history
User uploads or pastes; the app never reads email.
- Measured, pre-LLM and tiny (65 receipts, 296 unique items): matching abbreviated lines to the store's own full names: naive 0.62 / 0.47, best 0.93 / 0.79 (single receipt index / all receipts). https://arxiv.org/abs/2005.01828
- Optimistic: candidates were limited to items known to be purchased.
- No measured LLM accuracy on grocery abbreviations or receipt photos found.
- Pasted online orders usually carry full product names, so should be much easier than paper (inference, UNVERIFIED). Likely the best restock source for anyone ordering online or using pickup.
- Design: store per-store "receipt text -> ingredient" corrections so the same line never needs fixing twice. Unknown lines shown, not guessed silently.
- Retailer account linking: not recommended. Cooklist reviewers report Kroger/Costco/Sam's Club links broken for long stretches.
- Asian-market receipts (transliterations, department-only lines): UNVERIFIED; may be unusable.

## 4. Existing apps and why people quit
| App | Capture / upkeep | Source |
|---|---|---|
| SuperCook | Tick from 2,000+ ingredients, voice; remove by hand | https://apps.apple.com/us/app/supercook-recipe-by-ingredient/id1477747816 |
| Cooklist | Loyalty-card purchase sync, receipts, barcode; subtracts on cooking | https://apps.apple.com/us/app/id1352600944 |
| KitchenPal | Barcode, manual; quantities and expiry | https://apps.apple.com/app/id1084982489 |
| Pantry Check | Barcode inventory, expiry | https://apps.apple.com/us/app/id966702368 |
| NoWaste | Barcode, receipt scan, expiry | https://apps.apple.com/app/id926211004 |
| Samsung Food | Photo-to-food-list (Vision AI), paid tier per press | https://news.samsung.com/us/upgraded-samsung-food-raises-bar-for-food-experiences-ifa-2024/ (page not loaded; search summary) |

Complaints, from Apple's public review feed (most recent ≤150 per app, US; `https://itunes.apple.com/us/rss/customerreviews/id=<ID>/sortBy=mostRecent/json`). Keyword-filtered anecdotes, not a count; some are years old.
- **Upkeep itself:** KitchenPal — tracking quantities, cooking use and purchases, with several people, is too much work.
- **Setup cost:** Cooklist — an hour of scanning, then weak recipes. Pantry Check — hours of setup.
- **Scan misses:** KitchenPal (about a third found, 2020), NoWaste, Pantry Check.
- **Lost data / sync / sharing / login:** Pantry Check, NoWaste, SuperCook, Samsung Food. A frequent quit trigger after investment.
- **Broken receipt/store links:** Cooklist, NoWaste.
- **Paywalls on scanning.**
- **Brand-level items:** two brands of lasagna not totalled (KitchenPal) — store generic ingredients.
- **Bad payoff:** irrelevant recipe matches.

Research:
- Review of digital food-waste tools: manual entry is a main barrier; engagement drops after the first month; long-term use barely studied. https://pmc.ncbi.nlm.nih.gov/articles/PMC13606489/
- Household study with in-fridge camera: https://doi.org/10.1145/2463579.2463582 (details not read).

## 5. Keeping it current
| Approach | Upkeep | Believable? |
|---|---|---|
| Subtract recipe amounts | Low if every meal logged and amounts right | Poor: snacks, other meals, "1 bunch" vs grams, drift compounds |
| `have / low / out` | Very low | Good: claims little |
| Shelf-life decay | None | Fair as a prompt, bad as auto-delete |
| Confirm by exception | One tap after cooking | Good |

(Ratings are judgment, not measured.)

Recommended: the last three together.
- After "I cooked this": list only perishables and countables from the recipe; tap the ones used up or low. Skipping changes nothing.
- Decay lowers confidence, never deletes: "probably have" still matches, flagged.
- Ask at point of use ("this needs scallions, still got them?"), not in a chore queue.
- Restock via import flips items back to `have`.
- Spices, oils, sauces: assumed until marked out.

### Shelf-life data
- USDA FSIS **FoodKeeper**: JSON and XLS, CC0 per catalog metadata (search result; fetched page showed no licence text), modified 2025-01. https://catalog.data.gov/dataset/fsis-foodkeeper-data
- File: http://www.fsis.usda.gov/shared/data/EN/foodkeeper.json — returned 403 to a scripted request; download in a browser and commit it.
- Data dictionary: https://www.fsis.usda.gov/sites/default/files/media_file/2020-06/Data-Documentation-FoodKeeper-Application.pdf
- Coverage of Asian ingredients and of the app vocabulary: UNVERIFIED. Figures are storage guidance, not proof an item is still there.

## Still unverified
- Any vision-model accuracy on real fridges/pantries; video vs photos.
- LLM accuracy on receipt photos or pasted orders.
- Barcode hit rate (USDA, OFF, combined), especially Asian-market items.
- iPhone scan quality with the WASM library.
- ODbL interpretation for our exact storage design.
- FoodKeeper current contents and licence on the file itself.
- Samsung Food current flow and price.
- That upkeep-by-exception keeps people using it: untested; watch real use for a month.
