# Notes from the diary

[Talked through in my diary repo, 29 Dec 2026, before this repo was made. This is all of it. "Claude" marks what I didn't say.]

## The problem

My words: "when i want to reliably get an amount of energy cans, what multiplier to use".

- Energy cans are the Energy Drinks for Island Gold Rush. The game drops them from the Pinball Machine, and they're what I attack with.
- What I do about it now: not said.

## What it does

- I put in how many pinballs I have and how many cans I want. It tells me **the highest multiplier that still gets me there**, at the
  chance I'm fine with. [Claude's shape for it, from my problem.]
- Why the highest: the multiplier doesn't change the average, only how far off I can land. So x1 is always the safest, but it takes the
  most shots.
- If I want more than the average, it flips: a high multiplier gives the better chance, but it's a gamble. The page should say so.

## Where cans come from

Three places, with Gold Rush on:

| Source | Chance per shot | Cans at x1 | Where it's from |
|---|---|---|---|
| Can slot (bottom, right of the star) | 22% | 1 | Wiki |
| Star slot, then Radish Run | 1.7% × 13.79% | 40 + 5 per radish found | 1.7% is the wiki's. 13.79% is from my phone. The formula's mine |
| Card slot (middle) | 3.3% × not known | Not known | Wiki says "a chance" |

Everything is times the multiplier.

### Radish Run

My words: "theres an event from the middle slot that all sources dont mention that gives cans".

- Only comes up while Gold Rush is on. I shoot a Tatari at someone's camp to find radishes (Radroots), with a hint of how far off the
  shot was. It takes time to play, and gives no candy.
- **How often**, from [my phone, 29 Dec](2026-12-29-star-slot-chances.jpg): Raid 48.28%, Duel 17.24%, **Radish Run 13.79%**, Visit 12.07%,
  Feed 8.62%. So about 1 in 430 shots.
- **What it pays.** My words: "i think base is 600-200 = 400? with 50 extra per radish found", at x10. So 40 + 5 per radish at x1.
  It fits both runs in [Artiar's video](https://www.youtube.com/watch?v=iPIzxwTn5Dk&t=251s) (31 May 2026, test server): 3 found at x1 paid 55, and
  4 found at x10 paid 600. Only two runs, so it's not certain.
- The video looks like 6 shots a run, so 40 to 70 cans at x1.
- A reward that changes from run to run barely moves the chances. Whether I get a run at all matters a lot more.

## Numbers to check against

[Simulated by Claude. Can slot 22%, Radish Run 1.7% × 13.79% at 55 cans a run, card slot left out, every pinball at the same multiplier,
pinballs won back not counted. Expect small differences between runs.]

**10,694 pinballs, what I had on 29 Dec.** Average ~3,730 cans: ~2,350 from the can slot, ~1,380 from Radish Run.

| Multiplier | Shots | Radish Runs | I get at least this 9 times in 10 | Chance of 2,000 | Chance of 3,000 |
|---|---|---|---|---|---|
| x1 | 10,694 | ~25 | 3,380 | 100% | 100% |
| x3 | 3,564 | ~8 | 3,135 | 100% | 95% |
| x5 | 2,138 | ~5 | 2,960 | 100% | 89% |
| x10 | 1,069 | ~2.5 | 2,730 | 100% | 77% |
| x20 | 534 | ~1 | 2,280 | 99% | 71% |
| x40 | 267 | ~0.6 | 2,120 | 96% | 47% |
| x60 | 178 | 66% chance of none | 2,040 | 90% | 36% |
| x100 | 106 | 78% chance of none | 1,900 | 86% | 28% |

**5,000 pinballs, can slot only** (no Radish Run). Average 1,100. This one's exact, not simulated.

| Multiplier | Shots | Chance of 1,000 or more | Chance of 1,200 or more |
|---|---|---|---|
| x1 | 5,000 | almost 100% | almost 0% |
| x5 | 1,000 | 94% | 7% |
| x10 | 500 | 87% | 15% |
| x20 | 250 | 80% | 24% |
| x60 | 83 | 67% | 36% |

## The Pinball Machine

[From the wiki, read by Claude 29 Dec. Tapping a slot in the game shows its real chances.]

| Slot | Chance |
|---|---|
| Center card | 3.3% |
| Bottom far left | 25.1% |
| Bottom mid-left | 22% |
| Star, also called jackpot (bottom center) | 1.7% |
| Bottom mid-right | 22% |
| Bottom right | 25.5% |

They add up to 99.6%.

**Multipliers, and the pinballs I need to pick one:** x1 and x2 any, x3 240, x5 360, x10 600 or 720 (the wiki has both), x20 1,200, x40 2,400,
x60 4,800, x100 7,200, x150 12,000, x200 18,000. They aren't the same as the raft ones. Switching down when I'm below a multiplier's number locks
it till I have enough again.

**Pinball Trees:** each grows up to 50 pinballs over 10 hours, 5 at a time, then stops till I harvest. 8 trees at most, from beating bosses.
So 400 every 10 hours, or 960 a day if none sits full. They can't be harvested when the Pinball Depot is full.

**Other pinballs won back:** the capsule bumper at the top left, the card slot, and Duel.

### Other events, at x1

[I sent the wiki pages for these too. Whether they go in the calculator isn't decided.]

| Event | Item | Slot | Per hit | Average from 1,000 pinballs |
|---|---|---|---|---|
| Fishing Contest | Rods | Mid-left | 1 (my phone's screen shows it too) | ~220 |
| Marathon Party | Skateboards | Mid-right | 1 | ~220 |
| Treasure Hunt | Pickaxes | Star | 15 | ~255 |
| Cozy Farm | Fertilizer | Mid-left | 1 or 2, two pages disagree | ~220 or ~440 |
| Zobo Shooter | Bullet coins | Mid-left | "?" on the wiki | Not known |

Raft Race isn't on the wiki at all.

## Not decided

1. **Only for me, or for other players too**, like the Raft Race page? Claude asked, I haven't answered.
2. **Where I use it.** Claude's guess: a web page that works on the phone, cause the game's on my phone.
3. **Only cans, or the other events too?** My problem is only about cans. Claude's guess: cans first.
4. **How sure is "reliably"?** The tables use 9 in 10, that's Claude's pick. Raft Race lets me choose.
5. **Pinballs still to come**, like from the trees: counted, or only what I have now? I sent the tree page, but didn't say why.
   Related, my words from 23 Dec about Raft Race: "you're gonna need to input how many pinballs you have and like the probability of getting
   [rafts] for every pinball spent ... it might be helpful for almost all the future events, but then not now, not now."
6. **Look:** not said.

**To check in the game:**

- **The card slot:** its chances, and how many cans it gives. Tap it, screenshot it.
- **The can slot:** 22%, and 1 can at x1. One wiki page only mentions the card slot for cans.
- **Radish Run:** one more run to check the formula, if finding none still pays the 40, and how many I usually find.

## Watch out

- The odds can change with a game update, so they go in one table I can edit.
- Don't show a guess like it's a fact. The page should say which numbers are guesses.

## Pages

- Wiki: [Pinball](https://clashofcritters.wiki.gg/wiki/Pinball), [Minigame](https://clashofcritters.wiki.gg/wiki/Minigame),
  [Island Gold Rush](https://clashofcritters.wiki.gg/wiki/Island_Gold_Rush), [Fishing Contest](https://clashofcritters.wiki.gg/wiki/Fishing_Contest),
  [Cozy Farm](https://clashofcritters.wiki.gg/wiki/Cozy_Farm), [Zobo Shooter](https://clashofcritters.wiki.gg/wiki/Zobo_Shooter),
  [Marathon Party](https://clashofcritters.wiki.gg/wiki/Marathon_Party), [Treasure Hunt](https://clashofcritters.wiki.gg/wiki/Treasure_Hunt),
  [Pinball Tree](https://clashofcritters.wiki.gg/wiki/Decorations#Obtained_From_Clearing_Stages).
- To read them without a browser, use the wiki's `api.php` with a plain app name as the label. It blocks a bare `Mozilla/5.0`.
