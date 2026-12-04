# How SocialUs works

Briefing for idea chats, drawn from the plan, ops and web repos. It stands alone. **[unverified]** marks anything not checked against the code or a dated ruling.

## What it is

**SocialUs is a map-based app where the people of one town find and support each other. The message: "Locals, finding and supporting locals." Businesses are one kind of local among many, never the point.**

- It is never another business listing site. At launch it is "a yellow pages of organizations, not a white pages of people."
- SocialUs is built for the primary benefit of its members; they are not investors or payees, and no return is promised. SocialUs takes transaction income. Legal structure lives in the private legal repo.
- One market for now: the Sacramento area, opening to sign-ups 2027-01-06 as a beta to about April–May 2027. There is no "near you".
- No build freeze: approved work builds in its lane order.

## Ethos: the soul lines

**The lines every design call is checked against. Only never-extractive is [always]; the rest can change if we find something better.**

- We assume the best of each other.
- Everything we do benefits all of us, not a few.
- You choose. It works for you. Never extractive.
- We build the system, then get out of the way.
- Locals supporting locals.
- We evolve with our members however they evolve. The PM: "I only plan one day ahead whereas someone else may plan a year ahead."
- Defaults: trust first, offer a choice, share the benefit, make it self-serve, pick the well-worn path.
- Data serves the members it comes from. Never sold; opting out is one step.
- AI helps people and doesn't replace them. What an assistant knows belongs to the member, can be exported and deleted, and never trains anyone else's model.

**Find vs Discover.** Find is the tool: you look for something specific, and results are never reordered by payment. Discover is the fun: you browse with nothing in mind, and an algorithm may serve what interests you. Paid promotion, if it ever exists, is allowed on Discover only, and marked.

**Words we don't use.** People are never a category: no creators, vendors, sellers, makers, supporters or consumers. A person is "you." No chip or pill UI anywhere.

## The nouns

**Members make Pages; Pages post; members heart, save and get updates. Everything is listed under one shared label list.**

- **Member.** A person with a private account (Privacy, below).
- **Page.** Anything local with a purpose: gather, sell, offer or create. A business or a group. A Page needs a location to show up anywhere.
- **Unclaimed Page.** A real business added from public info. The owner claims it with a code emailed to an address at the business's website domain and owns it at once; claim by phone is built but off. Anyone can ask to remove an unclaimed Page; it hides at once.
- **Posts and their kinds.** A Page posts one of seven kinds, each with a shelf life; then it leaves Explore and search for "Earlier" on the Page.
  - Event and Reminder: until the date passes.
  - Offer (sale): its end date, else 7 days, never past 30.
  - Update (news): 7 days. Limited: 14 days. Hiring: 30 days.
  - **Proposal:** "would people want this?" Members tap "I'm in" (with a size) or "I can help" in one of eight roles; a count and goal bar show, the poster sees who. No money moves. 14 days.
- **Person posts** (without a Page, live). Lost & found, Free / for sale, Ask a neighbor. Up to 3 at once, 7 or 14 days. One answer instead of comments, "I saw it" or "I'm interested", seen only by the poster. Signed-in readers only. Posting needs a confirmed phone, not open yet, so only test accounts can post.
- **Listed under.** Pages and posts pick up to 3 labels from one shared list (12 top, about 65 finer). Free-typed tags are refused; pick none and labels are suggested from your own words.
- **Heart.** "I like this." The Page's managers see who; counts are not public. Feeds taste.
- **Save.** "Keep this for later." Private, listed on You. **Remind me / Add to calendar** on dated posts.
- **Get updates.** A Page's news by push, replacing promotional email; the owner never gets your contact details.
- **Shelves.** Explore is rows: what you get updates from, then Next 7 days, then rotating themed shelves (seasonal ones by date; order rotates per member per day). The ruled order is this week, then later, then Pages after the timely posts; today the list below the shelves mixes Pages and posts by last update.
- **Search groups:** time first (Today, Next 7 days, This weekend, Coming up), then Pages by kind, then posts by kind, then "From neighbors."
- **Taste** (Get specific, F113: approved, not built). "More like this" taps teach a taste record the member never has to manage; once enough agree, You shows a short summary they confirm or fix. Discover leans on it; Find only uses it to order and never hides a result. Ruling: no checkboxes or manual strength pickers as the main way in.

## Journeys

**Sign in with an emailed code, one onboarding screen, then Explore. Owners answer one question and land on a draft Page.**

**A member:**
1. The front page is for signed-out visitors. Enter an email, then the emailed 6-digit code; sign-up and sign-in are one step.
2. One onboarding screen: legal name (private), display name, zip, 18+ and Terms. The zip picks the market, or a waitlist if the town isn't open.
3. An optional "What are you into?" step.
4. Explore: one top row with search (What, Where, When), ➕ to create, and You. No bottom bar.
5. Everything under The nouns, and reporting.

**An owner:**
1. ➕ then "What are you starting?" Four answers set the purpose and make a draft Page.
2. Before publishing: name, where, description, Listed under, optional photo, and one line: "By posting you agree to the Terms."
3. Post: pick a kind first, then write.
4. Or claim an existing unclaimed Page.

**Reports, courtesy first.** A first report sends the poster a courtesy notice and the post stays up. A second report from someone else hides it for a person to review. Threats and sensitive content hide at once, and a sensitive-content poster is never told who or why.

## Stack and architecture

**A Next.js web app on Vercel, a Supabase Postgres database, and GitHub Actions for everything scheduled. No servers of our own, no GPU.**

- **App:** Next.js 16 and React 19 on Vercel; a merge to main deploys to production. Vercel Hobby (free) per the ops docs **[unverified against the dashboard]**.
- **Database:** Supabase Postgres (Free; Pro, $25/month, two weeks before launch) with PostGIS, pgvector (unused) and text search. Row-level security on every table.
- **Writes** go through one action layer: a named handler with a checked input per change.
- **Migrations:** applied by a manual GitHub workflow, with a daily drift check.
- **Scheduled jobs** (GitHub Actions): update pushes and a Thursday "this weekend" push, bug-report filing, nightly tests, a daily read-only production check, tap-speed checks, the venue-events import, test-account activity, and purges (deleted Pages after 14 days, IP records after 1 year).
- **Seeders and importers:** test personas (local only); real businesses loaded as unclaimed Pages; a daily reader of venues' own event pages (obeys robots.txt). None calls a model.
- **Other services:** Resend email and Mapbox maps (free tiers), Web Push with our own keys; Sentry wired but off until a key is set, Twilio parked until the PM adds keys.
- **AI in use today:** two places, both Anthropic, both only when a key is set: a first read of reported posts (shadow mode: it records, a person decides) and labelling members' bug reports. Detail: the AI briefing.

## Privacy and data rules

**You is private. Members see each other's display name and avatar only. Operators alone see legal name, email and phone. Nothing is sold.**

- No public member profile, ever (ruled).
- Your zip is never shown. A Page's exact address shows only if the owner makes it public.
- The address and time of every post and upload are kept for operators and deleted after one year.
- Any AI provider gets content only, never names, emails or member details. Suspected child-safety content is never sent to an AI.
- The privacy page is a draft; retention periods, an Anthropic processor agreement and the full processor list are on counsel's to-do list.

## How decisions flow

**The PM gives direction; agents research options with a recommendation; the PM decides.**

- **Decision rule:** 2–3 precedents first. A well-worn pattern: the agent decides and builds ("Path: well-worn"). Anything touching a ruling, legal, privacy, money or member trust goes to the PM as A/B/C with a recommendation ("Path: new territory").
- **The PM decides** ideas, what goes in each version, and the words and look; agents decide the rest. New user-facing copy and anything reaching production go to the PM.
- **Who builds:** Cowork plans in the plan repo; Dispatch, the PM's phone-side agent, turns each ask into a web Issue; Code agents build it: tests seen failing first, a reviewer agent's pass, self-merge when green, which deploys. Each PR says "PM doesn't need to review" or gives three phone steps to check it.
- **The record:** each ruling is dated and lives in the doc it governs. STATUS is generated.

## Known gaps between rulings and the app

**[verified in code 2026-12-04]**
- "Near you" wording is still live in the app title, share image and weekend push.
- The /join page still says "vendor."
- "Neighbor" wording is live (Ask a neighbor, /neighbors) though the PM asked for "locals".
