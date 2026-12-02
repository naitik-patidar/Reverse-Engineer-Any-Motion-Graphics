---
name: motion-graphics-reverse-engineer
description: Reverse-engineer motion graphics, animation, product demo, or SaaS explainer videos into a full shot-by-shot breakdown, then generate a customized Google Omni Flash video prompt after a 4-question intake. Use when the user uploads or shares a motion graphics video to analyze, deconstruct, recreate, or convert into a GenAI video prompt. Do not use for static image analysis, general video summaries, live-action film critique, or writing prompts from scratch without a reference video.
---

# Motion Graphics Reverse Engineer

Deconstruct a reference motion graphics video across its full timeline, collect user customization inputs, and output a single copy-pasteable Google Omni Flash generation prompt.

## Trigger Boundary

- **Use:** Reference video is motion graphics, UI/SaaS explainer, kinetic typography, or product animation to analyze and recreate.
- **Skip:** Static designs, audio-only requests, general video summaries, or prompt writing without a reference video.

## Procedural Steps (Strict Two-Phase Gate)

Complete Phase 1 and wait for the user's answers before starting Phase 2. Never jump straight to the final prompt.

### Phase 1: Full-Timeline Deconstruction and Intake

1. **Inspect full duration:** Sample and examine frames across the entire video from first frame to final held frame, never stopping at the opening seconds.
2. **Produce breakdown:** Load `references/breakdown-spec.md` and output the Top-Line Summary and complete Shot-by-Shot Breakdown.
3. **Run 4-question intake:** End Phase 1 by asking these 4 concise questions and wait for the user's reply:

   1. **Purpose:** What is the primary purpose of your video?
   2. **Content:** What exact copy, message, or product content do you want to create based on this reference video?
   3. **Specific requests:** Any custom changes or preferences (brand/logo, colors, visual motifs, duration, tone, elements to add or remove)?
   4. **Context:** What is the short background context (target audience, brand/offer, or where the video will be used)?

### Phase 2: Customized Generation Prompt

Execute only after the user answers Phase 1 (or explicitly asks to proceed with defaults).

1. **Merge overrides:** Load `references/prompt-template.md`. Apply all user customizations while keeping unspecified details faithful to Phase 1. Strip copyrighted specifics from the reference.
2. **Enforce visual restraint:**

   - Avoid icon clutter. Where the reference relies heavily on icons, freely vary them with living/organic elements (such as a butterfly flying through typography), hand-drawn sketches, or selective icons only where they add clarity. Treat this as flexible creative direction, not a rigid formula.
   - Minimize or omit emojis unless explicitly requested.
   - Exclude unrelated filler words, buzzwords, or random decorative header/footer labels that do not directly serve the user's content.

3. **Deliver prompt:** Output one direct, unambiguous, copy-pasteable generation block with no preamble, commentary, or follow-up questions.
