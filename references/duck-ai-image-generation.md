# Duck.ai Image Generation

Stage 7 of the pipeline (Image Generation). Generate one scene reference image per storyboard scene, using **Duck.ai (duck.ai)** in the agent's own browser. These stills are the visual contract for the video stage: identity, product, framing, and environment are fixed here.

## Procedure

1. Open duck.ai in your browser. Use the service as already configured; do not invent URLs, endpoints, or features.
2. For each scene in the plan ([scene-planning.md](scene-planning.md)):
   - Upload the **product reference image** supplied by the user.
   - Upload the **selected creator's master references** when the scene includes her ([character-sheet-system.md](character-sheet-system.md)).
   - Prompt for exactly the planned scene: subject, action/expression, Walmart-style retail surroundings, vertical 9:16 framing, raw smartphone photo look, natural store lighting.
   - Generate, then inspect before moving on.
3. Save each approved still with a scene-numbered name (`scene-01.png`, `scene-02.png`, …) in the production folder and record it in the job file.

Do not ask the user to re-upload the same image repeatedly unless the tool itself requires it. Reuse the supplied product image and the stored creator references across all scenes.

## Product fidelity rules

- Do not redesign the packaging.
- Do not change the product's shape.
- Do not change the product's colors.
- Do not invent logos or labels.
- Do not duplicate the product.
- Do not invent price signs or shelf-tag text.
- Avoid unnecessary object movement or extra props that compete with the product.

The product in every still must be recognizably the exact product from the user's image, matching the fidelity notes in [product-analysis.md](product-analysis.md).

## Creator identity rules

- The creator's face, skin tone, hair identity, and hand appearance match her Character Sheet exactly; clothing follows her clothing rules and the storyboard.
- Expression and outfit follow the scene plan and her profile ([creator-profiles.md](creator-profiles.md)).
- No other people in frame unless the scene plan explicitly calls for background shoppers — and even then, keep them blurred/secondary and never let them resemble another creator.

## Inspection checklist (per still)

- [ ] Correct creator identity (or correctly absent in B-roll).
- [ ] Product shape, colors, packaging, and label preserved.
- [ ] No invented text, logos, or price signs.
- [ ] Walmart-style retail surroundings, believable and generic.
- [ ] Vertical composition with headroom/footroom for captions.
- [ ] Raw smartphone look — not studio, not cinematic.

A still that fails any item is regenerated with an improved prompt before the video stage. See [error-recovery.md](error-recovery.md).

## V3 consistency and presentation (§3.4, §3.9)

Generate stills for scene continuity: same creator identity, hair/appearance, outfit within connected scenes, Walmart environment, and lighting across scenes; product identity and packaging preserved exactly. Frame product presentation beats deliberately — hero framing, visible-detail close-ups, label side to camera — with no unsupported claims, invented text, or price signs. A failed still is retried with an improved prompt (§3.13), preserving successful scenes. Detail: [creative-intelligence-engines.md](creative-intelligence-engines.md).

## V4 integration

Generated images pass Stage 8 Image Inspection (Realism Director + Product Interaction Director) before video generation: identity, product, hands, and continuity errors are repaired per-scene, preserving successful assets.
