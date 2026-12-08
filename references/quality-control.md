# Quality Inspector (Quality Control)

Stage 11 of the pipeline. Inspect the finished video before delivery. Nothing ships unchecked, and nothing is claimed finished unless the actual MP4 exists and has been checked.

## Verification checklist

Watch the full video and verify every item:

- [ ] **Creator identity** — correct creator (never substituted), face, skin tone, hair, and hand appearance matching her Character Sheet in every appearance; clothing within her clothing rules; visibility per her settings; no drift, no blending.
- [ ] **Product appearance** — shape, colors, packaging, and label identical to the user's image in every scene; no duplicates.
- [ ] **No invented claims** — no price, discount, savings, specification, logo, label text, or price sign that was not in the product brief.
- [ ] **Voiceover** — correct words, correct creator voice profile, natural delivery, fully intelligible.
- [ ] **Captions** — accurate, synchronized, readable, inside safe zones, burned in.
- [ ] **Hook** — visual hook in the first frame; audio hook inside 1.5 seconds.
- [ ] **ZIP-code CTA** — present, clearly spoken and captioned, naturally worded.
- [ ] **Aspect ratio** — 9:16 vertical, 720p.
- [ ] **Duration** — approximately 15 seconds.
- [ ] **Technical cleanliness** — no black frames, no broken/frozen scenes, no obvious visual artifacts (warped hands, morphing faces, flickering labels), no audio clipping or dead silence.

## Fix loop

- If a scene fails, regenerate or correct **only that scene** whenever possible: new still ([duck-ai-image-generation.md](duck-ai-image-generation.md)), new clip ([omni-flash-video-generation.md](omni-flash-video-generation.md)), re-edit that segment, re-check.
- If voiceover or captions fail, regenerate that layer only.
- Re-run the full checklist after any fix; a fix must not break sync or duration.
- Record every failure and fix in the production job file.

## Quality report

Write a short report for delivery ([../workflows/final-delivery-checklist.md](../workflows/final-delivery-checklist.md)):

```
QUALITY INSPECTOR REPORT
Creator / identity check:
Product fidelity check:
Claims check (brief-traceable):
Voiceover / captions check:
Hook / CTA check:
Format (9:16, 720p, duration):
Scenes regenerated (which, why):
Known limitations (honest, or "none"):
```

Honest limitations are reported, never hidden. A video with a known defect is either fixed or delivered with the defect stated plainly.
