# Practices (25)

Generated from the knowledge store v2 seed (socialus-web #1559). Read-only: do not edit here. The store replaces this folder when it is live (#1558).

## Copy voice  `practice.copy-voice`
*holds: for-now · status: live · domain: communications*

Copy follows the copy tone guide; new user-facing copy is approved by the copywriter (the PM, for now).

**Why:** The PM (2026-10-26), after a friend who said it, because the safety paragraph read as policy. Tone approved, option A (2026-10-06).

## Knowledge in the store, code by PR  `practice.knowledge-in-store-code-by-pr`
*holds: for-now · status: live · domain: building*

Code, migrations, CI and agent config change by PR; knowledge changes through the store with propose, not as markdown files.

**Why:** 2026-11-29: a PR exists so checks catch breakage before production; knowledge has no production to break. The PM (2026-11-11): "the goal of all of this is to move away from documents as record keeping".

## Direction, then options  `practice.direction-then-options`
*holds: lasting · status: pm-reviewed · domain: building*

The PM gives direction; for a feature, agents find who has done it before and bring options with a recommendation; the PM decides.

**Why:** Don's model for building the app (2026-11-01). The cloud key reaches every department but not the PM's right to decide, until a second person shares deciding (2026-11-10).

## No new paid tools yet  `practice.no-new-paid-tools`
*holds: until-launch · status: pm-reviewed · domain: building*

Keep what we pay for to a minimum: add a paid tool only when it clearly saves the PM's time or the platform needs it.

**Why:** Bootstrapped and member-funded. The PM, for F128 (2026-11-10).

## Park what needs an expert  `practice.park-what-needs-an-expert`
*holds: for-now · status: draft · domain: building*

An issue needing knowledge we don't have in-house is not guessed at: it is parked in the store as an open question for that field and the PM is told in one line.

**Why:** The PM, 2026-11-29: a catch-all for any department we don't currently have; issues needing special knowledge get deferred and captured.

## Runs unattended  `practice.runs-unattended`
*holds: lasting · status: pm-reviewed · domain: building*

Work runs on its own; people are asked only for judgment.

## Unfinished work ships switched off  `practice.unfinished-work-ships-switched-off`
*holds: lasting · status: pm-reviewed · domain: building*

Unfinished work merges switched off behind a flag, each flag with a removal date.

## One part time operator  `practice.one-part-time-operator`
*holds: until-launch · status: pm-reviewed · domain: building*

Interruptions batch to the PM's days (Friday to Monday); only severity 1 interrupts midweek.

## Our own flags  `practice.our-own-flags`
*holds: until-launch · status: pm-reviewed · domain: building*

Flags live in our own database rather than a paid flag service.

## Load test locally  `practice.load-test-locally`
*holds: until-launch · status: pm-reviewed · domain: building*

Load-test locally with free tools, not on production; upgrade a plan only for a proven limit.

## How the store is built  `practice.how-the-store-is-built`
*holds: lasting · status: pm-reviewed · domain: building*

The planning model: three views of one set of stories (opportunity tree, delivery hierarchy, story map) plus the guides, each in its source's own terms; what the app holds follows schema.org and GoodRelations (agent, promise, object); the PM's words are other names. Each model and level carries its source's sample and checks; anything new at that level is compared to them before it goes in. Each record carries a domain (who owns it) beside its kind (what it is); the domain sets who can create and edit. Starting domains: building, finance, telemetry and bugs, communications, trust and safety, legal; a new department is a new value. The PM edits everything for now; legal records stay private to legal.

**Why:** The PM's time is the scarcest resource and the budget is small; agents fill the gaps.

## Record only what agents reuse  `practice.record-only-what-agents-reuse`
*holds: lasting · status: pm-reviewed · domain: building*

Record only what another agent on different work needs; a one-off call goes into the thing it shapes. Records hold what is true now.

## Adapt dont adopt  `practice.adapt-dont-adopt`
*holds: lasting · status: pm-reviewed · domain: building*

Before adding or changing a practice, check DORA (how code ships) and 12-Factor Agents (how agents work); adapt what fits a one-person team with agents.

## Pm sees only judgment calls  `practice.pm-sees-only-judgment-calls`
*holds: lasting · status: pm-reviewed · domain: building*

The reviewer fixes rule breaks itself; every PR says whether the PM needs to look, and where.

## Roles  `practice.roles`
*holds: lasting · status: pm-reviewed · domain: building*

The PM rules; the planning agent doesn't commit code; the build agent does.

## Every ask becomes an issue  `practice.every-ask-becomes-an-issue`
*holds: lasting · status: pm-reviewed · domain: building*

Every PM ask is filed as an Issue, sorted as feature, change, bug, process or chore; only launch blockers jump the line.

## Tests first  `practice.tests-first`
*holds: lasting · status: pm-reviewed · domain: building*

A failing test for each criterion, and for every bug, before the fix.

## Check every deploy  `practice.check-every-deploy`
*holds: lasting · status: pm-reviewed · domain: building*

Each deploy checks the database, a read-only smoke opens changed screens, a nightly phone speed check runs; red files a bug.

## Cheapest model that works  `practice.cheapest-model-that-works`
*holds: lasting · status: pm-reviewed · domain: building*

A light model for routine work; the top model for design, money, privacy rules and tricky builds.

## Secrets out of code  `practice.secrets-out-of-code`
*holds: lasting · status: pm-reviewed · domain: building*

The code repo is public: secrets only in GitHub and Vercel settings, and no personal names.

## Measure the method  `practice.measure-the-method`
*holds: lasting · status: pm-reviewed · domain: building*

Measure the method: Issue to merge time, bugs, and how often the PM had to look.

## Previews off  `practice.previews-off`
*holds: while-one-person-team · status: pm-reviewed · domain: building*

Only main builds; previews are off so the PM isn't asked to review every PR.

**Why:** PM time, not money: one reviewer is the bottleneck.

## Map is the intent  `practice.map-is-the-intent`
*holds: lasting · status: pm-reviewed · domain: building*

The story map and its stories are the intent; each story carries its built status and code area. Map has it, code doesn't: backlog. Code has it, map doesn't: an agent adds it to the map, and brings user-facing ones to the PM. Code does it differently: drift, an Issue; the PM decides which side is right. Checked when a PR names its story and in a weekly sweep.

**Why:** The PM (2026-11-30). Precedents: specs as source of truth (HumanLayer), Living Documentation (Martraire).

## Feedback triaged by agents  `practice.feedback-triaged-by-agents`
*holds: lasting · status: pm-reviewed · domain: finance*

All member feedback is triaged and, where possible, handled by agents without the PM: sort it (bug, can't find it, request, idea, safety), act on the well-worn ones (fix, or open an Issue) and close the loop with the member. A request for something that exists is a findability bug, not a dismissal. The PM sees only new territory, user-facing copy and safety's worst.

**Why:** The PM (2026-11-30): save the PM's time. Precedents: Linear Triage, Intercom and Zendesk auto-triage.

## Settle design direction by comparing real screens  `practice.design-direction-exercise`
*holds: for-now · status: provisional · domain: design · serves: principle.purpose*

The PM states the feeling and names references he loves and hates. Agents return three distinct directions as real screens (sign-up, a Page, an answer in chat), the PM picks or blends, and the winner becomes the brand and design system: tokens plus short do and don't rules, with every screen checked against it. Taste stays with the PM; checking is mechanical.

**Why:** The PM (2026-12-04): sets direction by topic; agents draft the whole topic. Precedents: Material, Apple HIG, Stripe and Polaris design systems.

