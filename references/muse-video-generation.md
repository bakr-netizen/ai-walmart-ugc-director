# Muse Video Generation

Stage 8 of the pipeline. Generate one video clip per storyboard scene, using the **Muse video generation** tool already configured in the agent's own browser, from the approved scene reference images and the storyboard ([scene-planning.md](scene-planning.md)).

## Procedure

1. Open the configured Muse video tool in your browser. Use it as already configured; do not invent URLs, endpoints, or capabilities for it.
2. For each scene in the plan ([scene-planning.md](scene-planning.md)):
   - Upload the approved scene reference image from [duck-ai-image-generation.md](duck-ai-image-generation.md).
   - Prompt for the planned action and **handheld smartphone UGC camera movement**: slight natural shake, push-in, tilt, or pan exactly as planned.
   - Set duration to the planned scene length; vertical 9:16.
   - Generate, download, and inspect the clip before moving on.
3. Save clips scene-numbered (`scene-01.mp4`, `scene-02.mp4`, …) in the production folder and record them in the job file.

## Movement rules

- **Camera movement rather than morphing:** the camera moves; the product and creator do not transform, melt, or change shape.
- Natural micro-movement only: breathing, small gestures, product held steady or demonstrated as planned.
- Avoid unnecessary object movement, floating products, or background elements rearranging themselves.
- Raw smartphone feel: imperfect framing is good; smooth cinematic glides are wrong for this format.

## Preservation rules

- Creator identity (face, skin tone, hair, hand appearance) stays locked to the reference still and her Character Sheet for the whole clip; Identity Lock: STRICT.
- Product appearance (shape, colors, packaging, label) stays identical to the reference still.
- No new text, logos, price signs, people, or duplicate products appear mid-clip.
- Environment stays a believable Walmart-style retail setting.

## Inspection checklist (per clip)

- [ ] Identity stable from first to last frame.
- [ ] Product stable and undistorted.
- [ ] Camera movement matches the plan and reads as handheld phone footage.
- [ ] Duration matches the scene plan closely enough to sync voiceover.
- [ ] No artifacts: warped hands, extra fingers on the product, flickering labels, morphing faces.

A failed clip is regenerated for that scene only, with an improved prompt. Never restart the whole production for one scene. See [error-recovery.md](error-recovery.md).

## V3 consistency (§3.4) and recovery (§3.13)

Clips must preserve scene continuity — creator facial identity, hair/appearance, product identity/packaging, outfit within connected scenes, Walmart environment, lighting, and handheld camera continuity — under Strict Creator Identity Lock and Product Identity Lock. A Muse video-generation failure means regenerating the affected clip only, preserving successful clips. Detail: [creative-intelligence-engines.md](creative-intelligence-engines.md), [quality-learning-engines.md](quality-learning-engines.md).

## V4 integration

Generated scenes pass Stage 10 Video Inspection (Realism Director + Product Interaction Director); defective scenes are repaired or regenerated individually, with product B-roll preferred over unrealistic interaction. Camera behavior follows [v4-camera-director.md](v4-camera-director.md).
