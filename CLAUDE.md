# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Nature

This repository is a **static build archive** — it contains only the compiled output of a Three.js + MediaPipe Hands web application. There is no source code, no package.json, no build tooling, and no test suite. The original source was built elsewhere and the `dist/` folder was committed directly.

## What's Here

```
dist/
  index.html              # Entry point; mounts a single <div id="app">
  assets/
    index-BfdI38Vw.js    # Bundled + minified JS (~628KB); built with Vite
    index-DKJ2VsRF.css   # Compiled CSS
  favicon.svg
  icons.svg
```

## Running the App

Since there is no build step, serve the `dist/` folder directly with any static file server:

```bash
# Python (no install required)
python3 -m http.server 8080 --directory dist

# Node (if npx is available)
npx serve dist
```

Then open `http://localhost:8080` in a browser. The app requires camera access for hand tracking.

## Application Architecture (from bundle analysis)

The single JS bundle wires together three systems:

1. **Three.js scene** — perspective camera, WebGL renderer, custom vertex/fragment shaders. Ten mesh objects represent finger positions; shaders produce a pulsing wireframe-grid visual effect driven by a `time` uniform updated each frame.

2. **MediaPipe HandLandmarker** — loads the MediaPipe Hands WASM model, captures webcam video, and runs real-time landmark detection. 21 hand landmarks are mapped to the Ten finger meshes via lerp-based smooth positioning.

3. **Animation loop** — `requestAnimationFrame`-based; updates the `time` shader uniform, polls MediaPipe for new landmark data, and resizes the renderer on window resize events.

## Modifying the App

Because only the built output is present, any source-level changes require:
1. Obtaining the original source repository (Vite project with TypeScript/JavaScript).
2. Editing source files, then running `vite build` to regenerate `dist/`.
3. Committing the new `dist/` output here.

Directly editing the minified `index-BfdI38Vw.js` is not practical.
