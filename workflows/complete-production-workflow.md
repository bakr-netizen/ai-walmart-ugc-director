# Complete Production Workflow

The end-to-end runbook. **Only two user inputs: creator name + one Walmart product image.** One finished UGC video + social package out. Everything else is automatic — extracted from the image, retrieved from existing creator configuration, or generated. The user's only other interaction is selecting one of three generated creative concepts.

```
Creator Name + Product Image
→ Product Analysis
→ Creator Identity Loading
→ Creative Brief
→ Three Creative Concepts
→ User selects concept
→ Voiceover and Storyboard
→ Image Generation
→ Omni Flash Video Generation
→ Voiceover and Captions
→ Editing and Assembly
→ Quality Inspector
→ Final Video Delivery
```

## Before you start

- [ ] Creator name received (one of the two inputs).
- [ ] One Walmart product image received (the other input).
- [ ] Nothing else requested from the user — never ask for product name, price, category, description, target audience, product benefits, video concept, hook, voiceover script, or scene descriptions.
- [ ] Production folder created; job file opened from [production-job-template.md](production-job-template.md).

## Stage 1 — Product Analysis (automatic product intelligence)

Follow [../references/product-analysis.md](../references/product-analysis.md): identify the product, read the visible name, detect the displayed price, analyze category, identify visible features, determine potential target customers, extract selling angles, identify visual opportunities. Write the product brief into the job file. If price or identity cannot be reliably determined, ask ONLY for that missing information. Never invent a price or specifications.

## Stage 2 — Creator Identity Loading

Retrieve the named creator's existing Character Sheet and Creator Identity configuration ([../references/creator-profiles.md](../references/creator-profiles.md), [../references/character-sheet-system.md](../references/character-sheet-system.md)). Apply exact identity, face/appearance consistency, skin tone, hair, clothing rules, hand appearance, visibility settings; Identity Lock: STRICT. Never substitute another creator. If the creator does not exist, stop and explain the Character Sheet must first be created.

## Stage 3 — Creative Brief (automatic)

Generate from the product brief + creator profile per [../references/script-generation.md](../references/script-generation.md): target customers, selling angle, tone, must-show facts, off-limits claims.

## Stage 4 — Three Creative Concepts (automatic)

Generate exactly three distinct concepts (title, hook, angle, key visual) per [../references/script-generation.md](../references/script-generation.md).

## Stage 5 — User selects concept

Present the three concepts briefly; record the user's selection in the job file. If none fits, generate three fresh concepts automatically.

## Stage 6 — Voiceover and Storyboard

Write the voiceover script for the selected concept ([../references/script-generation.md](../references/script-generation.md): visual hook, audio hook ≤1.5s, ZIP-code CTA, ~35–45 spoken words) and storyboard it scene by scene ([../references/scene-planning.md](../references/scene-planning.md): ~15s total, creator vs. B-roll, handheld camera moves, transitions, voiceover sync).

## Stage 7 — Image Generation (Duck.ai)

Follow [../references/duck-ai-image-generation.md](../references/duck-ai-image-generation.md): one inspected scene reference still per storyboard scene, product and identity preserved, no invented text or price signs.

## Stage 8 — Omni Flash Video Generation

Follow [../references/omni-flash-video-generation.md](../references/omni-flash-video-generation.md): one inspected clip per storyboard scene from the approved stills, handheld UGC camera movement, no morphing.

## Stage 9 — Voiceover and Captions

Voiceover per [../references/voiceover-system.md](../references/voiceover-system.md) (creator voice profile, exact script text), then burned-in captions per [../references/captions-and-editing.md](../references/captions-and-editing.md) (accurate, synchronized, readable, safe-zone).

## Stage 10 — Editing and Assembly

Assemble clips + voiceover + captions + optional subtle SFX + transitions. Export MP4, 9:16, 720p, ~15s.

## Stage 11 — Quality Inspector

Run the full checklist in [../references/quality-control.md](../references/quality-control.md). Regenerate only failed scenes/layers. Write the quality inspector report.

## Stage 12 — Final Video Delivery

Deliver per [final-delivery-checklist.md](final-delivery-checklist.md): MP4, title, caption, hashtags, cover concept, quality report. Never publish automatically.

## Throughout

- Two-input rule is mandatory: all other information is automatically extracted, retrieved from existing configuration, or requested only when genuinely unavailable.
- Browser-first, no APIs required: [../references/browser-automation.md](../references/browser-automation.md).
- Failures recovered per stage: [../references/error-recovery.md](../references/error-recovery.md).
- Every decision, file, failure, and fix recorded in the job file.
