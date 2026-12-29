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
- `DEFAULT_SURE` and `DEFAULT_CLOSE`, a bit further down, are how sure and how close (±25%) it starts at.

## Next

[The nearest 3-4 tasks. When I say "continue", start at the first one, and go on to the next by yourself. Take a step out
when it's done.]

1. **Try.** Everything is built, tested off-screen and online [30 Dec]. I haven't tried it yet. I open the link on my phone, and Claude fixes
   what I find:
   - My real numbers, with an amount and with the amount left empty. Do the answers make sense?
   - "Also on" set to the event that's running next to Gold Rush.
   - Tatari Party: tick "Count them" and fill in the 3 boxes from the game. The line under them should show the same reward as my phone.
   - After that, tick the goals in the [repo journal](doc/repo-journal.md) that work.

## Open questions

[Things not decided yet. Remove one once it's answered.]

- Did I already get a 500 pinball grand prize in this Tatari Party? That tells which of two spots I'm on, 17 or 25. Everything else on that
  screen matched the page.
- Do I want to type an amount for both events, and get one multiplier for both? Now it picks for the top event only. Claude offered, I
  haven't said.
- Does "I was scared I'd fall asleep" go in the diary's all-in-one CoC app idea, as the problem? Claude asked, I haven't said.
- Which payouts are still guesses: the ones tagged on the page under "Chances and payouts".

## Offline notes

[Keep this section last. I type here when I'm offline or out of usage.]
