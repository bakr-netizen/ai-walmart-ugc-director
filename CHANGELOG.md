# Changelog

All notable changes to the **ai-walmart-ugc-director** skill are documented here.

## [4.0.0] — 2026-12-09

### Added — V4 Professional Production Upgrade (V2 + V3 + V4)

V4 upgrades V3 without rebuilding it. **Golden Rule: never remove, weaken, or break an existing V2 or V3 feature to implement a V4 improvement.** A complete V3 backup was created before modification. Two inputs only, four Creators with strict identity/voice locks, preserved settings (15s, 9:16, 720p, American English, raw smartphone UGC, handheld, Walmart environment, burned-in captions, ZIP-code CTA, final MP4), fixed product-presentation structure, Duck.ai + Muse browser workflow, no intermediate approvals, manual publishing.

- **System 1 AI Hook Intelligence:** new `references/v4-hook-intelligence.md` (five internal concepts, 9-criterion evaluation, regenerate weak hooks within a retry budget, strongest feasible fallback, Visual/Spoken/Optional-Text synchronization; user never selects, concepts never displayed in final delivery) and `references/v4-hook-learning-library.md` (exactly 40 references in 8 categories A–H, each with visual mechanism, psychological trigger, curiosity mechanism, emotional reaction, storytelling structure, product relevance, execution requirements, AI generation difficulties). Supersedes V3's three-concepts step.
- **System 2 Realism Director:** `references/v4-realism-director.md` — face/expression, body, hands, continuity inspection; per-scene correction preserving successful assets.
- **System 3 Cinematic Camera Director:** `references/v4-camera-director.md` — 11 techniques, 7 rules, authentic smartphone behavior.
- **System 4 Advanced Scene Director:** `references/v4-scene-director.md` — purpose/continuity/actions/presentation/reaction timing/camera/transitions/story; fixed presentation order.
- **System 5 Advanced Audio Director:** `references/v4-audio-director.md` — voice identity, emotional delivery, sound design, synchronization.
- **System 6 Advanced Product Interaction Director:** `references/v4-product-interaction.md` — strict preservation, interaction requirements, integrity never-list, B-roll fallback.
- **System 7 Professional Editing Director:** `references/v4-professional-editing.md` — editing/captions/sound/visual requirements within preserved specs.
- **System 8 Final Video Quality Gate:** `references/v4-final-quality-gate.md` — inspect the actual assembled MP4 (A–F), PASS / REPAIR / REGENERATE, failure loop, never deliver known critical failures, never falsely report a pass.
- **Claim protection** strengthened in product analysis: never invent specs/features/benefits/results/discounts/prices/savings/availability/inventory/reviews/claims; price only if legible/supplied; no fabricated stock, authentic-footage implication, or Walmart endorsement suggestion.
- **Workflow** restructured to the 15-stage autonomous pipeline; production memory preserved and extended with camera approaches, known generation problems, successful techniques, QC findings.
- **Strict V4 scope:** only the eight systems; no Creative Diversity Engine, marketing automation, audience targeting, performance strategy, affiliate optimization, extra inputs/approvals, external APIs, or paid services. Existing optional V3 performance capability is preserved unexpanded.
- All V3 files (libraries, engines, production history, compatibility checklist) remain and are linked from SKILL.md.

## [3.0.0] — 2026-12-09

### Added — V3 Upgrade: Intelligence, Creativity & Quality Enhancement

V3 upgrades the preserved V2 core; it is not a replacement or rebuild. **Golden Rule: never remove, weaken, or break an existing V2 feature to implement a V3 improvement.** V2 Core + V3 Intelligence Upgrade = AI Walmart UGC Studio V3. Anything beyond V3 scope is reserved for V4.

- **Input system unchanged:** exactly two inputs — one Walmart product image + one creator selection (Jessica, Karen, Patricia, Linda). No manual prompt writing, script writing, scene planning, or intermediate approvals.
- **§3.1 Viral Chaos Hook Intelligence:** new `references/viral-chaos-hook-library.md` with exactly 40 numbered Viral Chaos / Unexpected Discovery reference hooks (pattern + creator adaptation each). Learning/inspiration resource, NOT mandatory templates; adaptive selection, high creative freedom, original hooks generated per production.
- **§3.2 American UGC Script Intelligence:** new `references/american-ugc-script-library.md` with 12 professional American UGC script examples teaching natural American English, conversational delivery, viral storytelling, curiosity/emotion, natural presentation, authentic reactions, non-aggressive natural CTAs. Originals only, never copy.
- **§3.3 Voice Personality Engine:** independent recognizable voice per creator; emotion (excitement, surprise, curiosity, humor, confidence, natural reactions) adapted per scene; identity consistent.
- **§3.4 Scene Consistency Engine:** facial identity, hair/appearance, product identity/packaging, outfit within connected scenes, Walmart environment, lighting, camera continuity; Strict Creator Identity Lock and Product Identity Lock remain active.
- **§3.5 Strict Quality Control Engine:** completed video inspected on ten criteria (hook strength, creator identity consistency, product accuracy, visual quality, voiceover quality, audio synchronization, caption accuracy, scene continuity, editing quality, CTA correctness); insufficient output rejected and corrected before delivery.
- **§3.6 Anti-Repetition Engine:** production history tracks hooks, scripts/repeated expressions, scene concepts, camera angles, creator reactions, repeated visual patterns; diversity increases across productions.
- **§3.7 Product-to-Hook Matching Engine:** product analyzed before creative direction; real characteristics/intended use matched to hooks; never invent features, benefits, prices, discounts, specifications, or availability.
- **§3.8 Dual Hook Synchronization Engine:** unexpected visual event + natural spoken reaction/sound, synchronized; repetitive opening phrases/sounds avoided.
- **§3.9 Product Presentation Intelligence:** actual product shown clearly, visible details highlighted, packaging/logos/colors/text preserved, appropriate close-ups/angles, no unsupported claims.
- **§3.10 Standard Editing Enhancement:** preserved specs — 9:16, 15-second default, 720p, burned-in captions, natural transitions, fast-paced editing, appropriate sound effects, natural background ambience, American female voiceover.
- **§3.11 Learning & Improvement Engine:** persistent production history (`assets/production-history.md`, format in `references/production-history.md`) recording selected hook, script structure, creator performance, visual quality, production errors, successful improvements, repetition patterns. Reference-based learning, not automatic model fine-tuning.
- **§3.12 Performance Intelligence:** optional; analyzes views, average watch time, audience retention, engagement, and comments only when the user supplies published statistics; absent stats, production continues normally.
- **§3.13 Smart Error Recovery Engine:** Duck.ai failure → retry/improve prompt; Muse video-generation failure → regenerate affected clip; voiceover issue → regenerate; caption issue → correct; editing issue → repair without full rebuild; successful assets preserved.
- **§3.14 Autonomous Creative Director:** agent analyzes, develops concepts, selects hook/concept, generates original scripts, directs scenes, maintains creator personality, supervises quality, decides independently, delivers without unnecessary user intervention.
- New references: `creative-intelligence-engines.md`, `quality-learning-engines.md`, `production-history.md`; new `workflows/v3-compatibility-testing.md` (§6 testing requirements; documentation alone does not complete a feature).
- Preserved V2 pipeline (§5) remains operational: product image analysis, creator selection/identity loading, American English script generation, scene planning, Duck.ai image generation, Muse video generation, voiceover, captions, editing/assembly, quality inspection, final MP4, title/caption/hashtags/cover concept. Browser automation and manual publishing preserved.

### Changed — superseded v1.1.0 behaviors (per V3 blueprint)

- **No intermediate approvals:** v1.1.0's user concept-selection step is superseded by blueprint §2/§3.14. Three creative concepts are still generated internally; the agent now selects the best itself.
- **Muse video generation naming:** blueprint §5/§3.13 names Muse video generation, superseding v1.1.0's Omni Flash naming. `references/omni-flash-video-generation.md` renamed back to `references/muse-video-generation.md`; all links and mentions updated.

## [1.1.0] — 2026-12-08

### Changed — CRITICAL UPDATE: simplified user input

- **Only two user inputs, mandatory:** (1) Creator Name, (2) One Walmart Product Image. The user must NOT be asked to manually provide product name, product price, product category, product description, target audience, product benefits, video concept, hook, voiceover script, or scene descriptions. All other information is automatically extracted, retrieved from existing configuration, or requested only when genuinely unavailable.
- **Automatic product intelligence:** after receiving the image the agent identifies the product, reads the visible name, detects the displayed price, analyzes the category, identifies visible features, determines potential target customers, extracts selling angles, and identifies visual opportunities. If price or identity cannot be reliably determined, it asks ONLY for the missing information. Never invent a price or product specifications.
- **Automatic creator selection:** the user enters the creator name only; the system retrieves the matching existing Character Sheet and Creator Identity configuration and applies exact identity, face/appearance consistency, skin tone, hair, clothing rules, hand appearance, visibility settings, Identity Lock: STRICT. Never substitute another creator. If the creator does not exist, the agent explains that the Character Sheet must first be created.
- **Updated workflow:** Creator Name + Product Image → Product Analysis → Creator Identity Loading → Creative Brief → Three Creative Concepts → concept selection → Voiceover and Storyboard → Image Generation → video generation → Voiceover and Captions → Editing and Assembly → Quality Inspector → Final Video Delivery
- Video generation tool renamed in this version (superseded in 3.0.0 — see below); reference file and all links updated accordingly.
- Creative brief and three creative concepts are generated automatically (concept-selection step superseded in 3.0.0 — see below). Quality control stage renamed **Quality Inspector**.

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
- Browser-first architecture: Duck.ai for scene images, browser video tool for clips, environment voice and editing tools; no API connections required.
- Per-stage error recovery: retry the failed scene only, never restart the whole production, never claim completion without a checked MP4.
- Reference guides for every stage, a complete production runbook, a production job template, and a final delivery checklist.
