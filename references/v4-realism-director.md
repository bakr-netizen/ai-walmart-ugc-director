# System 2 — Realism Director (V4)

## Mission

Reduce AI artifacts and make Creator performances look natural and believable. Inspect every generated scene (image stage and video stage) before it enters the edit. Works with the preserved V3 Scene Consistency Engine ([creative-intelligence-engines.md](creative-intelligence-engines.md)) and feeds [v4-final-quality-gate.md](v4-final-quality-gate.md).

## Inspection checklist

### Face and expression
- Facial identity consistency with the approved character reference.
- Natural expressions; realistic eye movement; natural blinking.
- No facial distortion; no sudden identity changes.

### Body movement
- Natural walking; realistic arm movement; appropriate gestures.
- Natural posture; correct body proportions; no unnatural body deformation.

### Hands
- Correct finger count and structure; natural gripping; realistic pointing.
- Consistent hand position; no fused or distorted fingers.

### Scene continuity
- Same Creator identity; consistent hair and appearance.
- Consistent clothing within connected scenes.
- Consistent Walmart environment, lighting, and visual style.

## Correction workflow

When an issue appears: (1) identify the affected scene, (2) determine the source of the problem, (3) preserve successful generated assets, (4) regenerate or repair only the affected element, (5) inspect the corrected result, (6) continue production only when the scene is acceptable. Do not regenerate the entire video unnecessarily. Simplify the action or fall back to product B-roll when a movement repeatedly fails; record known generation problems in production history ([production-history.md](production-history.md)).
