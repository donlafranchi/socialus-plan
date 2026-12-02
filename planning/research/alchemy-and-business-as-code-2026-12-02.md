**As of 2026-12-02** · Source: the PM's episode summary (Syntax, Wes Bos with Sam Goodwin) and the timestamped tool list he added; Alchemy, Distilled, Effect, Cloudflare, Rivet, Archil, Boat, E2B, Daytona, Vercel Sandbox, T3 Code, Axiom, TypeScript 7 and Blacksmith repos and docs; `socialus-web` main read 2026-12-02 · Maintained by: hand (research note; deleted at 30 days or once ruled and placed)

# Alchemy, agent-first infrastructure and "business as code"

*The PM, 2026-12-02:* "I want a new code session to review this topic as it relates to socialus. I'm trying to plan long term and prepare." The episode: Alchemy is a framework that writes a whole product (cloud resources, backend, API, business rules) as one type-checked TypeScript program on the Effect library, so agents can change it and the compiler catches mistakes. Its larger aim is "business as code", meaning the whole company (payroll, payments, HR) expressed as code that can be split into modules, forked and improved by AI.

**Bottom line: nothing here changes our stack before January 6, and most of it shouldn't change it after. Alchemy is still in beta and supports neither Vercel nor Supabase. Two ideas are worth keeping. One is running agents in a sandbox their keys never enter, which Vercel already offers. The other is Alchemy Domain's "business rules as tested stories", which is the same direction as our knowledge store's departments.**

**Your call:** none now. After January 6, the first one to pick up is the agent sandbox (section 4).

## The picture

Alchemy stacks four layers. Below is what each one is, and what we use in its place today.

| Layer | Alchemy's choice | Ours today |
|---|---|---|
| Language and runtime | Effect (typed errors, retries, dependency wiring) | Plain TypeScript, Next.js, zod |
| Infrastructure | Alchemy v2: resources written as code, over SDKs that Distilled generates from each provider's API | Vercel, Supabase, Mapbox and the rest, set up by hand and documented in the infrastructure doc; migrations in git |
| Stateful compute | Durable Objects, Rivet or Effect Cluster: one live, addressable object per key | Postgres rows with Supabase rules; no live per-key state |
| Business model | Alchemy Domain: commands, events and given/when/then stories, offered to agents as MCP tools | The knowledge store (decisions and why, by department) plus scenarios with pass/fail criteria |

Alchemy says agents don't hold secrets or deal with low-level cloud setup: they call high-level business actions, and the framework turns those into safe infrastructure. That is the part closest to our own direction.

## Per idea

The fit labels: **ours already** means we do it in another form; **after beta** means a candidate once January 6 has passed; **watch** means look again when the trigger fires; **never [for now]** means not while the stated reason holds.

| # | Idea | What it is | Fit | Why | Cost and risk | Revisit when |
|---|---|---|---|---|---|---|
| 1 | Alchemy v2 | Infrastructure as Effect code, many providers | **watch** | v2 is beta ("expect breaking changes"); no Vercel or Supabase provider | Moving would mean a rewrite of our deploy and database setup; one maintainer's project | v2 is stable *and* covers Vercel and Postgres/Supabase, or our hand setup has caused an outage |
| 2 | Effect | Typed effect system for TypeScript; v4 stable since 2026-10-01 | **watch** | Strong for retries and error paths, but it amounts to a second language inside TypeScript | Steep learning curve; agents write it less reliably than plain TS; would touch every file | The same class of unhandled-error or retry bug keeps recurring in agent PRs |
| 3 | Distilled | Effect SDKs generated from provider API specs | **watch** | Only matters if we adopt Effect or Alchemy | None today | Alchemy or Effect are adopted |
| 4 | Agent sandboxes that never see keys | Agents run in a microVM; the firewall adds credentials on the way out | **after beta** | Our agents run on the PM's Mac with real keys in reach. This is the biggest real gap the episode points at | Small. Vercel Sandbox does it natively (credential brokering on all plans since 2026-08); Archil, Boat and E2B do the same | After January 6, or sooner if an agent leaks or misuses a key, or if agents start running unattended in the cloud |
| 5 | Durable Objects and actors | A live, single-threaded object per key with its own storage | **after beta** | No current need. Likely uses: live event rooms, per-Page agents, chat | Cloudflare means a second host. Rivet runs on Vercel and is the closest fit | A scenario needs live shared state per Page or event, or an always-on agent per member or Page |
| 6 | Compile-time and test-first verification for agents | Types and tests catch agent mistakes before deploy | **ours already** | TDD, fail-first checks, mutation testing, evals and the action-layer check are all in place | — | — |
| 7 | OpenTelemetry and Axiom | Standard tracing, stored in Axiom dashboards | **watch** | Sentry and the uptime checks cover errors and outages. Traces matter only when performance work needs them | The Axiom log drain needs Vercel Pro; Vercel's own tracing support is cheaper | A slow request can't be explained with Sentry alone |
| 8 | T3 Code | Theo's open-source GUI over Claude Code, Codex and others | **never [for now]** | The Claude desktop app and Dispatch already cover it | — | Dispatch or the desktop app stops meeting our needs for running agents side by side |
| 9 | TypeScript 7 (the native compiler) | Microsoft's port, 8–12x faster builds; written in Go (the episode's "TS-Rust") | **after beta** | Faster CI type checks for free | Low. Check that Next.js and our lint tooling support it first | CI type-check time becomes a bottleneck, or Next.js recommends it |
| 10 | Blacksmith | Cheaper GitHub Actions runners | **never [for now]** | Our code repo is public, so its Actions minutes cost nothing | — | The code repo goes private |
| 11 | Alchemy Domain / "business as code" | The company's processes as commands, events and tested stories | **watch** | See below | Version 0, with no stated maturity | Store v2 has shipped *and* a second department (finance, once payments exist) runs real operations |

Links: [Alchemy](https://alchemy.run) · [Alchemy repo](https://github.com/alchemy-run/alchemy) · [Distilled](https://github.com/alchemy-run/distilled) · [Effect](https://effect.website) · [Durable Objects](https://developers.cloudflare.com/durable-objects/) · [Cloudflare Agents](https://github.com/cloudflare/agents) · [Rivet](https://github.com/rivet-dev/rivet) · [Alchemy Domain](https://alchemy.run/domain) · [Archil](https://archil.com) · [Boat (in Alchemy)](https://alchemy.run/boat) · [Vercel Sandbox firewall](https://vercel.com/docs/sandbox/concepts/firewall) · [T3 Code](https://github.com/pingdotgg/t3code) · [Axiom](https://axiom.co) · [TypeScript 7](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/) · [Blacksmith](https://blacksmith.sh)

## "Business as code" against our store and departments

**The two meet in the middle: the store makes our *decisions* readable by agents, and Alchemy Domain makes a company's *operations* runnable by agents.** Neither replaces the other.

| | Knowledge store (ours) | Alchemy Domain |
|---|---|---|
| Unit | A ruling: date, words, why, departments, strength | A command or event: "list item", "refund paid" |
| Proof | Fail-first checks named by `enforced_by` | given/when/then stories run as tests |
| Agent access | MCP: `live`, `why`, `propose` | MCP: each command and read becomes a tool |
| Walls | Departments can't read each other's internal records | One ordered partition per key |
| Covers | Why things are the way they are | How the business runs, step by step |

**What to borrow, after store v2 ships (no imports, nothing before then):**
- **Stories as tests for rulings.** A ruling like "members are never charged twice" could carry a given/when/then story. We already half-do this: scenarios have pass/fail criteria and checks are seen failing first.
- **Department operations as tools.** When finance has real work (payments, payouts), its actions could be store-listed MCP tools that agents call, instead of agents holding keys. This is the same idea as section 4, one level up.

**What not to borrow:**
- **Payroll and HR as code.** There is no entity or staff yet, and anything here is legal and money, so it goes to counsel. New territory if it ever comes.
- **"Forkable company."** A fork per metro is tempting for expansion, but it splits the one record of rulings that the store exists to keep whole. New territory, and it touches member trust.

## What this note does not do

- No stack change, ticket or code before January 6, per Dispatch's hard line.
- The knowledge store was not read or written; v2 is still pending.
- The episode itself was not found online. Tool names were checked against the real projects.
- "DevVM" has no confident match: probably Daytona, or Alchemy's "declared dev box" mode.
- Effect v4's speed figures come from secondhand sources and weren't checked against the official post.
