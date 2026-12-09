# Installation

## What you need

- An AI agent that loads Agent Skills (a folder containing `SKILL.md` with YAML frontmatter).
- The agent's own browser, able to open **duck.ai**, with the **Muse video generation** tool already configured in it.
- A voice generation tool available in the agent environment (any female American-English creator-style voice).
- A video editing/rendering tool available in the agent environment (anything that can assemble clips, mix voiceover, burn captions, and export MP4 9:16 720p).

No API keys are required by this version of the skill. Duck.ai and Muse video generation are used through the agent's browser.

## Install from GitHub

```bash
git clone https://github.com/bakr-netizen/ai-walmart-ugc-director.git
```

Move or symlink the cloned `ai-walmart-ugc-director/` folder into the directory your agent loads skills from, so the path ends with:

```
<skills-directory>/ai-walmart-ugc-director/SKILL.md
```

## Install from ZIP

1. Download `ai-walmart-ugc-director-skill.zip`.
2. Extract it. You get one folder: `ai-walmart-ugc-director/`.
3. Move that folder into your agent's skills directory, keeping the structure intact (`SKILL.md` at the folder root, `references/`, `workflows/`, and `assets/` beside it).

## Verify the installation

Confirm all of these exist inside the skill folder:

- `SKILL.md` (with `name: ai-walmart-ugc-director` in its YAML frontmatter)
- `references/` with 26 guides (17 V2/V3 + 9 V4) (including the 40-hook viral chaos library, American UGC script library, V3 engine references, and production-history format)
- `workflows/` with 4 files (including the V3 compatibility & testing checklist)
- `assets/README.md` and `assets/production-history.md` (empty learning log template)

Then ask your agent to list or describe the skill. It should recognize **ai-walmart-ugc-director** and its trigger: only two inputs — a creator name (Jessica, Karen, Patricia, or Linda) plus one Walmart product image.

## First-run creator setup

The four creators need an existing Character Sheet and Creator Identity configuration before the first production — during production the user supplies only the creator name and the system retrieves her configuration automatically. If a named creator does not exist, the agent explains that the Character Sheet must first be created; it never substitutes another creator.

1. Check `assets/` for existing approved master references per creator.
2. If none exist, create them during this initial setup, following [references/character-sheet-system.md](references/character-sheet-system.md): one character sheet per creator (face, skin tone, hair identity, hand appearance, clothing rules, visibility settings, angles, expressions, outfit references).
3. Store each creator's approved references under `assets/<creator>/` and reuse them for every production. Never regenerate or swap an approved identity mid-series.

Identity Lock is STRICT: a creator's identity never changes between videos, and creators are never blended or substituted.

## Run your first production

Send the agent ONLY TWO inputs — a creator name and one Walmart product image. Do not add product name, price, category, description, target audience, benefits, concept, hook, script, or scene descriptions; all of that is automatic.

> Creator: Linda [one Walmart product image]

The agent runs automatic product intelligence and creator identity loading, generates five internal Hook concepts, evaluates them, and selects the strongest itself — no intermediate approvals. It then produces the dual-hook script and storyboard, Duck.ai images, Muse video clips, voiceover and captions, editing and assembly, and the Strict Quality Control pass — and delivers the MP4 plus title, caption, hashtags, cover concept, and quality report, recording the production in history for learning. Publishing is manual.

## Uploading this repository to GitHub yourself

If you received the ZIP and want your own GitHub copy:

1. Create a new empty repository on GitHub named `ai-walmart-ugc-director` (do not initialize it with a README).
2. Extract the ZIP and open a terminal in the extracted `ai-walmart-ugc-director/` folder.
3. Run:

```bash
git init
git add .
git commit -m "Add ai-walmart-ugc-director skill"
git branch -M main
git remote add origin https://github.com/<your-username>/ai-walmart-ugc-director.git
git push -u origin main
```

4. Refresh the repository page and confirm `SKILL.md`, `references/`, `workflows/`, and `assets/` are all present.

## V4 note

Version 4.0.0 adds eight production systems (Hook Intelligence with a 40-reference learning library, Realism, Camera, Scene, Audio, Product Interaction, Professional Editing, Final Video Quality Gate) on the preserved V2 + V3 foundation. No new tools, APIs, subscriptions, or user inputs are required: Duck.ai images + Muse video through the agent browser, two inputs only, manual publishing.
