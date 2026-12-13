# Transactional email for password reset (research, 2026-12-13)

Question: cheapest low-friction way for a ~100-user public app on `*.vercel.app` to send password-reset email; is email needed at all?

## Bottom line
- **Every provider below needs a domain you own to email arbitrary users.** None can verify `*.vercel.app` (Resend: "a domain you own ... not a shared or public domain"). Exceptions are sandbox/test modes that only reach the owner or a few pre-verified addresses, which is useless for a public app.
- **Cheapest path with email:** buy a domain (~$10-15/yr, uncited estimate) + Resend or Brevo free tier ($0 volume cost). Needs DNS records once.
- **Lowest friction, no email:** **Sign in with GitHub and/or Google (OAuth)**, no passwords, no reset flow, $0, no domain. Keep email+password only if the owner wants it; then password reset needs the domain.
- Recommendation: **OAuth-only (GitHub first) for the public demo**, plus the existing no-account try mode. Defer email/password reset until a domain exists.

## Provider comparison (free tier, domain need, signup friction)
| Provider | Free tier | Domain needed to send to anyone? | Notes |
|---|---|---|---|
| Resend | 3,000/mo, 100/day, 3 domains [1] | Yes: "You must add and verify at least one domain" [2]. `onboarding@resend.dev` only sends to your own account email [3] | Own signup + API key. Node SDK exists (not re-verified here). |
| Postmark | 100 emails/mo, no overages, no expiry [4] | Pricing page doesn't state; not verified | 100/mo is thin but fine for ~100 users resetting rarely. |
| SendGrid | **No free plan.** 60-day trial, 100/day, then paid from $19.95/mo [5] | Docs steer to domain authentication [6]; single-sender not covered on that page | Secondary sources only for retirement [5]; Twilio changelog not fetched. Skip. |
| Mailgun | 100/day, 1 custom domain [7] | Sandbox domain limited to 5 authorized recipients [8]; custom domain needed beyond that | Reports conflict on whether a card is required [8]. Skip. |
| Amazon SES | $0.10 per 1,000 [9]; new-account credits up to $200, 6-month free plan [9] | Sandbox: send only **to** verified addresses, 200/day [10]. Production access request, response within 96h [10]. Single email-address identity is allowed instead of a domain [11] | Highest friction (AWS account, sandbox exit). Cheapest at scale, irrelevant at 100 users. |
| Brevo | 300/day, transactional counts toward it, no expiry, no card [12] | Brevo's own setup says verify a sending domain [12]; free-mail From addresses get swapped (Gmail rule) per a secondary source [12]. Not confirmed from Brevo docs (help pages returned 403) | Most generous free daily cap. Account approval step [12]. |

## Vercel Marketplace
- Resend is listed on the Marketplace, described as "Vercel Native"; installing creates an API key stored as `RESEND_API_KEY` in the project; CLI: `vc i resend` [13].
- `vercel integration add <slug>` provisions a resource, installs the integration if missing, connects it to the linked project, and runs `vercel env pull`; flags for non-interactive use [14]. So `vercel integration add resend` should work with no dashboard clicking for the key. **Unverified:** whether it prompts for terms/billing in a browser (`accept-terms` "requires an interactive terminal and human confirmation"; `--yes` only for neon [14]) and what plan it picks. The listing says "Pro plans available from $20" [13] and does not show a free plan. Test with `vercel integration add resend --help` (lists products and billing plans [14]) before assuming $0.
- Native integrations are meant to avoid creating a separate provider account [15], but this does **not** remove the domain requirement: you must still add and verify a domain in Resend [2].
- No other email integration was visible on the Messaging category page (page was truncated; Knock and Novu are notification platforms, not SMTP/API senders) [16]. Run `vercel integration discover email` to confirm; `vercel` CLI is not installed in this environment so I could not.

## Avoiding email
| Option | Needs email? | Needs domain? | Friction |
|---|---|---|---|
| GitHub OAuth (Better Auth) | No for sign-in. Gotcha: private primary email gives `email_not_found`; use a `mapProfileToUser` fallback [17] | No. Callback URL is just your deployed URL [17] | Create an OAuth app in GitHub settings, copy client id/secret, set callback. ~5 min, one-time, manual. |
| Google OAuth | No | No | Create client in Google Cloud console [18]. Public use: scope-based verification is required for sensitive scopes; verification not required while in Testing status [19]. Basic sign-in scopes' exact threshold not confirmed from sources fetched. Heavier than GitHub. |
| Passkeys (Better Auth plugin) | Docs don't require email; passkey-first registration can create a user without one [20] | rpID defaults to hostname of baseURL; `vercel.app` hostname works as rpID in principle [20] (not tested) | Built on SimpleWebAuthn; stability not stated in docs [20]. Lost device = lost account unless a fallback exists. Good for a second factor, risky as sole login. |
| Magic links / email OTP | Yes | Yes | Same email problem. |
| Email+password with reset | Yes: Better Auth requires you to supply `sendResetPassword`; it does not send mail itself [21] | Yes (via provider) | Current state of the app. |

Library notes:
- **Better Auth + Express:** mount `toNodeHandler` on `/api/auth/*` (v4) or `/api/auth/*splat` (v5) before body parsers; **ESM only, CommonJS unsupported** [22]. Check the server's module format before adopting.
- **Auth.js `@auth/express`:** labelled experimental, "API will change"; ESM only [23]. Prefer Better Auth, or plain `passport-github2`/`arctic`-style code if the owner wants minimal deps (not researched).

## Recommended path and costs
1. **Now ($0, no domain):** add GitHub sign-in (optionally Google later). Keep existing email+password accounts working; hide or disable "forgot password" until email exists. Existing users can be linked by email on first OAuth sign-in (design decision, not researched).
2. **If the owner wants password reset:** buy one domain; add Resend free tier (3,000/mo, 100/day [1]) or Brevo free (300/day [12]); verify via DNS records. Try `vercel integration add resend` first to avoid manual key setup, but confirm plan/pricing with `--help` since the listing shows only $20+ [13][14]. Use a subdomain (Resend recommends e.g. `updates.example.com` [2]).
3. **Cost summary:** OAuth route $0. Email route about the cost of a domain; the sending itself is $0 at this scale on Resend/Brevo free.
4. **Do not use** SendGrid (no free plan [5]), Mailgun (sandbox 5-recipient limit [8]), or SES (sandbox + approval wait [10]) for this.

## Open items for the owner
- Does he want email+password at all in the public build? Dropping it removes the whole email dependency.
- Is spending ~$10-15/yr on a domain acceptable? (Earlier note: no new subscriptions without his say.)

## Sources
1. https://resend.com/pricing
2. https://resend.com/docs/dashboard/domains/introduction
3. https://resend.com/docs/knowledge-base/403-error-resend-dev-domain
4. https://postmarkapp.com/pricing
5. https://mailfully.com/blog/sendgrid-free-plan-alternatives (via search result summary; secondary)
6. https://www.twilio.com/docs/sendgrid/ui/account-and-settings/how-to-set-up-domain-authentication
7. https://www.mailgun.com/pricing/
8. https://www.mailgun.com/blog/dev-life/build-transactional-workflows-for-abandoned-cart-notifications/ (via search summary; also https://mailtrap.io/blog/mailgun-sandbox-tutorial/)
9. https://aws.amazon.com/ses/pricing/
10. https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html
11. https://docs.aws.amazon.com/ses/latest/dg/creating-identities.html
12. https://www.brevo.com/features/email-api/ and https://www.brevo.com/free-smtp-server/ (via search summary); https://yamm.com/blog/brevo-pricing/ (secondary, Gmail rule). Brevo pricing and help pages could not be fetched (page empty/403).
13. https://vercel.com/marketplace/resend
14. https://vercel.com/docs/cli/integration
15. https://vercel.com/docs/integrations/create-integration/marketplace-product
16. https://vercel.com/marketplace?category=messaging
17. https://www.better-auth.com/docs/authentication/github
18. https://developers.google.com/identity/protocols/oauth2/web-server
19. https://support.google.com/cloud/answer/10311615
20. https://www.better-auth.com/docs/plugins/passkey
21. https://www.better-auth.com/docs/authentication/email-password
22. https://www.better-auth.com/docs/integrations/express
23. https://authjs.dev/reference/express

Caveat: fetches used a summarizing model; Node SDK existence for each provider was not separately verified from docs.
