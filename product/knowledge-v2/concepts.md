# Concepts (64)

Generated from the knowledge store v2 seed (socialus-web #1559). Read-only: do not edit here. The store replaces this folder when it is live (#1558).

## Member  `concept.member`
*Also called: person (refused as a noun, 2026-09-19); user; account; You (their private surface)*

One real person: one US mobile number and a display name; no legal name yet, no password; known to the platform as a real person. Others see their display name. SocialUs holds a verified phone number, not shown to anyone, to act if someone deals in bad faith; a legal name is gathered later (when members interact, especially once payment is connected), how is deferred.

**Why:** The PM (2026-11-12): "The goal is to get a phone number and a name (don't ask for a legal name), a zip code and then what they plan on doing in the app." (2026-09-14): never anonymous to the platform, pseudonymous to everyone else. / The PM (2026-11-30): legal names are for SocialUs to use against bad faith; phone numbers serve that for now; display name for now, legal name later.

## Page  `concept.page`
*Also called: group (the groups table); organization; listing (not used in copy, 2026-10-08); shop*

An entity people organize around, of any kind and size: a sole trader, shop, farm or restaurant; a club, team or meetup group; a market, venue, school, congregation, nonprofit or cause. A Page is that entity's home on SocialUs. It holds everything the entity offers, asks for or proposes (its Items), its posts and its locations, and it is where the people around it (owners, members, supporters, customers) gather online and arrange to meet in real life. One Page per entity and one mechanism for every kind: owners add the sections they need (a products section, a services section, a calendar for recurring meetups or classes, and so on), and the kind of Page only sets which sections it starts with, not what it may do. Starting a Page, the app guides the creator by asking what they want to create and sets up the sections to match; the exact steps are a design choice.

**Why:** The PM (2026-09-12): an organizing entity for something that needs more than one of anything. The PM (2026-11-30): Pages serve every kind of entity; a Page houses what its entity does and offers and is the gathering place for it and its people. Precedents: Facebook Pages, Google Business Profile, schema.org Organization and its subtypes. / The PM (2026-12-01): the UI guides the creator by asking what they want to create; the details are dictated by design.

## Business Page  `concept.business-page`
*Also called: business; enterprise; vendor (retired)*

A Page for an enterprise that sells products or services; the type sets a new Page's defaults, not what it may do.

**Why:** 2026-10-05: Business and Social group are the two types of Page, with use cases as presets under them.

## Social group  `concept.social-group`
*Also called: group; community; meetup group; club*

A Page for people who do things together: a group, club, meetup or community; it can have members.

**Why:** 2026-10-05: Business and Social group are the two types of Page.

## Post  `concept.post`
*Also called: announcement; local tip; member post; lost and found; free / for sale; update*

What a Page or a member publishes. One mechanism: an announcement, a local tip, lost and found or free/for sale is a post used that way. A post can point to an Item (an event, a proposal). A member who doesn't need a Page can post a one-time thing (an event, something for sale or free) on their own. A local tip is what members know about a Page or place, shared for others, including flagging a claim that seems dishonest or misleading: a kind of review without star ratings or a review site.

**Why:** The PM (2026-10-01): "Posts will replace announcements as the noun but an announcement is a post so could remain in the ontology as pointing to the post." / The PM (2026-11-30): local tips are how members flag dishonest claims, a review without becoming a review site. Precedents: Nextdoor recommendations, Community Notes.

## Event  `concept.event`
*Also called: gathering; meetup; class; course session; happening; occasion (withdrawn); one-time event Page (retired)*

An Item that happens at a time and place. A class is an Event (one run of a course); a post announces it.

**Why:** The PM (2026-11-30): adopt schema.org; things are nodes, Offer/Demand/Proposal are connections to a thing; a class is an Event; wonder and initiative are precursors (Proposal).

## Proposal  `concept.proposal`
*Also called: wonder; initiative (before it is real); Idea (retired); Rally (retired); Wish it existed; Propose something (the button)*

The first step in finding support or interest for something that doesn't exist yet: an idea to see whether anyone wants it. What is proposed decides the Item (a Service, Product, Event or Project), and the kind can stay open until it becomes real. It exists so people can create new things, which is how SocialUs works as a local economic engine. When it succeeds, the author creates the real Item the ordinary way and links it from the Proposal; there is no automatic conversion.

**Why:** The PM (2026-11-01): "the name is proposal in the ontology and in the app until or unless we find something better." / "It's really a way to test a market to see if anyone would be interested." / The PM (2026-11-30): adopt schema.org; things are nodes, Offer/Demand/Proposal are connections to a thing; a class is an Event; wonder and initiative are precursors (Proposal). The PM (2026-12-01): proposal is the first step; we want to help people create new things and be an economic engine.

## Page owner  `concept.page-owner`
*Also called: creator (retired 2026-11-16; shorthand per C-0001); owner; producer; organizer; seller; maker; vendor (retired); representative; founder (only who started it); steward*

A member who runs or represents a Page, by owner authority on it; a person's relation to a Page, not a stored type. An owner self-attests when making or claiming a Page, backed by their verified phone number; members can flag a dishonest claim with a local tip; stronger checks only if false claims show up.

**Why:** The PM (2026-11-26): people are the center, so a Page owner and a Page supporter are two relations to a Page, not two kinds of person. Internal vocabulary; member-facing copy uses verbs (2026-09-14).

## Page supporter  `concept.page-supporter`
*Also called: patron (internal); consumer (internal: party to an RSVP or transaction); supporter; customer; neighbour*

Everyone on the other side of a Page from its owner; a party to its RSVP or transaction is a consumer. Derived, not stored.

**Why:** The PM (2026-09-14): "The other side is patron. That's the closest I think we'll get." (2026-09-30): "It's the opposite side of the creator/producer/organizer (page owner:founder)."

## Follower  `concept.follower`
*Also called: get updates (the subscription); subscriber; follow*

A member who watches a Page and gets its updates, coordinating nothing; private Pages have members, not followers.

**Why:** The PM (2026-09-29): "a follower is more passive. Just getting updates announcements but not needing to coordinate".

## Page member  `concept.page-member`
*Also called: member (of a Page); community member; membership*

A more involved follower who joined a Page to coordinate and RSVP; the Page decides whether joining needs approval.

**Why:** The PM (2026-09-29): "A member is basically a more involved follower". (2026-09-15): "Anything private wouldn't have followers, they have members".

## Support  `concept.support`
*Also called: the ribbon; heart; like*

A one-tap soft backing of a Page; it puts nothing in anyone's inbox.

**Why:** The PM (2026-09-17): "Support is a like or a follow. I don't know if there's a difference yet. I just don't want to copy Airbnb exactly which is why the ribbon."

## Response  `concept.rsvp`
*Also called: RSVP; I'm coming*

A member says they're coming to an event: a thumbs up or nothing; its parties see it.

**Why:** 2026-09-12: now a thumbs up or nothing; later four states. Who sees it: rule.transactions-visible-to-parties.

## Purchase  `concept.purchase`
*Also called: transaction; sale*

A member bought from a business Page, confirmed by the seller, dated, with both members on it. Deferred.

**Why:** 2026-09-30: purchasing in the app is deferred, and with it who sees a purchase.

## Venue  `concept.venue`
*Also called: host; venue Page kind (refused)*

A role, not a noun: an organization hosting at a Location; anything can host.

**Why:** The PM's confirmation (2026-09-12): the Page is justified by what the organization is, not by the hosting.

## Location  `concept.location`
*Also called: address; pin; anchor*

A physical place a member declared: permanent, recurring-temporary or an area; it has no members of its own.

**Why:** nouns.md spine: Person, Item, Location. Precision: rule.owner-sets-location-precision.

## Appearance  `concept.appearance`
*Also called: pop-up; stall*

A Page at a venue for a bounded time; appearances don't overlap, because people are in one place at a time.

**Why:** 2026-11-27: a Page is people, and people are in one place at a time.

## Place  `concept.place`
*Also called: place tree; area*

A place SocialUs reserves (a neighborhood, town or city up to a state), not claimed by members; kept for official uses such as a place's dashboard. Its address is the place itself (/sacramento-ca, /sacramento-ca/midtown; the state is added because towns share names), owned by structure because every Page lives under a place; no names need reserving. Its dashboard shows both there and in chat when someone asks (generative UI). A park or other gathering spot (a third place) is not a Place but a Page, owned by whoever runs it or unclaimed until someone does. A Page's address uses its home town, fixed when it first goes live so links never break; which town it shows in for browsing follows where it is now.

**Why:** places.md: a place is an infrastructural scope nobody declares, kept apart from Locations. / The PM (2026-11-30): place pages as dashboards; works with generative UI (A2UI) plus stable URLs. / The PM (2026-11-30): address fixed at first publish, browsing follows the current location. Precedents: W3C 'Cool URIs don't change'; Eventbrite and Nextdoor add the state.

## Town  `concept.town`
*Also called: home town; community; city; CDP*

A member's home community, decided by their zip.

**Why:** Approved 2026-10-11 (F103 to F106): the town is where a Page's give-back returns.

## Market  `concept.market`
*Also called: metro (retired 2026-10-11); MSA (retired); region (its row kind); area; market area*

A named set of whole counties and county subdivisions; a member's zip decides their market and home town; nobody picks one.

**Why:** The PM (2026-09-30), keeping the zip: "How will we know what's going on in their area without it." (2026-10-11): the metro rulings were scaffolding.

## Market ring  `concept.market-ring`
*Also called: market edge; market three ring*

Where a market ends: the one-hour method (hubs of 50,000, free-flow drive time from the hub); set once, moved by a ruling.

**Why:** The PM (2026-11-23): "Let's separate these two concerns and one concern is a market opening and which consumers can also sign up." Option E approved.

## Search ring  `concept.search-ring`
*Also called: three ring search; rings*

How far one person's search widens from their vantage, hood, town, area, then beyond, until it finds enough.

**Why:** The PM (2026-11-23): "the three ring search is that's how wide we go when we're trying to find a certain number of results".

## Vantage  `concept.vantage`
*Also called: where I'm looking from*

The place a member looks from: their home town by default, changed for the session by typing a place.

**Why:** Approved 2026-10-11 (F105): a vantage is session state, not a stored travel plan.

## Tag  `concept.tag`
*Also called: hashtag (refused); keyword; label / item tag (internal, 2026-11-26); interest category (internal, 2026-10-12); collection (platform-owned, not a tag)*

An owner's own plain words for what their Page, Items or posts are; public. Search matches by meaning (embeddings), not a fixed list; members never pick from a category list. For counting (trends, market intelligence) and browsing, an AI sorts each Page, Item or post into a short set of buckets (the PM's list, borrowing Shopify's open taxonomy names where they fit) and flags uncertain sorts. Tags decide what matches, not what comes first.

**Why:** The PM (2026-11-30): owners write tags in their own words; search maps them to a shared dictionary. Precedent: Etsy (seller tags mapped to its taxonomy). / The PM (2026-11-30): search by meaning plus AI-filled buckets; temporary, to review with more data. Precedent: Shopify's AI categorization into its open taxonomy.

## Value  `concept.value`
*Also called: values tag (not a tag); what you stand for*

What a member or Page owner cares about when buying; the member chooses whether it is private, shared or public.

**Why:** The PM (2026-10-01): "A persons values are only known to them." (2026-11-25): what you stand for can be public or private. Rule: rule.values-are-private.

## Request  `concept.request`
*Also called: chat-search; generated interface; front door; Explore (a result, not a destination); shelves (retired 2026-11-24); ask (lowercase, everyday talk with the agent); Ask (old name, renamed 2026-12-01)*

What a member says to the agent in chat or search, by typing or voice; the answer is built for it. Behind the scenes: members just chat. Not to be confused with an Ask (the verb for looking for something, which creates an Item). Explore and the map are things a request returns.

**Why:** The PM (2026-11-26): "/explore is now a request from chat. so a new member should land in the chat interface and then the interface is based on user request like from generative ui". The PM (2026-12-01): chatting with an agent is requesting, kept behind the scenes, so the capital-A Ask can be the verb.

## Waitlist  `concept.waitlist`
*Also called: waiting list; landing list*

Anyone can sign up, no invite needed; a person whose zip is outside an open market joins its waitlist and gets in when it opens (emailed once). Staff-only, counted per market. A market opens when it has enough makers across a good mix of categories, not just a count (100 nail salons isn't a market), plus enough supporters; the numbers are placeholders until there's data. Towns wait so SocialUs can pay for its own growth rather than borrow or take investors; revenue that pays for a town can shorten its wait.

**Why:** The PM (2026-11-12): "I need a nice simple way for people to say what they're interested in". / The PM (2026-11-30): sign-up is open, gated only by whether the market is open. Precedents: Nextdoor, Clubhouse area-by-area launches. / The PM (2026-11-30): the 100 makers and 1,000 supporters threshold needs adjusting with more data; a good mix of categories matters more than a count. / The PM (2026-11-30): waiting is so the app pays for itself and doesn't grow so fast it needs investors (principle.grow-without-selling-out).

## Give-back  `concept.give-back`
*Also called: rebate; refund; surplus; where the money goes*

An open idea: how Pages give back to their community, and how SocialUs helps. Not designed yet; see outcome.local-money-comes-back.

**Why:** The PM (2026-11-30): a lofty future goal, left wide open; ideas only, no rulings, no tests until SocialUs can collect money.

## Staff  `concept.staff`
*Also called: operator; reviewer; moderator; team*

People on the SocialUs team; they see the data their role needs, gated by roles and permissions.

**Why:** Rule: rule.two-privacy-levels (2026-10-09).

## Opportunity solution tree  `concept.opportunity-tree`
*Also called: direction tree; why tree*

The why view (Teresa Torres): outcome, then opportunity, then solution, then assumption test.

**Why:** practice.how-the-store-is-built (2026-11-29).

## Outcome  `concept.outcome`
*Also called: pillar*

A measurable change we want for members or the business; the top of the opportunity tree.

**Why:** The PM (2026-11-29): "we shouldn't create an item called a pillar just because it's my term but instead use Teresa's term".

## Opportunity  `concept.opportunity`
*Also called: need*

A member need, pain or desire that, met, moves an outcome.

**Why:** Torres; the PM's word is need (2026-11-29).

## Solution  `concept.solution`
*Also called: idea*

A way to meet an opportunity; a feature serves a solution.

**Why:** Torres; the PM's word is idea (2026-11-29).

## Assumption test  `concept.assumption-test`
*Also called: test*

A small, quick check of the riskiest assumption behind a solution.

**Why:** Torres; the PM's word is test (2026-11-29).

## Strategic theme  `concept.strategic-theme`
*Also called: category*

A business objective that groups the epics working toward it.

**Why:** SAFe; the PM's word is category (2026-11-29).

## Epic  `concept.epic`
A large body of work under a strategic theme, split into features.

**Why:** SAFe. Journeys are story maps, not epics (the PM, #1558, 2026-11-29).

## Feature  `concept.feature`
A service that meets a member need, shippable in a release; it serves a solution.

**Why:** SAFe (2026-11-29).

## Story  `concept.story`
A small piece of value for a member; stored once, linked to its feature and to its story-map step.

**Why:** The PM (#1558, 2026-11-29): a story is stored once and links to both its feature and its map step.

## Story map  `concept.story-map`
The walk view (Jeff Patton): activities left to right, steps under each, stories beneath, cut by release slices.

**Why:** The PM (#1558, 2026-11-29): existing JY- journeys and story_map are this; journeys are not SAFe epics.

## Activity  `concept.activity`
A big thing a person does, on the story map's backbone; made of steps.

**Why:** Patton (2026-11-29).

## Step  `concept.step`
One thing a person does within an activity; stories hang beneath it.

**Why:** Patton (2026-11-29).

## Release slice  `concept.release-slice`
*Also called: slice*

A line across a story map: the stories that ship together.

**Why:** The PM's word is slice (2026-11-29).

## Guide  `concept.guide`
Knowledge outside the views that governs work: a principle, guideline, hard rule, concept or practice.

**Why:** practice.how-the-store-is-built (2026-11-29).

## Principle  `concept.principle`
A lasting belief that shapes every decision.

**Why:** 2026-11-29.

## Rule  `concept.rule`
*Also called: ruling*

A specific constraint, with the check that enforces it (a test, SQL policy or lint) or none yet.

**Why:** The PM (#1558, 2026-11-29): rules carry a named check.

## Concept  `concept.concept`
A named thing in the domain, with other names, broader and narrower terms, a schema.org match and links.

**Why:** The PM (#1558, 2026-11-29): SKOS other names and broader/narrower, a schema.org match.

## Practice  `concept.practice`
How we work: a repeatable method with its why.

**Why:** 2026-11-29.

## Hood  `concept.neighborhood`
*Also called: hood; neighbourhood*

A recognised neighborhood: the finest place band.

**Why:** Approved 2026-10-11 (F103 to F106): three rings, hood, town, market.

## Relationship  `concept.relationship`
*Also called: connection*

A connection both people chose.

## Delivery hierarchy  `concept.delivery-hierarchy`
*Also called: delivery tree; SAFe*

The how view (SAFe): strategic theme, then epic, then feature, then story.

**Why:** practice.how-the-store-is-built (2026-11-29).

## Item  `concept.item`
*Also called: thing; listing*

Something people can do together in real life: a Product, Service, Event or Project. A member or a Page offers it, asks for it or proposes it; posts point to it.

**Why:** The PM (2026-11-30): adopt schema.org; things are nodes, Offer/Demand/Proposal are connections to a thing; a class is an Event; wonder and initiative are precursors (Proposal). The PM (2026-12-01): items are things; offer, ask and propose are verbs around them.

## Product  `concept.product`
*Also called: goods*

A thing made or sold.

**Why:** The PM (2026-11-30): adopt schema.org; things are nodes, Offer/Demand/Proposal are connections to a thing; a class is an Event; wonder and initiative are precursors (Proposal).

## Service  `concept.service`
Something a person or business does for others.

**Why:** The PM (2026-11-30): adopt schema.org; things are nodes, Offer/Demand/Proposal are connections to a thing; a class is an Event; wonder and initiative are precursors (Proposal).

## Project  `concept.project`
*Also called: initiative (when it is real); cause; effort*

People gathering to accomplish something together: a build day, a cleanup, a community garden. The thing a Proposal most often grows into. Not built yet.

**Why:** The PM (2026-11-30): adopt schema.org; things are nodes, Offer/Demand/Proposal are connections to a thing; a class is an Event; wonder and initiative are precursors (Proposal). The PM (2026-12-01): the project is people gathering to accomplish something; it is missing from the app today.

## Offer  `concept.offer`
*Also called: offering; trade; barter*

A verb: a member or Page provides an Item, with its terms (price, free, barter, availability). Free applies to any Item: a service (help paint fences) or a product (extra pavers). A time-limited deal is an Offer with an end date.

**Why:** The PM (2026-11-30): adopt schema.org; things are nodes, Offer/Demand/Proposal are connections to a thing; a class is an Event; wonder and initiative are precursors (Proposal). The PM (2026-12-01): free belongs to products too; this replaces the 2026-09-15 stance that free stays on services only.

## Ask  `concept.demand`
*Also called: Demand (schema term); wanted; looking for*

The verb for looking for something (schema term: Demand): a member or Page is looking for an Item, the other side of an Offer, e.g. help painting a fence. Making an Ask is a separate process that creates the Item so the Ask can happen. Capital-A Ask is this verb; lowercase ask is everyday speech. Hiring is an Ask for work, with the job as a Service.

**Why:** The PM (2026-11-30): adopt schema.org; things are nodes, Offer/Demand/Proposal are connections to a thing; a class is an Event; wonder and initiative are precursors (Proposal). The PM (2026-12-01): Ask is the verb; chat is a Request.

## Agent, promise, object (GoodRelations)  `concept.offer-model`
*Also called: GoodRelations; offer model; things and connections*

The app view (Martin Hepp, GoodRelations, adopted into schema.org): an agent (a member or Page) makes a promise (Offer, Demand, or our adapted Proposal) about an object (an Item: Product, Service, Event or Project). Things are nodes; promises are connections that carry their own terms. Said plainly: Items are the things; Offer, Ask and Propose are the verbs people take around them. Old kinds product, service, gathering, initiative are Items; ask, wonder and offer are verbs, and volunteering is an Offer or Ask on a free Service. Push verbs (supplying) and pull verbs (seeking) per kind, as member-facing labels on Offer and Ask: Product (sell, give away, lend, swap / buy, borrow, ask for); Service (offer, volunteer / hire, ask for help); Event (host / attend, ask for one); Project (lead, contribute / join, call for helpers); any Item before it is real (propose / back it). Responses are a member acting on someone's edge (attend, buy, back, join). A new verb is a label plus terms, not a new edge.

**Why:** The PM (2026-11-30): store it like the SAFe and Torres models; adopt schema.org, adapt what it lacks.

## Local  `concept.local`
*Also called: support local; shop local; locals*

Supporting locals: people, businesses and groups rooted in a community, so money, time and effort come back to it. Where something is is its location (near, nearby), not 'local'. For now an owner is local by saying so in words: they name the town where they live and operate, members see that name, nothing is computed.

**Why:** The PM (2026-11-30): local is for the purpose of supporting locals; naming where something is isn't special. Principle: principle.local-money-stays-local. / The PM (2026-11-30): self-declared in words for now; save how others determine it.

## Dormant Page  `concept.dormant-page`
*Also called: quiet Page; archived*

A Page with no activity for 90 days: hidden from discovery and shown as quiet, never deleted for being quiet. Any member or owner can wake it; only its owner closes it.

**Why:** The PM (2026-11-30). Precedents: Facebook archived groups, Meetup's notice before closing.

## Visibility  `concept.visibility`
*Also called: who can see; privacy level*

A member with several relationships to a Page sees the union of what each allows, and nothing extra. A transaction, RSVP or one-on-one is visible to its parties, as far as it needs; without a transaction, it can be visible. Who's going to an event shows names and small photos to signed-in members who can see the event; strangers and signed-out visitors see only the count.

**Why:** Folded from rule.visibility-is-union and rule.transactions-visible-to-parties (moves_to, approved 2026-11-29). The PM (2026-11-30): show who's going (Meetup, Facebook events).

## Section  `concept.section`
*Also called: widget; block; tab; component*

A building block a Page owner adds to their Page for what they need: products, services, a calendar for recurring meetups or classes, posts, members. Each holds that Page's Items of its kind.

**Why:** The PM (2026-11-30): the Page creator adds widgets based on what they need. Precedents: Shopify sections, Squarespace blocks, Facebook Page tabs.

## Algospeak  `concept.algospeak`
*Also called: unknown words; coded language; slang*

Slang or coded words people use in place of plain ones. Many are harmless new trends worth learning from; some are a way to slip past the rules (drugs, weapons, scams). The same word can be either, so context decides.

**Why:** The PM (2026-11-30): unknown words can be used for good things and bad things; figure out which and whether to be concerned; its own item.

## Generated interface  `concept.generative-ui`
*Also called: generative UI; generated interface; widgets; A2UI (one example)*

The interface SocialUs builds for each request: the agent picks from our own set of components (widgets) and fills them with the answer. We design the components ourselves, so the look stays ours, and our own agents draw on our components and resources. Inside our app no sandbox is needed, since the components are our code; what members write is shown as data, never run as code. Letting other apps show our components is a later option, allowed when it benefits our members, and that is where a sandbox (MCP Apps) matters.

**Why:** The PM (2026-12-01): render our own components, design them ourselves rather than have a host draw its own style; others may render them if it benefits members; our app is self-contained, so no sandbox. Builds on the 2026-11-26 ruling (chat and search with a generated interface). Options considered: Google A2UI (host draws), MCP Apps (sandboxed HTML), Vercel AI SDK pattern (tool call rendered as our component; the closest fit).

## Brand and design system  `concept.brand-and-design-system`
*Also called: style guide (the narrower term); brand book; design language*

The full design package: a design system (tokens for color, type and spacing, components, patterns, content and voice rules) plus brand guidelines (logo, color, type, imagery, voice). Written so agents can read it; tokens run in code and the store holds the choices and their reasons.

**Why:** The PM (2026-12-01): asked what a full design package for the program is called.

