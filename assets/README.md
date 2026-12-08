# Assets

This folder holds the creators' master character references — the locked identities used by every production.

## Layout

```
assets/
├── jessica/    # master face, angles, expressions, hair, body, outfits, identity.md
├── karen/
├── patricia/
└── linda/
```

## How assets get here

- On first use of a creator, if her folder has no approved references, the agent generates her character sheet during initial setup and saves it here. See [../references/character-sheet-system.md](../references/character-sheet-system.md).
- Approved references are reused for every later production. They are never regenerated, swapped, or blended between creators.
- Outfit references may be added over time; face and hair identity never change.

## Version control

Reference images are local production assets and are excluded from git by default (see `../.gitignore`). If the owner wants approved references versioned in the repository, remove the `assets/<creator>/` lines from `.gitignore` and commit them deliberately.

Do not store user product images or finished videos here; those belong in per-production folders outside the skill.
