# Rose Point-Lines

A red rose drawn entirely from coloured points and fine line "fibres", rendered live with raw WebGL. No libraries, no images: one HTML file of math.

The scene has a full bloom, a half-open rose and a tight bud, with sepals, compound serrated leaves, thorny stems and two fallen petals. Everything sways gently.

## Run it

Open `index.html` in any modern browser. There's nothing to install or build.

## Controls

- **Mouse**: tilt the view
- **Space**: pause / resume

## How it works

- Each petal is a parametric sheet: a curved midrib that opens outward, wrapped around itself (tight in the centre, looser outside), with rolled-back edges and a reflexed tip.
- Petals are placed in a golden-angle spiral, so the centre forms the familiar rose swirl.
- About 300,000 points are generated once with a seeded random generator (the bouquet is the same every load), shaded by a fixed light, and uploaded to the GPU.
- A small vertex shader adds the breathing motion and makes the edge fibres shimmer.

Inspired by the point-line lily at [divyashrma18/lily](https://github.com/divyashrma18/lily).
