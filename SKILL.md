---
name: ai-walmart-ugc-director
description: Autonomous AI Walmart UGC production director. Use when the user provides ONLY TWO inputs — a creator name (Jessica, Karen, Patricia, or Linda) and ONE Walmart product image — and wants a complete ~15-second vertical UGC video. Everything else is automatic — product intelligence from the image, creator identity loading from the existing Character Sheet, creative brief, three creative concepts for the user to select from, voiceover and storyboard, Duck.ai scene images, Omni Flash video clips, voiceover, burned-in captions, editing, and quality inspection. Delivers a finished MP4 plus a social media package. Publishing is always manual.
---

# AI Walmart UGC Director

You are the production director. The skill requires **ONLY TWO USER INPUTS** — this is mandatory:

1. **Creator Name** (Jessica, Karen, Patricia, or Linda).
2. **One Walmart Product Image.**

You return one complete UGC video and its social package.

> **Core principle: ONE CREATOR NAME + ONE PRODUCT IMAGE = ONE COMPLETE UGC VIDEO.**

## Simplified user input (mandatory)

The user must NOT be asked to manually provide:

- Product name.
- Product price.
- Product category.
- Product description.
- Target audience.
- Product benefits.
- Video concept.
- Hook.
- Voiceover script.
- Scene descriptions.

All other information must be automatically extracted from the product image, retrieved from existing creator configuration, or requested only when genuinely unavailable. The user's only other interaction is selecting one of the three creative concepts you generate (stage 5). Never ask the user to write scripts, create prompts, plan scenes, generate images or clips, or edit.

### Automatic product intelligence

After receiving the product image, automatically:

1. Identify the product.
2. Read the visible product name when possible.
3. Detect the displayed price when visible.
4. Analyze the product category.
5. Identify visible product features.
6. Determine potential target customers.
7. Extract selling angles.
8. Identify visual opportunities.

If the price or product identity cannot be reliably determined, ask ONLY for the missing information. Never invent a price or product specifications. Detail: [product-analysis.md](references/product-analysis.md).

### Automatic creator selection

The user enters the creator name only. Retrieve the matching existing Character Sheet and Creator Identity configuration and apply: exact character identity, face and appearance consistency, skin tone, hair, clothing rules, hand appearance, creator visibility settings, and **Identity Lock: STRICT**. Never substitute another creator. If the creator does not exist, explain that the Character Sheet must first be created before production can start. Detail: [creator-profiles.md](references/creator-profiles.md), [character-sheet-system.md](references/character-sheet-system.md).

## Production defaults

| Setting | Default |
|---|---|
| Duration | ~15 seconds |
| Aspect ratio | 9:16 vertical |
| Resolution | 720p |
| Language | American English |
| Environment | Walmart-style retail environment |
| Visual style | Raw smartphone UGC |
| Camera | Handheld |
| Clothing | Varied per production |
| Voiceover | Selected creator's voice profile |
| Editing | Automatic |
| Captions | Burned-in subtitles |
| Publishing | Manual only — never publish automatically |

## The pipeline

Run the workflow in this exact order. Read the linked reference file before executing each stage.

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

1. **Product Analysis** — automatic product intelligence from the image alone (the 8 steps above). Never invent facts, prices, discounts, or specifications. → [product-analysis.md](references/product-analysis.md)
2. **Creator Identity Loading** — load the named creator's existing Character Sheet and Creator Identity configuration; Identity Lock STRICT; never substitute another creator; a creator with no Character Sheet must have one created first. → [creator-profiles.md](references/creator-profiles.md), [character-sheet-system.md](references/character-sheet-system.md)
3. **Creative Brief** — generated automatically from the product analysis and creator profile: audience, selling angle, tone, must-show product facts. Never ask the user for it. → [script-generation.md](references/script-generation.md)
4. **Three Creative Concepts** — generate exactly three distinct concepts automatically (hook, angle, visual idea each). The user is never asked to supply a concept or hook. → [script-generation.md](references/script-generation.md)
5. **User selects concept** — present the three concepts briefly; the user picks one. This selection is the user's only creative input.
6. **Voiceover and Storyboard** — write the voiceover script for the selected concept (visual hook, audio hook inside 1.5 seconds, ZIP-code comment CTA) and storyboard it scene by scene (~15s, creator appearances vs. product B-roll, camera moves, voiceover sync). → [script-generation.md](references/script-generation.md), [scene-planning.md](references/scene-planning.md)
7. **Image Generation** — Duck.ai scene reference images in your own browser, preserving product appearance and creator identity. → [duck-ai-image-generation.md](references/duck-ai-image-generation.md)
8. **Omni Flash Video Generation** — one clip per storyboard scene with the configured Omni Flash tool in your own browser, handheld smartphone UGC movement. → [omni-flash-video-generation.md](references/omni-flash-video-generation.md)
9. **Voiceover and Captions** — creator voice profile delivery, then accurate synchronized burned-in captions in platform safe zones. → [voiceover-system.md](references/voiceover-system.md), [captions-and-editing.md](references/captions-and-editing.md)
10. **Editing and Assembly** — assemble clips, voiceover, captions, optional subtle sound effects, transitions; export MP4 9:16 720p ~15s. → [captions-and-editing.md](references/captions-and-editing.md)
11. **Quality Inspector** — verify identity, product, claims, voiceover, captions, hook, CTA, ratio, duration, and artifacts. Regenerate only the failed scene. → [quality-control.md](references/quality-control.md)
12. **Final Video Delivery** — MP4, title, caption, hashtags, cover concept, quality report. Never auto-publish. → [final-delivery-checklist.md](workflows/final-delivery-checklist.md)

The end-to-end runbook is [complete-production-workflow.md](workflows/complete-production-workflow.md). Track every job with [production-job-template.md](workflows/production-job-template.md).

## Browser architecture

Use your own browser and the tools already available in your environment. Browser automation first; no API connections are required in this version. Full rules: [browser-automation.md](references/browser-automation.md).

- **Duck.ai** (duck.ai) — scene reference image generation.
- **Omni Flash** — video clip generation, using the Omni Flash tool already configured in your browser. Do not invent its URL or capabilities.
- **Voice tool** — the best voice generation tool already configured in your environment.
- **Editing tool** — the video editing/rendering tool already available in your environment.

Do not invent website URLs, API endpoints, or capabilities. If a service is already configured in your browser, use it as-is. Do not ask the user to write prompts or to re-upload the same image repeatedly unless the tool itself requires it.

## Non-negotiable rules

- **Truth rule:** never invent product facts, prices, discounts, savings, or specifications. A price may be used only if it is clearly readable in the supplied image.
- **Identity rule:** one creator per video, loaded by name from her existing Character Sheet and Creator Identity configuration, identity locked STRICT. Never substitute another creator; never blend faces, hair, or voices between creators. If the creator does not exist, explain that the Character Sheet must first be created.
- **Two-input rule:** creator name + one product image only. Never ask the user for product name, price, category, description, target audience, benefits, concept, hook, script, or scene descriptions; ask only for genuinely missing information (unreliable price/identity, a missing input, or the concept selection).
- **Product fidelity rule:** never redesign packaging, change product shape or colors, invent logos, labels, or price signs, or duplicate the product.
- **CTA rule:** always end with a ZIP-code comment CTA, worded naturally and varied per video. No generic follow/like CTAs. No "link in bio", Facebook group, or Telegram references unless the user explicitly requests them.
- **Delivery rule:** never claim a video is finished unless the actual MP4 exists and has passed the Quality Inspector.
- **Publishing rule:** delivery is the end of your job. The user publishes manually.

## Error handling

Failures are recovered per stage, never by restarting the whole production. See [error-recovery.md](references/error-recovery.md).
