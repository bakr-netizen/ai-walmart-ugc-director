# Changelog

All notable changes to the **ai-walmart-ugc-director** skill are documented here.

## [1.1.0] — 2026-12-08

### Changed — CRITICAL UPDATE: simplified user input

- **Only two user inputs, mandatory:** (1) Creator Name, (2) One Walmart Product Image. The user must NOT be asked to manually provide product name, product price, product category, product description, target audience, product benefits, video concept, hook, voiceover script, or scene descriptions. All other information is automatically extracted, retrieved from existing configuration, or requested only when genuinely unavailable.
- **Automatic product intelligence:** after receiving the image the agent identifies the product, reads the visible name, detects the displayed price, analyzes the category, identifies visible features, determines potential target customers, extracts selling angles, and identifies visual opportunities. If price or identity cannot be reliably determined, it asks ONLY for the missing information. Never invent a price or product specifications.
- **Automatic creator selection:** the user enters the creator name only; the system retrieves the matching existing Character Sheet and Creator Identity configuration and applies exact identity, face/appearance consistency, skin tone, hair, clothing rules, hand appearance, visibility settings, Identity Lock: STRICT. Never substitute another creator. If the creator does not exist, the agent explains that the Character Sheet must first be created.
- **Updated workflow:** Creator Name + Product Image → Product Analysis → Creator Identity Loading → Creative Brief → Three Creative Concepts → User selects concept → Voiceover and Storyboard → Image Generation → Omni Flash Video Generation → Voiceover and Captions → Editing and Assembly → Quality Inspector → Final Video Delivery
- Video generation is now **Omni Flash** (configured tool in the agent browser); `references/muse-video-generation.md` renamed to `references/omni-flash-video-generation.md` and all links updated.
- Creative brief and three creative concepts are generated automatically; the user only selects a concept. Quality control stage renamed **Quality Inspector**.

## [1.0.0] — 2026-12-08

### Added

- Initial release of the autonomous AI Walmart UGC production director skill.
- Core principle: ONE PRODUCT IMAGE + ONE CREATOR = ONE COMPLETE UGC VIDEO.
- Four locked creator identities: Jessica (viral finds), Karen (smart deals), Patricia (home & family), Linda (hidden clearance), each with personality, speaking style, voice profile, and independent character references.
- Character sheet generation system with strict identity lock; master references generated at initial setup and reused.
- Eleven-stage autonomous pipeline: product analysis, creator selection, script generation, scene planning, Duck.ai image generation, video generation, voiceover, captions, editing, quality control, final delivery. (Superseded by the 1.1.0 workflow above.)
- Production defaults: ~15 seconds, 9:16, 720p, American English, Walmart-style retail environment, raw smartphone UGC, handheld camera, burned-in captions, manual publishing only.
- Truth rules: no invented product facts, prices, discounts, or specifications; price used only when clearly readable in the supplied image.
- ZIP-code comment CTA requirement on every script; no generic follow/like CTAs; no link-in-bio or group references unless explicitly requested.
- Browser-first architecture: Duck.ai for scene images, browser video tool for clips (Omni Flash from 1.1.0), environment voice and editing tools; no API connections required.
- Per-stage error recovery: retry the failed scene only, never restart the whole production, never claim completion without a checked MP4.
- Reference guides for every stage, a complete production runbook, a production job template, and a final delivery checklist.
