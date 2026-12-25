---
layout: post
title: "Iron Warrant, post 5: how the enemy picks a move (the enemy AI, part 1 of 3)"
---

The enemy in Iron Warrant doesn't follow a script. Twice a second each of
its regiments weighs what it could do: charge your
archers, attack the spearmen in front of it, flank a regiment that is
already fighting, shoot, back away from cavalry, take a hill, or pull out
of a melee it is losing. It does the best of these. Leave your archers
uncovered and something will go for them. Lock one of its regiments in a
fight and expect a second one in your flank.

![Diagram: one think of an enemy regiment; the general above picks the army's posture (aggressive, defensive, counter) and only weights the options; below, four options scored as products of factors between 0 and 1: charge your archers 0.76 becomes the order, attack your spearmen 0.12, flank and take the hill ruled out by a zero]({{ '/assets/2026-12-21/ai-general-think.png' | relative_url }})

<video controls muted playsinline preload="metadata" width="100%" poster="{{ '/assets/2026-12-21/ai-general-poster.jpg' | relative_url }}" aria-label="Twelve regiments a side on a test field; the debug overlay lists each enemy regiment's choice and draws a line to its target; the enemy army goes for the drow rangers, then the fight at the ford">
  <source src="{{ '/assets/2026-12-21/ai-general-web.mp4' | relative_url }}" type="video/mp4">
</video>

Each option gets a score made of factors between 0 and 1, multiplied
together: the distance, what the target is worth, the danger around
it, how this pairing usually goes. Each factor comes from a small
curve kept in a data file, so we tune it without touching code. One zero
rules the option out; a regiment can't flank an enemy who isn't fighting
anyone.

Above the regiments sits a general. Every two seconds it looks at the whole
army and picks a posture. Aggressive is the default. It turns defensive
when its missile troops outgun yours or it is clearly the weaker side, and
goes from defensive to counter once its line is engaged. The general gives
no orders. It raises or lowers the weights of the options, so a defensive
army values a hill more and a counter-attacking one values flanks more.

A regiment's current order gets a 25% bonus, which keeps it from swapping
between two near-equal choices every half second. Each score also gets up
to 5% noise, taken from a hash of the battle's seed, the moment and the
regiment rather than from the game's dice, so the same battle plays out the
same way and replays still match.

We passed on behaviour trees, which get rigid when the question is "which
of twelve targets is best", and on GOAP, which plans chains of actions for
a regiment that only ever has one order. A local language model needs
seconds per decision, and we make several a second. Reinforcement learning
needs millions of matches and has to start over after every balance change.
Unity's tools can't run in our core, which works without Unity
([post 2]({{ site.baseurl }}{% post_url 2026-12-12-the-battle-doesnt-know-unity-exists %})).

Against the old AI, which simply attacks the nearest enemy, it wins about
59% of 600 seeded battles across six line-ups, playing each side in turn.
We want 70%. An automatic weight search reached 63% on the battles it was
tuned on but gained only 1.4 points on new ones, inside the noise. It had
mostly found lucky seeds, so we kept the hand-set weights.

One thing is still open: if you stand and wait, it doesn't attack. When we
recorded the first post, every battle like that ended in a draw at the time
limit. It's a bigger job, planned for later. Next in this series: what the
AI is allowed to see.

How would you get an AI to attack an army that holds its ground? Comments
are below.

Next part: [what the enemy can see]({{ site.baseurl }}{% post_url 2026-12-25-what-the-enemy-can-see %}).

Previous post: [how long a fight should last]({{ site.baseurl }}{% post_url 2026-12-18-how-long-a-fight-should-last %}).

Follow along on X ([@ironwarrantgame](https://x.com/ironwarrantgame)) or on
LinkedIn ([Iron Warrant](https://www.linkedin.com/company/iron-warrant)).
