# CoC Pinball Calculator

Tells me which pinball multiplier to use in Clash of Critters when I want to reliably get an amount of something for an event: energy cans
for Island Gold Rush first, and the same for rods, rafts, pickaxes and the rest.

**Copy from:** [My pick, 29 Dec 2026] `../CoC-Raft-Race-Automator`, a one-file web page that does the same kind of thing for
rafts: the multiplier picker, how sure I want to be, and the plain-word answer. What's there already gets built as one batch.

**Also copy from:** [My pick, 30 Dec 2026] another player's [Reward Calculator](https://adj-acent.github.io/ClashOfCritterResourceCalculator/):
the Tatari Party tiers, the other events, and pinballs needed for an amount. If any of its code goes in here, keep its copyright notice.

## How to work on this

- **Repo journal**, [`doc/repo-journal.md`](doc/repo-journal.md): my own words, plus a summary of problems, goals,
  rejected ideas and look. Read it before deciding what to build.
- **Everything known so far**, [`doc/reference/notes-from-the-diary.md`](doc/reference/notes-from-the-diary.md): the odds, the maths,
  numbers to check against, and what's not decided. Read it first.
- **Design choices**, [`doc/live-design-choices/`](doc/live-design-choices/README.md): one file per feature. Read a
  feature's file before changing it.
- **Backlog**, [`doc/backlog.md`](doc/backlog.md): tasks past the nearest 3-4, and features I skipped.
- **Reference**, [`doc/reference/`](doc/reference/README.md): check it before designing anything.
- **Odds go in one clearly marked table**, so I can change them myself when the game does. Mark which ones are guesses.
- **Live at https://hwatprogramming.github.io/CoC-Pinball-Calculator/** (GitHub Pages, from `main`). Every push to `main` updates it in
  about a minute. [Since 30 Dec 2026] It's mainly for me, but the repo is public for this, so nothing private goes in here.

- **When I send how a run went**, record it in [`doc/reference/my-runs.md`](doc/reference/my-runs.md), the way it says there. It's to find out
  if the page is too pessimistic.
- **In a cloud session:** `/project-done` isn't there, it's not in this repo. Run it on my computer, or paste its `SKILL.md`. GitHub Pages can't be
  checked from there either, so I check the live page myself.

## Trying it

- **Double-click `index.html`.** It's one file: no install, no build step, no internet. It remembers what I typed last time.
- It's only numbers I type in. It doesn't read or change any files of mine.
- **To check it with Playwright CLI:** it can't open `file:` pages, so serve the folder first
  (`python -m http.server 8765 --bind 127.0.0.1`) and open `http://127.0.0.1:8765/index.html` in its own session (`-s=pinball`).
- **Numbers to check against** are in the notes. That table counts 55 cans a Radish Run and the page counts 57, so the page is a little higher.

## What I can change myself

All of it is at the top of the script in `index.html`, under `EDIT HERE`. Open it in Notepad, search for that, save, and reload the page.
Everything else gets worked out from these.

| Name | What it is |
|---|---|
| `EVENTS` | each event: its name, what it gives, the chance and how many it pays at x1 |
| `CAN_EXTRAS` | what else gives cans: Radish Run and the drink cards |
| `PINBALLS_BACK`, `DUEL` | pinballs I win back |
| `MULTIPLIERS` | the multipliers, and how many pinballs each one needs |
| `FULL_TREES` | what full trees give, 400 |
| `STAGES` | Tatari Party rewards. `STAGES_GUESS` above it goes to `false` once I've checked them in the game |

- `guess: true` next to a number tags it as a guess at the bottom of the page. For an event or Radish Run, "What to do" says it too.
  Take it out once I've checked it in the game.
- `DEFAULT_SURE`, a bit further down, is how sure it starts at. `DEFAULT_CLOSE_CANS` (±50%) and `DEFAULT_CLOSE` (±25%, the other events) are
  how close.

## Next

**Project status: done, my call 30 Dec 2026.** I'll come back if I think of a new feature or find a bug while using it.
- It stays done after new features and bug fixes. This note only comes off when I say to remove the done status.
- Don't suggest work, don't pull tasks up from the backlog, and don't ask if it's done or what's next.
- When I bring a feature or a bug, do it like normal. After that it's done again, without me saying so.
- Leftovers, and things I haven't tried yet, go in the backlog. Don't raise them.
- **My ask, 31 Dec 2026: when I say "continue", do these two.** Everything they need is in
  [`doc/reference/my-runs.md`](doc/reference/my-runs.md). Then take this out, and it's done again.
  1. **Count my 31 Dec recording.** It's on my PC, see "Waiting to be counted". Do it the way "How Claude counts a video" says, add its row to
     "Full runs", and compare all my runs together with the page.
  2. **Check my cans**, see "Still to check, 31 Dec 2026". Say what it can and can't tell, cause what I had before isn't known.
  - Tell me the result, commit and push. Don't change the odds on the page without my yes.
- **Still coming from me:** how many cans my friend really has. Don't wait for it.

[The nearest 3-4 tasks. When I say "continue", start at the first one, and go on to the next by yourself. Take a step out
when it's done.]

## Open questions

[Things not decided yet. Remove one once it's answered.]

## Offline notes

[Keep this section last. I type here when I'm offline or out of usage.]
