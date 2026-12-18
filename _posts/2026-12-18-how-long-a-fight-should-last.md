---
layout: post
title: "Iron Warrant, post 4: how long a fight should last"
---

In Iron Warrant a fight between two equal regiments lasts about three
minutes. Marching up to it takes about a minute. What decides most fights
is which regiment you send against which, and from which side.

The first half of this post is for players and covers what wins a fight.
The second half is for developers: how we set the pace of a battle and how
we keep the balance from drifting while the rules keep changing.

![Diagram: what wins a fight; damage multipliers of blade, point and blunt weapons against no armour, light, heavy, monster hide and walls; front, flank and rear, with charge losses x1, x1.5 and x3; about a minute to contact, three minutes for two equal regiments, 45 seconds for two against one, a minute and a half for cavalry into swordsmen]({{ '/assets/2026-12-18/balance-types.png' | relative_url }})

## Part 1. On the field

### Weapon against armour

Every blow has a type: a blade, a point (spears, arrows) or a blunt weapon
(maces, hammers, an ogre's club). Every regiment wears a type of armour:
none, light, heavy, a monster's hide, or walls. The type sets the damage
before anything else counts:

- A sword does half its damage against heavy armour. A mace does one and a
  half.
- A point does one and a half against men without armour and a quarter more
  against monsters.
- A blade or a point barely scratches walls.

Then the armour's own value takes its share, and some regiments' weapons
pierce part of it. Guns and regiment leaders skip all of this, and their
hits land in full.

Chance enters in two places only: whether a blow gets past the parry, and
whether it's a critical hit. Everything else is arithmetic you can learn.

### Where you hit

A regiment is strongest in front. Its shields face that way and all of its
front rank fights back. Hit it in the flank and only its side file answers.
Hit it in the rear and only the back rank answers, and blows from behind
can't be parried.

A charge kills a share of the target the moment it lands. Cavalry takes 2% of
a regiment from the front, half as much again in the flank, and three times
as much in the rear. Spearmen do double damage to cavalry, and a formed
phalanx stops a charge cold.

### How long it takes

Armies deploy 200 m apart and infantry marches at 2 m/s, so the lines meet
about a minute after the first order. A cannon gets five to seven shots in
on the way.

Two equal regiments fight for about three minutes. Two against one is over
in about 45 seconds, 79 if a steady friend of the one stands nearby. A
cavalry charge into swordsmen settles in about a minute and a half.


### What this means when you play

- Send maces at heavy armour and spears at cavalry and monsters. Swords are
  for men in light armour.
- Don't attack the front if you can reach a flank. The front is where a
  regiment is built to fight.
- A fight between equals is long. It gives you time to bring up a second
  regiment, and the second regiment is usually what ends it.
- A locked fight is a target. Archers get volley after volley at men who
  can't step out, so don't leave yours under arrows.

## Part 2. Behind the scenes: three knobs and a test suite

All of this was settled in the first days of November, in the same loop as
the morale rules from the
[previous post]({{ site.baseurl }}{% post_url 2026-12-15-regiments-break-before-they-die %}):
I play and say what feels wrong, Claude reproduces it in the console over
hundreds of seeded battles, we change a rule or a number, and we measure
again.

![Diagram: the balance loop; play-test, reproduce in the console over seeded battles, change one thing, run the matrix of 14 control matches (all in range, 2,800 battles in about 14 seconds), check the tempo, write the decision record, play again]({{ '/assets/2026-12-18/balance-loop.png' | relative_url }})

### The damage model

The first decision was the model itself. The tabletop chain was the obvious
candidate: roll to hit, roll to wound, roll the armour save. It's faithful
to the genre's roots, but in real time a player can't read three chances
stacked on each other, and it has no natural place for "the wrong weapon
against heavy armour". Fully worked-out averages with no dice were the
other end, easy to balance and dull, because a battle never surprises you.

We took the middle: hit points, damage, a table of attack type against
armour type, and dice only for the parry and the crit. The cost is that
every new type grows the balance space, so the lists stay short and we
prefer a number (armour piercing) to a new type.

### Knob one: hit points, and why one factor wasn't enough

Once regiments could wrap around each other's flanks, an even fight of
swordsmen was over in 17 seconds. The genre's battles take minutes, so the
first idea was to multiply everyone's hit points. We measured it on 200
battles per row:

| HP × | Even melee | Archers vs standing spearmen | Army with guns wins |
|---|---|---|---|
| 1 | 17 s | 71 s | 96% |
| 3 | 29 s | 302 s | 29% |

The melee went from 17 to 29 seconds, and archers took more than four times
as long. Morale broke a regiment long before it was cut down, and morale
didn't care about hit points. Arrows and shells work through losses, so they
slowed in proportion. One factor alone would have shifted the balance
between missiles and melee and left the pace almost where it was.

So morale went first: it stopped wearing down even fights (the previous
post). Then hit points ×8, with missile and artillery damage ×8 to match.
The even melee went to 87 seconds and archers kept their 59.

### Knob two: the approach

In the next play-test contact came a few seconds after the start: lines 60 m apart closed in about 8 seconds, and a
cannon fired once or twice before the melee. We did all three things on the
list: halved every speed, moved the armies 200 m apart, and made the test
map bigger. The first infantry contact moved to about 55 seconds, and a
whole battle from 49 to 105 seconds.

One rule broke on the way. A charge needed an 8 m run, and at half speed
regiments rarely got that far before contact, so most charges stopped
counting. The charging side's edge fell from over 60% to 52%. The run went
to 4 m and the edge came back to 80%. Since then a threshold that means
"time spent moving" is written in seconds, not metres.

### Knob three: the melee, again

After the slower approach I found the melee too fast again: by the time I
brought a second regiment up, the first was already running. Two on one
broke in 19 seconds, and a rear charge broke a fight 2 seconds after it
landed. More hit points alone kept two on one at about 24 seconds, because
the pressure on morale started at full strength from the first second.

The fix was hit points ×4 again, plus morale pressure that builds up over
seconds (since replaced by the morale pool from the previous post). One
number didn't scale with it. A charge kills a share of the regiment, and a
share doesn't care about hit points. At four times slower melee a cavalry
regiment that charged again and again beat a formed phalanx 95% of the
time. Charge shares went down four times too, cavalry's from 10% to 2%.

Before the share, a charge was only bonuses on ordinary blows. Damage is discrete, a man dies from a blow or he doesn't, so
"about a tenth of a regiment" jumped: cavalry into spearmen went from 9% to
18% on one step of tuning. A share with a fixed multiplier for the flank and
the rear is predictable and easy to tune per unit.

### The matrix of control matches

Every change above moved something else. The guard against that is a
matrix of control matches: 14 fights that pin down who should beat whom,
each run 200 times with fixed seeds, each with an allowed range and a line
saying why. Swordsmen against swordsmen must stay between 40% and 60%.
Swordsmen must beat spearmen at least 55% of the time, because spearmen are
for cavalry. A formed phalanx must stop cavalry at least 85% of the time.

The ranges are wide on purpose. They pin down who counters whom and leave
parity for later, so an ordinary change doesn't set off a false alarm. Run today: 2,800 battles
in about 14 seconds, all 14 in range.

The same seed always gives the same battle, so a failed row can be replayed
and looked at frame by frame. It works like integration tests with
tolerances at my day job: you assert the behaviour the business cares
about within a range, and a red test points at the change that broke it.

### What it costs, and what's open

- Many rows sit at 100%. The ranges say who wins and nothing about the
  margin. The real balance pass waits until every unit is in.
- Effects measured as a share have to be rescaled by hand whenever the pace
  changes. Hits and damage scale with hit points; shares don't.
- One on one is long, about three minutes. A real battle rarely has one, so
  I'm fine with it for now.
- Archers are strong against a locked fight: archers plus two regiments
  beat three regiments 64% of the time today. I'd rather terrain and the AI
  general answered that than cut the archers' numbers.
- Magic isn't in the core yet, and it will open the matrix again.

How do you check balance in your game: ranges like these, exact targets, or
play-tests only? Comments are below.

Follow along on X ([@ironwarrantgame](https://x.com/ironwarrantgame)) or on
LinkedIn ([Iron Warrant](https://www.linkedin.com/company/iron-warrant)).
