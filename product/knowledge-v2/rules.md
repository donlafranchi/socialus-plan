# Rules (13)

Generated from the knowledge store v2 seed (socialus-web #1559). Read-only: do not edit here. The store replaces this folder when it is live (#1558).

## Disclose only to legal process  `rule.disclose-only-to-legal-process`
*holds: for-now · status: pm-reviewed · domain: legal*

Member data is disclosed only in response to valid legal process; we don't take part in disputes between members unless a court orders it.

**Why:** The PM said yes (2026-10-01): the law reaches further than a court order, and a promise to refuse a valid subpoena may not be one we can keep. Counsel finalises the wording.

## Demand is not a promise  `rule.demand-is-not-a-promise`
*holds: for-now · status: live · domain: building*

Showing unmet demand is not a promise that acting on it pays.

**Why:** 2026-09-15: forty searches are forty searches, not forty customers; the voice guide forbids promises the product can't back.

## Child safety is a legal duty  `rule.illegal-content-preserved-and-reported`
*holds: for-now · status: pm-reviewed · domain: trust-and-safety*

Illegal content is a legal duty, not a moderation call. Suspected child sexual abuse material is not sent to AI or restored; it is preserved and reported to NCMEC.

**Why:** Ruled 2026-10-05/06: a US provider must report apparent CSAM to NCMEC "as soon as reasonably possible" and preserve it (18 U.S.C. 2258A). Images are first checked against known-CSAM hashes.

## No hashtags  `rule.no-hashtags`
*holds: for-now · status: live · domain: building*

Members never type hashtags and no hashtag shows on a card; a '#word' is plain text; search text is plain lowercase words.

**Why:** The PM (2026-10-12, #137): it puts no work on posters and keeps cards in plain words. Search box text is plain words, as Google writes it (2026-10-11).

## Tags match, they don't rank  `rule.tags-match-not-rank`
*holds: for-now · status: live · domain: building*

Tags decide what matches, not who comes first.

**Why:** The PM asked for the rule to be defined, and doesn't like "never" (2026-10-01).

## Transactions are visible to their parties  `rule.transactions-visible-to-parties`
*holds: for-now · status: live · domain: building*

A transaction, RSVP or one-on-one is visible to its parties, as far as it needs; without a transaction, it can be visible.

**Why:** The PM (2026-09-30): "Whoever is party to the rsvp sees it. If it's for a group of folks they all do. If it's for one on one then only the parties." / "If no transaction it can be visible."

**Check:** socialus-web tests/visibility.test.ts (visibility matrix)

## Several relations see the union  `rule.visibility-is-union`
*holds: for-now · status: live · domain: building*

A member with several relationships to a Page sees the union of what each allows, and nothing extra.

**Why:** The PM (2026-09-30): "H yes."

**Check:** socialus-web tests/visibility.test.ts (visibility matrix)

## One canonical Page address  `rule.one-canonical-page-address`
*holds: for-now · status: live · domain: building*

One canonical address per Page, many indexes onto it; the Place in a URL is never part of a Page's identity.

**Why:** The PM asked whether a Page can live at two endpoints (2026-09-21): yes to many organisations, no to many addresses.

## Quiet things sort last  `rule.staleness-sorts-last`
*holds: for-now · status: live · domain: building*

Anything quiet for 90 days sorts last rather than being hidden; a post's shelf life, when it ends, is separate.

**Why:** The PM (2026-09-15): "We should date these things and not display things that haven't had any interaction in 90 days. Or show them last." Sorting last was taken.

## The real-person claim  `rule.real-person-claim`
*holds: for-now · status: live · domain: building*

Say "Every member is a real person with a real phone." It goes in the Terms; we never claim zero bots.

**Why:** The PM (2026-11-12): "we can position this as eliminating Bots", then "I like this approach." (2026-11-27): "every member is a person will be in terms and I'll come up with where else."

## Ownership is membership  `rule.page-ownership-is-membership`
*holds: always · status: live · domain: building*

Page ownership is a membership row and nothing else: owners are co-equal; adding the row grants access, removing it revokes.

**Why:** 2026-11-26: so access is auditable; when owners disagree, that is a conversation between people, not platform machinery.

## Facts, not legal acts  `rule.records-facts-not-legal-acts`
*holds: for-now · status: pm-reviewed · domain: legal*

The platform records facts; it never performs legal acts or speaks legal language between members.

**Why:** PRINCIPLES.md (2026-10-12). The PM (2026-09-30): legal-entity details are asked only at business registration, and only of members who have a legal entity.

## Technology layer, not the bank  `rule.technology-not-bank`
*holds: for-now · status: pm-reviewed · domain: building*

The platform is the technology layer, never the bank.

**Why:** PRINCIPLES.md (2026-10-12): a chartered partner holds member funds; the platform holds none and stores no card numbers.

