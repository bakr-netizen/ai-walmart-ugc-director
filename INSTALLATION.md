# Installation

## What you need

- An AI agent that loads Agent Skills (a folder containing `SKILL.md` with YAML frontmatter).
- The agent's own browser, able to open **duck.ai** and **muse.ai**.
- A voice generation tool available in the agent environment (any female American-English creator-style voice).
- A video editing/rendering tool available in the agent environment (anything that can assemble clips, mix voiceover, burn captions, and export MP4 9:16 720p).

No API keys are required by this version of the skill. Duck.ai and Muse are used through the agent's browser.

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
- `references/` with 12 guides
- `workflows/` with 3 files
- `assets/README.md`

Then ask your agent to list or describe the skill. It should recognize **ai-walmart-ugc-director** and its trigger: one Walmart product image plus one creator (Jessica, Karen, Patricia, or Linda).

## First-run creator setup

The four creators need master character references before the first production:

1. Check `assets/` for existing approved master references per creator.
2. If none exist, the agent generates them during initial setup, following [references/character-sheet-system.md](references/character-sheet-system.md): one character sheet per creator (face, hair identity, angles, expressions, outfit references).
3. Store each creator's approved references under `assets/<creator>/` and reuse them for every production. Never regenerate or swap an approved identity mid-series.

Identity lock is strict: a creator's face and hair identity never change between videos, and creators are never blended.

## Run your first production

Send the agent exactly two things:

> [one Walmart product image] Creator: Linda

The agent runs the full pipeline autonomously — analysis, script, scenes, Duck.ai images, Muse clips, voiceover, captions, edit, QC — and delivers the MP4 plus title, caption, hashtags, cover concept, and quality report. Publishing is manual.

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
