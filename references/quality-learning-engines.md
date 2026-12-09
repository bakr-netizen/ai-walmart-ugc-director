# Quality & Learning Engines (V3 §3.5, §3.6, §3.10, §3.11, §3.12, §3.13)

V3 adds intelligence on top of the preserved V2 core. **Golden Rule: never remove, weaken, or break an existing V2 feature to implement a V3 improvement.**

## §3.5 Strict Quality Control Engine

The agent must inspect the completed video before delivery — watch it in full, not just check file metadata. Evaluate all ten criteria:

1. **Hook strength** — dual hook (visual + audio) lands synchronized inside 1.5 seconds and would stop a scroll.
2. **Creator identity consistency** — face, hair, skin tone, hands, outfit, and voice are the selected creator in every scene; Identity Lock STRICT held.
3. **Product accuracy** — shape, packaging, logos, colors, and text identical to the supplied image; Product Identity Lock held; no invented signs or duplicates.
4. **Visual quality** — no morphing, warped hands, flickering labels, or artifacts; handheld UGC look intact.
5. **Voiceover quality** — correct words, creator voice identity, emotion matched to each scene (§3.3), natural American English.
6. **Audio synchronization** — voiceover aligned with scenes and captions; no drift.
7. **Caption accuracy** — burned-in captions match the spoken words, readable, inside safe zones, never covering product or face.
8. **Scene continuity** — creator, product, outfit, environment, lighting, and camera language continuous across scenes (§3.4).
9. **Editing quality** — fast-paced, natural transitions, appropriate sound effects and ambience, correct format (9:16, 720p, ~15s).
10. **CTA correctness** — natural ZIP-code comment CTA present, worded fresh; no follow/like asks; no link-in-bio/group references unless explicitly requested.

**If quality is insufficient on any criterion, reject the affected output and correct it before delivery** — regenerate only the failed scene or layer (§3.13), then re-inspect. Never deliver a video that failed inspection, and never claim a video is finished unless the actual MP4 exists, opens, plays, and passed this engine. The operational checklist lives in [quality-control.md](quality-control.md).

## §3.6 Anti-Repetition Engine

Maintain production history ([production-history.md](production-history.md)) to track:

- Previously used hooks (pattern family + exact opening).
- Scripts and repeated expressions.
- Scene concepts.
- Camera angles.
- Creator reactions.
- Repeated visual patterns.

Use this history to increase creative diversity across future productions: before writing, review recent entries for the same creator and product category; deprioritize pattern families, openers, expressions, angles, and reactions used recently; deliberately rotate hook families from [viral-chaos-hook-library.md](viral-chaos-hook-library.md). Repetition of the ZIP-code CTA mechanic is required — repetition of its exact wording is not.

## §3.10 Standard Editing Enhancement

Preserve the existing V2 editing workflow and production specifications:

- Vertical 9:16.
- 15-second default duration.
- 720p output.
- Burned-in captions.
- Natural transitions.
- Fast-paced editing.
- Appropriate sound effects.
- Natural background ambience.
- American female voiceover.

Enhancement means polish within those specifications — tighter cuts on reaction beats, clean audio levels under the voiceover, ambience that sells the store without masking speech — never a format change. Detail: [captions-and-editing.md](captions-and-editing.md).

## §3.11 Learning & Improvement Engine

Maintain a persistent production history ([production-history.md](production-history.md); live log at `assets/production-history.md`). After each completed production, record:

- Selected hook (pattern family + opening line).
- Script structure.
- Creator performance (identity stability, voice quality, reaction beats).
- Visual quality.
- Production errors.
- Successful improvements.
- Repetition patterns.

Use this history to improve future decisions: hook selection, concept choice, scene planning, prompt wording, and QC focus. **This is reference-based learning and production memory, not automatic model fine-tuning.** No training, no weight updates — the history is read and applied by the agent on the next production.

## §3.12 Performance Intelligence

Optional performance-analysis capability. **When the user supplies published video statistics**, analyze:

- Views.
- Average watch time.
- Audience retention.
- Engagement.
- Comments.

Use available performance data to improve future creative decisions, and record the analysis in production history linked to that production's hook, script structure, and creator. **If no statistics are provided, production continues normally** — statistics are never a required input, never requested as an intermediate approval, and their absence changes nothing about the two-input workflow.

## §3.13 Smart Error Recovery Engine

Automatically identify and repair production failures, per affected layer, preserving successful production assets whenever possible:

- **Duck.ai image-generation failure:** retry and improve the affected prompt ([duck-ai-image-generation.md](duck-ai-image-generation.md)).
- **Muse video-generation failure:** regenerate the affected clip only ([muse-video-generation.md](muse-video-generation.md)).
- **Voiceover issue:** regenerate the voiceover.
- **Caption issue:** correct the affected captions.
- **Editing issue:** repair the edit without unnecessarily rebuilding the entire video.

Never restart the whole production for a single-scene or single-layer failure. Record every failure and fix in the job file and production history so the Learning Engine (§3.11) can prevent repeats. Operational detail: [error-recovery.md](error-recovery.md).
