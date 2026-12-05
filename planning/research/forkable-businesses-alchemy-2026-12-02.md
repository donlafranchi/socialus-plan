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

## Every idea he names, explained, and what it could mean for SocialUs

*The PM, 2026-12-02:* "I want all of his other insights too for how we build the platform going forward." Each idea below has three parts: what it is in plain words, what it could mean here, and when. "After beta" means a candidate after January 6. Nothing here is decided.

### 1. How software gets described

**Declarative programming (1:37–2:31).** There are two ways to get something done. *Imperative* is a recipe: do this, then this, then this. *Declarative* is a picture of the result: "there should be a website, a database and a nightly backup", and a tool works out the steps and fixes any drift. Spreadsheets are declarative: you write `=A1+B1` and never say when to recalculate. Infrastructure as code made servers declarative, and Sam wants everything to be.
- *For SocialUs:* this is the heart of option A. A member describes the end state ("I deliver within 3 miles, 10 to 6, $5 fee") and the platform makes it so, and keeps it so when something changes.
- *When:* the design principle now, a build after beta.

**Vertical integration (4:04–5:21).** Like Tesla building the whole car in one factory: one framework from servers to screens, rather than a dozen tools glued together. Because one tool sees everything, it can check that everything fits.
- *For SocialUs:* the shop description, the screens it generates, its rules and its money path should be one thing, not four that drift apart.
- *When:* a principle for the "Out of one, many" design.

**"If it compiles, it's sound" (5:21–5:56).** A compiler is the checker that runs before anything goes live. Alchemy pushes so much into it that a missing permission or setting becomes an error before deploy, not a 2 a.m. surprise. Its access rules are least privilege by construction: each piece gets exactly the access its code uses, and no more.
- *For SocialUs:* "member data is never shown beyond what the member chose" could, one day, be checked before deploy instead of tested after.
- *When:* watch.

**Local is the same as live (6:39–7:44).** The program runs identically on a laptop, in a preview and in production, so an agent tests the real thing. Twenty agents can each run their own copy at once.
- *For SocialUs:* we already give each PR a preview. The gap is that our database and outside services can't be copied that cheaply.
- *When:* after beta.

**Anything with an API is a building block (8:31–10:25, 38:24–39:20).** Every outside service (payments, email, maps, banks) becomes a piece with the same shape. An automated loop reads each vendor's API description, generates the piece, and finds where the vendor's own description is wrong. Sam keeps a "wall of shame" of vendor errors, and the loop has covered all of AWS.
- *For SocialUs:* a local's business might plug in their payment processor, booking tool or delivery app as uniform pieces.
- *When:* watch.

**Layers you can swap (11:04–14:47).** Build in layers and swap the bottom one in one line, for example a cheap database in development and a sturdier one in production, or one cloud for another. Above that sits a layer that describes the app only in business terms.
- *For SocialUs:* "nothing locked in" at the platform level too. A described business shouldn't care what it runs on.
- *When:* a principle.

### 2. Durable Objects: one little live program per thing

**What they are (15:37–19:00).** Picture each shop, Page or member having its own tiny, always-available program in the cloud, with its own name, its own memory and a live connection. There is exactly one copy of it in the world, so two people can never change it at the same moment and corrupt it. It sleeps when nobody is using it and costs nothing then (Cloudflare calls this hibernation). You can have millions.

**Why it's different.** Today a typical app is one big server plus one big database, and every request queues through it. Keeping things in order across many users ("did two people just book the last slot?") is the hard part of distributed systems. With one program per thing, each thing keeps its own order, naturally.

**What gets built on them.** Long-running steps that survive crashes, live rooms, and agents: an agent that runs for hours is simply one of these little programs you can talk to. Cloudflare invented the idea; Rivet and Effect Cluster offer open versions.

- *For SocialUs:* a Page is already "an organizing entity for something that needs more than one of anything", which is exactly the shape. Uses:
  - each Page's shop as its own little program, keeping its bookings and orders in order;
  - a live room per event for check-ins and chat;
  - a standing agent per Page that answers customers while the owner sleeps;
  - each member's own assistant.
- *When:* after beta, the first time a Page needs its own always-on agent or a live room. Rivet is the closest fit to our host.

### 3. Functional programming and "effects"

**Functional programming in plain words (26:05–27:02, 55:04–55:30).** Write software as pure functions: same input, same output, every time, and nothing touched on the side. A function that works out a delivery fee from a distance is pure. A function that also quietly emails the customer is not. Pure pieces can be tested in isolation, combined like Lego, and reasoned about with certainty.

**Effects (24:19–26:40, 28:00–29:03).** The messy parts (calling a payment service, writing to a database, retrying when the network fails) are described as values that a runtime carries out, rather than done immediately. Because they are descriptions, the system knows every way a step can fail, can retry it safely, and records what happened for free. Effect is the TypeScript library that does this.

**Why now (25:39–26:40).** These methods were known for decades but too hard for most programmers, so tools aimed at the average person. Agents don't mind hard; they mind ambiguity. The rigorous way is now the cheap way.

- *For SocialUs:* the rules of a member's business ("deposits are refundable up to 24 hours before") are naturally pure functions. Write them that way and they can be checked, shown to the member in plain words, and copied safely into someone else's fork.
- *When:* the rules layer of option A; a full rewrite is a watch.

### 4. Verifiable business patterns

**Domain-driven design (19:04–20:30, 47:27–48:10).** Model the software in the business's own words: *orders, deposits, refunds, a regular customer*. No *tables, queues, servers*. The business owner and the software speak the same language.

**Behaviour tests: given / when / then (19:29–19:52, 46:26–46:41).** Each rule is a short story. *Given* a customer has $80 credit, *when* they order $100, *then* the order is refused. Agents write these well and people read them easily. Alchemy Domain turns such stories into the running program and its tests at once.

**State machines (46:41–47:14).** A business process as a fixed set of states and allowed moves. An order goes *requested → accepted → ready → picked up*, or *cancelled*, never from *picked up* back to *requested*. Nothing outside the drawn moves can happen.

**Formal proof (45:55, 46:41–47:14).** Because a state machine is small and exact, a proof tool (he names Lean) can check every possible path, not just the ones a test thought of. Then that rule needs no tests: it is proven. Our 2026-11-26 proving-promises note reached the same place by another road.

- *For SocialUs:* this is how a member's shop earns trust that's hard to fake. Each shop's policies are stories; its process is a state machine; the platform checks the shop runs as it says; the member reads their rules in plain words.
- *For our own rulings:* a ruling could carry its own given/when/then story, extending our fail-first checks.
- *When:* the core of option A, after beta.

### 5. How agents should build

**Judge tools by how verifiable they are (26:47–27:42).** Not by how short or familiar the code is. A tool that looks strange to people is now a positive signal if machines can check it (54:19–54:27).

**Push checks upstream (45:09–46:11).** The cheapest check is the compiler. Then fast tests, then an agent clicking through the app, and CI last as the final gate. Turn whole kinds of bugs into compile errors.

**Conventions and one file, one test (33:46–34:37).** Strict file and naming conventions, as in Rails and Next.js, so every agent knows where things go. His whole workflow: ask an agent to reproduce the problem as a failing test, fix it and open a PR, with an agents file and skills supplying the rest. This is our method already.

**Never give agents secrets (23:26–24:14, 32:08–33:18).** Agents reach outside services through a proxy that adds the key on the way out, so the agent never sees it. Own that proxy yourself, because vendors are being hacked.

**Sandboxes, and filesystems as sandboxes (30:30–32:08).** Agents work in throwaway machines. Archil's twist: a filesystem where each command gets exactly the computing power it needs, instead of a fixed-size machine.

**CI should take seconds (42:19–44:36).** Today every check reinstalls everything. Boot from a ready-made, already-built snapshot instead. Record-high npm downloads are a symptom of that waste.

**Change is cheap now (27:52–28:00).** People resisted change; agents don't. Rewrites that were unthinkable are now ordinary.

- *For SocialUs:* we already do TDD, fail-first checks, a preview per PR and skills. The gaps worth taking after beta: keys kept from agents, checks pushed earlier, faster CI.

### 6. Self-improving, forkable systems

**The factory builds itself (39:34–40:16, 51:44–52:00).** Build the system that builds the product with the same tool, so the factory can itself be forked, deployed, tested and upgraded. Then it improves itself.

**The new bottleneck is judgment (34:46–36:34).** Building is now easy, and his project is the same kind of problem repeated a million times, so it scales. Contributions outrun one person: he treats each one as signal, has skills that reshape a contribution to fit the conventions, and can only judge ideas one at a time.

**Harnesses are thin (37:25–37:54).** Agent apps may not last, because they are only code; what holds people is the subscription. Value moves to the framework and the data.

- *For SocialUs:* our pipeline plus the knowledge store is a first self-improving factory for SocialUs the company. The same judgment bottleneck will hit any member-improved library, so plan its curation early.

### 7. Business as code, and software as content

**A whole company in one program (47:51–50:11).** Email, domain, payment policy, payroll, company formation, cap table, HR, products and services: each a declared building block. Companies can already be formed by API (a bank account, tax records, email). His sharpest line on this (50:08): building an *agent that clicks through setup* is the wrong product. Each piece should be a declared building block, wired together.
- *For SocialUs:* this sharpens the shop-setup agent. The interview's output is a described business made of building blocks; the agent doesn't fill in settings forms.

**Forkable companies and remix culture (50:20–52:10).** Software becomes like content: someone makes a thing in a weekend, others fork it and mix it with two or three other ideas. Then the forks grow into a network.
- *For SocialUs:* that network, run for locals, with trust and money staying local.

**UI built for machines (53:36–55:13).** FoldKit builds screens from plain functions and state machines, tested by behaviour, not React's tag syntax. That makes interfaces easy to generate and embed.
- *For SocialUs:* a candidate shape for the chat-generated interface, after beta.

## How to follow the project

- **Alchemy:** [releases and code](https://github.com/alchemy-run/alchemy) and [blog](https://alchemy.run). v2 is in beta. Look again when v2 goes stable, when Alchemy Domain ships a stable version, or when Vercel or Postgres support arrives.
- **Effect:** v4 has been stable since 2026-10-01; [effect.website](https://effect.website).
- **Neighbouring projects:** Rivet (open Durable Objects), FoldKit (UI built for machines), and the Syntax episode with Michael Arnaldi (Effect's creator), recorded the week before.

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
