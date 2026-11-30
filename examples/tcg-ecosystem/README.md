# Card Game Ecosystem Problem Space Map

What people who play, collect, sell, teach or make card games are trying to do. The sources include people trying boxed and digital card games, organizing local events and looking for someone to play with. Run `MAP=examples/tcg-ecosystem/map.json npm run dev` to open this version locally. The hosted example follows its own deployment schedule. [Hosted map](https://miguel.design/problem-space-map/tcg/)

Two complete-game studies contributed 368 operator-acquired summaries and zero owner-interview summaries. The first drew on Reddit accounts and the second on BoardGameGeek reviews. They describe decisions a purchase count would miss, including trying a friend’s copy and deciding against buying, playing little after giving a relative a copy, and paying to enter a tournament that failed to supply its advertised prize kit. These accounts have now been reviewed for grouping. The earlier tabletop field checks also remain in the graph, including the accounts of arriving on standby, trying a second venue and wanting a rematch.

## What the map includes

| Measure | Evidence in the 30 November 2026 build |
|---|---|
| Corpus | 7,829 operator-acquired summaries from 2,375 accounts, plus 332 summaries from five owner-interview accounts. The full graph has 8,161 summaries from 2,380 accounts. Public sources span different games, platforms and roles. These counts describe whom the research reached. |
| Displayed hierarchy | 261 tasks raised by at least four accounts, under 70 goals and 16 purposes. The full graph contains 1,969 task groups and 84 goals. Footprints count distinct accounts within a group. An account can appear in several groups, and parent footprints include evidence from narrower child tasks omitted from this view. |
| Satisfaction | Models read a person's account of how a task went and cited a source statement for each decision. Of 3,680 operator account–task pairs, 3,567 received a score from 0 to 10 and 113 had insufficient evidence. Of 101 owner-interview pairs, 100 received scores and one had insufficient evidence. In total, 114 of 3,781 pairs have no numeric score. The map rounds the mean of each task’s numeric scores to one decimal. Two tasks have no numeric scores and use a neutral height solely for display. |
| Historical midpoint | The earlier coding rubric assigned 5 both to neutral outcomes and to missing evaluations. All 504 such historical ratings are marked as ambiguous in the research data, comprising 490 operator and 14 interview account–task pairs. They remain in the displayed average for continuity. The companion opportunity ranking excludes them from its informative mean. |
| Products and tools | The map shows 86 products and tools in 173 placements across 91 tasks, at most four per task. Of these, 169 placements trace to operator-acquired accounts. Four historical editorial placements show TCGplayer, Pokémon TCG Live, Pirate Ship and Scryfall. Owner-interview product references remain available in the underlying research archive. Where a logo is unavailable, the map shows the initial. |
| Other ways people complete the task | The research archive holds 1,331 cited practices across 245 tasks, including calling the shop, playing with a smaller group, lending a spare deck or giving up on an event. Operator-acquired accounts alone support 1,289 practices, owner-interview accounts alone support 21, and both sources support 21. The map displays named products and tools. |

The graph and the satisfaction ratings reflect model readings of accounts selected through particular listening routes. The ratings have no independent judge or respondent-supplied satisfaction scale. Higher reach can reflect where researchers found a readable community. Unrepresented products, silent customers and people who stayed away can change the interpretation. The records do not establish addressable demand or willingness to pay.

## Rebuild and review changes

The accelerator repository holds the source graph and the citable records. This example uses grouping `tcg-corpus-v22` and the companion rankings use `tcg-flows-v23-complete-games`. Relative paths below assume the two repositories are checked out side by side. Run these commands from the accelerator root after its graph is current.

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

The build retains unchanged reviews, replaces changed accounts' cited practices and carries forward existing editorial placements. Multiple independent review files can be supplied with repeated `--reviews` arguments. A single integrator writes the final outputs after all source imports are complete. The v18-to-v20 catch-up reviewed 279 changed account–task pairs across 105 tasks. The v21 update reviewed another 14 pairs across six tasks. In v22, five displayed tasks have only ambiguous historical scores and two have no numeric scores. The companion opportunity ranking therefore covers 254 of the 261 displayed tasks.

| File | Contents |
|---|---|
| `groups.csv` | Displayed hierarchy with summary and distinct-account counts |
| `satisfaction.csv` | Per-task numeric means, with empty values for the two unscored tasks |
| `solutions.json` | Products, tools and the tasks where they are used |
| `map.json` | Validated data rendered by the map |
| `og.png` | Social preview |
