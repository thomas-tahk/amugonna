# Chief state

Vision: [vision.md](vision.md)
Phase: Deploy (personal) — local review passed 2026-11-08
Branch: `local-core-allergens`, based on [merged M1](https://github.com/thomas-tahk/amugonna/pull/26).
Next action: on owner OK, merge `local-core-allergens` → main (client prod auto-deploys with VITE_API_URL set), then phone gate.
Waiting on owner: OK to put the branch live (merge to main), asked in chat 2026-12-13.

The prior session added ingredient exclusions and label confirmations, appearance settings, Korean recipe discovery and titles, private URL/text imports, favorites and notes, source-preserving edits, stable local sessions, backup tooling, and deployment preparation. See the [personal review plan](../superpowers/plans/2026-10-31-personal-review.md).

Prior verification recorded 970 server/client tests and 19 browser passes, with one phone-only case skipped on desktop. The live publisher import → edit → private save → favorite → note → cook flow ran locally. A restart preserved login, and a backup restore matched record counts in a disposable database.

Deployment: Automatic Vercel previews are disabled for this branch during local review. Hosting must satisfy the no-new-subscription and no-idle-suspension constraints.

Decisions: Korean discovery through more sources and visible titles, with existing ranking. The shelf links to publishers and imported recipe copies are private. Optional AI assistance, full KR/EN UI, photo entry and shopping lists remain later work.

Decision 2026-11-08: hosted DB = Neon free plan, a new database in his existing Neon account (data ~11 MB; scale-to-zero wake delay accepted; no new subscription). Owner local review passed; selection/matching nuance is long-term work, not a launch blocker.

Hosting done 2026-12-13: Vercel project `amugonna-server` (root server/, git-connected) + Neon `amugonna-db` (iad1) provisioned through Vercel Marketplace, env wired by Vercel; DIRECT_URL, JWT_SECRET, NODE_ENV, ALLOWED_ORIGINS, PERSONAL_ACCESS_EMAIL set (prod+preview). Local data copied, all table counts match. https://amugonna-server.vercel.app/health = DB Connected; stranger register = 403. Client VITE_API_URL = server /api (prod+preview). Preview links blocked by Vercel Authentication (turning it off was refused by the permission classifier).

Updated: 2026-12-13
