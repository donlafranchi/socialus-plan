**As of 2026-12-02** · Source: the full transcript of Syntax, "You Can Build Literally Anything (Alchemy)", Wes Bos with Sam Goodwin (56 min, youtube.com/watch?v=vIJdaBr7K4s), read end to end; Alchemy, Alchemy Domain and the sandbox projects' docs; this repo's model, what-this-is and IMAGINE ("Out of one, many" and its parts) · Maintained by: hand (research note; deleted at 30 days or once ruled and placed)

# Forkable businesses: what Sam Goodwin's Alchemy says about where SocialUs is going

*The PM, 2026-12-02:* "What this person is describing sounds EXACTLY like what I'm trying to produce with SocialUS. It is literally the code version of what I'm hoping to allow people to do." And: "This is the first time I've heard anyone clearly speak about the MAJOR PARADIGM SHIFT about to happen."

**Bottom line: Sam is building the developer version of "Out of one, many". He describes a whole business as one program in its own terms, then lets anyone fork, remix and run it. SocialUs can be the same thing for people who will never write code: a local describes their business to an agent, the description becomes the shop, rules are stated as plain stories the shop is tested against, and the shop can be forked by the next local. The episode answers the open question "which layer comes first": the description layer, because forking, widgets and trust are all built on it.**

**Your call:** which layer of "Out of one, many" comes first, after January 6? **A, the business described in its own terms (recommended)**; B, ready-made business templates locals copy; C, the shared widget library. Detail under "The call".

## The paradigm shift, in Sam's terms

Five claims run through the episode. Each one has a counterpart in SocialUs.

| # | Sam's claim (timestamp) | The SocialUs counterpart |
|---|---|---|
| 1 | **The description is the system.** You say what the system should be and the tool makes it so; nobody clicks through dashboards (2:06, 6:31) | A member says what their business is and the platform makes it so. The member never configures anything; the chat-and-generated-interface ruling (2026-11-26) already points here |
| 2 | **Software becomes content.** Someone makes something over a weekend, others fork it and mix it with two or three other ideas, like remixes of a viral dance (50:35) | The widget library members improve and share. "Out of one, many": a local delivery business is a fork of one that worked in another neighbourhood |
| 3 | **Forkable companies.** Express a whole company as one program, so anyone can take it and run it themselves; nothing outside the program should matter (47:51, 50:20, 51:25) | "Nothing should be locked in" (the PM, 2026-11-27). Locals own their brand and customer relationship, and they can take their business with them |
| 4 | **Speak the business's language, not the cloud's.** Rules are written as behaviour: given an $80 balance, a $100 withdrawal is rejected. The framework turns that into running software and tests (19:14–20:22) | A seller's policies (refunds, delivery radius, deposits) stated in plain words and checked, so the shop does what it says. That is the trust layer's raw material |
| 5 | **Never give agents the secrets.** A proxy the owner controls adds credentials on the way out; the owner, not a vendor, should run that proxy, since the credentials are theirs (23:26, 32:08) | Members own their money accounts and keys. SocialUs's agents act for a member without holding what is theirs, so wealth isn't extracted and nothing is held hostage |

Three more claims change how SocialUs itself gets built:
- **The human was the ceiling; that ceiling is gone.** Rigorous methods (test-first, domain-driven design, formal proofs) were held back because people found them hard. Agents don't, so judge tools by how easily agents can verify them (25:39–27:19).
- **Every user gets their own little program.** Durable Objects give each key one live instance with its own storage and real-time connection: "give every user their own little program" (17:11). A Page, "an organizing entity for something that needs more than one of anything", is exactly that shape.
- **Self-improving, forkable systems.** The system that builds Alchemy should be built in Alchemy, so it can be forked and can improve, test and upgrade itself (39:34–40:16, 51:44). Our agent pipeline and knowledge store are an early version of this for SocialUs the company.

## What SocialUs adds that Sam doesn't

Sam's network is for developers and stops at the code. He doesn't address who a forked business serves, who it can trust, or where the money goes. That gap is what SocialUs is for:

| Sam's network has | SocialUs adds |
|---|---|
| Forks of code | Forks of *local* businesses, with customers and money staying local |
| Anyone can run anything | Trust that costs more to fake than it pays: vouching, a verification floor, a private honesty signal |
| Developers prompting AI | Anyone describing their business to an agent in conversation |
| Code as the only truth | Members' own choices about what is shown; "decent, caring people" as the trust model |
| A company per program | A commons: the many benefit, not a few; wealth circulates |

He also names the bottleneck we will hit. Once making things is easy, the hard part is judging contributions. He closes 50 PRs and 60 more open overnight, and ideas, unlike bugs, need a person to think about them one at a time (34:46–35:52). For SocialUs, a member-improved widget library needs a way to curate contributions that doesn't run through the PM. Possible inputs: members' own signals, vouching, and checks that refuse a widget whose stories fail.

## How each "Out of one, many" part maps

| Part (IMAGINE, 2026-11-27) | What the episode adds |
|---|---|
| **An agent that interviews a seller and sets up the shop** | The interview's output should be a *description*: what is offered, where, when, and the rules as stories. It shouldn't be a pile of settings. The shop is then generated from it, the way Alchemy turns code into infrastructure. Change the description and the shop changes |
| **A widget library members improve and share** | A widget is a forkable piece with its own stories. A fork that breaks its stories doesn't go live. That gives remixing without breakage, and a check that isn't the PM |
| **A trust layer members power** | Stated rules that are checked are a trust signal: "this shop's refund policy is the one it actually runs." It is harder to fake than a badge |
| **A small transaction fee** | The money path is a part of the description too. Credentials stay with the member, and SocialUs never holds them (claim 5) |
| **The whole: 100,000 Amazons** | Each local's business is one small addressable program, many of them, forked from each other and improved locally. That is the network Sam describes, run for locals |

## Where it touches a ruling

- **Payroll, HR and employee management are a Won't** (what-this-is). Sam's company-as-code includes them. The ruling stays. If "Out of one, many" ever needs them, it is new territory, and legal goes to counsel.
- **Basic versions, not full platforms** (2026-09-30). That fits: a forked local business is a basic version, many times over.
- **Money** answers to the settled never-extractive principle; nothing here changes it.
- **Before January 6:** no stack change, ticket or code (Dispatch's hard line). This note gives direction only.

## The call: which layer first, after January 6

Sam builds in layers: infrastructure, then the business domain, then the whole company, then the network. "Out of one, many" is also approached in layers, smallest first, each unlocked by data from the one before.

- **A. Described business first (recommended).** The interview agent turns a conversation into a Page's business description (offers, hours, area, rules as plain stories), and the generated interface reads from it. Every later layer stands on it: you can't fork, share widgets from, or trust a business that isn't described. Precedents: Shopify's onboarding builds a store from answers; Alchemy Domain's given/when/then stories; Stripe's declarative product and price objects.
- **B. Templates first.** Ship two or three ready-made local businesses (a delivery runner, a rental, a class) that locals copy. It's quick to show, but without A every copy drifts by hand.
- **C. Widget library first.** Members share pieces now. It's the most "network", but with nothing to plug into, and the curation problem arrives before the trust layer.

## Tools from the episode, for later

None of these is for now; each has a revisit trigger.

| Tool | What it is | Fit | Revisit when |
|---|---|---|---|
| Alchemy v2 | Whole stack as one Effect program | watch: beta, no Vercel or Supabase support | v2 stable with Postgres/Vercel support |
| Alchemy Domain | Business rules as stories, compiled to live objects, offered to agents as tools | watch: the closest existing form of option A | Option A is chosen; read it as a precedent first |
| Durable Objects / Rivet | One live program per key | after beta | A Page needs its own always-on agent or live room |
| Secret-proxy sandboxes (Vercel Sandbox, Archil, Boat) | Agents run without ever seeing keys | after beta | First unattended cloud agent, or any key incident |
| Effect | Typed language layer agents verify well | watch | The same retry or error bug keeps recurring |
| TypeScript 7 (the native compiler) | Much faster, lighter compiles | after beta | CI type checks get slow |
| FoldKit | A UI framework built for machines: state machines, behaviour tests | watch | The generated interface needs a verifiable UI layer |

Links: [episode](https://www.youtube.com/watch?v=vIJdaBr7K4s) · [Alchemy](https://alchemy.run) · [Alchemy Domain](https://alchemy.run/domain) · [Alchemy Domain as agent tools](https://alchemy.run/domain/mcp) · [Rivet](https://github.com/rivet-dev/rivet) · [Durable Objects](https://developers.cloudflare.com/durable-objects/) · [Vercel Sandbox firewall](https://vercel.com/docs/sandbox/concepts/firewall) · [Archil](https://archil.com) · [Effect](https://effect.website)

<details><summary>Episode, section by section</summary>

| Time | What Sam says | Why it matters here |
|---|---|---|
| 1:17–3:17 | Infrastructure as code solved configuration by declaring the end state; Alchemy extends that to the whole stack | Describe, don't configure (claim 1) |
| 4:04–5:56 | Vertical integration: if it compiles, the infrastructure is right; least-privilege access is guaranteed | Agents stop asking a person to click dashboards |
| 6:31–7:57 | The code is the whole system; local equals deployed; every PR gets a preview | Same as our preview-per-PR flow |
| 8:31–10:25 | Anything with an API becomes a resource; Distilled generates SDKs; every cloud looks the same | Any outside service a local uses could become a plug-in piece |
| 11:04–14:47 | Layers: pick a cloud, then go up to Alchemy Domain and describe the app in business terms only | The layering pattern for "Out of one, many" |
| 15:37–19:00 | Durable Objects: one addressable program per key, with storage and real time; one per user; ideal for agents | A Page or a member's shop as its own program |
| 19:04–20:30 | Alchemy Domain: given/when/then business rules compiled to live objects; let agents speak the business's language | Option A's mechanism |
| 22:46–24:14 | Tunnels and proxies; never give agents secrets | Members own their keys (claim 5) |
| 25:05–27:42 | He designs for agents rather than human readers; humans were the ceiling; judge tools by how verifiable they are | How we pick tools from here |
| 28:00–29:42 | Effect gives tracing for free; dashboards and alarms declared in the same program | Monitoring as part of the description |
| 30:30–33:18 | Sandboxes; own your credential proxy; providers are getting hacked | Security is the risk in a network of forks |
| 33:46–38:00 | Test-first, one file one test, AGENTS.md and skills; contributions outrun one person's judgment | Our method already; the curation bottleneck |
| 38:24–40:16 | The Distilled-to-Alchemy flywheel; self-improving forkable systems | Our pipeline and store, grown up |
| 42:19–47:14 | CI should take seconds; push checks upstream; state machines can be formally proven | Ties to the 2026-11-26 proving-promises note |
| 47:27–52:10 | The goal is a framework that expresses an entire company; forkable companies; software as remixable content; a network | The paradigm shift the PM heard |
| 53:36–55:30 | FoldKit: UI as pure functions and state machines, built for machines | A candidate shape for the generated interface |

</details>
