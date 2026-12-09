# Creative Intelligence Engines (V3 §3.3, §3.4, §3.7, §3.8, §3.9, §3.14)

V3 adds intelligence on top of the preserved V2 core. **Golden Rule: never remove, weaken, or break an existing V2 feature to implement a V3 improvement.** The two-input system, creator identity locks, product fidelity rules, ZIP-code CTA, and manual publishing are unchanged.

## §3.3 Voice Personality Engine

Each creator maintains an independent, recognizable voice identity (profiles in [voiceover-system.md](voiceover-system.md)). The engine adapts emotional delivery to each scene while the voice identity itself never changes:

- **Excitement** — discovery beats, reveals, the decision moment.
- **Surprise** — the dual-hook opening, unexpected details.
- **Curiosity** — inspection, label reading, comparison.
- **Humor** — self-aware confessions, small physical comedy.
- **Confidence** — verdict lines, the CTA.
- **Natural conversational reactions** — breaths, small laughs, "okay", "look", sentence fragments.

Rules:

- One voice identity per creator across all productions; never blend or borrow another creator's voice.
- Emotion follows the storyboard beat by beat; mark the intended emotion per scene in the job file so generation and QC can check it.
- Jessica's excitement, Karen's steadiness, Patricia's warmth, and Linda's assurance are different instruments — the same emotion is played differently by each creator.
- If a generated take sounds like a different person, or emotionally flat for its beat, regenerate the voiceover (Smart Error Recovery, §3.13).

## §3.4 Scene Consistency Engine

Improve visual continuity across generated scenes. Maintain across every connected scene:

- Creator facial identity.
- Hair and physical appearance.
- Product identity and packaging.
- Outfit consistency within connected scenes.
- Walmart environment.
- Lighting and visual continuity.
- Camera continuity (handheld smartphone UGC language throughout).

**Strict Creator Identity Lock and Product Identity Lock remain active at all times.** Practical enforcement:

- Generate scene stills from the same approved creator references and the same product image; carry the previous approved still forward as a continuity reference where the tool allows.
- Fix one outfit per production (varied between productions, consistent within connected scenes) and record it in the job file.
- Keep one environment logic: same aisle family, same lighting temperature, same shelf dressing style across scenes.
- Inspect stills and clips side by side before assembly; a scene that breaks continuity is regenerated alone, never by rebuilding the production.
- Camera continuity: movement vocabulary (push-in, tilt, pan, whip) stays handheld and motivated; no sudden cinematic glides.

## §3.7 Product-to-Hook Matching Engine

Analyze the product before selecting the creative direction. Match the product's real characteristics and intended use to suitable hooks and storytelling concepts from [viral-chaos-hook-library.md](viral-chaos-hook-library.md).

- Start from the product brief ([product-analysis.md](product-analysis.md)): category, visible features, packaging, colors, intended use as evident from the image.
- Choose hook patterns the product can honestly perform: a demo hook needs a visible function; a scale hook needs visible size cues; a label hook needs readable packaging text; a scarcity hook needs genuinely visible scarcity.
- Reject patterns that would require claims the brief cannot support.
- **Never invent product features, benefits, prices, discounts, specifications, or availability** to make a hook work. If the hook needs a fact the image does not prove, the hook is wrong — pick another.

## §3.8 Dual Hook Synchronization Engine

Generate two coordinated attention-grabbing elements for every opening:

- **Visual Hook:** an unexpected visual event or action in the first frame/second.
- **Audio Hook:** a natural spoken reaction, sentence, or relevant sound, landing inside the first 1.5 seconds.

Synchronize both elements so they hit together and create a stronger opening than either alone: the cart bump lands on "that was NOT planned"; the whip-pan lands on "come back here"; the silent point breaks into "That. That right there."

- Avoid repetitive opening phrases and sounds — check [production-history.md](production-history.md) for recent openers (including overused "Wait" openings) and choose fresh ones.
- The audio hook is written in the creator's voice personality (§3.3); the visual hook is storyboarded explicitly in [scene-planning.md](scene-planning.md).
- QC evaluates hook strength as a synchronized pair, not as separate parts (§3.5).

## §3.9 Product Presentation Intelligence

Improve product presentation while preserving the existing V2 production structure:

- Show the actual product clearly — hero framing at least once, label side to camera.
- Highlight relevant visible details with close-ups and appropriate camera angles.
- Preserve original packaging, logos, colors, and text exactly (Product Identity Lock).
- Use camera movement rather than product morphing; the product is held, turned, placed, or demonstrated as planned — never transformed.
- Avoid unsupported product claims in visuals and words alike: no invented price signs, badges, comparisons, or before/after implications the brief cannot prove.
- Creator visibility stays selective per her configuration: product B-roll carries detail beats; the creator carries reaction and verdict beats.

## §3.14 Autonomous Creative Director

The agent acts as an autonomous creative director throughout production. It must:

- Analyze the product.
- Develop creative concepts (five internal Hook concepts in V4, per [v4-hook-intelligence.md](v4-hook-intelligence.md)).
- Select the most appropriate hook — and the best concept — itself.
- Generate original scripts.
- Direct scenes.
- Maintain creator personality.
- Supervise production quality.
- Make creative decisions independently.
- Deliver the finished production without unnecessary user intervention.

**No manual prompt writing, script writing, scene planning, or intermediate approvals.** The user provides exactly two inputs — one Walmart product image and one creator selection — and receives the finished production. The only permitted questions back to the user are for genuinely unavailable information (an unreliable price/product identity, a missing input, or a creator whose Character Sheet does not exist yet). Optional performance statistics (§3.12) are analyzed only when the user chooses to supply them; they are never requested as a production input.
