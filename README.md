# Voxel Landscape

A procedurally generated 3D voxel island rendered with Three.js. No build step, no
dependencies to install — it's a single `index.html` served statically.

## What it does

- **Procedural terrain** — heightmap built from 5-octave value-noise fBm plus a
  ridged layer, masked by a radial island falloff so the land dissolves into the sea
  instead of ending in a square cliff. Two box-blur passes smooth the heightmap so
  hills roll rather than stair-step.
- **Voxel meshing** — every block is written into a hash map, then fully enclosed
  blocks are culled (all six neighbours occupied). What survives is drawn as a single
  `InstancedMesh`, so the whole island is one draw call.
- **Palette** — grass on top, a band of dirt beneath, stone deeper down, sand on
  anything within one block of sea level. Each voxel gets a small deterministic value
  jitter so large flat areas don't read as single-colour slabs.
- **Trees** — placed on columns above the waterline with a slope of at most one block,
  so they never perch on a cliff face. Trunks of varying height, a randomised leaf
  canopy around the top.
- **Clouds** — a separate instanced mesh with shadows disabled, floating well clear of
  the peaks.
- **Water** — a single opaque plane at sea level. Deliberately opaque: a translucent one
  reveals the submerged terrain block underneath, which reads as a floating square.
- **Sky** — a CSS gradient behind a transparent canvas. A shader-based sky dome banded
  visibly at this camera angle; the CSS gradient can't.

## Running locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

It needs to be served over HTTP — ES module imports and the import map won't work
from a `file://` URL.

## Structure

Everything lives in `index.html`: styles, import map, and one module script. Three.js
is pulled from unpkg via an import map, so there is nothing to bundle.

## Controls

Drag to orbit, scroll to zoom. The camera auto-rotates slowly when idle.
