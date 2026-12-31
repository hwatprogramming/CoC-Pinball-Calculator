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
| Can slot (bottom, right of the star) | 22% | 1 | 22% is the wiki's, and the game says the same. The 1 is on my phone too: it shows x5 at x5 |
| Star slot, then Radish Run | 1.7% × 13.79% | 40 + 5 per radish found | Both are in the game. The formula's mine |
| Card slot (middle), Purple Drink Card | 3.3% × 7.98% | 15 | Both are in the game. The 15 is from a video, 30 Dec |
| Card slot (middle), Gold Drink Card | 3.3% × 1.99% | 50 | Chance the same. The 50 is from a video, 30 Dec |

Everything is times the multiplier.

### Radish Run

My words: "theres an event from the middle slot that all sources dont mention that gives cans".

- Comes up while Gold Rush is off too, and so do the Drink Cards. Seen in my run on 30 Dec, the day before Gold Rush. I shoot a Tatari at someone's camp to find radishes (Radroots), with a hint of how far off the
  shot was. It takes time to play, and gives no candy.
- **How often**, from [my phone, 29 Dec](2026-12-29-star-slot-chances.jpg): Raid 48.28%, Duel 17.24%, **Radish Run 13.79%**, Visit 12.07%,
  Feed 8.62%. So about 1 in 430 shots.
- **What it pays.** My words: "i think base is 600-200 = 400? with 50 extra per radish found", at x10. So 40 + 5 per radish at x1.
  It fits both runs in [Artiar's video](https://www.youtube.com/watch?v=iPIzxwTn5Dk&t=251s) (31 May 2026, test server): 3 found at x1 paid 55, and
  4 found at x10 paid 600. A third one from another video fits too: 4 found at x200 paid 12,000. [30 Dec]
- A fourth one, 5 found paid 325, didn't show the multiplier. The formula gives 65 at x1, so that's x5 exactly, and no other multiplier
  gives a sensible number. [30 Dec]
- **A fifth one doesn't fit:** 2 found at x20 paid 900, so 45 at x1. The formula says 50 (1,000 at x20). 45 is what it gives for 1 found.
  Either it was 1 found, or 2 pays less than the formula says. Not settled. [30 Dec]
- A sixth one fits: 3 found paid 165, no multiplier given. That's 55 at x3. [30 Dec]
- So it's right for 3, 4 and 5 found. 1 and 6 aren't checked. I looked for 0 and 1 in videos and they're hard to find, so they're rare and don't
  matter much. [30 Dec]
- **0 found pays 15 at x1, not 40.** I got 45 at x3. [31 Dec] So the formula only works from 3 up. It pays 15 for 0, 45 for 2, 55 for 3, 60 for 4 and
  65 for 5. That also settles the 2 found that paid 45. 1 found would be about 30, but that's Claude's guess.
- The six runs paid 55, 60, 60, 65, 45 and 55 at x1, so **57 on average**. Use 57 in the calculator, it doesn't need the formula. The check
  table below still uses 55, and 57 adds about 50 cans for 10,694 pinballs.
- My recorded run had three more, all 3 found: two paid 1,100 at x20, so 55, and one paid double cause 2 balls hit the star slot in one press.
  With those and one from a video it's 10 runs, average 56. The page still says 57, too close to matter. [30 Dec]
- My 31 Dec run had four more, at x1 they're 55, 60, 60 and 15. That's 14 runs, average 54. With 54 on the page, 10,000 pinballs would show about 80
  fewer cans, 2% less. Not changed. [31 Dec]
- The video looks like 6 shots a run, so 40 to 70 cans at x1.
- A reward that changes from run to run barely moves the chances. Whether I get a run at all matters a lot more.

### Drink cards

[Added by Claude, 29 Dec, after I opened the card slot on my phone.]

- **How often**, from [my phone, 29 Dec](2026-12-29-card-slot-chances.jpg): Candy Card blue 24.98%, purple 35%, gold 8.02%. Pinball Card
  blue 10.02%, purple 10.02%, gold 1.99%. **Drink Card purple 7.98%, gold 1.99%.** They add up to 100%.
- So a purple one is about 1 in 380 shots, a gold one about 1 in 1,520.
- [All the card payouts here and below are from videos I watched of people spending their pinballs, 30 Dec. One card each.]
- **Purple pays 15 at x1.** My words: "at x100, purple drink is 1500".
- **Gold pays 50 at x1.** My words: "at 200x, golden energy drink is 10k".
- For 10,694 pinballs that's about 420 cans from purple and 350 from gold on average. But gold is rare: at x60 I'd have an 11% chance to see
  even one, and it would pay 3,000.

### Pinball cards

- **Blue pays 5 at x1.** 200 at x40.
- **Purple pays 10 at x1.** 400 at x40.
- **Gold pays 30 at x1.** 1,800 at x60.
- Blue and purple are each 3.3% × 10.02%, so about 1 in 300 shots. Gold is 3.3% × 1.99%, about 1 in 1,520.
- 10,694 pinballs win back about 180 from blue, 350 from purple and 210 from gold. With Duel's 220, that's 960, or **0.090 pinballs back per
  pinball**.

### Tatari Party reward tiers

[Found by Claude, 29 Dec. Two places have the same tiers and amounts: TataDex below, and the calculator I sent on 30 Dec. I haven't seen it
in the game myself yet.]

- [TataDex](https://tatadex.org/events/rewards/?activity=pinball), a fan database, has numbers that look like they're from the game's files
  (version 0.51.1). It also has the can slot at 22%, same as the wiki.
- The cake event (Tatari Party, Rebuild, Mad Invention) has 150 reward tiers. While Gold Rush is on, some candy tiers seem to turn into cans.
- Cakes come from the bottom right slot, 25.5% and 4 at x1, so about 1 cake per pinball at any multiplier.

| Tier | Cakes needed from the start | Cans | Cans so far |
|---|---|---|---|
| 4 | 400 | 50 | 50 |
| 13 | 3,070 | 55 | 105 |
| 20 | 5,550 | 165 | 270 |
| 32 | 9,560 | 100 | 370 |
| 42 | 15,180 | 200 | 570 |
| 55 | 24,840 | 200 | 770 |

- All 150 tiers would be 4,105 cans, but that needs 332,940 cakes.
- What I'd get depends on the tier I'm on. My phone shows 110/220 for 5 captures, which fits tier 6, 15, 17, 23, 25 or 28.
- **Checked in the game** [[my phone, 30 Dec](2026-12-30-grand-prize.jpg)]: Grand Prize Progress 6/8 to 500 pinballs. So it's tier 17 or 25, both are
  220 cakes for 5 captures at 6/8. The list has the right grand prize, the right "/8" and the right reward there.
- To tell them apart: it's 25 if I already got a 500 pinball grand prize this event. Or look at the next reward: 200 cakes means 17, 250 means 25.
- **Settled: it was 17**, so the 1st 500 pinball grand prize. I got 40 rods after it, which is tier 18. The one after 25 pays 50. [30 Dec]
- 6/8 means I'm on the 6th reward since the last grand prize, not that I've collected 6.

### Other minigames from the star slot

None of them give cans. Raid, Visit and Feed only pay candy, and Visit and Feed pay the most of it. [Me, 29 Dec. The wiki's
[Minigame](https://clashofcritters.wiki.gg/wiki/Minigame) page agrees.]

**Duel pays pinballs too: 3 per correct Tatari at x1, times the multiplier, and nothing for 0 right.**

- From three Duels: 3 right at x10 paid 90, 2 right at x2 paid 12, and 3 right at x40 paid 360. [29 and 30 Dec. At least some are from
  the videos.]
- 3 each is the only "base + so much each" that fits them all. My earlier guesses don't: 45 + 15 each would pay 15 at x2, and 60 + 10 each
  would pay 16.
- 3 is the most I can get right.
- The wiki says about 15 times the multiplier, which would be 150 at x10. Use mine.
- **How it works**, my words: "i get to pick 5 out of 10 tatari and i assume there are 5 elements and 2 tatari to represent each element,
  the enemy has 3 tatari and 3 elements, i need to pick elements taht counter all 3 eleemnts".
- **Chances from that**, if I pick blind [worked out by Claude, every possible pick counted]: 3 right 40.5%, 2 right 52.4%, 1 right 7.1%.
  0 right can't happen, cause only 4 of the 10 don't counter anything. Average is 2.33 right.
- So a Duel pays 7 pinballs on average at x1, or 70 at x10.
- **How much it matters:** a Duel is about 1 in 340 shots (1.7% × 17.24%). So 10,694 pinballs win back about 220, about 2%
  more.

### Another player's calculator

[I sent [this one](https://adj-acent.github.io/ClashOfCritterResourceCalculator/) on 30 Dec: "i think this link is good". Claude read its
page and [code](https://github.com/adj-acent/ClashOfCritterResourceCalculator). Last changed 18 Nov 2026.]

- **What it does:** I put in my pinballs, or an amount I want, and pick the multiplier (it says launch size). It shows what I'd get from
  the Tatari Party tiers and the machine. For an amount I want, it shows the pinballs needed for a 90% and a 10% chance.
- **What it doesn't do:** tell me which multiplier to use. It also leaves out Radish Run and the drink cards, so its cans are too low. Radish
  Run and the drink cards are almost half the cans in the table below.
- **Same as ours:** 22% for the can slot, 1 can at x1, 25.5% and 4 for the cakes, and every can tier.
- **Pinballs won back from the card slot and Duel:** it says 0.091 per pinball when Gold Rush is off, and 0.054 when it's on. The payouts
  I sent, with my phone's chances taken while Gold Rush is on, come to 0.090. So the payouts agree, but its Gold Rush number is too low. Use mine.
- **New, Raft Race:** the machine pays 1 raft at 22%, like rods.
- Its code is free to use for non-commercial things, as long as the copyright notice stays. [PolyForm Noncommercial]

## Numbers to check against

[Simulated by Claude, 30 Dec, 200,000 runs each. It replaces the 29 Dec table, which left out the card slot and pinballs won back. Expect
small differences between runs.]

- Counted: can slot, Radish Run at 55 cans a run, both drink cards, and the pinballs won back from pinball cards and Duel, played again at
  the same multiplier. What's left below the multiplier gets played at x1.
- Not counted: the Tatari Party tiers, cause they depend on the tier I'm on.
- One pinball is 0.4213 cans and 0.0898 pinballs back on average.

**10,694 pinballs, what I had on 29 Dec.** Average ~4,950 cans. Before replaying the pinballs won back it's ~4,505: 2,353 can slot, 1,379
Radish Run, 422 purple drink cards, 351 gold ones.

| Multiplier | Shots at the start | I get at least this 9 times in 10 | Chance of 2,000 | Chance of 3,000 | Chance of 4,000 | Chance of 5,000 |
|---|---|---|---|---|---|---|
| x1 | 10,694 | 4,520 | 100% | 100% | 99.9% | 43% |
| x2 | 5,347 | 4,350 | 100% | 100% | 98% | 45% |
| x3 | 3,564 | 4,220 | 100% | 100% | 96% | 45% |
| x5 | 2,138 | 4,020 | 100% | 99.9% | 91% | 45% |
| x10 | 1,069 | 3,650 | 100% | 99% | 81% | 45% |
| x20 | 534 | 3,100 | 100% | 92% | 71% | 45% |
| x40 | 267 | 2,570 | 99.6% | 79% | 62% | 44% |
| x60 | 178 | 2,360 | 98% | 71% | 51% | 45% |
| x100 | 106 | 2,150 | 95% | 59% | 42% | 33% |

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

They add up to 99.6%. **The game says 25.5% for the far left too**, so that's 100%. The rest are the same. [I tapped them all, 30 Dec]

**Multipliers, and the pinballs I need to pick one:** x1 and x2 any, x3 240, x5 360, x10 600 or 720 (the wiki has both), x20 1,200, x40 2,400,
x60 4,800, x100 7,200, x150 12,000, x200 18,000. They aren't the same as the raft ones. Switching down when I'm below a multiplier's number locks
it till I have enough again.

**Tapping or holding:** a tap is 1 shot, a hold is 15 shots in a row, so 150 pinballs at x10. It doesn't matter for the chances, as long as
each of the 15 lands on its own. The page counts single shots. [Me, 30 Dec]

**Pinball Trees:** each grows up to 50 pinballs over 10 hours, 5 at a time, then stops till I harvest. 8 trees at most, from beating bosses.
So 400 every 10 hours, or 960 a day if none sits full. I normally collect twice a day, so 800. [30 Dec] They can't be harvested at 420 pinballs or more. How I save up past that is in [pinball-hoarding.md](pinball-hoarding.md).

**Other pinballs won back:** the capsule bumper at the top left, the card slot, and Duel.

### Candy

[Sent from the diary, 30 Dec 2026.]

- **Candy Boosts from stages add up, they don't multiply.** Mine are x28.3 in total, and my machine shows 2,830 and 5,660, so 100 and 200
  times 28.3.
- The table of which stage gives what is in the CoC-Stage-Runner repo, `doc/reference/star-rewards.md`.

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

**Use these instead of the wiki's** [30 Dec]. TataDex and the other player's calculator are newer, and agree on all of them. They're all from
one 22% slot, at x1:

| Event | Item | Per hit |
|---|---|---|
| Fishing Contest | Rods | 1 |
| Raft Race | Rafts | 1 |
| Treasure Hunt | Pickaxes | 1 |
| Artifact Adventure | Torches | 1 |
| Cozy Farm | Fertilizer | 2 |
| Zobo Shooter | Bullet coins | 100 |

- **Gold Rush and one of these can be on at the same time.** [Me, 30 Dec] Cans have their own 22% slot, so the same shots win both.
- Pickaxes are the big change: the wiki says 15 from the star slot.
- TataDex doesn't list Raft Race, it lists Marathon at 1. The other calculator says Raft Race replaced Marathon.
- The Tatari Party tiers pay these too, in place of some candy tiers.

## Not decided

1. ~~Only for me, or for other players too?~~ **Decided 29 Dec:** mainly for me. Copy from the Raft Race page.
2. ~~Where I use it.~~ **Decided 29 Dec:** same hosting as Raft Race, so a GitHub Pages link that opens on my phone. This repo goes
   public for it, once the page is built. Rejected: keeping this one private and putting only the page in a second public repo.
3. ~~Only cans, or the other events too?~~ **Decided 30 Dec:** the other events too. Build my own, and copy these from the other player's
   calculator:
   - The Tatari Party tiers, counted from the tier I'm on.
   - The other events: rods, rafts, skateboards, pickaxes and so on.
   - Pinballs needed for an amount I want.

   Mine also picks the multiplier and counts Radish Run, which that one doesn't. Its chart and candy aren't in, my call 30 Dec. Why is in the
   [repo journal](../repo-journal.md), under Rejected.
4. ~~How sure is "reliably"?~~ **Decided 30 Dec:** 90%, so 9 in 10. I can change it on the page, same as Raft Race.
5. ~~Pinballs still to come.~~ **Decided 30 Dec:** one box for the pinballs I have, plus a tick for full trees that adds 400. My words: "well
   if i spend all my pinballs while my tree is full, thats an additional 400". That's about 185 more cans.
   - Not counted: 800 a day from trees while I'm saving up, cause I can't collect at 420 or more. See [pinball-hoarding.md](pinball-hoarding.md).
   - Event rewards I'm holding back: I add them to the number myself.
6. ~~Look.~~ **Decided 30 Dec:** "same as raft race but dark theme".

**To check in the game:**

- **Tatari Party rewards:** tier 17 and 18 are right. The rest of the list still isn't checked.
- **The can slot:** 22%. The 1 can at x1 is done.
- **Radish Run:** done. 1 and 6 found aren't checked, but they're rare.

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
