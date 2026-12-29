# Live design choices

One file per feature that's built and in the app. Each records the options that
were on the table, which one was picked, why, and what the pick costs.

CLAUDE.md links here instead of carrying the reasoning itself. If you're about to
change how a built feature behaves, read its file first — some record something the
user tried and rejected.

| File | Covers |
|---|---|
| [multiplier-pick.md](multiplier-pick.md) | Which multiplier it tells me to use, and when it says it's a gamble |
| [how-it-works-out-chances.md](how-it-works-out-chances.md) | Playing the pinballs 10,000 times, and what gets counted |
| [tatari-party.md](tatari-party.md) | The reward tiers, and why they're off till I tick them |
| [two-events.md](two-events.md) | Gold Rush and another event at the same time |
| [pinballs-needed.md](pinballs-needed.md) | How many pinballs an amount needs at each multiplier |
| [look.md](look.md) | Raft Race in dark, and the order of the cards |

## Writing a new one

When a feature ships, add its file here and a row to the table, then cut the
reasoning out of CLAUDE.md, leaving a link. Name the file for the feature —
`export.md`, not `decision-3.md`.

Keep the same shape: **what it is**, then a section per decision with the options,
the pick, and the cost.
