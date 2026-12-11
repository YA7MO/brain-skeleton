# Encephalon Atlas

An interactive 3D atlas of the human brain. Orbit the brain, click any of 15 regions, and the camera flies in to a close-up with the region's definition, functions, Brodmann areas and clinical notes.

Open `index.html` in a browser. No build step; libraries load from CDNs.

- `index.html`: standalone page (open locally)
- `encephalon.html`: the same page without the document wrapper, as published to claude.ai

Stack: Three.js r147 (WebGL, procedural geometry, bloom and a custom post-processing shader), GSAP 3.12 for the camera and text animation, plain HTML/CSS/JS.

Add `#prefrontal`, `#hippocampus` and so on to the URL to open a region directly, or `#xray` to start in X-ray mode.
