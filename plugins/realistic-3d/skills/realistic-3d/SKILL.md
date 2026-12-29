---
name: realistic-3d
description: Make a real-time 3D scene look real, one layer at a time - scale, shape, colour, materials, light, contact shade, air, camera - with the same view compared before and after each step. Use it when building or improving a 3D scene, model, product viewer, game level or visualisation in three.js, React Three Fiber, Babylon.js, Godot, Unity or similar, and whenever someone says "make it realistic", "it looks fake", "it looks like plastic", "everything floats", "it looks cheap" or "make it cinematic", or asks for models drawn from code in place of downloaded ones.
license: MIT
---

# Realistic 3D

"Make it realistic" gives an agent nothing to aim at, so it adds glow and fog. Realism comes from layers that each
do one job. Work on one, compare, then move to the next.

## Before changing anything

1. **Agree what real means here.** Find or ask for reference photographs of the actual thing, in similar light. If
   the scene carries information (stock levels, a map, a product's true colour), that has to stay readable: say which
   parts must not change.
2. **Fix two or three cameras:** the usual view, a close one and a low one. Save them as code so that every picture is
   taken from the same place.
3. **Take the "before" pictures and measure the frame time** on the slowest machine it must run on. Without both you
   cannot tell improvement from difference.

## Work in this order

Each layer hides or spoils the ones after it. Good light on wrong proportions is still wrong.

| Layer | Get right | Usual mistake |
|---|---|---|
| 1. Scale | Real measurements, 1 unit to 1 metre, checked beside a person or a door | Sizes guessed by eye |
| 2. Shape | The outline first, then thickness and rounded edges | Knife-sharp edges that never catch the light |
| 3. Colour | Plain colours, no pure black, no pure white, few strong hues | Shading painted into the colour |
| 4. Materials | How rough each surface is, and how that varies across it | Everything equally shiny |
| 5. Light | One clear main light, softer fill, something to reflect | Many lights of equal strength |
| 6. Contact | Dark where things meet the floor and each other | Objects that seem to float |
| 7. Variety and wear | Small differences between copies, dirt where hands and wheels go | Perfect clones in a perfect grid |
| 8. Air | Haze with distance, only as much as the place has | Fog to hide an empty scene |
| 9. Finish | Tone mapping, smooth edges, very little else | Bloom, blur and grain over everything |
| 10. Camera and movement | A believable lens and moves with weight | Wide lens, instant stops |

`references/layers.md` says how to do each one, with the three.js names. Read the part for the layer you are on.
`references/words.md` holds precise words for buildings, landscapes, vehicles and cameras: use it to turn a vague
request into an exact one, or to help the person say what they want.

## One layer, one pass

1. Say which layer and what should change.
2. Change only that.
3. Take the same pictures again and look at them side by side, at full size.
4. Measure the frame time again.
5. Keep it only if it is plainly better **and** affordable. Otherwise take it out. A layer that nobody can see in the
   comparison is only cost.

Show the person the pairs of pictures, not a description of them. They choose the look.

## When it looks wrong

| It looks | Look first at |
|---|---|
| Like plastic | Roughness: too low, or the same everywhere. Then: nothing in the scene to reflect |
| Like it floats | Contact shade under it, then the direction of its shadow |
| Like a toy | Scale, edges too thick or too sharp, a texture too large for the object |
| Flat | Fill light as strong as the main light |
| Washed out or too dark | Colour textures not marked as sRGB, or tone mapping applied twice |
| Metal that is black | No environment to reflect |
| Shimmering from afar | Missing mipmaps, or two surfaces at the same depth |
| Computer-made | Perfect repetition: turn, shade and nudge the copies |

## Your own models

Drawing models from code avoids licences and keeps files small. Take sizes from published measurements and shapes from
photographs. Do not trace, convert or edit somebody else's model and call it your own. If downloaded models or textures are
used, check that the licence allows it and keep the credit it asks for; a "free" model may forbid commercial use.

Check each finished model by itself: size, where it rests on the ground, triangle count, number of materials, file size,
and the names of any parts that must move. The [glTF Validator](https://github.khronos.org/glTF-Validator/) finds broken files.

## For everybody who uses it

- Anything that moves by itself for more than five seconds needs a way to pause it, and the reduced motion setting must
  be respected: jump to the new view in place of flying there.
- If the scene carries information, offer the same information as text or a table, and never rely on colour alone.
- Plan a simpler version for weak graphics. Test it: software rendering, old built-in graphics, a phone.

If it is too slow, that is separate work with its own method: measure first, then fix what the measurement shows.
