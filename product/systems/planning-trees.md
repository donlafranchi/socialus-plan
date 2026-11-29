# Planning trees

Two linked trees hold every piece of planned and built work. Agents read the tree before building; a missing level or a missing why is a gap to flag, not to guess.

## The schema

**Framework**: what we used, as data. A slug, a name, its levels in order.

| Framework slug | Name | Levels, top down |
|---|---|---|
| `opportunity-tree` | Opportunity Solution Tree (Teresa Torres) | outcome → need → solution → test |
| `delivery` | Themes, epics, features, stories (SAFe-style) | theme → epic → feature → story |

**Node**: every outcome, need, solution, test, theme, epic, feature, story.

- `slug`: `<level>.<readable-words>`, e.g. `need.say-what-im-after`. Stable: a rename changes the name, never the slug. Never reused.
- `framework`, `level`.
- `parent`: the slug one level up, same framework. A top level has none.
- `name`, `why` (the PM's words, dated), `status` (idea / ruled / building / built / dropped).
- `record`: the existing store id, if any (CO-0002, F076, JY-LAUNCH).

**Link across trees**: `<delivery node> serves <opportunity-tree node>`, e.g. `feature.waitlist-join serves solution.open-your-town`.

**Checks**: a parent is exactly one level up in the same framework; every node but a top level has a parent; every node has a why or shows as a gap.

## Worked example: the waitlist (built)

```
outcome.members-grow-their-town
 └ need.say-what-im-after
   └ solution.open-your-town          [CO-0002]
     └ test.don-walks-waitlist
theme.opening-a-town
 └ epic.sacramento-opens               [JY-LAUNCH]
   └ feature.waitlist-join             [F076]   serves solution.open-your-town
     └ story.waitlist-four-screens     [F076-S1]
```

## Rulings
- **2026-11-29 — Planned and built work lives in two linked trees, starting now: the opportunity tree (outcome → need → solution → test) for why, and the delivery tree (theme → epic → feature → story) for how; a delivery node serves an opportunity-tree node. Agents build from these trees.** The PM: *"I want A and now because this is what agents will use to build"*, to: adopt the two trees? A) yes, as shown on the waitlist and Know your Page owner examples, B) one tree with need and idea as notes, C) keep today's shape. Why: the worked examples showed the build side mostly there and the why side missing its top two levels; agents need the why above every feature. Path: new territory (how we plan). [for now] [replaces none] [binds tiers=planning,code surfaces=knowledge-store] `socialus-web` #1558.
- **2026-11-29 — Every node carries its parent's slug, and the framework used and its level names are recorded as data, so the same schema holds the opportunity tree and SAFe-style delivery.** The PM: *"when I describe an outcome perhaps it gets a slug id and the outcome slug id is tracked on the needs records and then same for needs slug on solutions and solutions slug on tests … Wouldnt this also work for SAFe as well?"* Why: it is how Vistaly (opportunity trees), Azure DevOps (its SAFe process) and Jira Plans (configurable hierarchy levels) store trees: one parent field per item, levels as configuration. Path: well-worn. [always] [replaces none] [binds tiers=planning,code surfaces=knowledge-store] `socialus-web` #1558.
- **2026-11-29 — Slugs are readable with the level as prefix, e.g. `need.say-what-im-after`; existing store ids stay as a second field.** The PM: *"A, readable slugs with the level prefix"*, to: A) readable slugs with level prefix, B) numbered ids only, C) both. Why: humans and agents read the slug and see its level without a lookup. Path: new territory (how we plan). [for now] [replaces none] [binds tiers=planning,code surfaces=knowledge-store] `socialus-web` #1558.
