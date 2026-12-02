# Google Omni Flash Prompt Template and Visual Rules

Use only during Phase 2.

## Visual Restraint Rules

- **Avoid icon overload:** Do not pack scenes with generic flat icons. Where the reference uses icons, vary them naturally with living/organic elements (e.g. a butterfly flying through words), hand-drawn sketches, or minimal icons only where functionally needed. Treat this as flexible creative direction, not a rigid rule.
- **Minimal emojis:** Avoid emojis unless explicitly requested.
- **Zero unrelated filler text:** Never attach random decorative copy, buzzwords, or unrelated labels to headers, footers, or margins. Every on-screen word must directly serve the user's content.
- **No copyrighted carry-over:** Recreate pacing, visual grammar, and motion mechanics without copying trademarks, logos, or proprietary UI from the reference video.

## Duration Scaling

- Google Omni Flash native output is 10 seconds.
- If the reference is longer and the user did not override duration, compress beat timings proportionally into a cohesive 10-second arc.

## Output Block Format

Emit the entire prompt inside one clean block using these exact labeled lines, with zero preamble, commentary, or questions:

```text
STYLE: [One dense sentence covering mood, lighting, color grading, camera feel, visual medium, and finish quality.]

SPECS: [Resolution], [Aspect ratio], [FPS], [Duration in seconds].

TIMELINE:
- [0.0s - X.Xs]: [Camera/composition, subjects with shape/scale/position (favoring organic/live/sketch variety over icon spam), exact hex colors, typography wording/animation, and transition.]
- [X.Xs - Y.Ys]: [...]
- [Y.Ys - 10.0s]: [...]

TYPOGRAPHY: [Locked font style/weight, hierarchy, hex colors, clean framing with zero unrelated header/footer text or emojis.]

SOUND DESIGN: [Music mood/tempo and beat-synced SFX timed to key visual beats.]

FINAL FRAME: [Exact composition, held elements, text placement, and lighting of the last held frame.]
```
