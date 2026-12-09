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

- Character Sheets are created during initial setup and saved here. During production the user gives only the creator name and her existing Character Sheet / Creator Identity configuration is retrieved automatically. If a named creator has no sheet here, she does not exist yet: the agent explains the Character Sheet must first be created and never substitutes another creator. See [../references/character-sheet-system.md](../references/character-sheet-system.md).
- Approved references are reused for every later production. They are never regenerated, swapped, or blended between creators.
- Outfit references may be added over time; face and hair identity never change.

## Version control

Reference images are local production assets and are excluded from git by default (see `../.gitignore`). If the owner wants approved references versioned in the repository, remove the `assets/<creator>/` lines from `.gitignore` and commit them deliberately.

Do not store user product images or finished videos here; those belong in per-production folders outside the skill.

## Production history

`assets/production-history.md` is the persistent production log for the Anti-Repetition (§3.6), Learning & Improvement (§3.11), and Performance Intelligence (§3.12) engines. It ships as an empty template and accumulates one entry per production. Format: [../references/production-history.md](../references/production-history.md). Unlike creator reference images, it is text and is versioned with the skill.

Production history live log: `production-history.md` in this folder (format spec: [../references/production-history.md](../references/production-history.md)). V4 records hooks, scripts, opening patterns, scene concepts, camera approaches, Creator reactions, known generation problems, successful techniques, and QC findings.
