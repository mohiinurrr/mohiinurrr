# Lily Point-Lines

A single stargazer lily bouquet rendered entirely as glowing points and fine lines in WebGL. Every petal, stem, leaf and stamen is generated procedurally in JavaScript, with no models, textures, images or libraries.

Single file. Zero dependencies. Just open `index.html`.

## What you see

- **Three open lilies:** six reflexed petals each, with crimson-to-pink gradients, dark speckles, a yellow nectar throat, stamens with anthers and a central pistil.
- **One wilted lily:** drooping, yellowed petals.
- **One closed bud:** ribbed, green fading to pale yellow.
- **Stems and five leaves:** all built from the same point-cloud approach.
- **Gossamer line work:** faint connecting lines drawn behind the flowers, plus fine hairs along petal edges.
- **Constant gentle motion:** every point drifts through a layered flow-noise field in the vertex shader.

## Quick start

No build step is required.

```bash
git clone https://github.com/<your-username>/lily-webgl.git
cd lily-webgl
```

Then either open `index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## Controls

| Action | Input |
| --- | --- |
| Tilt / orbit the view | Move the mouse (or pointer) |
| Pause the animation | `Space` |

The view also sways slowly on its own, so it stays alive without any input.

## How it works

1. **Seeded randomness:** a small linear congruential generator (seed `20261110`) replaces `Math.random()`, so the bouquet looks identical on every load.
2. **Local frames:** `frame(center, axis)` builds a coordinate system for each flower so petals and stamens can be modeled upright and then placed anywhere.
3. **Petal surface:** `petalSurface(o)` sweeps a curve into a surface. Parameters control length, width, cup angle (`phi0`, `a1`, `a2`), side curl (`k`), ruffles (`ruf`, `fr`), twist and bend. Each petal is then sampled as thousands of random points.
4. **Coloring and shading:** each point's color comes from its position on the petal (center vein, edge, tip, front or back side), with spots, nectar and pale edges layered on top. A simple diffuse term from a fixed light direction darkens and brightens it, and a few random points get a sparkle boost.
5. **Hairs and connections:** short line segments along petal edges become the fine hairs. Random pairs of nearby surface samples are joined with faint lines placed slightly behind the flowers.
6. **Vertex shader animation:** a flow field wobbles every point, plus a finer ripple and tiny per-point shimmer. Hair tips additionally sway with time.

### Data layout

Geometry is accumulated into three flat arrays and uploaded as `Float32Array` buffers with 11 floats per vertex:

```
position (3) | color (3) | hair vector (3) | seed (1) | tip flag (1)
```

### Render passes

1. **Opaque points:** depth-tested point cloud for all surfaces.
2. **Blended connection lines:** low-alpha gossamer lines, depth writes off.
3. **Blended hair lines:** brighter, with a small depth bias.

## Customization

- **Colors:** edit the palette object `C` near the top of the lily code.
- **Density:** change `n` in `addLily` (default `15000` points per petal group), the per-leaf count in `addLeaf`, and the connection count (`6000`) in `buildScene`. Lower these on slower devices.
- **Petal shape:** tweak the ranges in `petalOpts`.
- **Layout:** edit the `F` array (open lilies), `wilt`, `bud` and the `addLeaf` calls in `buildScene` to move, add or remove blooms.
- **Variation:** change the seed `_s` at the top to get a different random arrangement.
- **Motion strength:** adjust the multipliers `0.045` and `0.012` in the vertex shader.

## Performance notes

- The device pixel ratio is capped at 2.
- The scene contains several hundred thousand points, so the first load takes a moment while the geometry is generated.
- If frame rate is low, reduce the point counts listed above.

## Browser support

Requires WebGL 1.0, available in current Chrome, Edge, Firefox and Safari, including iOS and Android browsers.



