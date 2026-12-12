---
layout: post
title: "Iron Warrant, post 2: the battle doesn't know Unity exists"
---

The first piece of Iron Warrant had no graphics. It was a C# library that
takes two armies and a list of orders and plays the battle out in memory. By
the evening of day one it had 201 tests, and Unity wasn't installed yet.

Keeping the domain away from the UI is an old habit from my day job, and
"it's best practice" would be the short answer. Here is the longer one: what
we looked at, what we threw out, what the split gives a game, and what it
costs.

![Diagram: Unity, the console and the tests all use the core; inside it, replays, scenarios, AI and diagnostics sit on the rules, the rules on the simulation, the simulation on numerics]({{ '/assets/2026-12-12/core-modules.png' | relative_url }})

### Picking the engine

A typical battle is about 30 regiments, so around 600 soldiers on screen, and
I came with no gamedev experience. That narrowed things down quickly.

- **Godot 4** is free, open and light. But C# comes second to GDScript there,
  there are fewer ready assets, and I'd be building mass units from scratch.
- **Unreal 5** has the best picture out of the box and its own system for
  crowds. It also means C++ and Blueprints, and a heavy editor for a hobby.
- **My own engine** on MonoGame or Stride gives full control, and years of
  infrastructure before there is a game.

So, Unity: C#, a big asset store, and ready tools for drawing crowds.

### Where the battle lives

The way most Unity tutorials go, the logic sits in components on the objects
in the scene. If you come from .NET, it's business logic in the code-behind.
To test it you run the scene, and the rules end up scattered across it.

The second option was Unity's own high-speed toolkit, DOTS. It's fast and
made for crowds, but it ties the rules to Unity, and I didn't need the speed.
In my simulation the unit is the regiment. Thirty regiments are cheap to
calculate; the 600 soldiers are only drawn.

We took the third one: a plain library on `netstandard2.1` and C# 9, because
that's what Unity can compile, with no packages at all. Its assembly
definition has this line:

```json
"noEngineReferences": true
```

Any mention of `UnityEngine` inside the core is now a compile error, so nobody
has to remember the rule. That includes Claude, which writes most of the code.

The same folder is both a .NET project and a local Unity package. We also
considered a prebuilt DLL, but then every change in the rules needs a build
and a copy, and the debugger ends up in a binary. With shared sources Unity
recompiles the core by itself and I can step right into it.

### What it gives the game

It can fight without the game. The console plays 1000 battles, two regiments
against two, in 1.9 seconds on my PC. On the first day that turned up bugs no
unit test had caught. My favourite: in a mirror match, the regiment with the
lower id won 67% of the time. Regiments were processed in id order, and the
first in line got a small edge in morale. Playing by hand, I doubt I'd ever
have noticed.

A battle also comes out the same everywhere. The rules run at a fixed 20
ticks a second, on fixed-point numbers, with their own seeded random
generator. Floats can give slightly different results on different processors and compilers, and in
a long battle a slight difference grows into another winner. This matters for
online play later, where the usual approach in strategy games is to send only
the orders and let every machine calculate the same battle.

It already pays off in replays. A replay is the seed plus every order, with a
checksum every 5 seconds of game time. We recorded a 95-second battle in
Unity and replayed it in the console: all 20 checksums matched. Now when I
complain that my cavalry ran away for no reason, Claude replays the battle
and reads the log. (There was a reason. Their charge had run out before they
reached anyone, and they stood there under arrows.)

Then there are random maps. I want them generated from templates, and that
shaped the core early. Unity has a good terrain system and there are ready
generators for it, but they keep heights as floats inside the engine, where the console
can't see them. So a map is our own data: a grid of heights, zones for woods
and fords, buildings. Unity only draws it. The generator isn't written yet.
When it is, it will be plain C# too: the same seed gives the same map, and the
console can check that the armies can reach each other and that nobody starts
with a better hill.

The engine can change underneath. I planned to stay on the long-term version of
Unity. The installer gave me 6.6, and later a terrain shader pushed us to the
6.7 beta. Neither move was about the battle code.

And the repo can be split. The project uses bought asset packs, and I can't
publish those. The core has no art in it. If it ever makes sense to open
part of the code, the core can go out on its own, most likely under a licence
that doesn't allow commercial use. Then anyone who plays could check how the
battle really works. Nothing is decided yet.

### Inside the core

In the diagram, read it from the bottom. Numbers and random come first, then
the world with its clock, then the rules: units, terrain and the battle as a
whole. Those three use each other, and splitting them further would only be
for show. On top sit the parts that need the rules: the AI general, scenarios,
replays and the battle log.

The content is outside: 24 units, the maps and the scenarios are JSON files.
A new unit usually needs no code in the core.

One step of the world looks like this (shortened):

```csharp
public void Step()
{
    _events.Clear();

    foreach (var command in CommandsFor(Tick))
        command.Apply(this);

    foreach (var system in _systems)
        system.Update(this);

    Tick++;
}
```

![Diagram: commands from the player, the AI or a replay go into World.Step, 13 systems run in a fixed order, events go to the Unity view and the battle log]({{ '/assets/2026-12-12/core-tick.png' | relative_url }})

Commands are the only way in, whether they come from the player, the AI or a
replay. Then 13 systems run, always in the same order, and they talk through
events: melee reports the dead, and morale reads that in the same tick.

Unity looks at the result after each tick and draws the soldiers between the
last two, so 20 ticks a second look smooth at any frame rate. It picks which
soldier falls, but how many fall was decided in the core.

### What it costs

- No `Vector3` and no `Mathf` in the rules. We have our own number and vector
  types on top of [FixPointCS](https://github.com/XMunkki/FixPointCS), an
  open-source library whose files sit inside the core.
- Two JSON loaders. Unity doesn't ship `System.Text.Json`, so the game reads
  the files with Newtonsoft, and the two have to agree.
- Everything that changes during a battle has to go into the checksum. Forget
  one field, and a mismatch there goes unnoticed.
- The picture has to catch up with the rules. The core says three men died,
  and the view has to make three swords reach three men. A lot of our
  animation work is exactly this.

There's also a gap. The checksums match between .NET and the Unity editor, but
for the finished game Unity turns C# into C++, and I haven't run the same
check there yet. If you've been through that with a simulation like this, I'd
like to hear what broke. Comments are below.

Follow along on X ([@ironwarrantgame](https://x.com/ironwarrantgame)) or on
LinkedIn ([Iron Warrant](https://www.linkedin.com/company/iron-warrant)).
