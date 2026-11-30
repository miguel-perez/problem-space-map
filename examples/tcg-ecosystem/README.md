# Card Game Ecosystem Problem Space Map

What people who play, collect, sell, teach or make card games are trying to do. The newest sources also include people organizing and attending physical tabletop sessions. Run `MAP=examples/tcg-ecosystem/map.json npm run dev` to open this version locally. The hosted example follows its own deployment schedule. [Hosted map](https://miguel.design/problem-space-map/tcg/)

The last three tabletop field checks contributed four operator-acquired summaries and zero owner-interview rows. One group covers two people who reached a second venue. The other two concern going on standby and wanting a rematch. All three fall below this map’s four-account display threshold. The separate complete-game study has 285 operator-acquired summaries awaiting placement.

## What the map includes

| Measure | Evidence in the 30 November 2026 build |
|---|---|
| Corpus | 7,746 operator-acquired summaries from 2,321 accounts, plus 332 summaries from five owner-interview accounts. The full graph has 8,078 summaries from 2,326 accounts. Public sources span different games, platforms and roles. These counts describe whom the research reached. |
| Displayed hierarchy | 251 tasks raised by at least four accounts, under 68 goals and 16 purposes. The full graph contains 1,795 task groups. Footprints count distinct accounts within a group. An account can appear in several groups, and parent footprints include evidence from narrower child tasks omitted from this view. |
| Satisfaction | Models read a person's account of how a task went and cited a source statement for each decision. Among 3,525 operator account–task pairs, 3,460 received a score from 0 to 10 and 65 had insufficient evidence. Among 98 interview account–task pairs, 97 received scores and one had insufficient evidence. The map uses the mean of the numeric scores per task, rounded to one decimal. Every displayed task has at least one numeric value. |
| Historical midpoint | The earlier coding rubric assigned 5 both to neutral outcomes and to missing evaluations. All 504 such historical ratings are marked as ambiguous in the research data, comprising 490 operator and 14 interview account–task pairs. They remain in the displayed average for continuity. The companion opportunity ranking excludes them from its informative mean. |
| Products and tools | The map shows 86 products or tools in 171 placements across 90 tasks, at most four per task. Four previously published editorial placements used TCGplayer, Pokémon TCG Live, Pirate Ship and Scryfall. The remaining placements trace to a named use in an account. Where a logo is unavailable, the map shows the initial. |
| Other ways people complete the task | The research archive holds 1,265 cited workarounds across 236 tasks, including practices such as calling the shop, playing with a smaller group, lending a spare deck or giving up on an event. The map displays named products and tools. |

The graph and the satisfaction ratings reflect model readings of accounts selected through particular listening routes. The ratings have no independent judge or respondent-supplied satisfaction scale. Higher reach can reflect where researchers found a readable community. Unrepresented products, silent customers and people who stayed away can change the interpretation. The records do not establish addressable demand or willingness to pay.

## Rebuild and review changes

The accelerator repository holds the source graph and the citable records. This example uses grouping `tcg-corpus-v21` and the companion rankings use `tcg-flows-v22`. Relative paths below assume the two repositories are checked out side by side. Run these commands from the accelerator root after its graph is current.

```sh
python3 sandbox/tcg/atlas/build-psm.py --pending /tmp/tcg-psm-pending.json
python3 sandbox/tcg/atlas/build-psm.py
python3 sandbox/tcg/atlas/gaps.py
```

An empty pending array means the saved decisions cover current task membership and source text. If the file contains rows, read the supplied statements for each task and account. For each decision, return `task`, `scopeHash`, the cited `summary` ID and a `score` from 0 to 10, or JSON `null` when no evaluation is grounded. Optional `workaround` text and `solutions` entries must be supported by the cited statement or its context. A solutions entry uses `name`, `kind` and a short sentence describing the `use`. An account with revised statements is read again across its full current task evidence. For a newly eligible task, review the earlier members as well as the person who crossed the threshold.

```sh
python3 sandbox/tcg/atlas/build-psm.py --reviews /tmp/tcg-psm-decisions.json
python3 sandbox/tcg/atlas/gaps.py
```

The build retains unchanged reviews, replaces changed accounts' cited practices and carries forward existing editorial placements. Multiple independent review files can be supplied with repeated `--reviews` arguments. A single integrator writes the final outputs after all source imports are complete. The v18-to-v20 catch-up reviewed 279 changed account–task pairs across 105 tasks. The v21 update reviewed another 14 pairs across six tasks. Five current tasks have only ambiguous historical scores, so the companion ranking covers 246 of the 251 displayed tasks.

| File | Contents |
|---|---|
| `groups.csv` | Displayed hierarchy with summary and distinct-account counts |
| `satisfaction.csv` | Per-task numeric means |
| `solutions.json` | Products, tools and the tasks where they are used |
| `map.json` | Validated data rendered by the map |
| `og.png` | Social preview |
