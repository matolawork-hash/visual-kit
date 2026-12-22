# Motion Patterns, Storyboards & Explainer Vocab

Load this file **only** when building multi-shot storyboards or specific animation styles (isometric, diagrams, whiteboard/draw-on).

## 1. Compact Storyboard Structure
Keep each shot to 2–3 lines:
- **Shot 1 (Hook / Establish):** Wide or medium framing; lock subject, setting, and lighting.
- **Shot 2 (Action / Focus):** Closer framing; highlight the key interaction, concept, or data point.
- **Shot 3 (Bridge / Resolution):** Clean camera exit, wipe, or visual match-cut into the next idea.

## 2. Specialized Motion Vocabulary
- **Isometric / 2.5D:** `staggered layer reveal`, `extruded block lift`, `exploded diagram separation`, `slow isometric camera drift`, `depth-sorted shadow shift`.
- **Diagrams & Data Flows:** `progressive node and edge reveal`, `flowing connector pulse`, `bar growth`, `numeric count-up`, `camera focus zoom onto active node`.
- **Whiteboard / Draw-On:** `stroke-by-stroke path reveal`, clean high-contrast paper/board surface, minimal clutter, pacing tied to narration beats.
- **Still-Image Fallback Motion (Local Compositors):** `slow push-in / pull-out`, `horizontal tracking pan`, `subtle diagonal light sweep`, `ambient dust/grain overlay`, `foreground/background parallax`.

## 3. Clip vs. Still Realism Check
- **Do not** promise independent limb walking, lip-sync, or complex physics changes from a plain FFmpeg/Remotion pan over a single static PNG.
- **Do** mark shots that truly require *image-to-video* generation (Hailuo, Kling AI, or HappyWan) versus shots that work cleanly as layered motion graphics.

## 4. Asset Hygiene (Portable)
- Use lowercase, space-free filenames (e.g., `scene-01-hook.png`, `shot-04-diagram.svg`).
- Store still assets, generated clips, audio, and renders in separate project folders (`assets/`, `clips/`, `audio/`, `out/`).