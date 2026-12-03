# Astra Lab

An interactive, single-file 3D space-science lab. Open `index.html` in a modern browser (or host it with GitHub Pages).

## What it covers
- Solar system, planet formation, Big Bang, stars, supernovae, neutron stars, black holes (including spinning Kerr black holes)
- Relativity and Doppler effects (including time dilation under Doppler)
- Higgs boson, SPDC (quantum light)
- Quantum sector: entanglement, superposition, tunnelling, teleportation
- String theory (vibrating strings, compact dimensions, hidden dimensions, brane worlds)
- Dark matter (including the cosmic web) and antimatter
- Higher dimensions and a 5D penteract simulation
- Deep-dive physics on every module

## Libraries
- Three.js r128 (loaded from cdnjs), with OrbitControls, EffectComposer and UnrealBloomPass from the three@0.128.0 examples
- Google Fonts (optional, falls back to system fonts)

No build step is needed. Everything is in `index.html`.

## Hosting on GitHub Pages
1. Commit `index.html` and this README to a repository.
2. In the repository settings, enable Pages from the main branch, root folder.
3. Open the Pages URL.

## Notes
- Some 3D scenes are schematic (for example the brane-world stage and the cosmic web), as stated on each page.
- Tested headlessly with Chromium (WebGL via SwiftShader). Phone layout has not been checked on a real device.
