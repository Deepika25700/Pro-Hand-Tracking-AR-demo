# Pro-Hand-Tracking-AR-demo
Pro Hand Tracking AR demo uses MediaPipe Hands and Web Audio API to create an interactive neon-visual experience driven by real-time hand landmarks. Ideal as a demo / creative prototype for gesture-driven visuals and audio using only client-side web technologies.

## What this is
A single-file web app (index.html) that captures camera input, detects up to two hands using MediaPipe Hands, and renders neon, particle and matrix-like visuals on canvases while generating reactive audio via the Web Audio API. Interactions include pinch-triggered shockwaves/zaps, fingertip particles, cross-hand lightning/mandala visuals, and a hum that modulates with the distance between hands.

### Stack
- Language(s): HTML, CSS, JavaScript
- Framework / runtime: Plain browser environment (no build step)
- Notable libraries:
  - MediaPipe Hands (via CDN)
  - MediaPipe camera_utils / drawing_utils (via CDN)
  - Web Audio API (built into modern browsers)

## Features
- Real-time hand landmark detection (max 2 hands) using MediaPipe.
- Neon/glow visuals and particle effects rendered to HTML5 canvas.
- Audio feedback: continuous hum that responds to hand distance and short "zap" sound on pinch.
- Multiple selectable color themes (Rainbow, Cyberpunk, Lava, Ocean, Galaxy).
- Start overlay to initialize AudioContext and request camera permissions.
- Single-file, no build tools required — drop into a static server.

