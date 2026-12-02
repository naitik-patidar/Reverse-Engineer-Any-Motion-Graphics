# Reverse Engineer Any Motion Graphics

An agent skill (`motion-graphics-reverse-engineer`) that deconstructs any reference motion graphics, product demo, kinetic typography, or SaaS explainer video across its full timeline, collects customization requirements through a four-question intake, and outputs a copy-pasteable Google Omni Flash video generation prompt.

## Overview

Rather than guessing from the opening frames or immediately rewriting prompts without context, this skill enforces a strict two-phase gate:

1. **Phase 1 - Full-Timeline Deconstruction and Intake:** Inspects the entire reference video from the first frame to the final held frame, produces a detailed rebuild specification, and pauses to gather user customization inputs.
2. **Phase 2 - Customized Generation Prompt:** Merges the user's content and creative overrides with the structural mechanics of the reference, applies visual restraint rules, strips copyrighted specifics, and emits one clean prompt block formatted for Google Omni Flash.

## Repository Structure

```text
.
├── LICENSE
├── README.md
├── SKILL.md
└── references/
    ├── breakdown-spec.md
    └── prompt-template.md
```

- `SKILL.md` - Core skill definition, trigger boundaries, and strict two-phase workflow instructions.
- `references/breakdown-spec.md` - Phase 1 output schema covering the top-line summary and per-beat shot breakdown.
- `references/prompt-template.md` - Phase 2 prompt structure, duration scaling rules, and visual restraint constraints for Google Omni Flash.
- `LICENSE` - MIT License.

## Scope and Trigger Boundaries

**Use this skill when:**
- Analyzing, deconstructing, recreating, or adapting a reference motion graphics video, UI/SaaS explainer, kinetic typography piece, or product animation into a generative video prompt.

**Do not use this skill for:**
- Static image analysis
- Audio-only requests
- General video summaries or live-action film critique
- Writing prompts from scratch without a reference video

## How It Works

### Phase 1: Full-Timeline Deconstruction and Intake

1. **Full-duration inspection:** Examines frames across the entire duration of the reference video from the opening frame through the final held frame.
2. **Structured breakdown (`references/breakdown-spec.md`):** Outputs:
   - **Top-Line Summary:** Total duration, resolution and aspect ratio, estimated frame rate (24, 30, or 60 fps), one-line visual style, pacing rhythm, and recurring motifs.
   - **Shot-by-Shot Breakdown:** Per-beat timestamp range, composition and camera movement, subjects and elements (objects, UI cards, 3D assets, illustrations, organic elements, sketches, or icons), exact text and typography hierarchy, color palette with approximate hex values, lighting/shadow/texture details, motion easing and transitions, and audio cues (music mood/tempo, timed SFX, and audible voiceover cues).
3. **Four-question intake:** Pauses after the breakdown and asks:
   1. **Purpose:** What is the primary purpose of your video?
   2. **Content:** What exact copy, message, or product content do you want to create based on this reference video?
   3. **Specific requests:** Any custom changes or preferences (brand/logo, colors, visual motifs, duration, tone, elements to add or remove)?
   4. **Context:** What is the short background context (target audience, brand/offer, or where the video will be used)?

### Phase 2: Customized Generation Prompt

Executes only after the user answers Phase 1 (or explicitly asks to proceed with defaults).

1. **Merge overrides and strip IP:** Applies user customizations while keeping unspecified pacing, composition, and motion mechanics faithful to Phase 1, removing trademarks, logos, or proprietary UI from the original video.
2. **Duration scaling:** Google Omni Flash native output is 10 seconds; if the reference video is longer and no custom duration is requested, beat timings are compressed proportionally into a 10-second arc.
3. **Visual restraint rules:**
   - Avoids icon overload by varying scenes with organic/living elements, hand-drawn sketches, or selective icons where functionally helpful.
   - Minimizes or omits emojis unless explicitly requested.
   - Excludes unrelated filler copy, buzzwords, or decorative header/footer labels that do not serve the user's message.
4. **Output format (`references/prompt-template.md`):** Emits a single copy-pasteable text block with no preamble or follow-up commentary using six labeled sections:
   - `STYLE`
   - `SPECS`
   - `TIMELINE`
   - `TYPOGRAPHY`
   - `SOUND DESIGN`
   - `FINAL FRAME`

## Installation

Clone this repository directly into the skills directory supported by your AI coding agent (such as `.agents/skills/`, `.agent/skills/`, or `.claude/skills/`):

```bash
git clone https://github.com/naitik-patidar/Reverse-Engineer-Any-Motion-Graphics.git ~/.agents/skills/motion-graphics-reverse-engineer
```

For project-scoped installation inside a repository:

```bash
git clone https://github.com/naitik-patidar/Reverse-Engineer-Any-Motion-Graphics.git .agents/skills/motion-graphics-reverse-engineer
```

Keep `SKILL.md` and the `references/` directory together inside the skill folder so the agent can load both reference specs during Phase 1 and Phase 2.

## Usage Example

Share or attach a reference motion graphics video in your agent session and prompt:

```text
Use the motion-graphics-reverse-engineer skill to reverse-engineer this video.
```

The agent will produce the full shot-by-shot breakdown and ask the four intake questions before generating your final Google Omni Flash prompt.

## License

Licensed under the [MIT License](LICENSE).
