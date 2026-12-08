# AI Walmart UGC Director

An autonomous Agent Skill that turns **one Walmart product image + one selected AI creator** into one complete, ready-to-post UGC video — script, scene images, video clips, voiceover, captions, and edit included.

> **ONE PRODUCT IMAGE + ONE CREATOR = ONE COMPLETE UGC VIDEO.**

The user never writes scripts, creates prompts, plans scenes, generates media, edits clips, or approves intermediate stages. The agent directs the entire production and delivers the finished package. Publishing is always manual.

## What it does

Given a product photo and a creator name, the skill directs the agent to:

1. Analyze the product image (only what is actually visible — no invented prices or claims).
2. Load the selected creator's locked identity and master references.
3. Write a short American-English UGC script with a hook in the first 1.5 seconds and a ZIP-code comment CTA.
4. Plan ~15 seconds of scenes: selective creator appearances plus product B-roll.
5. Generate scene reference images on Duck.ai in the agent's own browser.
6. Generate video clips on Muse in the agent's own browser, handheld smartphone UGC style.
7. Generate the creator voiceover with the best voice tool in the agent's environment.
8. Burn in synchronized captions.
9. Edit everything into one MP4 (9:16, 720p, ~15 seconds).
10. Run quality control and regenerate only any failed scene.
11. Deliver the MP4 with a title, social caption, hashtags, cover concept, and quality report.

## Supported creators

| Creator | Angle | Delivery |
|---|---|---|
| **Jessica** | Viral Walmart finds | Energetic, excited, expressive American English |
| **Karen** | Smart shopping deals | Smart, practical, helpful, confident |
| **Patricia** | Home and family finds | Friendly, relatable, warm, natural |
| **Linda** | Hidden clearance finds | Confident, experienced, assured, conversational |

Each creator has a separate identity: consistent face, consistent hair identity, a distinct voice profile, her own personality and speaking style, and independent character reference images. Outfits may vary per production. Identities are never mixed. Master character references are generated once during initial setup (if they do not already exist) and reused for every later production.

## Required user inputs

Exactly two:

1. **One Walmart product image.**
2. **One creator name:** Jessica, Karen, Patricia, or Linda.

Nothing else. No script, no prompts, no scene plan, no approvals.

## Example

USER INPUT:
Product image + Creator: Linda.

EXPECTED RESULT:
Complete 15-second Walmart UGC video and social media package.

## Production workflow

```
Product image + Creator
  → 1  Product analysis        (visible facts only, never invented)
  → 2  Creator selection       (identity lock: STRICT)
  → 3  Script generation       (hook ≤1.5s, ZIP-code CTA)
  → 4  Scene planning          (~15s, creator + B-roll)
  → 5  Duck.ai images          (scene references, browser)
  → 6  Muse video clips        (handheld UGC, browser)
  → 7  Voiceover               (creator voice profile)
  → 8  Captions                (burned-in, synchronized)
  → 9  Editing                 (MP4 9:16 720p ~15s)
  → 10 Quality control         (regenerate failed scenes only)
  → 11 Final delivery          (MP4 + social package, manual publish)
```

## Output specifications

- **Video:** MP4, 9:16 vertical, 720p, approximately 15 seconds, raw smartphone UGC look, handheld camera, Walmart-style retail environment, burned-in captions, creator voiceover in American English.
- **Social package:** video title, posting caption, hashtags, cover/thumbnail concept, production quality report.
- **Publishing:** manual only. The skill never posts on the user's behalf.

## Installation

Copy this folder into your agent's skills directory (the folder that contains `SKILL.md` is the skill root), or clone the repository:

```bash
git clone https://github.com/bakr-netizen/ai-walmart-ugc-director.git
```

Then place/symlink `ai-walmart-ugc-director/` where your agent loads skills from. Full instructions, including first-run creator setup, are in [INSTALLATION.md](INSTALLATION.md).

## How to run

Send your agent one product image and one creator name, for example:

> [product image attached] Creator: Linda

The agent loads [SKILL.md](SKILL.md), follows the pipeline autonomously, and returns the finished MP4 and social package.

## Browser automation architecture

The skill is browser-first and requires no API connections in this version. The agent uses its own browser and the tools already configured in its environment:

- **Duck.ai** (duck.ai) for scene reference image generation.
- **Muse** (muse.ai) for video clip generation.
- The best **voice generation tool** available in the agent environment.
- The available **video editing/rendering tool** for assembly and export.

The skill forbids inventing URLs, endpoints, or capabilities, and forbids making the user re-upload the same image repeatedly unless a tool requires it. Details: [references/browser-automation.md](references/browser-automation.md).

## Repository layout

```
ai-walmart-ugc-director/
├── SKILL.md                  # main entry point
├── README.md
├── INSTALLATION.md
├── CHANGELOG.md
├── references/               # per-stage operational guides
├── workflows/                # runbook, job template, delivery checklist
└── assets/                   # creator master references live here
```

## Rules that never bend

- Never invent product facts, prices, discounts, savings, or specifications.
- Never mix creator identities; identity lock is strict.
- Never redesign the product, its packaging, shape, or colors; never invent logos, labels, or price signs.
- Always end with a ZIP-code comment CTA; no generic follow/like CTAs.
- Never claim a video is finished unless the MP4 exists and passed QC.
- Never publish automatically.
