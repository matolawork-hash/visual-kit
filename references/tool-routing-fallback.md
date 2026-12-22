# Tool Routing & Fallback Matrix

Load **only** when handing off specifications to generation, TTS, captioning, design, or rendering tools.
Note: `visual-kit` defines the priority and fallback order; automated quota/error switching lives in the caller workflow or script.

## 1. AI Video Clips
- **Expressive / UGC / Close-up / Music:** `Hailuo` → `Kling AI` → `HappyWan` → still-image motion (`Remotion` / `FFmpeg`).
- **Physics / Fast Action / Lighting Control:** `Kling AI` → `Hailuo` → `HappyWan` → still-image motion (`Remotion` / `FFmpeg`).
- **Longer Shots (15–45s) / Bulk 3D / Budget:** `HappyWan` → `Kling AI` → `Hailuo` → still-image motion (`Remotion` / `FFmpeg`).

## 2. Voice-Over (TTS)
- **Promo / UGC / Expressive:** `Gemini TTS` → `Chirp 3 HD` → `edge-tts`.
- **History / Education / Steady Narration:** `Chirp 3 HD` → `edge-tts` → `Gemini TTS`.

## 3. Subtitles / Captions
- **Fast Kinetic / Word-Paced:** `Groq Whisper API` → `mutagen/pydub` (script fallback when daily quota is reached or word-level timing is unnecessary).

## 4. Design & Assets
- **Brand Templates / Slides / Quick Edits:** `MCP Canva` → local/generated assets (`assets/`).

## 5. Composition, Editing & Final Assembly
- **Programmable Motion Graphics:** `Remotion` → `FFmpeg-AI` → `FFmpeg`.
- **Automated Editing Commands:** `FFmpeg-AI` → `FFmpeg`.
- **Final Cut / Sync / Audio-Subtitle Mux:** `FFmpeg` (mandatory final step).