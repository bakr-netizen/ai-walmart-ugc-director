# Character Sheet System

**Character Sheet Creation: GENERATE.**
**Identity Lock: STRICT.**

Each creator (Jessica, Karen, Patricia, Linda) owns an independent identity. This file defines how her master references are created once, stored, and enforced on every production.

## When to generate — and the missing-creator rule

- Character Sheets are created during initial setup, before the first production with a creator — not improvised mid-production.
- During a production, the user supplies only the creator name. Retrieve the matching existing Character Sheet and Creator Identity configuration from `assets/<creator>/` and apply it: exact character identity, face and appearance consistency, skin tone, hair, clothing rules, hand appearance, creator visibility settings, Identity Lock: STRICT.
- If approved references exist, reuse them. Never regenerate an approved identity.
- **If the creator does not exist** (no Character Sheet / Creator Identity configuration on file), stop and explain that the Character Sheet must first be created in initial setup before production can start. Never substitute another creator.
- Initial setup generation: if no sheet exists yet, generate the full character sheet, save it, and treat it as locked from that moment.

## What a character sheet contains

Generate and store, per creator:

1. **Master face reference** — front-facing, neutral expression, even lighting, raw smartphone-photo look (not studio glamour).
2. **Angle references** — three-quarter left, three-quarter right, profile.
3. **Expression references** — excited/surprised, smiling, talking mid-sentence, thoughtful — matched to her personality in [creator-profiles.md](creator-profiles.md).
4. **Hair identity reference** — her fixed hairstyle, color, length, and parting, shown clearly. Hair identity is part of the lock.
5. **Full/upper-body reference** — proportions and posture for in-store scenes.
6. **Outfit references** — a small set of everyday outfits. Outfits may vary per production; they are the only visual element allowed to change freely.
7. **Identity card** (`identity.md` in her folder) — written lock: face description, skin tone, hair identity, approximate age range, distinguishing features, hand appearance, clothing rules, creator visibility settings, voice profile summary, personality keywords. Together with the reference images this is the Creator Identity configuration retrieved by name on every production. The written card is the fallback reference when an image tool cannot accept uploads.

## Generation procedure

1. Generate the master face reference first, in the agent's browser image tool (Duck.ai per [duck-ai-image-generation.md](duck-ai-image-generation.md)), using the creator's profile: personality, angle, and speaking style should read in her default expression.
2. Generate every other sheet image from the master face as the identity reference, so all angles and expressions are the same woman.
3. Inspect each image: same face, same hair identity, no extra people, no text, no logos, natural smartphone look. Regenerate any image that drifts.
4. Save approved images under `assets/<creator>/` with clear names (`master-face.png`, `angle-left.png`, `expression-excited.png`, `hair.png`, `body.png`, `outfit-1.png`, …) plus `identity.md`.
5. Record in the production job file which reference set was used.

## Identity lock enforcement

- Every scene image that includes the creator is generated with her master references uploaded as identity input.
- Every video clip of the creator is generated from a scene reference image that already carries her locked identity.
- The voiceover always uses her voice profile from [creator-profiles.md](creator-profiles.md) and [voiceover-system.md](voiceover-system.md).
- Never blend two creators, never borrow another creator's hair, face, or voice, never "improve" or age-shift the face between productions.
- The Quality Inspector ([quality-control.md](quality-control.md)) compares every creator frame against the master face. A drifted face is a failed scene: regenerate that scene only.

## Storage layout

```
assets/
├── jessica/
│   ├── identity.md
│   ├── master-face.png
│   ├── angle-left.png
│   ├── angle-right.png
│   ├── expression-excited.png
│   ├── hair.png
│   ├── body.png
│   └── outfit-1.png
├── karen/     (same structure)
├── patricia/  (same structure)
└── linda/     (same structure)
```

Reference images are local production assets. They are excluded from version control by default (see `.gitignore`); remove those lines only if the owner explicitly wants approved references versioned.

## V3 note

Character sheets, reference assets, voice profiles, and strict identity locks are preserved unchanged in V3 (Golden Rule) and support all V3 systems for all four creators. No creator may inherit another creator's identity or voice.
