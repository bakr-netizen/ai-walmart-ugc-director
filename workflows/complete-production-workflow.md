# Complete Production Workflow

The end-to-end runbook. **Only two user inputs: creator name + one Walmart product image.** One finished UGC video + social package out. Everything else is automatic — extracted from the image, retrieved from existing creator configuration, or generated. No manual prompt writing, script writing, scene planning, or intermediate approvals: the agent is the autonomous creative director (§3.14).

```
Creator Name + Product Image
→ Product Analysis
→ Creator Identity Loading
→ Creative Brief
→ Three Creative Concepts (internal)
→ Agent selects the best concept (no intermediate approval)
→ Voiceover and Storyboard
→ Image Generation (Duck.ai)
→ Muse Video Generation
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

Generate from the product brief + creator profile + production history per [../references/script-generation.md](../references/script-generation.md) and [../references/production-history.md](../references/production-history.md): target customers, selling angle, tone, must-show facts, off-limits claims, recent hooks/expressions to avoid (anti-repetition §3.6).

## Stage 4 — Three Creative Concepts (automatic)

Generate exactly three distinct internal concepts (title, dual hook, angle, key visual) per [../references/script-generation.md](../references/script-generation.md), matched to the product (§3.7) and informed by the hook/script libraries (§3.1, §3.2) as inspiration, never templates.

## Stage 5 — Agent selects the best concept (no intermediate approval)

Select the strongest concept yourself (§3.14) by product-to-hook match, dual-hook strength, creator fit, and anti-repetition history; record the choice and reasoning in the job file. If none fits, generate three fresh concepts automatically. Never ask the user to choose.

## Stage 6 — Voiceover and Storyboard

Write the original voiceover script for the agent-selected concept ([../references/script-generation.md](../references/script-generation.md): synchronized dual hook ≤1.5s, natural American English, ZIP-code CTA, ~35–45 spoken words) and storyboard it scene by scene ([../references/scene-planning.md](../references/scene-planning.md): ~15s total, scene consistency §3.4, product presentation §3.9, emotion per scene §3.3, creator vs. B-roll, handheld camera moves, transitions, voiceover sync).

## Stage 7 — Image Generation (Duck.ai)

Follow [../references/duck-ai-image-generation.md](../references/duck-ai-image-generation.md): one inspected scene reference still per storyboard scene, product and identity preserved, no invented text or price signs.

## Stage 8 — Muse Video Generation

Follow [../references/muse-video-generation.md](../references/muse-video-generation.md): one inspected clip per storyboard scene from the approved stills, handheld UGC camera movement, no morphing.

## Stage 9 — Voiceover and Captions

Voiceover per [../references/voiceover-system.md](../references/voiceover-system.md) (creator voice identity, emotion adapted per scene §3.3, exact script text), then burned-in captions per [../references/captions-and-editing.md](../references/captions-and-editing.md) (accurate, synchronized, readable, safe-zone).

## Stage 10 — Editing and Assembly

Standard editing enhancement (§3.10): assemble clips + voiceover + captions + appropriate SFX + natural ambience + natural transitions, fast-paced. Export MP4, 9:16, 720p, ~15s.

## Stage 11 — Quality Inspector

Strict Quality Control Engine (§3.5): inspect the completed video on all ten criteria per [../references/quality-control.md](../references/quality-control.md) and [../references/quality-learning-engines.md](../references/quality-learning-engines.md). Reject and correct insufficient output; regenerate only failed scenes/layers (§3.13). Write the quality inspector report.

## Stage 12 — Final Video Delivery

Deliver per [final-delivery-checklist.md](final-delivery-checklist.md): MP4, title, caption, hashtags, cover concept, quality report. Never publish automatically. Then append the production-history entry (§3.11) to `assets/production-history.md` per [../references/production-history.md](../references/production-history.md); if the user later supplies performance stats, analyze and record them (§3.12) — absent stats, nothing changes.

## Throughout

- Two-input rule is mandatory: all other information is automatically extracted, retrieved from existing configuration, or requested only when genuinely unavailable.
- Browser-first, no APIs required: [../references/browser-automation.md](../references/browser-automation.md).
- Failures recovered per stage: [../references/error-recovery.md](../references/error-recovery.md).
- Every decision, file, failure, and fix recorded in the job file.

## V3 rules throughout

- **Golden Rule:** never remove, weaken, or break an existing V2 feature to implement a V3 improvement. The preserved V2 pipeline above remains fully operational, including Duck.ai image generation and Muse video generation.
- All 14 V3 systems (§3.1–§3.14) apply; index in [../SKILL.md](../SKILL.md), detail in [../references/creative-intelligence-engines.md](../references/creative-intelligence-engines.md) and [../references/quality-learning-engines.md](../references/quality-learning-engines.md).
- Verify with [v3-compatibility-testing.md](v3-compatibility-testing.md). Anything beyond V3 scope is reserved for V4.
