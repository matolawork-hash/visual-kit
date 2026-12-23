---
name: visual-kit
description: Auto-activate for visual direction, consistency locks, English Master Prompts, camera/motion cues, multi-shot storyboards, long-form video batches, and tool/fallback handoffs across free/local or paid video pipelines.
---

# visual-kit

Universal art-direction and visual-specification skill for creators, developers, and AI agents. Focuses on fast, consistent, token-efficient planning before handing off to image generators, video models, or local compositors.

## Role Boundaries (Avoid Conflicts)
- **In scope:** Visual style selection, consistency locking, `Master Prompt (EN)`, motion/camera direction, shot framing, concise storyboards, and routing handoff notes.
- **Out of scope (delegate):**
  - Video rendering, timeline coding, captions, audio mixing → video/composition skills (e.g., Remotion, FFmpeg, FFmpeg-AI, TTS tools).
  - Web UI, landing pages, or HTML/CSS design systems → frontend/design-system skills.
  - Finding or installing other skills → skill-discovery tools.

## Auto-Execution Protocol (Do Not Ask Before Acting)
When this skill is triggered, execute this pipeline automatically in one pass:
1. **Infer ratio & pacing independently:**
   - **Ratio:** Use the requested aspect ratio; if unspecified, default to `16:9` for standard/landscape framing or `9:16` only when vertical/Shorts/Reels/TikTok/UGC is explicitly implied (independent of duration).
   - **Pacing / batching:** Treat `< 90s` as a single spec or tight 3–6 shot pass; treat `3+ min` as act-based batches of 6–12 shots with consistency lock refresh per chapter.
2. **Auto-load only required references (silently):**
   - Multi-shot storyboard, `2.5D`/isometric, diagrams, whiteboard/draw-on → `references/motion-and-storyboard.md`.
   - `3+ min` video, chapter/act breakdown, style-to-mode mapping → `references/long-form-and-styles.md`.
   - Any render/TTS/caption/design handoff or quota/error fallback → `references/tool-routing-fallback.md`.
3. **Produce the visual spec** using **Standard Output Format**.
4. **Append a compact `Handoff Plan`** (only when execution/tooling is involved): primary tool + fallback chain per capability + `FFmpeg` final mux note, without writing full external scripts unless asked.

## Core Principles
1. **Token-efficient by default:** Return concise, structured specifications. Expand into full scripts, multi-scene batches, or technical notes only when requested.
2. **Neutral & portable:** Never hardcode machine-specific paths. Adapt tool suggestions to what is available in the user's workspace.
3. **Layer deduplication:** Remove any object assigned to `layers/` (e.g., calendar, timer, cards, phone, book) from image/img2img prompts to prevent duplicate rendering.
4. **Base & cutout hygiene:** Separate initial base (`shot1_base.png`), cleaned base (`desk_tidy.png`), and cutout/inpainted `layers/` (include background inpainting behind removed subjects/props).
5. **VO & caption sync:** Align on-screen captions and VO phrasing before emitting manifests; note any unverified reference files instead of assuming fallback chains.

## Execution Routing (Paid vs. Free/Local Fallback)
`visual-kit` outputs **instructions**, not automatic API calls. Always keep prompts reusable across both lanes:
- **Paid / Cloud Video Lane (optional):** For generative *image-to-video* or cloud tools (e.g., Hailuo, Kling AI, HappyWan, Veo, Runway), keep `Motion / Animation` focused on concise single-shot physical action and camera movement (typically 3–6s per clip, or longer single takes when supported by HappyWan).
- **Free / Local Fallback Lane (default when skipped, unavailable, or out of quota):** Direct assembly toward local/open tools (e.g., Remotion, FFmpeg-AI, FFmpeg, edge-tts). Favor *pan/zoom/crop*, *layered parallax*, *light sweeps*, *kinetic text*, and clean transitions over anatomical animation from a still image.

## Short-Form vs. Long-Form Rule
- **Short-form / single clip (< 90s):** Output one focused specification or a tight 3–6 shot sequence in a single pass.
- **Long-form (3+ min):** Do **not** generate an entire 50+ shot storyboard at once. Break into acts/chapters and work in batches (6–12 shots per turn), refreshing the consistency lock at each chapter boundary. Reserve generative clips for hooks, climaxes, and key B-roll; use layered motion graphics or stills for recurring explanatory segments.

## Core Visual Modes
Use these four umbrella modes (no need to invent redundant mode labels):
- `2D` (flat editorial, vector, comic/cel, minimalist, whiteboard)
- `2.5D` (isometric, stacked layers, exploded views, cutaways)
- `3D` (specify sub-style when relevant: `Realistic`, `UE5`, `Pixar-like`, `LEGO-like`, `Roblox-like`, clay/toy)
- `HYPER-DIMENSIONAL ABSTRACT` (conceptual, surreal, sci-fi energy, data-sculpture)

## Standard Output Format
1. **Mode & Ratio:** `[MODE: ... | RATIO: 16:9 / 9:16 / 1:1 / 4:5]` — brief rationale.
2. **Consistency Lock:** Subject/character identity, wardrobe/accessories, core props, color palette, and lighting/atmosphere to hold across shots.
3. **Master Prompt (EN):** One dense, clean English prompt ready for image generators or APIs (no filler adjectives).
4. **Motion / Animation:** Camera movement, subject/layer action, and lighting dynamics—explicitly noting whether it targets a *cloud video clip* or *local still-image motion*.
5. **Handoff Plan (when applicable):** Copy tool names and order verbatim from `references/tool-routing-fallback.md` when applicable (do not paraphrase or invert TTS/caption/mux chains unless the user explicitly overrides them; no raw `[PLACEHOLDER]` brackets): `Video: ... -> ...` | `TTS: ... -> ...` | `Captions: ... -> ...` | `Design: ...` | `Assembly: ... -> FFmpeg`.
