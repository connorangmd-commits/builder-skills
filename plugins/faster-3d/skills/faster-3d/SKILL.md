---
name: faster-3d
description: Find out why a real-time 3D scene is slow, stutters, drains the battery or takes long to load, and fix that cause with the right technique - instancing, culling, level of detail, stored light, compressed textures, smaller models. Use it for three.js, React Three Fiber, Babylon.js, WebGL, WebGPU or game engine work whenever someone says "fix the lag", "it's choppy", "low FPS", "my laptop gets hot", "it crashes on phones", "the page takes ages to load", or before adding many objects, shadows or effects to a scene.
license: MIT
---

# Faster 3D

"Fix the lag" invites guesses. A scene is slow for one main reason at a time, and a fix for a different reason changes
nothing. Find the reason, fix that, measure again.

## Step 1: Measure

- **Say which problem it is:** slow to load, slow all the time, or smooth with sudden hitches. They have different causes.
- **Use frame time in milliseconds, not frames a second.** Browsers wait for the screen, so 5 ms and 15 ms both show as
  60. The budget for 60 a second is 16.7 ms for everything. Note the usual frame and the slowest 5%.
- **Fix the test:** same camera, same window size, same pixel ratio, same moment. Keep the tab in front, because browsers
  slow or stop drawing hidden ones.
- **Measure on the slowest machine that matters**, plugged in and on battery. A laptop may have two graphics chips: find out
  which one is in use. Warm it up first and repeat, since results drift by 10 to 30% between runs.
- **Count** draw calls, triangles, textures and geometries (`renderer.info` in three.js). With several passes, set
  `renderer.info.autoReset = false` and call `renderer.info.reset()` once a frame, or only the last pass is counted.

Write the figures down before touching anything.

## Step 2: Find the limit

Change one thing at a time and watch the frame time. These are tests, not fixes.

| Try | If it gets much faster, the limit is |
|---|---|
| Halve the pixel ratio | Pixels: effects, heavy materials, overlapping transparency, shadows softened per pixel |
| Turn shadows off | The shadow pass, which draws the scene again for each light that casts |
| Turn post-processing off | An effect. Turn them on one by one |
| Replace every material with a plain unlit one | Material cost |
| Hide half the objects | Draw calls or triangles: compare with the counts |
| Stop updating the scene but keep drawing | Your own code each frame: animation, physics, state updates |
| None of these | The main thread: record a performance profile and read what runs |

Hitches with a good average usually mean something made during play: a texture or model arriving, a shader compiled on
first sight, or memory being cleaned up after many short-lived objects.

## Step 3: Use the technique that fits

`references/techniques.md` has each one with when it helps, when it does not, and the three.js names. In short:

| The limit | First choices |
|---|---|
| Too many draw calls | Instancing for copies, merging or batching for things that never move, fewer materials |
| Too many triangles | Simpler models, level of detail, flat stand-ins far away |
| Too many pixels | Cap the pixel ratio, drop an effect, store light and shade in advance |
| Shadows | Fewer casters, tighter area, redraw only when something moved |
| Work on things not seen | Culling by view, and by walls or rooms |
| Your own code | Do less each frame, reuse objects, draw only when something changed |
| Slow loading | Compressed textures, compressed models, load what is seen first |
| Memory or crashes on phones | Smaller textures, compressed formats, dispose of what is gone |

## Step 4: Prove it

Measure again with the same test, and take the same pictures to show that it still looks right. Report both:

```
Cause: <the limit, and the test that showed it>
Change: <what was done>
Frame time, <machine>, <window size>: <before> to <after> ms (slowest 5%: <before> to <after>)
Draw calls <n> to <n>. Triangles <n> to <n>. Download <n> to <n>.
Looks: <same, or what differs>
Not measured: <other machines, phones, battery>
```

Remove a change that did not help. Optimisations make code harder to read, so each has to earn its place.

## Keep it fast

- Set a budget the project can check by itself: triangles and file size for each model, draw calls for the usual view.
  A test that fails when a model doubles is worth more than a yearly clean-up.
- Offer a lighter version automatically for weak graphics, and test it by forcing it on.
- Pause drawing when the scene is hidden, off screen or not moving. It saves the most battery for the least work.
