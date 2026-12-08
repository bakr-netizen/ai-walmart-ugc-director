# Complete Production Workflow

The end-to-end runbook. One product image + one creator in, one finished UGC video + social package out. Execute every stage automatically; the user approves nothing intermediate.

## Before you start

- [ ] Product image received.
- [ ] Creator selected (Jessica / Karen / Patricia / Linda).
- [ ] Production folder created; job file opened from [production-job-template.md](production-job-template.md).
- [ ] Creator master references exist in `assets/<creator>/` — if not, generate them first ([../references/character-sheet-system.md](../references/character-sheet-system.md)).

## Stage 1 — Product analysis

Follow [../references/product-analysis.md](../references/product-analysis.md). Write the product brief into the job file. Price only if clearly readable; never invent facts.

## Stage 2 — Creator selection

Load the profile ([../references/creator-profiles.md](../references/creator-profiles.md)) and master references. Identity lock: STRICT. Never mix identities.

## Stage 3 — Script generation

Follow [../references/script-generation.md](../references/script-generation.md): visual hook, audio hook ≤1.5s, natural voiceover, product storytelling, ZIP-code CTA with fresh wording. ~35–45 spoken words.

## Stage 4 — Scene planning

Follow [../references/scene-planning.md](../references/scene-planning.md): scenes totaling ~15s, creator appearances vs. B-roll, handheld camera moves, transitions, voiceover sync.

## Stage 5 — Duck.ai image generation

Follow [../references/duck-ai-image-generation.md](../references/duck-ai-image-generation.md): one inspected scene reference still per scene, product and identity preserved, no invented text or price signs.

## Stage 6 — Muse video generation

Follow [../references/muse-video-generation.md](../references/muse-video-generation.md): one inspected clip per scene, handheld UGC camera movement, no morphing.

## Stage 7 — Voiceover

Follow [../references/voiceover-system.md](../references/voiceover-system.md): creator voice profile, natural slightly-fast delivery, exact script text.

## Stage 8 — Captions

Follow [../references/captions-and-editing.md](../references/captions-and-editing.md): accurate, synchronized, readable, safe-zone, burned-in.

## Stage 9 — Video editing

Assemble clips + voiceover + captions + optional subtle SFX + transitions. Export MP4, 9:16, 720p, ~15s.

## Stage 10 — Quality control

Run the full checklist in [../references/quality-control.md](../references/quality-control.md). Regenerate only failed scenes/layers. Write the quality report.

## Stage 11 — Final delivery

Deliver per [final-delivery-checklist.md](final-delivery-checklist.md): MP4, title, caption, hashtags, cover concept, quality report. Never publish automatically.

## Throughout

- Browser-first, no APIs required: [../references/browser-automation.md](../references/browser-automation.md).
- Failures recovered per stage: [../references/error-recovery.md](../references/error-recovery.md).
- Every decision, file, failure, and fix recorded in the job file.
