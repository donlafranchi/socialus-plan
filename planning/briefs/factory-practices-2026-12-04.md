# Factory practices: what we took from Kent C. Dodds, and why

**The PM, 2026-12-04:** adopt Kent C. Dodds' factory practices (talk "Closing the Agentic Loop", AI Engineer, and his `kcd-skills` package), compare them with how SocialUs already works, and keep what's better. Staging note: this file is temporary; the practices below go to the knowledge store for the PM's approval, and the file is deleted once they are live.

**Sources, checked vs assumed:** read his package's source in full (it only reads files and runs git; nothing hidden), his own talk page, and a news write-up of the talk. The YouTube transcript could not be fetched from the cloud, so nothing here quotes the spoken talk.

## Adopted (built, waiting for the PM's go)

- **Door on every PR.** Two-way (a revert puts it back): agents merge on green. One-way (schema, deleting data, sign-in and security, money, legal pages, shared links, the merge rules): never merged until the PM adds `pm-approved`. A check enforces it and labels the PR `one-way` so the PM can find what waits on him.
- **His PR outline:** Intent, Door, Cleanup, System changes, Verification, added to our existing PR opening (review call, Path, reviewer), in all three repos.
- **Cleanup line:** anything a PR leaves behind is done or tracked as its own chore.
- **Friction loop:** before a PR is ready the agent answers "what was hard, what was missing?" and files each lasting answer with the `friction` label. A weekly job groups reports with a shared cause into one chore.
- **Cost to the PM:** about 1 in 5 recent code changes would have waited (14 of the last 68 merged), almost all database changes he already approves today.

## Already ours (skipped)

- Feature flags with a removal date; nightly encrypted backups kept off the live database, with a monthly restore test (passed today).
- One gate in CI that every PR passes; health check after each deploy; a second session reviews code it didn't write.
- "Write down the no": settled rulings are never re-raised; the store holds them.
- The approval label itself: our method repo already used `pm-approved` this way since October.

## Skipped for now, and why

- **His private agent "factory" service:** private and paid; GitHub labels and jobs do the same job here.
- **A control command line the agents drive the app with:** a big build; our persona accounts, journeys in CI and the live smoke test cover most of it. Revisit after launch.
- **A 21-line cap on agent instructions:** ours run long (the code repo's is ~18,000 characters). Worth trimming after launch, not now.
- **Nightly cleanup agents** (dead code, stale tests, stale docs): only the friction sweep for now; add one at a time if friction shows the need.

## Conflicts to settle

- **"Deploys to main ask the PM first"** sits beside "agents merge on green", and every merge deploys. The door rule settles it: two-way merges deploy alone, one-way waits. Proposed to the store as a replacement.
- **It is a tripwire, not a lock:** agents act with the PM's GitHub login, so a label they add reads as his, and the code repo lets admins skip checks. The real lock is a separate agent login (already a live practice, not yet done).
- **Agent instructions** are treated as two-way (easy to revert); the checks that gate merges are one-way. Say if instructions should be one-way too.
- **Auto-merge only waits for required checks:** after merge, the door check must be added to each repo's required checks (the method repo has none yet).

## Other good points from the talk

- **Flags carry an owner, a success measure and a removal condition;** ours carry only a date and an Issue. Small follow-up.
- **Ship risky changes dark:** a flag often turns a one-way door into a two-way one.
- **Verification belongs in scripts, not the agent's memory;** agents claim only what they ran.
- **Decision records only for decisions that span many changes or that agents would re-propose,** each with "revisit if". See the review of our old records below.

## Our old architecture decision records, judged against his format

The 20 records written in May were deleted from the planning repo on 2026-05-30 and never reached the store as records; code still cites them (one, number 10, was merged into number 7 but is still cited dozens of times).

- **Real architecture (keep the idea):** tech stack (1); the single write path for all data (7); the members/sign-in link (15); groups and locations as one table plus one per kind (13, 14); markets as a kind of gathering, no separate table (5); member geography split (21); test helpers (18); URL shape (20, 22, 23); metro outline layer (24, never accepted).
- **Not architecture:** bottom-anchored screens (2, look and feel); default location (4, product behaviour); agent assistance (6, product vision); the three-filter policy test (9, a principle); doc archives (25, process); the clean-slate rebuild (19, a one-time plan, done).
- **Quality:** good bones (status, date, terse decision, consequences, one clean supersede), but none has "revisit if", most run 50 to 180 lines against his half page, several were edited after acceptance, they carry to-do lists that go stale, and the URL records (20, 22, 23) are already overtaken by later store decisions (links became `/sacramento-ca/<page>`, markets became sets of counties).
- **Recommendation:** rewrite only the live architecture ones (about eight) as short store records with "the no" and "revisit if", retire the rest, and fix the stale numbers in code comments. This matches the store practice already proposed ("record only what agents reuse").
