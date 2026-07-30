# The Starry Night — Infinite

An interactive Three.js piece in which Van Gogh's *The Starry Night* is only the
first frame. Open `index.html`; the painting assembles itself out of roughly half
a million individual three-dimensional brushstrokes and holds perfectly still.
Move the mouse and the flatness breaks — the strokes lie at different depths and
slide against each other. Scroll, and you fly off the hillside into the sky,
through the paint, and the swirl keeps going inward without ever ending.

Everything is generated: no images, no models, no textures. One file.

## Running it

Open `index.html` in a modern browser, or serve the directory over HTTP. Three.js
is loaded from a CDN via an import map pinned to r169.

## Controls

Nothing is announced — the discovery is the opening. The control bar appears only
when the pointer nears the bottom of the screen.

| | |
|---|---|
| move mouse | parallax; the painting gives itself away |
| drag | look around |
| scroll | fly forward / back, with inertia |
| `W A S D`, arrows | fly; `Q`/`E` down/up; `Shift` boost |
| `1`–`6` | presets: the painting · rooftops · cypress crown · alongside the moon · deep sky looking back · heart of the spiral |
| `R` or `Space` | return to the exact composition of frame one |
| `P` | photo mode |

Flow intensity (becalmed / Van Gogh / storm), flight speed and quality live in
the bar. Quality reduces stroke counts and shell depth only — never the palette,
the motion, or the accuracy of the first frame.

## How it works

**The painting is the coordinate system.** The composition is defined in canvas
coordinates `u,v ∈ [0,1]` — the ridge line, the flame profile of the cypress, the
eleven stars, the crescent, the double spiral. Everything in the world is then
placed along rays cast through that rectangle from the anchor camera, at freely
chosen depths. So the first frame reproduces the composition *by construction*
rather than by tuning, and the depth spread it hides is what gives the parallax.
The camera's field of view is fitted on resize so the canvas rectangle is always
fully contained, and the composition survives every aspect ratio.

**Strokes are geometry, not sprites.** Each is an instanced ribbon with a raised
spine, a tapered outline and torn edges — real cross-section, so the specular
crawls along the impasto ridge as you move. Three levels of detail (full ribbon,
simplified ribbon, oriented sprite) share one shader. Fragment detail — bristle
grooves, marbling, canvas tooth — is dealt out by how many pixels the stroke
actually covers, so a trowel filling the screen shows its grain while the same
stroke a mile off stays clean.

**The flow is conserved, not maintained.** The swirls, the stars and the moon are
vortices in one analytic 3-D field, integrated in the vertex shader. Each turns
as a *rigid body* through its core and shears only at its rim — and a rigid
rotation is an exact symmetry of density, so the spiral turns for ever without
winding itself flat. Stroke lifetime carries only small motions: a nudge along
the arm the stroke already lies on, a coherent travelling swell for the sky
rivers, and each load of paint's own churn. Strokes grow from nothing and shrink
away again, so recycling is invisible. The painting is the equilibrium the motion
lives inside.

**Density follows the paint.** A coarse map of canvas lightness is built first,
and strokes are dealt against it. Without that step the density arms and the
colour arms fall in different places and the great spiral cancels itself into
mush.

**The deep is endless.** Three procedurally generated cosmos archetypes are drawn
many times over with independent rotation, scale and palette shift, culled by
hand and recycled ahead of the camera as it flies, hazing toward deep ultramarine
at distance. Occasional colossal swirls the size of the original canvas drift
past in the far deep.
