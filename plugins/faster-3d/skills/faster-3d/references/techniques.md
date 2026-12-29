# Techniques

Names in `code` are from three.js. Check them against the version in the project.

## Fewer draw calls
Each separate mesh with its own material is at least one instruction to the graphics card, and one more for each shadow
light. A few hundred is comfortable on most machines; thousands are not.

| Technique | Use it when | Watch for |
|---|---|---|
| Instancing ([`InstancedMesh`](https://threejs.org/docs/pages/InstancedMesh.html)) | Many copies of one shape: boxes, trees, seats | Culled as one block, so split a large field into areas. Recompute its bounds after moving copies. Colours per copy are cheap |
| Batching ([`BatchedMesh`](https://threejs.org/docs/pages/BatchedMesh.html)) | Different shapes sharing one material | Set sizes in advance |
| Merging geometry | Things that never move or get clicked separately | Merged parts are culled together. Do not merge a whole town |
| Fewer materials | A model with a material for each part | Put colours in the vertices or in one shared texture |
| Trim sheet or atlas | Many small textures | Leave gaps between parts, or colours bleed at a distance |

## Less geometry
- **Simplify the model** to what the nearest camera can show. Models made for film have a hundred times too much.
- **Level of detail** ([`LOD`](https://threejs.org/docs/pages/LOD.html)): two or three versions by distance. It needs a
  gap between switching in and out, or it flickers at the border.
- **Impostors:** a flat picture facing the camera for distant trees and crowds.
- **Normal maps** in place of modelled bolts and grooves.
- Remove what is never seen: undersides, insides, backs against walls.

## Not drawing what is not seen
- **View culling** is automatic for each mesh if its bounds are right. A wrong bound makes things vanish at the screen's edge;
  switching culling off "fixes" that at full cost, so correct the bound.
- **Occlusion culling** (behind walls) is not automatic in three.js. In buildings, turn whole rooms on and off by where
  the camera is: simple and very effective.
- Bring the far distance in and hide the edge with a little haze.

## Fewer pixels, cheaper pixels
- **Cap the pixel ratio** at 1.5 or 2. A phone that reports 3 asks for nine times the pixels of 1.
- **Post-processing** touches every pixel several times. Count the passes, and ask what each adds. Half size is enough for blur and shade.
- **Transparency** drawn in layers (smoke, leaves, glass) is costly because each layer is painted. Use fewer, larger sprites and
  cut-out edges in place of blended ones where possible.
- Physical materials with clear coat or transmission cost more than standard ones, and those more than unlit.

## Light and shadow
- **Store what does not change.** Light and shade on fixed things can be worked out once and kept in a texture or in vertex colours.
- **Shadows:** one light that casts is usually enough. Mark only what matters with `castShadow`, fit the shadow camera tightly,
  and for a still scene set `renderer.shadowMap.autoUpdate = false` and ask for one update with `needsUpdate = true` when something moves.
- Small moving things can have a soft patch underneath in place of a true shadow.

## Your own code each frame
- Draw only on change if the scene is mostly still. In React Three Fiber, `frameloop="demand"` with `invalidate()`.
- Do not set React state every frame; change the object directly. See
  [scaling performance](https://r3f.docs.pmnd.rs/advanced/scaling-performance).
- Make vectors, matrices and arrays once and reuse them. Thousands of short-lived objects cause regular hitches.
- Object pooling: keep bullets, sparks and people that are finished, and use them again.
- Work out paths and schedules in advance, or in a worker, or a few each frame.
- Test for clicks against simple boxes, not the full model, and not on every mouse movement.

## Loading
- **Textures** are usually the largest part, and they grow in memory: 2048 by 2048 takes about 16 MB on the graphics card
  uncompressed, 22 MB with mipmaps, however small the JPEG was. Use the size that is really seen. KTX2 files
  ([`KTX2Loader`](https://threejs.org/docs/pages/KTX2Loader.html)) stay compressed on the card.
- **Models:** quantise and compress geometry. [glTF Transform](https://gltf-transform.dev/) and
  [meshoptimizer](https://github.com/zeux/meshoptimizer) do both and remove unused data. Look at the result: heavy settings show.
- **Make it from code:** patterns, simple models and even sounds can be generated in place of downloaded. Generating takes time at
  start, so measure that too.
- **Code size:** import only what is used, and load the 3D part of a page only when it is needed.
- **Hitches at first sight:** prepare shaders before showing the scene (`renderer.compileAsync`) and upload textures early (`initTexture`).

## Memory
Removing an object from the scene does not free it. Call `dispose()` on geometries, materials, textures and render targets
that are gone, and check that the counts in `renderer.info.memory` return to where they began after opening and closing the view a
few times. If they climb, something is being kept. Handle a lost graphics context too: phones take it away from background tabs.

More: [WebGL best practices](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices) on MDN.
