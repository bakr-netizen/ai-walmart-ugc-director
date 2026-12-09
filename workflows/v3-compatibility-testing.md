# V3 Compatibility & Testing Checklist (Blueprint §6)

V3 is an upgrade to V2, not a replacement. **Golden Rule: never remove, weaken, or break an existing V2 feature to implement a V3 improvement.** Before considering V3 complete, verify each item below. **No feature should be considered complete merely because its documentation has been written** — production items require a real run with a real product image.

## V2 core still works

- [ ] Two-input system: exactly one Walmart product image + one creator selection (Jessica, Karen, Patricia, or Linda); nothing else requested.
- [ ] No manual prompt writing, script writing, scene planning, or intermediate approvals.
- [ ] Automatic product intelligence from the image; no invented features, benefits, prices, discounts, specifications, or availability.
- [ ] Creator loaded by name from existing Character Sheet + Creator Identity configuration; Identity Lock STRICT; never substituted; missing creator explained, sheet created first.
- [ ] Preserved V2 pipeline runs end to end: product image analysis → creator selection and identity loading → American English script generation → scene planning → Duck.ai image generation → Muse video generation → voiceover generation → caption generation → video editing and assembly → quality inspection → final MP4 production → title, caption, hashtags, and cover concept.
- [ ] Browser automation approach and all working V2 integrations preserved.
- [ ] ZIP-code CTA present and natural; no Telegram/link-in-bio unless explicitly requested.
- [ ] Publishing remains manual.

## Four creators

- [ ] Jessica — energetic & excited — identity, voice, and personality intact.
- [ ] Karen — smart & practical — identity, voice, and personality intact.
- [ ] Patricia — friendly & relatable — identity, voice, and personality intact.
- [ ] Linda — confident & experienced — identity, voice, and personality intact.
- [ ] No creator inherits another creator's identity or voice; character sheets, reference assets, voice profiles, and strict identity locks preserved.

## V3 systems

- [ ] §3.1 Viral Chaos Hook Intelligence: original hook generated from pattern understanding (library = inspiration, not templates); adaptive selection; creator-adapted.
- [ ] §3.2 American UGC Script Intelligence: original script, natural American English, non-aggressive natural CTA; nothing copied from the library.
- [ ] §3.3 Voice Personality Engine: recognizable creator voice; emotion adapted per scene.
- [ ] §3.4 Scene Consistency Engine: face, hair, product, outfit, environment, lighting, camera continuous; both identity locks active.
- [ ] §3.5 Strict Quality Control Engine: all ten criteria inspected on the completed video; insufficient output rejected and corrected before delivery.
- [ ] §3.6 Anti-Repetition Engine: production history consulted before writing; recent hooks/expressions/angles/reactions avoided.
- [ ] §3.7 Product-to-Hook Matching: hook fits the product's real characteristics and intended use; no invented claims.
- [ ] §3.8 Dual Hook Synchronization: visual + audio hook synchronized inside 1.5 seconds; opener not repetitive.
- [ ] §3.9 Product Presentation Intelligence: product shown clearly, visible details highlighted, packaging/logos/colors/text preserved, close-ups appropriate, no unsupported claims.
- [ ] §3.10 Standard Editing Enhancement: 9:16, 15s default, 720p, burned-in captions, natural transitions, fast-paced, appropriate SFX, natural ambience, American female voiceover.
- [ ] §3.11 Learning & Improvement Engine: production history entry written after the production (hook, script structure, creator performance, visual quality, errors, improvements, repetition patterns).
- [ ] §3.12 Performance Intelligence: if the user supplied stats (views, avg watch time, retention, engagement, comments), analyzed and recorded; if not, production proceeded normally.
- [ ] §3.13 Smart Error Recovery: failures repaired per layer (Duck.ai prompt retry, Muse clip regeneration, voiceover regeneration, caption correction, edit repair) with successful assets preserved.
- [ ] §3.14 Autonomous Creative Director: agent analyzed, conceptualized, selected hook/concept, scripted, directed, supervised quality, and delivered without unnecessary user intervention.

## Production verification

- [ ] Complete production workflow tested with a real product image.
- [ ] Hook generation and diversity tested across multiple productions (history shows rotation, not repeats).
- [ ] Product identity preservation verified frame by frame against the supplied image.
- [ ] Scene consistency verified across all scenes.
- [ ] Voiceover and captions verified (words, sync, readability, safe zones).
- [ ] Error recovery tested (at least one induced or real per-layer failure repaired without full rebuild).
- [ ] Final MP4 output verified: file exists, opens, plays start to finish, correct format.
- [ ] Generated files actually exist and can be opened — checked on disk, not assumed.
