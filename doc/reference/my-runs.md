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
- **Expected:** run the maths part of `index.html`, from `EVENTS` to `Wording`, in Node. Use `playMany` with the tiers off, then `chanceOf`.

## Waiting to be counted

- **Another recorded run, 31 Dec 2026, 1:16 to 1:27am.** Found on my phone and copied to my PC. Take this out once it's a row below.
  - **Video:** `private-test/pinball-run-2026-12-31.mp4` (11 min, 620 MB, 720 × 1568). On my phone it's `Movies/XRecorder0/XRecorder_20261231_03.mp4`.
    Make a 5 pictures a second copy first, that's enough for counting.
  - **Event:** Fishing Contest, plus the can slot. Gold Rush hadn't opened yet.
  - **Multiplier:** x20 till 6 pinballs were left, then trees, then x3, and x1 for the last one.
  - **Pinballs:** the screen first shows 3,436, then I claimed Fishing Contest rewards. 4,126 at the first press, 0 at the end. More came in on the
    way from the party and trees.
  - **Rods:** 2,369 in the Fishing Contest lobby just before the first press. The bubble on the event's icon has the number after that.
  - **Cans:** the total isn't shown, so count the slot. There are a few Radish Runs, and a party reward that pays 200 cans.
  - [Claude only skimmed it to write this. Check these numbers while counting.]

## Full runs

| Date | Event | Pinballs used | Multiplier | Got | Expected | Chance of that or more | Notes |
|---|---|---|---|---|---|---|---|
| 30 Dec 2026 | Fishing, and the can slot while Gold Rush was off | 14,014 | x20, last 24 pinballs at x1 and x2 | 8,381 cans, 3,229 rods | 6,567 cans, 3,386 rods | 15% cans, 72% rods | Recorded, 803 balls. 3 Radish Runs, one paid double |

### 30 Dec 2026, recorded

[Counted by Claude from the recording. Pinballs, rods and cakes all match the game's counters exactly.]

- **Pinballs:** 11,754 at the start, 1,840 from the party, 400 from trees, 20 from the City of Gold pass, 0 at the end.
- **Won back:** 1,640 from cards and Duels, and the page expects about 1,380. Capsules gave 150 more.
- **Cans:** 3,681 from the slot, 4,400 from Radish Runs, 300 from a Purple Drink Card. Party gave 465 more, not in the table.
- **Rods:** party gave 100 more, not in the table.

| Slot | Hits of 803 | Mine | Mine + videos, 1,625 balls | Game says |
|---|---|---|---|---|
| Cans | 185 | 23.0% | 22.4% | 22% |
| Rods, or the other event's item | 166 | 20.7% | 21.5% | 22% |
| Cakes | 205 | 25.5% | 25.7% | 25.5% |
| Other side, only candy | 198 | 24.7% | 24.7% | 25.5% |
| Star | 14 | 1.7% | 2.0% | 1.7% |
| Card | 35 | 4.4% | 3.8% | 3.3% |

[Cans and rods with the videos are out of 1,613, one short video didn't show the split.]

- **The page looks right.** All six runs together gave 59,765 cans and the page expects 57,496.
- **I tapped every slot,** and the game shows the same chances as the page, also Radish Run 13.79% and the Drink Cards. They were all there with Gold Rush off.
- **All 3 Radish Runs found 3 radishes.** Two paid 1,100, so 55 at x1. The third had 2 balls in the star slot in one press and paid double, 2,200.
- **Piggy Bank event:** each reward card also puts pinballs in the pig, up to 2,500. Opening it costs $7.48, so the page leaves it out.

### Still to check, 31 Dec 2026

When Gold Rush starts, I'll say how many cans my friend and I really have. Written down before knowing:

- **Mine should be what I had before this run, plus 8,846** (8,381 and the party's 465).
- If I have more than that, cans are coming from somewhere nobody counted. If it's the same, nothing's missing.
- **My cans once Gold Rush opened**, from my screenshots on 31 Dec: 13,461 at 8:26am, 13,221 at 8:27am, 9,444 at 8:42am. They go down cause I was
  spending them, and I might have spent some before 8:26 too. The pictures are in `private-test/`, named `cans-2026-12-31-...`.
- The 31 Dec run above came after this was written, so its cans are in there too. What I had before the 30 Dec run isn't written down anywhere.
- For my friend, ask how many he had before, and if the Gold Drink Card was the 15k one (see "Before this log").

### Getting the recording on my laptop

It's already counted, so this is only for checking something again. It isn't in git, cause this repo is public and the recording shows friends' names
and messages.

- **On my phone:** `Movies/CoC pinball/`. `pinball-run-2026-12-30-small.mp4` (131 MB) is enough for counting, it's 5 pictures a second.
  `pinball-run-2026-12-30-full.mp4` is 1.8 GB.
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
| My friend | 13,000 | x150 | 27,000 cans | 6,090 | about 1 in 350, or 1 in 200 with party | He said 4 radishes gave 15k, a gold card gave 9k, and the rest came from "here and there". It fits exactly if those two got mixed up: 4 radishes pay 60 × 150 = 9,000, and a Gold Drink Card with 2 balls pays 2 × 50 × 150 = 15,000. The last 3,000 is 20 can hits, about what's normal. Not checked with him |
| Me | about 500 | not known | 200+ rods, 40 of them from the party | 121 + 40 | about 7% at x5, close to 0% at x1 or x2 | The multiplier, and if I collected trees |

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
- **Pinball Cards:** people in the videos won back about twice what the page expects, but I won back a normal amount. Probably their luck.
- **A card that gives rods: no.** I tapped the card slot with Fishing Contest on, and the list only has candy, pinball and drink cards.
- **Pinballs from the capsule bumper:** left out on purpose.
