---
layout: post
title: "Iron Warrant, post 7: how a regiment finds its way (the enemy AI, part 3 of 3)"
---

The two regiments in the clip are the same swordsmen, twenty men each, and
both are heading for the ford. One is in close order and goes between the
houses. The other is spread out, doesn't fit, and walks round. The light blue
lines are their paths. The yellow ones are our debug overlay and show who the
enemy is after.

<video controls muted playsinline preload="metadata" width="100%" poster="{{ '/assets/2026-12-27/pathfinding-poster.jpg' | relative_url }}" aria-label="Two regiments of swordsmen set off for the ford with their paths drawn in light blue; the one in close order walks into the gap between two houses, the one in loose order goes round the right-hand house">
  <source src="{{ '/assets/2026-12-27/pathfinding-web.mp4' | relative_url }}" type="video/mp4">
</video>

So the formation you pick also picks the road. Loose order loses fewer men to
an explosion, but it is twice as wide, and in the picture below it walks 87 m
where close order walks 65. Regiments go round rivers and houses by themselves
and look for the quickest way, so they also go round a wood if crossing it
would take longer. The enemy's regiments find their way by the same rules.

![Diagram: top view of two houses below a ford, drawn over the 2 m squares of the path grid; from the same start to the same goal the regiment in close order, 5 m wide, walks 65 m through the gap, and in loose order, 10 m wide, walks 87 m round the right-hand house; the gap is 13 m but the squares see only 10, close order needs 7 m and loose order 12]({{ '/assets/2026-12-27/pathfinding-gap.png' | relative_url }})

The search is A* on a grid of 2 m squares, in the core outside Unity
([post 2]({{ site.baseurl }}{% post_url 2026-12-12-the-battle-doesnt-know-unity-exists %})).
Every square stores its distance to the nearest wall or deep water, and a
regiment uses only the squares where that is at least half its width plus a
metre. One grid serves every formation that way. Then we pull the path
straight, or regiments would march in zigzags.

Unity has pathfinding built in, but it runs on floating point inside the
engine, and our battles also run in a console and have to replay exactly. A
mesh of polygons gives smoother paths for a lot more code. Flow fields suit a
crowd heading for one place, and we have about ten regiments heading for
different ones. Steering round whatever is in the way fails on a long river
with one ford.

When we profiled it, 3% of the searches did 90% of the work. Usually a wide
regiment was attacking an enemy next to a house, in a spot where it doesn't
fit. The search went through everything it could reach on a map of 72,000
squares before giving up. Now it first picks the nearest spot where the
regiment fits and goes there. Together with reusing memory between searches,
this halved the time of a battle step on that map.

It's still rough in places. The gap in the picture is about 13 m and the loose
regiment needs 12, so it should squeeze through, but on 2 m squares the gap
comes out at 10. Regiments also don't plan around each other: leave one
standing in the ford and nobody else gets across.

A reader on LinkedIn asked about wide regiments and narrow gaps. The plan is a
column: the regiment narrows, goes through and forms up again, with its flanks
open the whole time. Should it do that by itself, or only when you order it?
Comments are below.

Previous part: [what the enemy can see]({{ site.baseurl }}{% post_url 2026-12-25-what-the-enemy-can-see %}).

Follow along on X ([@ironwarrantgame](https://x.com/ironwarrantgame)) or on
LinkedIn ([Iron Warrant](https://www.linkedin.com/company/iron-warrant)).
