# Gesture-Controlled Atomic Nanoparticles

An interactive, browser-based 3D particle simulation and computer-vision lab built with **Three.js** and **MediaPipe Tasks Vision**. Control thousands of glowing atomic nanoparticles in real time using webcam hand gestures or fallback keyboard and on-screen controls.

---

## Features

- **15 Deterministic 3D Particle Structures:** Smoothly morphs between 15 mathematically sampled 3D shapes with a uniform particle count ($12,000$ to $18,000$ points, automatically scaled based on device hardware).
- **Real-Time Browser Hand Tracking:** Uses Google's MediaPipe `HandLandmarker` (`VIDEO` mode) to detect 21 3D hand landmarks locally in the browser—no video frames are ever uploaded, stored, or transmitted.
- **Anti-Jitter Gesture Engine:** Incorporates multi-frame stability verification, an $850\text{ ms}$ debounce cooldown, and neutral-reset locking to prevent accidental double triggers.
- **Custom Atomic Glow Shader:** Uses a custom GLSL `ShaderMaterial` with additive blending for crisp particle cores and subtle luminous halos without scene blur.
- **Complete Fallback Controls:** Full keyboard shortcuts, interactive buttons, and pointer-drag orbit controls ensure seamless operation even when webcam access is unavailable.

---

## Supported 3D Particle Shapes

1. **Sphere** — Fibonacci golden-angle distribution with 3 orthogonal meridian rings.
2. **Cube** — High-definition wireframe edges paired with uniform face sampling.
3. **Torus** — Quasi-random Halton sequence parametric torus.
4. **Heart / Love** — Layered 3D cushioned parametric heart contour.
5. **Pyramid** — Square-based 3D pyramid with reinforced edge density.
6. **Octahedron** — Dual-pyramid Platonic solid with sharp vertex definition.
7. **Icosahedron** — 20-faced Platonic polyhedron derived from the golden ratio ($\phi$).
8. **DNA Double Helix** — Twin intertwined sugar-phosphate backbones with 22 discrete base-pair rungs.
9. **Spiral Galaxy** — Dense galactic core with 4 logarithmic spiral arms.
10. **Wave Surface** — Damped radial cosine wave interference surface.
11. **Five-Point Star** — Faceted 3D star polyhedron with front and back apexes.
12. **Mobius Strip** — Non-orientable single-sided topological surface with a continuous boundary loop.
13. **Hypercube / Tesseract** — 4D perspective projection of a 16-vertex, 32-edge tesseract rotated in the $XW$ and $ZW$ planes.
14. **Atom Model** — Rutherford–Bohr atomic structure with a central nucleon cluster, 4 tilted elliptical orbits, and localized electron packets.
15. **Saturn with Ring** — Oblate spheroid planet tilted at $24^\circ$ with concentric ring bands separated by the Cassini division.

---

## Gesture & Fallback Controls

| Hand Gesture | Visual Cue | Action | Fallback Key / Button |
| :--- | :--- | :--- | :--- |
| **Peace Sign** ✌️ | Index & middle extended; others folded | Morph to the next 3D shape | `N` or `→` (**Next**) |
| **Open Palm** 🖐️ | All 5 fingers extended | Smoothly expand structure to $1.5\times$ while held | Hold `E` (**Expand**) |
| **Closed Fist** ✊ | All fingers folded inward | Smoothly contract structure to $0.65\times$ while held | Hold `C` (**Shrink**) |
| **Pinch** 🤏 | Thumb tip and index fingertip touching | Rapidly spin the particle cloud while held | Hold `S` (**Spin**) |
| **Rock Sign** 🤘 | Index & pinky extended; middle & ring folded | Trigger an outward explosion that reforms smoothly | `X` (**Explode**) |
| **Thumbs Up** 👍 | Thumb extended upward; other fingers folded | Cycle through 6 atomic colour palettes | `K` (**Color**) |
| *Reset View* | — | Reset scale, spin, explosion, and camera angle | `R` (**Reset**) |

> **Tip:** Click and drag anywhere on the 3D canvas with your mouse or touch screen to manually orbit and inspect shapes from any angle.

---

## Colour Palettes

- **Cyan Plasma** (`#38bdf8`)
- **Violet Nebula** (`#c084fc`)
- **Emerald Quantum** (`#34d399`)
- **Solar Gold** (`#fbbf24`)
- **Crimson Nova** (`#fb7185`)
- **Prismatic Rainbow** (HSL spatial gradient)

---

## Getting Started

Because webcam access (`navigator.mediaDevices.getUserMedia`) and ES module imports require a secure context, serve the HTML file over `localhost` or HTTPS:

### Option 1: Using VS Code Live Server
1. Open the folder containing `atomic-nanoparticles.html` in VS Code.
2. Right-click `atomic-nanoparticles.html` and select **Open with Live Server**.

### Option 2: Using Python or Node.js
```bash
# Python 3
python -m http.server 8080

# Or using npx
npx serve .
```
Then open `http://localhost:8080/atomic-nanoparticles.html` in a modern browser (Chrome, Edge, Firefox, or Safari) and grant webcam permission when prompted.

---

## Tech Stack & Architecture

- **Rendering Engine:** Three.js (`v0.160.0`) via ES Modules (`BufferGeometry`, `BufferAttribute`, custom GLSL `ShaderMaterial`).
- **Computer Vision:** MediaPipe Tasks Vision (`v0.10.14`) `HandLandmarker` running with GPU delegation.
- **UI & Styling:** Tailwind CSS CDN + custom high-contrast dark panels with mirrored `<video>` and `<canvas>` landmark skeleton overlays.
- **Zero Backend:** 100% client-side execution with precomputed `Float32Array` shape buffers for zero-allocation morphing at 60 FPS.