---
layout: post
title: "Iron Warrant, post 1: regiments, and nothing else"
---

By day I'm a solution architect, mostly cloud and .NET, with more than 20
years in software. In my spare time I'm making a game. It's called Iron
Warrant: a real-time tactics game about regiments. Blocks of soldiers in
formation, flanks, morale that holds or breaks, archers and guns, magic
later. If you remember Dark Omen, that's the feeling I'm after.

![A troll in the middle of a melee between swordsmen and orcs]({{ '/assets/2026-12-10/troll.jpg' | relative_url }})

### Why regiments

Look at what's out there: I can't find a regiment game that doesn't come
with a lot of things I don't need. In Total War the battles sit inside a
whole state to run: economy, politics, diplomacy. After a while the battles
become routine, and I catch myself pressing quick battle.

I want the opposite. Missions about one force, where there is only tactics
and the battle itself. And when it comes to a campaign, every battle should
be its own thing, not the tenth copy of the same fight.

One more idea I like comes from Heroes of Might and Magic: Olden Era: maps
generated from templates. For quick scenarios, and some day for PvP, it
means you can sit down and play a match without preparing anything.

### Why now, and why alone

Because now the hardest part for one person can be done with AI: the art,
the 3D models, the rigs. Paying animators and artists from day one is out
of reach for a hobby project, and enthusiasm alone doesn't carry you far.

And I was curious: what happens if I take Claude into a field where I
don't have much experience? I know .NET and the cloud well, but I came to
this with no experience in gamedev, Unity or 3D.

Why alone: there's nobody to argue with about simple things like how a
regiment should look or how the balance should work. :) It's also an
experiment for me: how far can one person get making a game with AI that
isn't AI slop?

### What it's made with

I picked the tools by one rule: what can one person realistically build?

- **Unity 6 and C#.** .NET is what I know best, and Unity has the most
  ready-made solutions. The battle itself is a separate pure C# library with
  no Unity inside: a deterministic simulation with a fixed tick and
  fixed-point math. The same battle replays exactly the same way, and it
  runs in a console thousands of times to check the balance.
- **Claude Code in VS Code** writes almost all of the code. I decide what
  gets built, how it should play, and I check every unit in the game.
- **Art:** concepts in Midjourney, fixes in Gemini, 3D models and rigs in
  Meshy, animations from bought packs and Mixamo for now. Voices and sound
  effects will come from ElevenLabs, music from AI generators. For the AI
  tools I mostly took what was recommended, without long research.
- **The setting is my own:** own factions, own units, own stats.

I'm saying all of this up front on purpose. You'll see the seams in the
pictures: this is a work in progress, not a trailer.

### What surprised me about working with Claude

I didn't compare models. I picked Claude because I already had it. What
surprised me is how much the structure matters. With VS Code and Claude
Code the project grew into a well-organised solution: a short status file,
a roadmap, a log of design decisions (50 so far), a one-page map of the
code. Every session starts from them. That keeps token use down, and the
code base gets better over time instead of turning into a pile.

The other thing is the large context window. On some topics I don't want
the conversation squashed into a summary halfway through, and that turned
out to matter more than I expected.

### Where it is now

<video controls muted playsinline preload="metadata" width="100%" poster="{{ '/assets/2026-12-10/melee-poster.jpg' | relative_url }}" aria-label="Swordsmen and orcs in melee, then the troll">
  <source src="{{ '/assets/2026-12-10/melee.mp4' | relative_url }}" type="video/mp4">
</video>

Two armies on a test field: swordsmen, spearmen, archers, forge dwarves
and two guns against orcs, pit butchers, a troll, tidebound spearmen and a
necromancer. Regiments march, charge, wrap round a flank, break and run,
and sometimes rally. Arrows and cannonballs are real projectiles that can
miss. Hills and woods block the view, and an AI general commands the other
side.

<video controls muted playsinline preload="metadata" width="100%" poster="{{ '/assets/2026-12-10/guns-poster.jpg' | relative_url }}" aria-label="The cannon and the mortar firing">
  <source src="{{ '/assets/2026-12-10/guns.mp4' | relative_url }}" type="video/mp4">
</video>

![A line of swordsmen meeting the orcs]({{ '/assets/2026-12-10/line.jpg' | relative_url }})

### Next, and where I'd like advice

Next I'm building tools so that Claude can check animations itself: does
a blow actually reach the man it hits, do the feet slide, does a giant's
punch have weight? Measured checks first, my eye second. Then every unit
goes through them.

If you've built an animation pipeline, used Cascadeur, or turned video
into motion, I'd like to hear what worked for you. Comments are below.

So, is it AI slop? Honestly, right now it still looks like it ;) But most
of the work is under the hood and hard to see in a video: the simulation
core, the plans for random map generation, and more. This is only the
first step.

The next few posts go back over how the game got here: the balance, the
performance, the choice of tools.

There's no release date and no fixed schedule. I'll post as the work moves
forward.

Follow along on X ([@ironwarrantgame](https://x.com/ironwarrantgame)) or on
LinkedIn ([Iron Warrant](https://www.linkedin.com/company/iron-warrant)).
