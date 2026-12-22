# visual-kit

Universal art-direction and visual-specification skill for AI-assisted video production. Built for creators, developers, and AI agents to generate fast, consistent, token-efficient visual plans before handing off to image generators, video models, or local compositors.

## ✨ Key Features

- **Cross-Model Consistency:** Designed to enforce strict visual direction, aspect-ratio separation, and verbatim tool-routing handoffs across different LLMs.
- **Core Visual Modes:** Supports four umbrella modes (`2D`, `2.5D`, `3D`, and `HYPER-DIMENSIONAL ABSTRACT`) with automatic style-to-mode mapping.
- **Short-Form & Long-Form Ready:**
  - `< 90s` videos produce a single tight spec or 3–6 shot sequence.
  - `3+ min` videos break into act-based batches (6–12 shots) with consistency lock refreshes to prevent visual drift.
- **Dual-Lane Execution Routing:** Keeps prompts reusable across both **Paid/Cloud Video Lanes** (e.g., `Hailuo`, `Kling AI`, `HappyWan`) and **Free/Local Fallback Lanes** (`Remotion`, `FFmpeg-AI`, `FFmpeg`, `edge-tts`).
- **On-Demand Reference Loading:** Only loads auxiliary reference files when needed to stay token-efficient.

## 📁 Repository Structure

```text
.
├── SKILL.md                          # Core instructions, auto-execution protocol & output format
├── LICENSE
├── README.md
└── references/
    ├── long-form-and-styles.md       # Act-based batching, aspect ratios & style mapping
    ├── motion-and-storyboard.md      # Motion vocabulary, clip vs. still realism & asset hygiene
    └── tool-routing-fallback.md      # Priority & fallback matrix for video, TTS, captions & assembly
```

## 🚀 Installation

Clone or copy this repository directly into your agent's skills folder:

```bash
# Example (Linux / WSL2 / macOS)
git clone https://github.com/matolawork-hash/visual-kit.git ~/.antigravity/skills/visual-kit

# Optional symlinks for other environments
ln -s ~/.antigravity/skills/visual-kit ~/.cline/skills/visual-kit
ln -s ~/.antigravity/skills/visual-kit ~/.gemini/antigravity/skills/visual-kit
```

## 📋 Standard Output Format

When triggered, `visual-kit` automatically outputs a structured specification in one pass:

1. **Mode & Ratio:** `[MODE: ... | RATIO: 16:9 / 9:16 / 1:1 / 4:5]`
2. **Consistency Lock:** Subject identity, props, palette, lighting, and atmosphere.
3. **Master Prompt (EN):** One dense, clean English prompt ready for image generators/APIs.
4. **Motion / Animation:** Camera movement and action dynamics (*cloud video clip* vs. *local still-image motion*).
5. **Handoff Plan:** Verbatim priority and fallback chains per capability (`Video`, `TTS`, `Captions`, `Design`, `Assembly -> FFmpeg`).

## ⚠️ Notes on Declarative Routing & Model Quirks

- **Declarative presets:** `visual-kit` outputs structured **instructions**, not automatic API calls. Tool chains in `references/tool-routing-fallback.md` act as default presets and can be overridden in your own workflow.
- **Cross-model behavior:** During multi-model QA (GPT Luna, DeepSeek v4 Flash, GLM-5.3-Flash, Opus, Astra), `v0.1.1` introduced strict verbatim-copy rules for the `Handoff Plan` and prohibited raw `[PLACEHOLDER]` brackets. Occasional minor reordering of fallback tools may still occur depending on the underlying LLM's generation habits.

## 📄 License

This project is licensed under the [MIT License](LICENSE).
