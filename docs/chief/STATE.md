# Chief state

Vision: [vision.md](vision.md)
Phase: Shape round 2 → mockups (vision.md). Research done; web search rejected; seed + shared pool.
Branch: `main` (deploys automatically to Vercel).
Next action: after his pick, Plan M2 (decide-tonight loop, shared pool, Google sign-in, try mode, feedback, login rate limit, totalTime parser, Korean top-up).
Waiting on owner: look direction. Rounds 2 and 3 both rejected; owner wants a live re-discussion of the look at his Mac (not cloud). Round 2 held more aesthetic than round 3 — treat round 2 as the nearer base. No mockup work in cloud. — https://github.com/thomas-tahk/amugonna/issues/31

The prior session added ingredient exclusions and label confirmations, appearance settings, Korean recipe discovery and titles, private URL/text imports, favorites and notes, source-preserving edits, stable local sessions, backup tooling, and deployment preparation. See the [personal review plan](../superpowers/plans/2026-10-31-personal-review.md).

Prior verification recorded 970 server/client tests and 19 browser passes, with one phone-only case skipped on desktop. The live publisher import → edit → private save → favorite → note → cook flow ran locally. A restart preserved login, and a backup restore matched record counts in a disposable database.

Deployment: Automatic Vercel previews are disabled for this branch during local review. Hosting must satisfy the no-new-subscription and no-idle-suspension constraints.

Decisions: Korean discovery through more sources and visible titles, with existing ranking. The shelf links to publishers and imported recipe copies are private. Optional AI assistance, full KR/EN UI, photo entry and shopping lists remain later work.

Decision 2026-11-08: hosted DB = Neon free plan, a new database in his existing Neon account (data ~11 MB; scale-to-zero wake delay accepted; no new subscription). Owner local review passed; selection/matching nuance is long-term work, not a launch blocker.

Hosting done 2026-12-13: Vercel project `amugonna-server` (root server/, git-connected) + Neon `amugonna-db` (iad1) provisioned through Vercel Marketplace, env wired by Vercel; DIRECT_URL, JWT_SECRET, NODE_ENV, ALLOWED_ORIGINS, PERSONAL_ACCESS_EMAIL set (prod+preview). Local data copied, all table counts match. https://amugonna-server.vercel.app/health = DB Connected; stranger register = 403. Client VITE_API_URL = server /api (prod+preview). Preview links blocked by Vercel Authentication (turning it off was refused by the permission classifier).

Updated: 2026-12-15
