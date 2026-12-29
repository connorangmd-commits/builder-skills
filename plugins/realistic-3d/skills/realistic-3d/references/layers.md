# The layers, one by one

Names in `code` are from three.js. Other engines have the same ideas under similar names. Check names against the
version in the project: three.js changes often (for example, recent versions no longer have the old soft shadow type).

Contents: scale and shape, colour, materials, light, contact shade, variety, air, finish, camera.

## Scale and shape
- Use metres. Look up real sizes; do not guess. Put a 1.75 m stand-in person in the scene while working.
- Get the outline right from the usual camera before adding detail. Detail nobody can see from any camera is waste.
- Real edges are rounded. A bevel of a few millimetres catches a line of light and does more than a texture.
- Give sheets, doors and panels thickness. Show gaps between parts that are separate in life.
- Put fine detail (bolts, seams, ribs) in a normal map when it does not change the outline.

## Colour
- Colour textures are sRGB (`texture.colorSpace = SRGBColorSpace`). Normal, roughness, metalness and shade maps are data
  and must stay linear. Mixing these up is the most common cause of washed-out or muddy scenes.
- Keep the colour map free of shadows and highlights. The lights add those.
- Nothing is pure black or pure white: soot and fresh snow both sit inside the range.
- Let most of the scene be quiet, so the few strong colours mean something.

## Materials
- Metalness is nearly always 0 or 1. Painted metal is 0, because the paint is what is seen.
- Roughness carries most of the realism. Vary it: polished where feet and hands go, dull in the corners.
- Layered surfaces in `MeshPhysicalMaterial`: `clearcoat` for car paint and varnish, `sheen` for cloth, `transmission` for
  glass, `iridescence` for thin films. Each costs more per pixel, so use them where they show.
- Car paint is built in layers in life and in 3D: base colour, metallic flake, a clear coat with its own low roughness.
- Match texture detail across the scene. One sharp object beside a blurred one looks pasted in.
- Hide repeats: break up tiling with a second, larger pattern of dirt or tone.
- Always generate mipmaps for textures seen at a distance or an angle, and raise `anisotropy` on floors.

## Light
- Start with one main light that has a direction and a reason: the sun, a window, a row of lamps.
- Fill the shadows softly, clearly weaker than the main light and slightly different in warmth.
- Give surfaces something to reflect: an environment map on `scene.environment`, prepared with `PMREMGenerator`. A very
  simple room built in code (a box with bright strips for lamps) often works as well as a photograph and has no licence.
- For a product or a character, three lights are a good start: main, weaker fill on the other side, one behind for the outline.
- Fit the shadow camera tightly round what is seen; a loose one wastes detail. Large outdoor scenes need cascaded shadows.
- Moving indoors to outdoors, or day to night, change light, environment and exposure together.

## Contact shade
This is what stops things floating, and it is worth more than any effect.
- **Things that never move:** work out the shade once and store it, in a texture for the floor or in the vertex colours.
- **Things that move:** a soft dark patch underneath, sized to the object.
- **Stacks and shelves:** darken the ones with others above them.
- **Screen-space shading** (`GTAOPass`) needs no preparation but works on every pixel of every frame. In one indoor
  scene it was three to four times slower on built-in graphics than stored shade, and looked no better. Compare both.

## Variety
- Turn copies by a half turn or a few degrees, shift them slightly, and vary their shade by 5 to 10%
  (`InstancedMesh.setColorAt` does this without extra cost in draw calls).
- Use a fixed seed, so the scene is the same each time and pictures can be compared.
- Wear follows use: tyre marks on turning paths, dust on top, scuffs at trolley height.

## Air
- Haze takes on the colour of the sky or room and grows with distance. Indoors there is very little.
- Shafts of light need dust or mist to be believable, and one strong light source.
- Smoke, fire and explosions: many soft, turning, fading sprites from a small texture. Dark smoke, bright core, sparks last.

## Finish
- Pick tone mapping once and early, since it changes every colour. `NeutralToneMapping` keeps colours close to what was
  chosen, which suits products and status colours. `ACESFilmicToneMapping` and `AgXToneMapping` look more like film and shift hues.
- With post-processing, tone mapping and colour conversion happen at the end (`OutputPass`), once.
- Bloom only for things brighter than white: lamps, sparks, a screen in the dark.
- Text and labels belong outside the effects, or they blur.
- Depth of field, grain and lens dirt are for films. In a tool that people use all day they are in the way.

## Camera
- A field of view of about 35 to 50 degrees is calm. Very wide views make rooms look like toys and stretch the edges.
- Put the camera where a person or a real camera could be, unless an overview is the point.
- Moves need to start and stop gently. Let the camera follow a little late, and never through walls.
- Keep near and far distances as tight as the scene allows. A tiny near value makes distant surfaces flicker.
