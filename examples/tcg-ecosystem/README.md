# Card Game Ecosystem Problem Space Map

What people who play, collect, sell, teach or make card games are trying to do. The sources include people trying boxed and digital card games, organizing local events and looking for someone to play with. Run `MAP=examples/tcg-ecosystem/map.json npm run dev` to open this version locally. The hosted example follows its own deployment schedule. [Hosted map](https://miguel.design/problem-space-map/tcg/)

The latest study, of playing card games apart (December 2026), added 300 operator-acquired summaries and zero owner-interview summaries from 180 people who play paper cards over webcam, use fan simulators beside paper play, film card play or build the tools. It adds a goal for playing with people who aren't in the room. Its tasks include setting up a camera and light so the cards can be read, finding remote opponents, software that won't work, and whether a fan-made tool will last. Earlier studies of complete games, shops, competitive scenes and tabletop field checks remain in the graph.

## What the map includes

| Measure | Evidence in the 6 December 2026 build (grouping v38) |
|---|---|
| Corpus | 11,583 operator-acquired summaries from 4,256 accounts, plus 332 summaries from five owner-interview accounts. The full graph has 11,915 summaries from 4,261 accounts. Public sources span different games, platforms and roles. These counts describe whom the research reached. |
| Displayed hierarchy | 435 tasks raised by at least four accounts, under 74 goals and 16 purposes. The full graph contains 2,423 task groups and 89 goals. Footprints count distinct accounts within a group. An account can appear in several groups, and parent footprints include evidence from narrower child tasks omitted from this view. |
| Satisfaction | Models read a person's account of how a task went and cited a source statement for each decision. Of 5,792 operator account–task pairs, 5,361 received a score from 0 to 10 and 431 had insufficient evidence. Of 111 owner-interview pairs, 110 received scores and one had insufficient evidence. In total, 432 of 5,903 pairs have no numeric score. The map rounds the mean of each task’s numeric scores to one decimal. Four tasks have no numeric scores and use a neutral height solely for display. |
| Historical midpoint | The earlier coding rubric assigned 5 both to neutral outcomes and to missing evaluations. All 504 such historical ratings are marked as ambiguous in the research data, comprising 490 operator and 14 interview account–task pairs. They remain in the displayed average for continuity. The companion opportunity ranking excludes them from its informative mean. |
| Products and tools | The map shows 86 products and tools in 202 placements across 110 tasks, at most four per task. Of these, 198 placements trace to operator-acquired accounts. Four historical editorial placements show TCGplayer, Pokémon TCG Live, Pirate Ship and Scryfall. Owner-interview product references remain available in the underlying research archive. Where a logo is unavailable, the map shows the initial. |
| Other ways people complete the task | The research archive holds 1,580 cited practices across 318 tasks, including calling the shop, playing with a smaller group, lending a spare deck or giving up on an event. Operator-acquired accounts alone support 1,538 practices, owner-interview accounts alone support 21, and both sources support 21. The map displays named products and tools. |

The graph and the satisfaction ratings reflect model readings of accounts selected through particular listening routes. The ratings have no independent judge or respondent-supplied satisfaction scale. Higher reach can reflect where researchers found a readable community. Unrepresented products, silent customers and people who stayed away can change the interpretation. The records do not establish addressable demand or willingness to pay.

## Rebuild and review changes

The accelerator repository holds the source graph and the citable records. This example uses grouping `tcg-corpus-v38` and the companion rankings use `tcg-flows-v40`. Relative paths below assume the two repositories are checked out side by side. Run these commands from the accelerator root after its graph is current.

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

The build retains unchanged reviews, replaces changed accounts' cited practices and carries forward existing editorial placements. Multiple independent review files can be supplied with repeated `--reviews` arguments. A single integrator writes the final outputs after all source imports are complete. The v18-to-v20 catch-up reviewed 279 changed account–task pairs across 105 tasks. The v21 update reviewed another 14 pairs across six tasks. The v36 update reviewed 179 changed account–task pairs across 75 tasks, all operator-acquired. In v36, four displayed tasks have no numeric scores and three more have only ambiguous historical scores; the companion opportunity ranking covers 408 of the 415 displayed tasks. The v37 update reviewed 161 changed pairs across 68 tasks, all operator-acquired; the ranking covers 417 of the 424 displayed tasks. The v38 update reviewed 247 changed pairs across 115 tasks (one owner-interview pair); the ranking covers 428 of the 435 displayed tasks.

| File | Contents |
|---|---|
| `groups.csv` | Displayed hierarchy with summary and distinct-account counts |
| `satisfaction.csv` | Per-task numeric means, with empty values for the two unscored tasks |
| `solutions.json` | Products, tools and the tasks where they are used |
| `map.json` | Validated data rendered by the map |
| `og.png` | Social preview |
