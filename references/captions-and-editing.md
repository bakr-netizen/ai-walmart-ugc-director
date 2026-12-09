# Captions and Editing

Stages 9–10 of the pipeline: burned-in captions (with the voiceover), then Editing and Assembly — full assembly and export, using the video editing/rendering tool available in the agent environment.

## Captions

- **Accurate:** caption text matches the spoken voiceover word for word, generated from the final script text ([script-generation.md](script-generation.md)) and the actual voiceover timing ([voiceover-system.md](voiceover-system.md)).
- **Synchronized:** each caption chunk appears with its spoken words; no drift, no captions running ahead of the voice.
- **Readable:** large bold type, high contrast (white text with dark outline or subtle shadow), short chunks of a few words, never covering the product or the creator's face.
- **Safe positioning:** keep captions inside the vertical safe zone shared by TikTok, Instagram Reels, and YouTube Shorts — clear of the bottom caption/CTA area, the right-side action buttons, and the top header zone. Lower-third placement, centered, is the default.
- **Burned-in:** captions are rendered into the video pixels, not delivered as a sidecar file.

## Editing

Assemble in scene-plan order ([scene-planning.md](scene-planning.md)):

1. **Clips** — trimmed to planned durations, hard cuts by default for raw UGC feel.
2. **Voiceover** — laid over the full timeline, synced to scene actions as planned.
3. **Captions** — burned in per the rules above.
4. **Sound effects** — optional and subtle only (a soft pop on the reveal, a gentle whoosh on a whip cut). Never louder than the voice, never gimmicky.
5. **Transitions** — cuts first; simple zoom/whip only where the plan calls for it. No fancy template transitions.

## Export specification

- **Format:** MP4
- **Aspect ratio:** 9:16 vertical
- **Resolution:** 720p (720×1280)
- **Duration:** approximately 15 seconds
- **Audio:** voiceover clear and front; no clipping; no long silence at head or tail

## Checks before QC

- First frame is the planned visual hook (no black frame, no fade-in delay).
- Audio hook lands inside the first 1.5 seconds.
- No gaps, frozen frames, or repeated frames between clips.
- Captions never cover the product label or the creator's mouth for extended stretches.
- File plays start to finish without errors.

Then hand off to the Quality Inspector ([quality-control.md](quality-control.md)). If editing/rendering fails, attempt another available rendering method before reporting a blocker ([error-recovery.md](error-recovery.md)).

## V3 Standard Editing Enhancement (§3.10)

Preserve the V2 editing workflow and specifications: vertical 9:16, 15-second default duration, 720p output, burned-in captions, natural transitions, fast-paced editing, appropriate sound effects, natural background ambience, American female voiceover. Enhancement is polish within those specs — tighter reaction cuts, clean levels under the voiceover, store ambience that never masks speech — never a format change. Detail: [quality-learning-engines.md](quality-learning-engines.md).

## V4 integration

Editing is directed by the Professional Editing Director ([v4-professional-editing.md](v4-professional-editing.md)) within preserved specs (15s, 9:16, 720p, burned-in accurate synchronized captions, natural transitions, no dead time/clipping/abrupt cuts, authentic UGC style).
