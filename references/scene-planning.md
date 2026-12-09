# Storyboard / Scene Planning

Stage 6 of the pipeline (Voiceover and Storyboard), alongside the script in [script-generation.md](script-generation.md). Input: product brief, loaded creator identity, the agent-selected concept, and its voiceover script. Scene descriptions are generated automatically — never ask the user for them. Output: a scene-by-scene storyboard totaling ~15 seconds, ready for image generation and Muse video generation.

## Decide for every scene

- **Duration** — seconds, summing to approximately 15.
- **Type** — creator appearance or product B-roll.
- **Visual content** — exactly what is in frame: creator action/expression, product position, Walmart-style retail surroundings.
- **Camera movement** — handheld smartphone moves only: slight shake, push-in, tilt down to product, pan across shelf, close-up drift. No cinematic crane/drone language.
- **Transition** — hard cut by default (raw UGC); simple whip or zoom cut only when it serves the hook.
- **Voiceover sync** — which script words play over this scene, word-timed to the action.

## Structure that works

A reliable default shape (adapt to the product, keep the total ~15s):

1. **Hook scene (0–2s)** — creator + product close to lens, strong expression, audio hook lands.
2. **Discovery/context scene (2–5s)** — creator in the aisle or product on shelf; where she found it.
3. **Demonstration B-roll (5–10s)** — product in use, hands only, the visible benefit in action.
4. **Reaction/payoff scene (10–13s)** — creator reacts or shows the result.
5. **CTA scene (13–15s)** — creator to camera, ZIP-code CTA delivered with eye contact.

The creator appears selectively. B-roll carries product detail; the creator carries trust and personality. She must appear at least in the hook and the CTA.

## Rules

- Raw smartphone UGC look throughout: vertical 9:16 framing, natural store lighting, slight handheld imperfection.
- Walmart-style retail environment: aisles, shelves, endcaps, carts — generic retail surroundings, no invented signage text, no invented price signs.
- One product, exactly as analyzed. No duplicates, no variants, no redesigned packaging.
- Clothing follows the creator's clothing rules and may vary per production within them; identity (face, skin tone, hair, hand appearance) never does. Creator appearances follow her visibility settings.
- Every scene must be generatable as one still reference image ([duck-ai-image-generation.md](duck-ai-image-generation.md)) and one short clip ([muse-video-generation.md](muse-video-generation.md)). If a scene needs complex multi-step action, split it.
- Movement comes from the camera, not from the product morphing or transforming.

## Output format

Write into the production job file, one block per scene:

```
STORYBOARD / SCENE PLAN (total ~15s)
Scene 1 | 0.0–2.0s | creator | visual: ... | camera: ... | transition: cut | VO: "..."
Scene 2 | 2.0–5.0s | b-roll  | visual: ... | camera: ... | transition: cut | VO: "..."
...
```

This plan is the contract for image generation, video generation, voiceover timing, and QC. Deviations are recorded in the job file, not improvised silently.

## V3 scene consistency (§3.4) and presentation (§3.9)

Storyboard for continuity from the start: creator facial identity, hair/appearance, product identity/packaging, outfit consistency within connected scenes, Walmart environment, lighting and visual continuity, and camera continuity. Strict Creator Identity Lock and Product Identity Lock remain active. Plan the dual-hook opening explicitly (§3.8) and product presentation beats (§3.9): hero framing, visible-detail close-ups, label side to camera, no unsupported claims. Mark the intended voice emotion per scene for the Voice Personality Engine (§3.3). Detail: [creative-intelligence-engines.md](creative-intelligence-engines.md).

## V4 integration

Scene planning is directed by the Advanced Scene Director ([v4-scene-director.md](v4-scene-director.md)) with camera choices from the Cinematic Camera Director ([v4-camera-director.md](v4-camera-director.md)): every scene contributes to Hook, product presentation, or CTA; fixed presentation order preserved; reaction timing, transitions, and story progression planned explicitly.
