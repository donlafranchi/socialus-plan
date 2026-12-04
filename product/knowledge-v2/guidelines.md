# Guidelines (38)

Generated from the knowledge store v2 seed (socialus-web #1559). Read-only: do not edit here. The store replaces this folder when it is live (#1558).

## Owners reach people without their contacts  `guideline.owners-reach-without-holding-contacts`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.technology-works-for-people*

A Page owner reaches the people who get their updates without holding their contact details; support alone sends no notification.

**Why:** The PM (2026-09-17): "There could be a get updates button. This should be in place of emails from vendors with offers etc." / "Where a support is perhaps a softer signal."

## Values are private  `guideline.member-chooses-who-sees-their-values`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.people-organize-to-shape-their-future*

Each member chooses whether their values are private, shared or public; values steer what they see and, shared, can encourage others.

**Why:** The PM (2026-10-01): "A persons values are only known to them. This will stay private." and "We probably shouldn't let consumers or producers search on values."

## The owner sets location precision  `guideline.owner-sets-location-precision`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.you-choose*

A Page's location is the address or neighbourhood its owner chose, never a guess; the platform never snaps, rounds or coarsens it.

**Why:** Confirmed 2026-09-12. 2026-11-27: a pin the owner did not choose is a confident wrong answer. The address field says it is public before anyone types (2026-09-09).

## Signed out reads as a stranger  `guideline.signed-out-reads-as-stranger`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.you-choose*

Visitors read what a signed-in stranger to the Page can; every write needs an account; no member's privacy loosens for a visitor.

**Why:** The PM, picking A for F134 (2026-11-12). (2026-09-30): "Signed out and signed in see a front door." An account buys continuity, not identity (2026-09-18).

**Check:** SQL policies (F134); socialus-web tests/f134-signed-out-explore.test.tsx

## Producers see aggregates only  `guideline.producers-see-aggregates-only`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.local-money-stays-local*

Page owners see who did a deliberate, visible act (reacted, RSVP'd, followed, joined); passive acts (viewing, searching) they see only as counts and trends, never who. Search is global, not per Page: owners get it as market intelligence where relevant (trends, timely searches), anonymized and in aggregate. Outliers may come; the PM decides them.

**Why:** The PM (2026-11-15): "We're not gonna tell producers what each individual user search, but it should say such so many people search for this thing in these areas". (2026-10-01): "We aren't 'rating' people." / The PM (2026-11-30): deliberate vs passive acts; search is business/market intelligence for Page owners.

**Check:** socialus-web tests/search-demand-db.test.ts

## Analytics stay in house  `guideline.analytics-in-house`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.technology-works-for-people*

Product analytics are counts in our own database, with no member id and nothing sent outside; a member who opts out is never counted.

**Why:** The PM, picking A for F133 (2026-11-12).

**Check:** socialus-web tests/usage-counts-db.test.ts

## Learn from deliberate acts  `guideline.learn-from-deliberate-acts`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.real-relationships-in-real-life*

Taste is learned from asks and deliberate acts (saves, 'More like this', follows); never from opens, views, time spent or scrolling.

**Why:** The PM (2026-11-25): "I essentially want the likes or "show me more like this" button to be something the user doesn't need to manage and perhaps is ephemeral and always evolving."

## Recognition only  `guideline.recognition-only`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.real-relationships-in-real-life*

Recognition for helping a community grow (points, a rank, a Founder badge) carries no money, perks or promise of future value.

**Why:** The PM (2026-11-28): "We want the people who help us grow gain status and be recognized for helping shape the future." Any wording about future value goes to socialus-legal first.

## Two privacy levels  `guideline.two-privacy-levels`
*holds: for-now · status: pm-reviewed · domain: trust-and-safety · serves: principle.technology-works-for-people*

Privacy has two levels: member to member is strict; staff see the data their role needs, gated by roles and permissions.

**Why:** The PM (2026-10-09): small-count suppression on staff metrics is "too far". (2026-10-12): "We are tracking, just not for shareholder benefit."

## Moderation grows with the community  `guideline.moderation-grows-with-the-community`
*holds: for-now · status: pm-reviewed · domain: trust-and-safety · serves: principle.encourage-dont-police*

Moderation grows with the community. Few members (now): agents read, sort and act on routine reports, logged and undoable; the PM sees only the worst and what an agent isn't sure of, at the least cost of his time and money. Many members (later): members moderate their own Pages and towns, SocialUs handles only the worst, agents assist both. The switch point is set when member numbers make it real. With one person, three layers: (1) automatic tools screen first (known child-abuse image matching, a text screen for clear threats); (2) members' reports and agents handle the rest: a first report sends the poster a courtesy notice, a second hides it automatically and goes to agents; new accounts are rate-limited; (3) the PM is alerted at once only for child content (the legal report) and credible threats of harm, and gets one daily digest of everything else. AI moderation runs in the background first and goes live only after a passing test and the PM's sign-off. The PM's review happens in a phone-friendly queue outside the app; the tool is picked when report volume is real.

**Why:** The PM (2026-11-30): protect his time and expenses; members as moderators later. Precedents: Reddit, Discord, Nextdoor. / The PM (2026-11-30) chose A: designed around one person's limited availability. Precedents: Cloudflare CSAM Scanning Tool, Thorn Safer, Hacker News and Reddit flag thresholds, Discord verification levels.

## Keep only what acts on bad faith  `guideline.keep-only-what-acts-on-bad-faith`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.you-choose*

SocialUs keeps only what it needs to act on bad faith: the phone number, and the IP address and time on each upload and post. Seen only by SocialUs, used only for abuse and legal requests, disclosed in the privacy policy. How long it's kept is parked for an expert (one year for now).

**Why:** The PM (2026-11-30).

## Public facts start unclaimed pages  `guideline.public-facts-start-unclaimed-pages`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.you-choose*

Public business facts may start an unclaimed Page, labeled as a sample and credited to its source; the owner can claim, change or remove it. Anything pulled from a person's own account (their Instagram, their calendar) needs their consent.

**Why:** The PM (2026-11-30). Precedents: Yelp, Google Maps listings owners claim. Matches #909's unclaimed-Pages loader.

## No pull back  `guideline.no-pull-back`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.technology-works-for-people*

We notify members about what they asked for, not to pull them back in; how much people use SocialUs is not a target to raise.

**Why:** The PM (2026-11-30). Precedent: Center for Humane Technology.

## Names by dispute not reservation  `guideline.names-by-dispute-not-reservation`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.encourage-dont-police*

Squatting and impersonation are handled by policy, not by reserving names: Page names implying official status ('official', 'city of') are held for verification, and the real owner can claim a name through a dispute process.

**Why:** The PM (2026-11-30). Precedents: Instagram, X and Reddit impersonation and name-dispute policies.

## Agents sort algospeak  `guideline.agents-sort-algospeak`
*holds: for-now · status: pm-reviewed · domain: trust-and-safety · serves: principle.encourage-dont-police*

When members use words the app doesn't know, agents read them in context and sort each one: a new trend feeds tags and market intelligence; a way around the rules goes to moderation. Nothing is blocked for a word alone.

**Why:** The PM (2026-11-30) chose A: unknown words are their own item, judged good or bad by context. Fits guideline.moderation-grows-with-the-community.

## Compete in the open, protect the person  `guideline.compete-in-the-open-protect-the-person`
*holds: for-now · status: pm-reviewed · domain: trust-and-safety · serves: principle.people-organize-to-shape-their-future*

Friendly competition is welcome: leaderboards, progress bars, referral and most-requested lists are all allowed. A person appears by name only if they opt in; every other count shown is an anonymized aggregate past the privacy floor.

**Why:** The PM (2026-11-30): "there is no ban remove all bans"; members may want a leaderboard of how they helped the platform grow; protect individuals and keep aggregates anonymous. No earlier ban had the PM's words behind it.

## Link, don't copy  `guideline.link-dont-copy`
*holds: for-now · status: pm-reviewed · domain: communications · serves: principle.local-money-stays-local*

Facts that already live elsewhere (hours, phone, menus, booking, reviews) are linked from their source, not re-entered here. A Page points to where the truth is kept.

**Why:** The PM (2026-11-30): "we are trying to not reproduce information easily found elsewhere … simplify what we create so one kind of thing can accommodate many uses … a less is more mentality." Precedents: Linktree, Product Hunt, Apple Business Connect.

## One thing, many uses  `guideline.one-thing-many-uses`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.technology-works-for-people*

Prefer one flexible thing to many near-copies: a Page with sections serves a shop, a band or a park. A new need adds a section, not a new type.

**Why:** The PM (2026-11-30): "we are trying to not reproduce information easily found elsewhere … simplify what we create so one kind of thing can accommodate many uses … a less is more mentality." Precedents: Notion blocks, Shopify sections, schema.org Organization.

## Less is more  `guideline.less-is-more`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.technology-works-for-people*

Build the least that helps people discover and support locals, then add what members ask for. The minimum: a Page (name, town, short story, links out), posts that point to an offer or event, chat and search, back and follow.

**Why:** The PM (2026-11-30): "we are trying to not reproduce information easily found elsewhere … simplify what we create so one kind of thing can accommodate many uses … a less is more mentality." Precedents: Basecamp's Getting Real (build less), the lean MVP. Requests surface through feedback triage and search demand.

## Kind on top, explicit underneath  `guideline.kind-on-top-explicit-underneath`
*holds: for-now · status: pm-reviewed · domain: trust-and-safety · serves: principle.encourage-dont-police*

Three layers of saying what we expect: the app's design and copy are positive and encourage decent behavior; the (i) explainer says plainly what we will and won't tolerate; the Terms of Service spell it out in full.

**Why:** The PM (2026-12-01): copy is positive, the rest is more explicit. Precedents: layered privacy notices (UK ICO); Nextdoor's Kindness Reminder over its Community Guidelines and Member Agreement; Airbnb's Community Standards under its Terms.

## A map appears when where decides  `guideline.maps-when-where-decides`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.local-money-stays-local*

Chat brings up a map when location is what decides the answer. Primary cases: what's on near me now or soon; where someone will be next (a market seller's stops); comparing by part of town; how active a town is. There may be others. Services that come to you, and online-only businesses, don't need one. An exact address shows as a pin and an area as a soft circle, never a guessed point. Activity maps show only groups past the floor of 10 people, so no individual can be singled out.

**Why:** The PM (2026-12-01): "We need use case data or we need more specific instances for when a map is useful"; the primary ways, not the only ones. Precedents: Google Maps, Airbnb and Yelp (map when place decides, list when it doesn't); Strava's 2018 heatmap exposed military bases because it had no floor. Neighborhood search and vouching wait until members ask.

## A Page helps a visitor decide it's worth visiting  `guideline.a-page-helps-visitors-decide`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.local-money-stays-local*

Publishing needs a name, a town and a short story. A way to reach the owner is not required, but the app tells the creator when none is added, since visitors look for one. Everything else is a section the owner can add, and the app encourages the ones that win people over: pictures, video and GIFs first. Other sections include who is behind the Page, a locals' tip summary, a patron score, a like score and a follower count. Any section that helps a visitor judge a Page is welcome. Facts that live elsewhere (hours, menu, booking) are linked, not retyped.

**Why:** The PM (2026-12-01): media may be the most important thing for converting someone, so encourage it; allow many kinds of sections; contact is encouraged, not required (there can be good reasons to withhold it). Precedents: Google Business Profile (photos drive engagement; name, place, category as the core), Airbnb (photos lead the listing), Linktree (links out), Apple Business Connect. Scores must come from real activity, as Yelp's filtered reviews show.

## Local independents lead  `guideline.local-independents-lead`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.local-money-stays-local*

SocialUs puts locally owned, independent businesses first. Larger companies are welcome but not boosted: a Page is one place, creating one asks whether the business is owned and run locally, and a Page for part of a larger company carries a plain label and gets no extra visibility. There is no hard size line; the details are tuned with real Pages.

**Why:** The PM (2026-12-01): friction for large businesses, framed as supporting independent and local-first. Precedents: Faire and BALLE (community defined by independent local ownership); Etsy's 2013 outside-manufacturing change and later tightening of creativity standards (what happens without it).

## One honest door in  `guideline.one-door-in`
*holds: for-now · status: pm-reviewed · domain: communications · serves: principle.local-money-stays-local*

There is one way in: the join page pitches and leads to sign-up, and its wording doesn't narrow us to one kind of maker. Sign-up is phone first, needs an open town, and has guards against fraud and abuse. It says plainly what the app is for. Creators agree to the rules once before their first Page goes live, and again when the rules change. Visitors from a closed town join its waitlist; their answers stay staff-only.

**Why:** The PM (2026-12-01) approved the joining plan. Precedents: Nextdoor (verified, one front door), Meetup, Strava (ask the least that keeps people safe).

## A post announces; the Item holds the details  `guideline.posts-point-to-items`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.local-money-stays-local*

A post points to an Item on a Page (a person's own page counts) and announces something about it: a sale, an event, a request, an idea. Price, dates and terms live on the Item's Offer, not in the post. Posts are public or for followers, and owners can edit them. Anyone can offer, ask or propose, and free applies to any Item. A Proposal is how people create something new, so it is a core part of the app, not a later one.

**Why:** The PM (2026-12-01) approved the posts, offers and events plan. Precedents: Shopify (product and discount), schema.org (Offer on a Product), Eventbrite (event page plus announcements), Kickstarter and Groupon (proposal with a tipping point).

## One store, many areas  `guideline.one-store-many-areas`
*holds: for-now · status: pm-reviewed · domain: building · serves: principle.you-choose*

Product, design and marketing decisions live in the same knowledge store, each record marked with its domain, so there are no separate documents to maintain. Agents write and read the records; the PM decides. The same shapes serve every area: principles and guidelines for direction, trees for campaigns and experiments, concepts for the words. Values that must run (colors, sizes) stay in code, and the store holds the choice and its reason. Legal stays private and outside it.

**Why:** The PM (2026-12-01): the store exists because tracking decisions got unwieldy and the same will be true of design and marketing; one person, and no more documents to manage with agents. Precedents: Notion and Confluence spaces, Backstage catalog owners.

## Design values live in code; the store holds the why  `guideline.design-tokens-in-code`
*holds: for-now · status: provisional · domain: design · serves: principle.purpose*

Colors, type, radius, shadow and motion are written once, as design tokens in the app code. The store keeps the choice and its reason, never a second copy of the values.

**Why:** The PM, design-language doc and rulings (2026-09 to 2026-10); provisional until the full design system work (2026-12-01).

## Design widgets, not screens  `guideline.design-widgets-not-screens`
*holds: for-now · status: provisional · domain: design · serves: principle.purpose*

The interface is built for each request from a small set of well-designed widgets, one for each thing people do here: find, look at a Page or Item, compare, see where, respond (RSVP, I'm in), create (offer, ask, propose), and see how a town is doing. We design the widgets and the rules for combining them, starting from what members do in the story map. Each widget is chosen from good existing examples, not invented.

**Why:** The PM (2026-12-01): the earlier design principles predate the generated interface, so redo them for it. Replaces the older design-language principles (kept as history in the old store). Precedents: Google A2UI, MCP Apps (formerly MCP-UI: a tool returns sandboxed HTML the host renders) and Vercel's AI SDK (the model calls a tool and the app renders a component; its streamUI is experimental, so the pattern matters more than the feature), Material and Apple HIG (components and patterns).

## Everything is within reach of one hand  `guideline.design-within-reach`
*holds: for-now · status: provisional · domain: design · serves: principle.purpose*

On a phone, the main controls sit in a small floating island at the bottom center: the few things you reach for most, with chat and search first. Larger screens put them at the edges. It is an aim with reasons, not a prohibition. Menus and filters give way to the agent doing the work.

**Why:** The PM (2026-12-01): the earlier design principles predate the generated interface, so redo them for it. Replaces the older design-language principles (kept as history in the old store). Precedents: Vercel and Supabase mobile (floating bottom island, not generative), Steven Hoober's thumb-zone research, Apple Maps' bottom sheet.

## Talk or type, however people work  `guideline.design-talk-or-type`
*holds: for-now · status: provisional · domain: design · serves: principle.purpose*

Anything members can do in the app can be asked for by typing or by voice, and the agent does the steps: no hunting through filters or forms. Forms appear only to confirm or fill in what the agent couldn't. We adapt to how people prefer to work.

**Why:** The PM (2026-12-01): the earlier design principles predate the generated interface, so redo them for it. Replaces the older design-language principles (kept as history in the old store). Precedents: ChatGPT and Siri voice. The PM's view is that younger members prefer voice; worth checking with real members.

## The interface is honest and encouraging  `guideline.design-honest-and-encouraging`
*holds: for-now · status: provisional · domain: design · serves: principle.purpose*

It shows what is true, with no stock or fake imagery and no promises about the future. It never makes someone feel they failed on their own work (a zero, an empty state) and invites the next step instead. Owners see what visitors see, with their controls on top.

**Why:** The PM (2026-12-01): the earlier design principles predate the generated interface, so redo them for it. Replaces the older design-language principles (kept as history in the old store). Echoes the voice guide and kind-on-top-explicit-underneath.

## The look is chosen from what we actually have  `guideline.design-look-from-what-we-have`
*holds: for-now · status: provisional · domain: design · serves: principle.purpose*

The visual identity serves what members really upload, which may not be glossy photography, so it must work with ordinary pictures. Current direction: terracotta and the Aime typeface. The accent exists to show what you can act on, and it may change. The full brand and design system settles the rest. Design runs on phones first and laptops up to about 1440 pixels.

**Why:** The PM (2026-12-01): the earlier design principles predate the generated interface, so redo them for it. Replaces the older design-language principles (kept as history in the old store). Precedent: Airbnb works because its imagery is strong; ours may not be.

## Say only what works today  `guideline.say-only-what-works-today`
*holds: for-now · status: provisional · domain: communications · serves: principle.purpose*

What SocialUs says it can do lists only what is live and proven, by kind of person, with what can't be done yet in plain words: "not built yet" or "built, waiting on its checks". Never a promise about the future.

**Why:** The PM (2026-11, F129), approved in the tools plan (2026-12-04). Precedents: Apple's feature availability lists, Stripe's capability status.

## One audience, one message, one goal per campaign  `guideline.marketing-one-message-per-campaign`
*holds: for-now · status: provisional · domain: marketing · serves: principle.purpose*

A campaign has a single goal measured in members and Pages (for a town: the maker mix plus supporters that opens it), one audience and one message. Anything else waits for its own campaign.

**Why:** The PM (2026-12-04): sets direction by topic; agents draft the whole topic. Precedents: Cold Start (Andrew Chen, atomic networks), Nextdoor's neighborhood-by-neighborhood launches.

## Grow one town at a time  `guideline.marketing-town-by-town`
*holds: for-now · status: provisional · domain: marketing · serves: principle.purpose*

Marketing builds a town to the point it opens, then the next. Spend and attention follow the waitlist, and searches in unopened towns show where to go next.

**Why:** The PM (2026-12-04): sets direction by topic; agents draft the whole topic. Consistent with towns waiting so growth pays for itself. Precedents: Nextdoor, Cold Start.

## Test small, then spend  `guideline.marketing-test-small-then-spend`
*holds: for-now · status: provisional · domain: marketing · serves: principle.purpose*

Try a cheap version in one town, measure sign-ups and Pages created, then decide. Agents can't taste the market, so the market decides. Real local makers see drafts before money is spent.

**Why:** The PM (2026-12-04): sets direction by topic; agents draft the whole topic.

## Agents propose options; the PM decides goal, audience, message and go  `guideline.marketing-agents-propose-pm-decides`
*holds: for-now · status: provisional · domain: marketing · serves: principle.purpose*

Agents act as strategist, copywriter, channel specialist and analyst and bring two or three options with cost and evidence. The PM decides the goal, the audience, the one message, and go or no-go. Member-facing words go through the copywriter, and nothing public goes out until the PM says so.

**Why:** The PM (2026-12-04): sets direction by topic; agents draft the whole topic. This is how decisions flow, applied to marketing.

## Marketing is warm and plain  `guideline.marketing-kind-and-honest`
*holds: for-now · status: provisional · domain: marketing · serves: principle.purpose*

We market the way the app behaves: kind on top, explicit underneath. No hype, no urgency tricks, no named-competitor comparisons, and claims only about what works today.

**Why:** The PM (2026-12-04): sets direction by topic; agents draft the whole topic. Links to the voice guide and say-only-what-works-today.

