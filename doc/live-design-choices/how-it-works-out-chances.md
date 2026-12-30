# How it works out the chances

**What it is:** the page plays all my pinballs 10,000 times at each multiplier, and counts how often I got the amount.

## Why playing it out, and not a formula

- Pinballs I win back get played again, the party gives rewards along the way, and leftovers go at a lower multiplier. A formula for all of
  that would be hard to read and change.
- It uses the same random numbers every time, so the same boxes always give the same answer.
- **Cost:** chances can be off by about half a point. It takes under a second.

## What gets counted

- The event's own slot, and for Gold Rush also Radish Run and both drink cards.
- Pinballs won back: 3 pinball cards and Duel. That's about 9 back for every 100.
- Full trees, if I tick it: 400 more. My words: "well if i spend all my pinballs while my tree is full, thats an additional 400".
- Tatari Party, if I tick it. See [tatari-party.md](tatari-party.md).

## What doesn't

- **800 a day from trees while I'm saving up.** I can't collect at 420 or more.
- **Event rewards I'm holding back.** I add them to my pinballs myself.
- **Candy.** [My call, 30 Dec 2026] It's mainly for Stage Runner, since that's the one that affects it the most.
- **Pinballs from the capsule bumper.** [My call, 30 Dec 2026, no reason given] So the numbers could be a bit low.

## Checked against

- A separate simulation in Python, for 10,694 pinballs: same chances within a point. The numbers are in
  [the notes](../reference/notes-from-the-diary.md).
