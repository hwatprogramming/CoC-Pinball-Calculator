# Repo journal

[My own entries about this project, oldest first, all in this one file. Each entry is
in my words. Claude fixes grammar, spelling and small things like that, as long as
the meaning and most of my wording stay the same. Nothing gets added to an entry. A new entry goes at the end of the entries, above "Repo summary".

Claude keeps the Repo summary up to date from the entries.]

## 29 Dec 2026, Which multiplier for energy cans

When I want to reliably get an amount of energy cans, what multiplier do I use?

There's an event from the middle slot that all sources don't mention that gives cans. Rewards from Radish Run are variable. I think the
base is 600 - 200 = 400? With 50 extra per radish found.

## 30 Dec 2026, Maximising for a certain event

It's mainly for me. I calculate pinballs so that I maximise for a certain event. I want it to be the same as the Raft Race calculator in
terms of the hosting.

If I spend all my pinballs while my trees are full, that's an additional 400.

## 30 Dec 2026, The look

Same as Raft Race but dark theme.

I prefer it almost black from about the third card down. Easier on the eyes at night. Leave the yellow row as it is.

## 30 Dec 2026, Two events at the same time

Gold Rush and another event can occur concurrently, so can we also see the stats for the other event token?

## 30 Dec 2026, No amount, only a range

Can I leave out how many cans I want, and it gives me the ideal multiplier to get a certain number of cans (+- a range), like the Raft Race
calculator?

## 30 Dec 2026, x5 is too much tapping

x5 at 10k pinballs is quite hardcore.

Most of the time I'm comfortable with x20 and x10. Before this repo, if I had a lot, I stuck to x20 even when I could go to x40, but this repo
tells me x10 is safer.

## 30 Dec 2026, Why I'm so on about CoC now

[Said in the diary, sent here 30 Dec 2026.]

Why am I so on about CoC now? Cause I stockpiled 10k pinballs and I'm aiming for MVP in the next Gold Rush and 1st place in fishing, if
possible. And with 10k pinballs, ideally, I'd want to optimise the amount of candy I get by progressing in stages.

## 30 Dec 2026, Only how much I can get

I personally don't really have a target for drinks or rods. I just want to know how much stuff I can get, on average.

No need for a chart? I just want stats: I've got x pinballs, so expect drinks and rods, but also factor in Tatari Party, etc.

## 30 Dec 2026, Rods too, not only drinks

Can we also add an input for event tokens, how much I'm aiming for, and a switch for tokens vs drinks? Right now, from Each multiplier onwards,
I can't switch to rods, and it'll be nice if I can see rods in the table as well. Same for In plain words: it doesn't mention if the numbers
are rods or drinks, a bit confusing.

## 30 Dec 2026, It feels too pessimistic

I have a feeling that our calculations are off and it's really pessimistic, but I can't put my finger on it. When I do spend my pinballs, can
you record it so it serves as data?

## 30 Dec 2026, A feeling we're missing something

Then how did my friend get 27k drinks from 13k pinballs? According to him: "I doubt that's avg, 5k pb can have at least 3-5k cans". I have a
feeling we're missing something.

I'll let you know the drink cans that me and my friend actually got tomorrow, when Gold Rush starts.

## 31 Dec 2026, Recorded another round

[Said in the diary, sent here 31 Dec 2026.]

I also recorded spending another round of pinballs for the pinball calculator.

## 31 Dec 2026, The main purpose of this app

I think the main purpose of this app was to investigate why my friend got so many drinks with so few pinballs, but it's unexplained so far.

Maybe he had more pinballs than he reported, or he's just really lucky. I'll never know. He said that he got gold cards, which I think sways
the output of drinks more.

## 31 Dec 2026, Still feels pessimistic

I'm still feeling that the calculations are more pessimistic or missing something, so do keep it in the backlog until I want to come back to
investigate again.

# Repo summary

[Kept by Claude, built from the entries above. Every line carries the date of the
entry it came from, e.g. `[6 Oct]`, so the reasoning is one jump away.]

## Problems

[What I ran into that this app is for. The problem, not the result I want. Filled first,
before any goals.]

- I don't know which multiplier to use when I want to reliably get an amount of energy cans. [29 Dec]
- I work out my pinballs by myself to get the most for a certain event. [30 Dec]
- I've saved up 10k pinballs, and I'm aiming for MVP in the next Gold Rush and 1st place in fishing. I also want the most candy out of them,
  by progressing in stages. [30 Dec]
- The page feels too pessimistic, and I can't tell why. My runs get recorded to find out. [30 Dec] Still feels that way after two recorded
  runs, so it stays in the backlog till I want to investigate again. [31 Dec]
- My friend got 27k cans from 13k pinballs, and I have a feeling we're missing something. [30 Dec]
- The main purpose of this app: finding out why my friend got so many drinks with so few pinballs. Unexplained so far. [31 Dec]

## Ideas and features

- Count Radish Run's cans too, other sources leave it out. It pays 400 at x10, plus 50 per radish. [29 Dec]
- Count 400 more pinballs when my trees are full. Built. [30 Dec]
- Show the other event's token too when Gold Rush and another event are on together. Built. [30 Dec]
- Leave the amount empty and get the ideal multiplier for landing within a range, like Raft Race. Built. [30 Dec]
- It should land on x10 or x20 most of the time, that's what I'm comfortable with. x5 with 10k pinballs is too much tapping. [30 Dec]
- Show how much I'd get on average, drinks and rods, with Tatari Party counted too. I don't have a target amount. Built. [30 Dec]
- An amount box for the other event's token too, and a switch between tokens and drinks on every card. Built. [30 Dec]
- Say if the numbers are rods or drinks in In plain words. Built. [30 Dec]

## Goals

[Checkboxes. Each goal says which problem it solves. A goal I drop moves to Rejected with the
date and why, never gets deleted. I say when the app is done, with `/project-done`.]

[Written by Claude from my words, 29 and 30 Dec. I went through them 30 Dec, and made 5 a real goal, not an extra.]

1. [ ] Tells me the highest multiplier that gets me the cans I want, at how sure I want to be. (solves: not knowing which one is reliable)
2. [ ] Says it plainly when I want more than the average, cause then it's a gamble at any multiplier. (solves: same)
3. [ ] Counts everything that gives cans: can slot, Radish Run, drink cards, Tatari Party tiers, pinballs won back and full trees. (solves:
   other calculators leave some out, so their numbers are too low)
4. [ ] Tells me how many pinballs I need for an amount. (solves: knowing if I have enough saved up)
5. [ ] Does the same for the other events, like rods, rafts and pickaxes. I pick the event first. (solves: "i calcualte pinballs so that i
   maximise for a certain event")
6. [ ] I can change the odds myself in one table, and open it on my phone from a link. (solves: the odds change with game updates)

## Rejected

[Ideas and goals dropped, with the date and why.]

- **One multiplier for an amount of both events.** I don't really have a target for drinks or rods, I just want to know how much I can get on
  average. [30 Dec 2026]
- **Candy on the page.** It's mainly for Stage Runner, since that's the one that affects it the most. [30 Dec 2026]
- **A chart.** I just want stats. [30 Dec 2026]
- **Counting pinballs from the capsule bumper.** I said ignore it, no reason given. So the page's numbers could be a bit low. [30 Dec 2026]

## Look

"same as raft race but dark theme" [30 Dec 2026]

Almost black lower down, cause it's easier on the eyes at night. [30 Dec 2026]

How that turned out is in [the look](live-design-choices/look.md).
