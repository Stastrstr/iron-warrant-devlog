---
layout: post
title: "Iron Warrant, post 3: regiments break before they die"
---

In Iron Warrant a regiment almost never dies to the last man. Long before
that it turns round and runs, and most battles are won by making the enemy
run.

The first half of this post is for players and covers what a battle does to
a regiment's nerve. The second half is for developers: the morale rules went
through four rewrites in two days, and the versions we threw away each made
sense on their own.

![Diagram: what takes morale and what holds it; a steady regiment falls past the marks 250 to 50 and rolls to break; a retreat can rally once, a caught or second break ends in flight under the white flag; below, the five versions from the bar to the pool]({{ '/assets/2026-12-15/morale-flow.png' | relative_url }})

## Part 1. On the field

### A pool of nerve

Every regiment carries a morale pool. Line infantry start with 500, archers
and crossbowmen with 400, guns with 450, cavalry with 550, ogres with 600.
Things that happen in the battle take chunks out of it, and the chunks are
big on purpose: you can watch a regiment's state change and know why.

### What takes it

| What happens | Morale |
|---|---|
| Missiles or a shell take 30% of the men still standing within one second | −250 |
| Charged in the rear / flank / front | −150 / −100 / −40, more from heavy attackers (cavalry +40, ogres +120) |
| A friendly regiment breaks within 20 m | −50 |
| Men lost | −4 for every 1% of the regiment, double while it stands under arrows and can't shoot back |
| Losing the melee | up to −10 every round, by how much of each side is still standing |
| A gunpowder volley goes off within 10 m | −25 |

The worst thing for a regiment is dying fast with no way to answer. That is
why the big missile loss is the largest number in the table, and nothing
softens it. A charge hits differently: a third of the shock lands on contact
and the rest sinks in over the next few seconds.

### What holds it

- A steady friend within 30 m halves most losses: melee, charges, fear,
  friends running. It does nothing against arrows and shells.
- Every full rank behind the first, up to three, takes 10% off.
- A braced regiment (spearmen in a defensive stance) takes no shock from a
  charge on the side it faces.
- Winning helps: when the enemy you fight breaks or dies you get +100, and
  for five seconds friends breaking nearby don't touch you. A charge that
  lands gives the charger +40.
- Out of the fight and not under fire, a regiment gets back 10 a second.

### How it breaks

Above 250 a regiment never runs, whatever happens to it. At 250 its flag
shows it is wavering, and it fights a little worse. Every time it falls
past the next mark it rolls once: 25% to break at 250, then 40, 55, 70, and
85% at 50. At zero there is no roll.

A broken regiment leaves the line in one of two ways. The first is a
retreat: it turns round, runs for five seconds, walks for five more and
takes no orders. If no enemy is within 15 m and its morale has climbed back
to 300, it rallies and you can send it back in. That works once, and the
nerve doesn't fully heal: its maximum drops to 60%, so a 500 regiment can
never go above 300 again.

<video controls muted playsinline preload="metadata" width="100%" poster="{{ '/assets/2026-12-15/morale-retreat-poster.jpg' | relative_url }}" aria-label="Two regiments in melee; the red one breaks and retreats, no white flag">
  <source src="{{ '/assets/2026-12-15/morale-retreat.mp4' | relative_url }}" type="video/mp4">
</video>

The second is flight under the white flag. It comes when morale hits zero, when
the enemy catches a retreating regiment and grinds it down, or when a
regiment breaks for the second time. A fleeing regiment never rallies, and
once it runs off the edge of the field it's out of the battle.

You can also pull a regiment out yourself with the Retreat order. It runs
the same way, but its friends don't panic, the enemy gets no bonus, and it
rallies without losing any of its maximum. Once you give the order you
can't take it back.

### What this means when you play

- Hit regiments that are already fighting, from the side or the rear.
- Keep a second line within 30 m of the first.
- Don't leave infantry standing under arrows. Shoot back, charge, or pull
  back.
- A regiment that has rallied once is fragile, and its next break is the
  white flag.
- A break spreads. Every friend within 20 m loses 50, and a wavering one
  may roll again.

## Part 2. Behind the scenes: four rewrites in two days

All of this was settled in two days at the start of November. The loop was
the same each time: I play and say what feels wrong, Claude reproduces it
in the console over hundreds of seeds, we change a rule, and we measure
again on a thousand battles (the console is from the
[previous post]({{ '/2026/12/12/the-battle-doesnt-know-unity-exists/' | relative_url }})).
Every change got a short decision record, which is why I still have the
numbers.

### Version 0: a bar

Morale was a bar. At zero the regiment broke, a second break removed it on
the spot, and nothing was random. That was predictable and flat: a regiment
at 1% fought exactly like one at 100% until it snapped.

### Version 1: dice

We added a test. Below 40% of the bar a regiment rolled every two seconds in
melee and after every shock, such as a flank charge or a friend breaking
nearby, and the lower the bar, the higher the chance to fail. A failed test
now had two outcomes: a retreat it could come back from, and a flight off
the field.

The first draft started the risk at 60%, and luck took over. Swordsmen
against spearmen went from 92/8 to 55/45, and a single regiment of ogres beat two of
swordsmen 31% of the time. At 40% the better unit won again (67/33), with
some surprises left.

Play-testing found two more things. In one melee both sides broke in the
same tick and ran away from each other, so now a melee has one loser, the
side with less morale left. And a winner would break its enemy, start the
chase, and run itself half a second later. The console reproduced it in 18
of 150 seeds: a neighbour lost its own fight, retreated, then raised the
white flag a second later, and each step shook the winner. A bigger
victory bonus would have lifted winners who weren't in danger, so we gave
the winner five seconds in which friends breaking nearby don't count.

### Version 2: events, not wear

Every man lost cost morale, so in an even fight both sides drained at the
same pace, and past half losses the tests broke one of them out of nothing.
In this kind of game a regiment breaks for a reason: it loses the melee,
it's shot to pieces, it's charged from behind, its friends run. Casualties
became a slow wear, and the real cost moved to losing the exchange, killing
fewer than you lose.

I turned down one idea here, a test when a regiment is down to a quarter.
It comes from tabletop games, and being nearly destroyed isn't a reason to
run by itself. After the change an even one-on-one was fought to the end.

### Version 3: pressure

Then I found melee far too fast. By the time I brought a second regiment
up, the first was already running. Two on one broke in 19 seconds, and a
rear charge into a fight broke the victim two seconds later. A player can't
react to that, and the game turns into select all, attack.

Making the men four times tougher slowed the fight down, but two on one
still broke in about 24 seconds. So I wrote down what I think scares a
regiment: dying fast with no answer first, then a rear charge, a flank
charge, being surrounded. Those should sink in over seconds, and steady
friends nearby should soften them. That became the rules: the charge shock
drained over time, being outnumbered started to count after 15 seconds, and
a friend within 30 m halved most of it. Two on one went to 39 seconds.

### Version 4: the pool

By then morale had a bar of about 60 points, losses counted in shares and
percents, a test with a rising chance, a collapse rule, a flight roll for
caught retreats, sudden losses and pressure that built up. Each rule had a
reason, but nobody could predict what they did together.

The next play-test showed it. A cavalry regiment whose charge ran out
stood under arrows, broke, and raised the white flag 0.65 seconds later on
the next arrow. One mortar shell sent four regiments straight to the white
flag.

So I proposed starting over with a big pool, big readable numbers per
event, checks at fixed marks and flight only at zero. That's what is in the
game now. Out went the timed test, the collapse, the flight roll, the
losses-against-kills exchange, the sudden loss in melee and the separate
penalties for being outnumbered and surrounded. The strength balance every
round covers those last two.

We also looked at marks without dice, always breaking at 250. That is
predictable enough to game. One roll per mark keeps some doubt, and the
flag still tells you how close a regiment is.

One trap on the way: I first measured strength as men times their weight,
and four ogres came out weaker than twenty men, so the men held while being
cut down. Strength is now the share of a regiment still standing.

Measured over 20 seeds, from contact to the first regiment breaking:

| Case | Pressure | Pool |
|---|---|---|
| One on one | 3.2 min | 2.9 min |
| Two on one | 39 s | 45 s |
| Two on one, a steady friend 25 m away | 52 s | 79 s |
| Cavalry charge into swordsmen | 57 s | 96 s |
| Ogres against swordsmen | 31 s | 52 s |

Almost every break is now a retreat: one white flag in 120 fights. The
single rally came out of measuring too. With two allowed, a battle of four
regiments dragged on for 8 to 20 minutes.

### What it costs, and what's open

- The numbers are starting values and will move after real play-tests.
- One on one is long, about three minutes. A real battle rarely has one, so
  I'm fine with that for now.
- A general who falls, banners and terror aren't in yet. A general nearby
  will also speed up recovery.
- Every change to a number shifts the balance, so each one means running
  the whole matrix of matches again.

I've seen the same thing at my day job, where business rules that each pass
review add up to something nobody expected. Here fewer rules with bigger
numbers were easier to tune, and a player can read them off the flag.

If you've built a morale system, did you go with a chance that rises
smoothly or with fixed marks? Comments are below.

Follow along on X ([@ironwarrantgame](https://x.com/ironwarrantgame)) or on
LinkedIn ([Iron Warrant](https://www.linkedin.com/company/iron-warrant)).
