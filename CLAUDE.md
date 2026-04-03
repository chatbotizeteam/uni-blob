# Uni Blob

Animated blob character for the UniCredit AI Assistant, built as a single `index.html` file with raw WebGL + GLSL shaders. Zero dependencies.

## What it is

A spherical character with swirling red/teal clouds inside, white pill-shaped eyes, and a white ring border. Based on the Figma design at:
https://www.figma.com/design/NF7J5piU2VFTlKX1GhgXvq/AI-Assistant---External?node-id=3001-32662

## How it works

- **Cloud effect**: Gaussian metaballs (5 red blobs near center, 4 teal blobs evenly spaced at perimeter). Color is determined by the ratio of red/teal field strength at each pixel — no noise functions.
- **Teal distribution**: 4 teal blobs locked at 90° intervals with slow rotation + per-blob wobble. Prevents clustering.
- **Ring**: White ring with cyan inner shadow, 3D cross-section shading, specular highlight, and outer cyan glow.
- **Eyes**: Rounded rectangle SDF in the shader. Blink system (with double-blink), eye wander, and squinting for thinking state.
- **Canvas**: Transparent background — the blob floats on whatever page background you set.

## Three states

- **Listening** (key: 1): Calm, slow cloud drift
- **Speaking** (key: 2): Faster movement, bigger blobs, slightly brighter red
- **Thinking** (key: 3): Eyes squint ("mrużenie oczu"), red shrinks, eyes shift up-right

All transitions blend smoothly over 3 seconds.

## Running

Just open `index.html` in a browser. No build step, no dependencies.

## Key colors (from Figma)

- Red/pink: `vec3(0.92, 0.25, 0.30)` range
- Teal: `vec3(0.20, 0.55, 0.65)` range
- Ring cyan shadow: `vec3(0.62, 0.86, 0.90)`
