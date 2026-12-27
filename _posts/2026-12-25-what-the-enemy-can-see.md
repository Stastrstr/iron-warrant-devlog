---
layout: post
title: "Iron Warrant, post 6: what the enemy can see (the enemy AI, part 2 of 3)"
---

The enemy in Iron Warrant plays under the same fog of war as you. In the clip
three orc regiments come for my dwarves, the closest target. The dwarves step
behind a house. The orcs walk on to where they last saw them, forget them
after 20 seconds and pick the swordsmen further back. Then they cross the
river, see the dwarves past the corner of the house and turn on them. (The
clip runs at four times normal speed.)

<video controls muted playsinline preload="metadata" width="100%" poster="{{ '/assets/2026-12-25/ai-fog-poster.jpg' | relative_url }}" aria-label="Three orc regiments march on the dwarves; the dwarves step behind a house and the lines turn light blue, pointing at the spot where they were last seen; the lines jump to the swordsmen; once across the river the orcs see the dwarves again and turn on them">
  <source src="{{ '/assets/2026-12-25/ai-fog-web.mp4' | relative_url }}" type="video/mp4">
</video>

The lines are our debug overlay. Yellow runs to a target the regiment sees,
light blue to the place where it last saw one.

![Diagram: top view of what one enemy regiment sees: 250 m in a half circle ahead and 40 m all round; a regiment in the open is seen, regiments behind a hill, behind a house, in woods and behind its back are hidden; when it loses you it walks to where it last saw you and forgets you after 20 s]({{ '/assets/2026-12-25/ai-fog-sight.png' | relative_url }})

An army sees your regiment as soon as one of its own does. Hills, houses and
woods block the view. A regiment standing in woods stays hidden until an enemy
comes within 20 m, or until it shoots or charges. The enemy general also
counts only the regiments it sees or remembers, so a hidden one makes your
army look weaker than it is.

All of this is computed in the core, outside Unity
([post 2]({{ site.baseurl }}{% post_url 2026-12-12-the-battle-doesnt-know-unity-exists %})).
Hiding the models on screen would have been cheaper, but then the AI would
know more than you do, and a replay or a battle in the console wouldn't match
the game.

Each check tries up to 15 lines, from 3 points on the observer's front to 5 on
the target, and stops at the first clear one. A single line from centre to
centre is 15 times cheaper, but a regiment halfway round a corner would go
blind. We look four times a second instead of twenty, because nobody notices a
quarter of a second. We also dropped the more realistic version, where each
regiment can target only what it sees itself: artillery could never use its
range, and you would wonder why an enemy in plain view can't be targeted.

While setting up this clip we caught the AI cheating. It thinks before the
battle's first tick, and until the first look everyone counted as visible, so
it remembered every regiment for 20 seconds. In the game the deployment phase
comes first and vision already works there, so only the battles we run in the
console had the bug. It's fixed, and the AI's score over 600 of those battles
didn't move.

The AI still doesn't expect an ambush: once it forgets a regiment, that
regiment doesn't exist for it. It also always knows where your deployment zone
is, and marches there when it sees nobody.

Should an enemy that has lost you go looking, or is it more fun when it
forgets? Comments are below.

Previous part: [how the enemy picks a move]({{ site.baseurl }}{% post_url 2026-12-21-how-the-enemy-picks-a-move %}).

Next part: [how a regiment finds its way]({{ site.baseurl }}{% post_url 2026-12-27-how-a-regiment-finds-its-way %}).

Follow along on X ([@ironwarrantgame](https://x.com/ironwarrantgame)) or on
LinkedIn ([Iron Warrant](https://www.linkedin.com/company/iron-warrant)).
