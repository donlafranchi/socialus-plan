# Your to-do list

**As of 2026-12-05** · Source: hand-written · Maintained by: hand (set by tend-docs from the last commit date; the owner confirms on next edit)

Everything only you can do: set-up, accounts, calls and reviews, now and before launch. App features are not here; ask an agent "what's next" for those.

Agents keep this list. When you finish something, say so and the line is deleted; git keeps the history. Steps live behind each link, never here.

## Focus: open Sacramento as a beta, Wednesday January 6, 2027

The PM, 2026-11-23: "B." then "Approve launch B". Must-haves only; a private dry run with a few invited testers the week of Dec 28; stickers, item tags and Google/Apple sign-in follow in January; AI chat, values and the blue dot, the pulse map and floating wishes come later. [Brief](planning/briefs/sacramento-launch-campaign-2026-11-22.md) Your part, in order:

1. **By Nov 29: four steps that gate the build.**
   - **Twilio:** open an account and create a Verify service (no number to buy). Phone sign-up can't text a code without it. [Steps](https://github.com/donlafranchi/socialus-web/issues/707)
   - **Resend:** add socialus.org. Waitlist invites, the vendor and patron emails and the urgent-report alert go by email. Free tier: 100 a day. [Steps](https://github.com/donlafranchi/socialus-web/blob/main/INFRASTRUCTURE.md#6-transactional-email)
   - **Supabase Pro** ($25 a month), spend cap on: free pauses after a quiet week and has no daily backups. [Steps](https://github.com/donlafranchi/socialus-web/blob/main/INFRASTRUCTURE.md#2-database-and-auth)
   - **Alert steps:** finish monitoring (Sentry, Vercel spend, UptimeRobot), item 3 under "Everything else" below.
2. **By Nov 26: hand your copywriter the words:** the homepage (your 11-21 draft [copy brief](planning/briefs/homepage-copy-brief-2026-11-21.md) and [intent brief](planning/briefs/homepage-intent-brief-2026-11-21.md)), the sample prompts, the "is my town open?" answers, the first vendor and patron email wave, and the waitlist storyboard. [Storyboard](planning/briefs/waitlist-join-journey-2026-11-12.md) Words back by Dec 11; you approve by Dec 15. Launch B assumes the homepage's first slice is rules only (A); [brief](planning/briefs/town-before-it-opens-2026-11-21.md).
3. **By Dec 4: walk the waitlist on your phone:** [socialus.org/join/waitlist](https://socialus.org/join/waitlist), signed in as operator, and say what felt wrong. Then apply the one migration that keeps name, number, zip and plans with each entry: `gh workflow run apply.yml -R donlafranchi/socialus-web --ref 1299-waitlist-answers -f confirm=apply` (phone: Actions → Apply migrations → Run workflow → branch `1299-waitlist-answers` → type `apply`).
4. **By Dec 4: pick where the Sacramento market ends** (E recommended: the hour you ruled 10-27, not built yet). [Brief](planning/briefs/sacramento-market-edges-2026-11-23.md) Same day: **ask counsel whether the beta Terms and Privacy hold for real sign-ups** before the company exists. The question is written up in your legal repo.
5. **By Dec 15: the Mapbox production key,** locked to socialus.org. [Steps](https://github.com/donlafranchi/socialus-web/blob/main/INFRASTRUCTURE.md#4-maps-and-geocoding) Same day: **say where the three landing pictures came from** (town square, main street, park, from your 2026-10-31 concept): no source or licence is recorded, so commercial-use rights are unverified; and **write the positive posting reminder,** one line that encourages good, decent posts (a marked placeholder holds its place).
6. **By Dec 18: say who watches the report queue in opening week,** and how fast.
7. **Week of Dec 28: the private dry run** with a few invited testers, not the waitlist.
8. **Wednesday Jan 6: Sacramento opens** as a beta.

In January, after opening: approve and order the stickers (new spend); join the Apple Developer Program ($99 a year, your exception to "no new paid tool before go-live") and set up Google and Apple sign-in (a free Google Cloud client and Sign in with Apple; agents send the steps).

Later, not now: whether reported or repeat accounts are asked for a photo ID.

Agents' part, all milestoned for Jan 6: phone sign-up, new accounts start small, screening every post before it publishes (in shadow first), the safety package, the launch-blocking checks, the rules-only homepage with "is my town open?", sample prompts, the invite send and the first email wave.

## Everything else, in order

1. **Give cloud threads the store (about 5 minutes).** In Claude project settings, give cloud threads a cloud environment that allows www.socialus.org and saves the store key, so the six new practices can be proposed for your approval.
2. **Confirm the rulings the knowledge store will rest on (four short reviews, phone).** A blind test showed the store misses many of your specific rulings; each review lists the ruling, its reason and what an agent guessed. Tick "right" or "needs change" for each, or say it to an agent. Once these are confirmed, agents write the missing records and the rest of the store round follows. Start with the high-confidence one: [1](https://github.com/donlafranchi/socialus-web/issues/1635), [2](https://github.com/donlafranchi/socialus-web/issues/1636), [3](https://github.com/donlafranchi/socialus-web/issues/1637), [4](https://github.com/donlafranchi/socialus-web/issues/1638).
   - **Then apply the store's search update (one tap):** lets agents search the store by several words. `gh workflow run apply.yml -R donlafranchi/socialus-web --ref 1612-search-by-words -f confirm=apply` (phone: Actions → Apply migrations → Run workflow → branch `1612-search-by-words` → type `apply`).
3. **Run the report test with three accounts.** Proves the AI first read on reports. [Steps](https://github.com/donlafranchi/socialus-web/issues/220)
4. **Decide the one-strike policy.** How we treat people trying to get over. [Options](planning/research/one-strike-2026-11-06.md)
5. **Finish monitoring (about 15 minutes, computer).** [Detail](https://github.com/donlafranchi/socialus-web/blob/main/INFRASTRUCTURE.md#11-error-tracking)
   - **Sentry, check what was sent unscrubbed (11-16 to 11-26):** for ten days error reports went out without the email, phone and search-term scrubbing (fixed now). In Sentry, Issues → socialus-web → last 14 days: open each issue first seen since 11-16; if its URL or message shows an email, phone number or someone's search words, tick it and Delete. Then Project Settings → Security & Privacy → turn on Data Scrubber and Use Default Scrubbers. Or sign in to Sentry in the app's browser pane and tell an agent to do the check.
   - **Vercel, spend alert:** vercel.com → team socialus → Settings → Billing → Spend Management → set **$60**, notifications on, leave "Pause production deployments" **off** → Save.
   - **Previews, your call (Pro lifted the build cap):** A) keep them off (now); B) previews only for PRs marked for your look, each pointed at a test database, about 3 cents a build (recommended: you see UI before it is live, members' data stays out of it); C) previews for every PR, the same, more builds.
6. **Open the remaining accounts:** a free HUD account (web #849) and Cloudflare image safety (child-safety scanning no longer needs an NCMEC account, so it can go on now). Also file the private Supabase support ticket.
7. **Talk with 5 people who have tried SocialUs,** after the landing page and sign-up are live (the PM, 2026-11-12). Real evidence for the next calls. [Plan](planning/research/founding-circle-2026-10-21.md)
8. **Read the wording waiting for you:** decency lines, Remind me, search card. [Wording](planning/research/rules-review-2026-10-25.md)
9. **After the waitlist: pick the reward for bringing people in, how new kinds of business are welcomed and the map pins.** [Brief](planning/briefs/unmet-search-and-welcome-2026-11-12.md)
10. **React to ideas:** scouts, artists, outer counties, outreach. [Ideas](planning/research/local-creators-2026-10-21.md)
11. **After the waitlist and the chat-first first slice: shop by your values and the blue dot, pick the first slice.** [Brief](planning/briefs/shop-by-your-values-2026-11-21.md)
12. **Who is local here?: pick the first slice** for showing the person behind a Page (A recommended: the owner's card with up to three pasted clips). [Brief](planning/briefs/who-is-local-here-2026-11-23.md)
13. **After January 6: pick how we prove our costliest promises** (A recommended: random-sequence tests on sign-up and bans, no new plugin). [Review](planning/research/proving-promises-2026-11-26.md)
14. **Answer the product calls from the chore cleanup (about 10 minutes, phone).** Eight short questions, each with a recommendation: the old knowledge store's unfinished work, the help page and logo for opening, map pins, a visitor's area, later ideas to keep or drop, prepaid lines, businesses with no website, seeded fitness classes. Say the letter for each to an agent. [List](https://github.com/donlafranchi/socialus-web/issues/1569#issuecomment-7418629748)

Low priority: in Cloudflare, delete the leftover Worker named socialus-plan-dashboard.

## Before launch (production, April to May 2027)

| When | What | Why |
|---|---|---|
| January 1, 2027 | **Form the company (LLC).** Specifics live in socialus-legal. | Commercial hosting terms, child-safety registration and card payments all need it |
| After the company, by 2027-04-01 | **Register with the NCMEC CyberTipline** and switch off the manual form. [Runbook](https://github.com/donlafranchi/socialus-ops/blob/main/operations/staff-safety.md) | Required reporting; the beta uses the public form, which can't take images |
| From 2027-03-01 | **Re-review paid tools now that budget opens:** feature flags, GitHub and Vercel plans. [Runbook](https://github.com/donlafranchi/socialus-ops/blob/main/operations/go-live-paid-tools.md) | We built our own until there was money |

Vercel Pro is on since 2026-11-16 ($20 a month). About $48 a month in all at launch, before usage.
