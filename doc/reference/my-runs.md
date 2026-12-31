# My runs

[What I really got when I spent pinballs, next to what the page expects. I think the page is too pessimistic, but I can't put my finger on
it, so this is to find out. Started 30 Dec 2026.]

## What to send Claude

Two screenshots of the pinball screen are enough for most of it, one **before** and one **after**. Then say:

1. **Multiplier**, and if I changed it partway, the pinballs I had when I did.
2. **Pinballs added along the way:** trees, party rewards, anything else that isn't the machine itself.
3. **Party rewards I got** that paid cans or rods. Or Grand Prize Progress and the cake bar, before and after.
4. **Radish Runs and Drink Cards:** how many, and what each paid. For cans only.
5. **Anything that gave cans or rods and isn't on the page.** That's the most useful one, it could be what's missing.

If I don't know one, I say so. A guess gets marked as a guess.

**Send every run, also the bad and boring ones.** If I only send the good ones, the page will look too low even if it's right.

### Or a screen recording

The best one, cause Claude can count every ball. Lower multiplier means more balls, so more to learn from.

1. **Before and after, show on screen:** my cans (Gold Rush screen), the other event's item, my pinballs, and the Tatari Party popup.
2. **Same multiplier the whole time.**
3. **Let the candy counter at the top stop** before the next press. Claude counts the balls from it.
4. **Collect trees, daily rewards or shop pinballs on camera,** or not at all.
5. **Don't put the video in this repo,** it's public. Give Claude the file's path.

## How Claude records it

- One row per run, in the order they happened. Never drop a run cause it looks odd.
- **Pinballs used** = before + added along the way - after. Pinballs won back from the machine aren't added, the page counts those itself.
- **Got** = after - before, minus what party rewards paid.
- **Expected** = the page's average for those pinballs at that multiplier, with Tatari Party off. Also write how often the page would give that
  much or more, using the script in `index.html`.
- **Compare all full runs together**, not one by one. Don't change the odds from one run. Say which number looks off before changing it.

## How Claude counts a video

[Saved 30 Dec 2026, so another session can do it too.]

- `ffmpeg` pulls the frames. Read the numbers between presses. A held press is 15 balls, fewer when pinballs run out.
- **Balls:** pinballs before and after, plus what came in. Everything has to add up to the exact pinball. The capsule bumper gives 30 or 60 at
  any multiplier.
- **Other event's item:** the number in the bubble on its icon, minus party rewards, divided by what one hit pays.
- **Cakes:** the party bar and the `STAGES` list, divided by 4 × multiplier.
- **Stars and cards:** the small number on those slots.
- **Cans:** candy total minus party candy, divided by a side slot's candy, gives units. A side slot is 1 unit and a can or item slot is 2. Take
  stars and cards off the balls, then units minus those balls = can hits + item hits.
- **Read the candy total right before it flashes.** It can stand still for a second or two and still go up. The party's candy is in it too, and the
  party icon shows how much that was.
- **Expected:** run the maths part of `index.html`, from `EVENTS` to `Wording`, in Node. Use `playMany` with the tiers off, then `chanceOf`.

## Waiting to be counted

[Nothing right now.]

## Full runs

[Expected is with 57 cans a Radish Run, what the page used till 31 Dec 2026. It's 54 now, about 2% fewer cans.]

| Date | Event | Pinballs used | Multiplier | Got | Expected | Chance of that or more | Notes |
|---|---|---|---|---|---|---|---|
| 30 Dec 2026 | Fishing, and the can slot while Gold Rush was off | 14,014 | x20, last 24 pinballs at x1 and x2 | 8,381 cans, 3,229 rods | 6,567 cans, 3,386 rods | 15% cans, 72% rods | Recorded, 803 balls. 3 Radish Runs, one paid double |
| 31 Dec 2026 | Fishing, and the can slot while Gold Rush was off | 6,106 | x20, last 286 pinballs at x3 and x1 | 5,088 cans, 1,506 rods | 2,858 cans, 1,475 rods | 5% cans, 41% rods | Recorded, 390 balls. 4 Radish Runs |

### 30 Dec 2026, recorded

[Counted by Claude from the recording. Pinballs, rods and cakes all match the game's counters exactly.]

- **Pinballs:** 11,754 at the start, 1,840 from the party, 400 from trees, 20 from the City of Gold pass, 0 at the end.
- **Won back:** 1,640 from cards and Duels, and the page expects about 1,380. Capsules gave 150 more.
- **Cans:** 3,681 from the slot, 4,400 from Radish Runs, 300 from a Purple Drink Card. Party gave 465 more, not in the table.
- **Rods:** party gave 100 more, not in the table.
- **I tapped every slot,** and the game shows the same chances as the page, also Radish Run 13.79% and the Drink Cards. They were all there with Gold Rush off.
- **All 3 Radish Runs found 3 radishes.** Two paid 1,100, so 55 at x1. The third had 2 balls in the star slot in one press and paid double, 2,200.
- **Piggy Bank event:** each reward card also puts pinballs in the pig, up to 2,500. Opening it costs $7.48, so the page leaves it out.

### 31 Dec 2026, recorded

[Counted by Claude from the recording. Every one of the 28 presses adds up: balls, candy, rods, cakes and pinballs.]

- **Pinballs:** 4,126 at the first press, 10 from the City of Gold pass, 250 from the Christmas slot machine, 1,440 from the party, 280 from trees,
  0 at the end.
- **Won back:** nothing from cards or Duels, and the page expects about 600. That's a 2% chance. Capsules gave 60.
- **Cans:** 1,243 from the slot, 3,545 from Radish Runs, 300 from a Purple Drink Card. Party gave 200 more, not in the table.
- **Rods:** party gave 50 more, not in the table.
- **Why so many cans:** 4 of the 7 stars were Radish Runs, and the page expects 1. That's about a 1% chance.
- **Radish Runs:** 3 found paid 1,100 and 4 found paid 1,200, twice, all at x20. **0 found paid 45 at x3, so 15 at x1.** That one's new, see the
  [notes](notes-from-the-diary.md#radish-run).

### All my runs together

| | Got | Expected | Chance of that or more |
|---|---|---|---|
| Cans | 13,469 | 9,428 | 4% |
| Rods | 4,735 | 4,863 | 65% |
| Pinballs won back from cards and Duels | 1,640 | 1,990 | 64% |

Where the balls landed:

| Slot | 30 Dec, 803 balls | 31 Dec, 390 balls | Both, 1,193 | Mine + videos, 2,015 | Game says |
|---|---|---|---|---|---|
| Cans | 185 | 80 | 22.2% | 22.0% | 22% |
| Rods, or the other event's item | 166 | 94 | 21.8% | 22.0% | 22% |
| Cakes | 205 | 102 | 25.7% | 25.8% | 25.5% |
| Other side, only candy | 198 | 95 | 24.6% | 24.6% | 25.5% |
| Star | 14 | 7 | 1.8% | 2.0% | 1.7% |
| Card | 35 | 12 | 3.9% | 3.6% | 3.3% |

[Cans and rods with the videos are out of 2,003, one short video didn't show the split.]

- **The slots match the page.** With the videos, cans and rods both come out at 22.0%.
- **I got more cans than average cause of Radish Runs.** I had 7 of them and the page expects about 3. They paid 7,945 of my 13,469 cans.
- **Is Radish Run more common than the game says?** Can't tell yet. 7 out of 20 stars is about a 1 in 70 chance, but the videos only had 1 in about 19.
  Together that's normal luck, about 1 in 9. It's the one to watch.
- **All seven runs together, mine and the videos:** 64,853 cans, and the page expects about 60,300. That much or more happens 35% of the time.

### My cans once Gold Rush opened

[My numbers, 31 Dec 2026.]

- **14,403 cans "from the 2 runs recorded".** Claude's count is 14,134: 8,846 from 30 Dec and 5,288 from 31 Dec, party rewards included.
- **269 aren't explained**, about 2%. What I had before the 30 Dec run isn't written down, so it could be that.
- **Pinballs I forgot, spent between the two recordings? No.** The cake bar was 2,086/2,860 at the end of 30 Dec and still 2,086/2,860 at the start of
  31 Dec. 269 cans takes about 575 pinballs on average, and at x20 that would almost surely have moved it.
- **Spent after the 31 Dec recording? Could be.** It stopped at 1:27am, and the trees had grown some more by the morning. No recording to check.
- Anything missed at x20 comes in twenties, and 269 doesn't. So leftover cans from before are more likely than a missed hit, but it isn't proof.
- **So nothing big is missing.** If some source gives cans that nobody counted, it gave me 269 at most.
- My screenshots fit: 13,461 at 8:26am, 13,221 at 8:27am and 9,444 at 8:42am, going down cause I was spending them.
- **Next time:** write down my cans right before the first press. Then this is exact.

### Getting the recordings on my laptop

They're already counted, so this is only for checking something again. They aren't in git, cause this repo is public and the recordings show friends'
names and messages.

- **On my phone:** `Movies/CoC pinball/`. `pinball-run-2026-12-30-small.mp4` (131 MB) is enough for counting, it's 5 pictures a second.
  `pinball-run-2026-12-30-full.mp4` is 1.8 GB.
- **The 31 Dec one** is `Movies/XRecorder0/XRecorder_20261231_03.mp4` on my phone, 620 MB. The small copy (123 MB) is only on my PC, in
  `private-test/pinball-run-2026-12-31-small.mp4`.
- **With USB debugging:** plug the phone in and tap Allow on it, it asks again for a new computer. Then from this folder:

  ```
  mkdir private-test
  adb pull "/sdcard/Movies/CoC pinball/pinball-run-2026-12-30-small.mp4" private-test/
  ```

- **`adb` is Google's tool for talking to the phone.** If the laptop doesn't have it, it's usually in `%LOCALAPPDATA%\Android\Sdk\platform-tools`, or get
  "SDK Platform-Tools" from Google.
- **Without USB debugging:** plug it in, pick File transfer on the phone, and copy it in File Explorer.
- Keep it in `private-test/`, git ignores that folder. Counting it needs `ffmpeg` too.

## Videos of other people spending pinballs

[My idea, 30 Dec 2026. Kept apart from my own runs.]

- **Useful if** it shows the pinballs and cans or rods at the start and end, and the multiplier, with no cuts in between. If I can see where each
  ball lands, count the star and card slots too.
- **Pick them before knowing the result.** People post their lucky runs, so write down if the title gives away a big win.
- **From a cloud session:** YouTube videos didn't open, cause its network blocks `*.googlevideo.com`. Screenshots from the video work.

| Video | Event | Pinballs used | Multiplier | Got | Expected | Chance of that or more | Big win in the title? |
|---|---|---|---|---|---|---|---|
| [Virgo, 1 Jun 2026](https://www.youtube.com/watch?v=oTjwwEc2LWE) | Gold Rush + Fishing | 26,300 | x200, last 15 shots x2 | 19,604 cans, 7,610 rods | 12,289 cans, 6,361 rods | 15% cans, 12% rods | No |
| [Clash of Critters God, 25 Aug 2026](https://www.youtube.com/watch?v=uDJZxaBqYSc) | Gold Rush + Fishing | 18,850 | x200 | 2,600 cans, 6,200 rods | 8,790 cans, 4,558 rods | 99.6% cans, 6% rods | Yes, "INSANE LUCK" |
| [AG Collections, 3 Nov 2026](https://www.youtube.com/watch?v=ols73UZ_4Jk) | Gold Rush + Cozy Farm | 3,410 | x40 | 880 cans, 1,600 fertilizer | 1,598 cans, 1,649 fertilizer | 64% cans, 57% fertilizer | No |
| [MyiSuki, 5 Dec 2026](https://www.youtube.com/watch?v=R4IEFuPOb9w) | Gold Rush + Artifact Adventure | 50,380 | x200 | 18,400 cans, 12,400 torches | 23,537 cans, 12,179 torches | 61% cans, 44% torches | No |
| [Clashingan, 29 Dec 2026](https://www.youtube.com/watch?v=GQGgI72ix6I) | Gold Rush + Fishing | 9,710 | x100 | 9,900 cans, 2,500 rods | 4,544 cans, 2,348 rods | 6% cans, 39% rods | No |

[Counted by Claude, 30 Dec 2026. Pinballs in and out add up exactly in all five. Party rewards are taken out. The "INSANE LUCK" one is edited:
its first screen is a thumbnail, so I worked out its 18,132 starting pinballs from the counter after the first press.]

### All five together

| | Got | Expected | Chance of that or more |
|---|---|---|---|
| Cans | 51,384 | 50,932 | 44% |
| Rods, torches and fertilizer (fertilizer halved, it pays 2) | 29,510 | 26,270 | 8% |
| Pinballs won back from cards and Duels | 22,300 | 10,735 | 4% |

Where the balls landed, 822 shots. It's those five, plus 12 shots from the "3 PINBALLS" video below:

| Slot | Hits | Seen | Page | Luck alone can move it by |
|---|---|---|---|---|
| Cans | 176 of 810 | 21.7% | 22% | ±2.9 |
| The other event's item | 181 of 810 | 22.3% | 22% | ±2.9 |
| Cakes | 212 | 25.8% | 25.5% | ±3.0 |
| Other side, only candy | 203 | 24.7% | 25.5%, from the game | ±3.0 |
| Star | 19 | 2.3% | 1.7% | ±0.9 |
| Card | 26 | 3.2% | 3.3% | ±1.2 |

- **The slots match the page.** No sign that it's too pessimistic, and people mostly upload good runs, so the real odds aren't likely to be higher.
- **Items are a bit high cause of the pinballs won back**, not cause of the slot. They got about twice the pinballs the page expects, nearly all from
  Pinball Cards. Could be luck or lucky uploads. It's the one to watch.
- **Can't tell from these:** Radish Runs and Drink Cards are too rare. There was 1 Radish Run (3 found, 55 at x1), 3 Purple Drink Cards and 1 Gold.
- **Also seen in them:** Cozy Farm pays 2, Zobo Shooter pays 100, Artifact Adventure pays 1. Party tiers 1 to 89 match the page's list.
  If more than one ball lands in the card slot in one press, you get one card and it pays that many times: 2 balls paid double, 3 paid triple.
  Two balls in the star slot work the same way, seen in my own run. So the page's average is still right, holding only makes it swing more.

### Videos I couldn't use

| Video | Why |
|---|---|
| [3 PINBALLS, SmokedBacon](https://www.youtube.com/watch?v=MK6fxTrza5w) | Only 12 shots, and the title gives away a big win. Its shots are in the slot count only |
| [INSANE 200X](https://www.youtube.com/watch?v=g_MRQVnbMy4) | It's one press from the Clash of Critters God video, so it's counted already |
| [6000 Pinballs reward, WinceyYT](https://www.youtube.com/watch?v=0WnDGDsPgJE) | One shot. It's a Gold Pinball Card, 6,000 at x200, same as the page's 30 at x1 |
| [Pinball Calculator, Artiar](https://www.youtube.com/watch?v=6jQL4wgbWPU) | Nobody plays in it, but it shows the game's own star and card chances at about 2:30. It's about the Reward Calculator I copied from, and that one leaves out Radish Runs and Drink Cards |
| [Saving tips, Peter Viriya](https://www.youtube.com/watch?v=Gaqjs572k38) | No run. Same tip as my [pinball-hoarding.md](pinball-hoarding.md): stop at 419, then collect 400 from the trees |
| [Pinball bonus tip, A Moment to Play](https://www.youtube.com/watch?v=5f45rSRl2mQ) | Beginner tips, only one press. It's where the 3 balls paid triple |

## Before this log

[Missing details, and I brought them up cause they were high. So they're hints, and don't count with the full runs.]

| Who | Pinballs | Multiplier | Got | Expected | Chance of that or more | Not known |
|---|---|---|---|---|---|---|
| My friend | 13,000 | x150 | 27,000 cans | 6,090 | about 1 in 80, if he held the button and got party rewards | He said 4 radishes gave 15k, a gold card gave 9k, and the rest came from "here and there". It fits exactly if those two got mixed up: 4 radishes pay 60 × 150 = 9,000, and a Gold Drink Card with 2 balls pays 2 × 50 × 150 = 15,000. The last 3,000 is 20 can hits, about what's normal. Not checked with him |
| My friend, 31 Dec | not known | not known | 31,000 cans in total | - | - | Told to me after Gold Rush opened. It's 4,000 more than before, and I don't know if he spent more pinballs. On average 4,000 takes about 8,500 |
| Me | about 500 | not known | 200+ rods, 40 of them from the party | 121 + 40 | about 7% at x5, close to 0% at x1 or x2 | The multiplier, and if I collected trees |

### Why my friend got so many

[Worked out by Claude, 31 Dec 2026. My words: "maybe he had more pb than he reported or he's just really lucky, I'll never know".]

- **Not a source we missed, as far as I can tell.** My own two recorded runs have 269 cans at most that nobody can explain, out of 14,403.
- **27,000 from 13,000 pinballs at x150 is about 1 in 80.** It said 1 in 350 before, but that counted every ball by itself. When I hold the button, 2 balls
  in the card or star slot in one press pay double, and that makes big wins more likely. The average stays the same.
- **It's the x150.** That's only about 87 balls, so one or two big wins decide everything. At x20 it never happened in 400,000 tries.
- **He says he got gold cards, and those sway it the most.** A Gold Drink Card is 7,500 cans at x150, or 15,000 with 2 balls. 13,000 pinballs get at
  least one about 6% of the time. The average is then about 16,500 cans, not 7,000, and 27,000 or more goes from under 1% to 9%. With a Radish Run too,
  it's 36%. A gold card can also be candy or pinballs, and I don't know which kind his were.
- **If he had more pinballs than he said:** 1 in 47 with 16,000, and 1 in 25 with 20,000. So that alone doesn't explain it, he was lucky too.
- **Can't be settled** without a recording. This is as far as it goes.

## How much it takes to tell

[Worked out by Claude, for rods or the can slot, 22% a shot. Shots matter, not pinballs.]

| Shots | Like | Luck alone can move it by about |
|---|---|---|
| 100 | 1,000 at x10 | ±37% |
| 500 | 5,000 at x10 | ±17% |
| 1,000 | 10,000 at x10 | ±12% |
| 5,000 | 5 of those | ±5% |

- Rods show it faster than cans, cause cans depend on rare Radish Runs and gold cards. With both events on, one run gives both.

## What could be too low

- **The slot chances: no.** I tapped them all in the game on 30 Dec 2026. Star 1.7%, card 3.3%, cans and rods 22%, cakes 25.5%, same as the page.
- **Pinball Cards:** people in the videos won back about twice what the page expects, but over two runs I won back a bit less than it expects. Probably
  their luck.
- **How often a star is a Radish Run:** the one to watch, see "All my runs together".
- **A card that gives rods: no.** I tapped the card slot with Fishing Contest on, and the list only has candy, pinball and drink cards.
- **Pinballs from the capsule bumper:** left out on purpose.
