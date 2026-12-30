---
name: make-a-game
description: Build a game with an AI agent in small playable steps - choose the engine, prove the fun with plain shapes, use proven tools in place of writing physics or terrain from nothing, and have automatic players find what people would. Use it whenever someone wants to make, prototype, extend or fix a game in Godot, a browser, Unity or similar, or says "make me a game", "it isn't fun", "the player gets stuck", "add enemies", "add levels" or "balance this".
license: MIT
---

# Make a game

Agents are quick at producing game code and slow to notice that the result is dull or cannot be won. So keep it playable at every step, test it by playing, and leave the art until last.

## Limits

- **Your own names, characters, art, music and levels.** The way a genre plays is open to all; another game's work is not.
- Check the licence of every asset and tool, and keep a list. "Free to download" is not a licence to sell.
- Children may play: no accounts, chat, tracking or purchases unless asked for, and check the law first if so.

## Step 1: One sentence and one minute

Write what the player does, what gets in the way, and why they try again: "Steer a boat through fog by listening for bells." Then describe one minute of play.
If that minute is not interesting, more features will not help. List what is out of the first version.

## Step 2: Pick the engine first

| Want | Start with |
|---|---|
| A small game anyone opens from a link | The browser: canvas, or a library the project already has |
| 2D or 3D for computers or phones | [Godot](https://godotengine.org/): free, MIT licence, and its scenes are text that an agent can read |
| The team already uses an engine | That one |

Then have the agent **read the documentation of the installed version** before writing. Engines change between versions, and remembered code is often for the old one.

## Step 3: Use what exists

Look inside the engine before adding anything. Godot already has physics ([Jolt](https://docs.godotengine.org/en/stable/tutorials/physics/using_jolt_physics.html)
is the default in new projects), path finding, noise for generated worlds, and simpler versions of distant models.

| Still missing | Tool |
|---|---|
| Large landscapes | [Terrain3D](https://github.com/TokisanGames/Terrain3D), Godot 4 |
| Worlds to dig through | [Voxel Tools](https://github.com/Zylann/godot_voxel), Godot 4 |
| Fire, smoke and spells | [Effekseer](https://github.com/effekseer/EffekseerForGodot4), once the engine's own particles are not enough |
| Textures made from rules | [Material Maker](https://github.com/RodZill4/material-maker) |
| Automatic tests | [GUT](https://github.com/bitwes/Gut) or [gdUnit4](https://github.com/godot-gdunit-labs/gdUnit4) |

Outside Godot: [Jolt](https://github.com/jrouwe/JoltPhysics) for physics, [Recast](https://github.com/recastnavigation/recastnavigation) for paths,
[ozz-animation](https://github.com/guillaumeblanc/ozz-animation) for characters, [meshoptimizer](https://github.com/zeux/meshoptimizer) for lighter models,
[FastNoiseLite](https://github.com/Auburn/FastNoiseLite) for noise. Add one at a time, check that it supports your engine version, and ask before installing.

## Step 4: Build in playable steps

1. Move around a box with plain shapes. Get the feel right here: how fast it starts, stops, turns and jumps.
2. The one thing that makes this game itself.
3. A way to win, a way to lose, and an instant restart.
4. One finished level.
5. Sound, art and effects.
6. More levels.

After each step it runs, someone plays it, and the version is saved. Do not start the next one on a broken game.

- Keep numbers such as speed, damage and prices together in one file, so they can be tuned without hunting through code.
- Keep rules apart from drawing, so that they can be tested without a screen.
- Move by time passed, not by frame, or fast computers play a faster game.
- Use one stored seed for anything random, so that a bug can be repeated.

## Step 5: Let machines play it badly

Automatic players find what careful people miss. Run hundreds of short games without a screen, some random and some following a simple plan, and look for:

- players or enemies that cannot die, scores that go backwards, games that never end
- places to get stuck in or fall out of
- one weapon or tactic that nearly always wins
- a slowdown as objects pile up

In Godot, `--headless` runs without a window. Record the seed of each failure, fix the cause, and keep that seed as a test.

Machines cannot tell you whether it is fun. **Watch someone new play without helping them**, and write down where they stop, sigh or ask.

## Step 6: Before sharing

- Works with keyboard, controller or touch, whichever was promised, and the keys can be changed.
- Sound can be turned down, shaking and flashing turned off, and nothing depends on colour alone.
- Saves survive an update and a crash.
- Runs smoothly on the weakest machine you mean to support, tested on one.
- The exported version was played, not only the one in the editor.

## Report

What can be played now and how to start it, what the automatic games found, what a person still needs to judge, and the one next step.
