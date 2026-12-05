# Factory practices: store proposals, staged (2026-12-04)

Staging only: the thread that built these could not reach the store's `propose` tool from the cloud (the host is not allowed there yet). An agent with store access proposes each record below with `propose`, exactly as written, status `proposed`, for the PM's approval; then deletes this file and the companion brief in the same PR. Nothing here is live until the PM approves it in the store. Field names follow `knowledge.records`.

## 1. practice.door-on-every-pr (new)

- kind: practice · concern: how-shipping · strength: rule · scope: process · audience: operators · owner: engineer · holds: always · path: well-worn
- answer: Every PR says its door. Two-way (a revert puts it back) merges on green by whoever did the work. One-way (schema or migrations, deleting data, sign-in and security, money, legal pages, links people have shared, the merge rules) never merges until the PM adds `pm-approved` after the last commit; the ask goes on the PM's to-do list. A flag that ships it dark can make a one-way change two-way.
- why: The PM, 2026-12-04, adopting Kent C. Dodds' factory practices: agents get autonomy where mistakes are cheap and the PM keeps the calls that can't be taken back. 14 of the last 68 merged code PRs would have been one-way, nearly all migrations the PM already approves.
- enforced_by: socialus-web, socialus-plan, socialus-ops: .github/workflows/door.yml (door check); .github/one-way-paths.txt (one-way floor)
- tags: process, shipping, factory

## 2. practice.merge-on-green-self (amend the live record)

- answer (new): Whoever does the work merges a two-way door on green; the PM is held only for one-way doors and what he must judge.
- why (add): Narrowed by practice.door-on-every-pr, 2026-12-04.

## 3. production-asks-pm (amend the live decision)

- answer (new): Anything that can't be undone (a one-way door: destructive migration, deleting data, rewriting history, the other one-way kinds in practice.door-on-every-pr) asks the PM first. A two-way merge to main deploys without asking.
- why (add): The old wording also covered every deploy to main, which every merge is, and so conflicted with merge-on-green. The door rule settles it (the PM, 2026-12-04).

## 4. practice.cleanup-tracked (new)

- kind: practice · concern: how-shipping · strength: rule · scope: process · audience: operators · owner: engineer · holds: always · path: well-worn
- answer: Every PR says its cleanup: none, done in this PR, or a `chore · Cleanup:` Issue that says when it is ready.
- why: Leftover flags, old paths and temporary code were found only by accident (Kent C. Dodds' PR outline, adopted 2026-12-04).
- enforced_by: door check (Cleanup line)
- tags: process, shipping, factory

## 5. practice.friction-loop (new)

- kind: practice · concern: how-agents · strength: rule · scope: process · audience: operators · owner: engineer · holds: always · path: well-worn
- answer: Before a PR is ready, its agent answers "what was hard, what was missing?" and files each lasting answer as a `friction` Issue (search first, one papercut each), or says none on the PR's Friction line. Friction is not fixed mid-task unless small and in scope. A weekly sweep groups reports that share a cause into one `friction-group` chore.
- why: The PM, 2026-12-04: make agents complain, so the factory fixes what slows it instead of each agent working around it alone.
- enforced_by: door check (Friction line); .github/workflows/friction-sweep.yml (weekly grouping)
- tags: process, agents, factory

## 6. practice.adr-only-for-architecture (new)

- kind: practice · concern: how-deciding · strength: rule · scope: process · audience: operators · owner: engineer · holds: always · path: well-worn
- answer: An architecture decision record is kept only for a real architecture choice: one that shapes many changes or that agents would otherwise re-propose. It says the choice (ideally as what not to do), why, and "revisit if", in half a page. Product calls, principles, look and feel and process are not architecture records.
- why: The PM, 2026-12-04: "Our ADRs were previously written for all decisions and now I only want them for actual architecture decisions." Kent C. Dodds' decision-record format; matches the proposed practice.record-only-what-agents-reuse.
- tags: process, deciding, factory

## 7. Follow-up, not a proposal (for the chore cleanup)

- Rewrite the live architecture records from May (tech stack, single write path, members and sign-in, the table-per-kind pattern, markets as gatherings, member geography, test helpers, URL shape) as short store records under practice 6, checking each against newer store decisions first (the URL ones are overtaken).
- Fix code comments that cite the merged record number 10 (it became 7).
- Feature flags: add an owner and a success measure beside the removal date (Kent's flag rule).
