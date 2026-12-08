# AI Walmart UGC Director

An autonomous Agent Skill that turns **only two user inputs — a creator name + one Walmart product image** — into one complete, ready-to-post UGC video: creative brief, three concepts, script, storyboard, scene images, video clips, voiceover, captions, and edit included.

> **ONE CREATOR NAME + ONE PRODUCT IMAGE = ONE COMPLETE UGC VIDEO.**

The two-input requirement is mandatory. The user is never asked for the product name, price, category, description, target audience, benefits, video concept, hook, voiceover script, or scene descriptions — all of it is automatically extracted from the image, retrieved from existing creator configuration, or generated. The user's only other interaction is selecting one of three generated creative concepts. Publishing is always manual.

## What it does

Given only a creator name and a product image, the skill directs the agent to:

1. Run automatic product intelligence on the image: identify the product, read the visible name, detect the displayed price, analyze the category, identify visible features, determine potential target customers, extract selling angles, and identify visual opportunities (no invented prices or claims; ask only for genuinely missing price/identity info).
2. Load the named creator's existing Character Sheet and Creator Identity configuration (Identity Lock: STRICT; never substitute another creator — if she does not exist, her Character Sheet must first be created).
3. Generate a creative brief automatically.
4. Generate three creative concepts automatically.
5. Let the user select one concept — their only creative input.
6. Write the voiceover script (hook in the first 1.5 seconds, ZIP-code comment CTA) and storyboard ~15 seconds of scenes.
7. Generate scene reference images on Duck.ai in the agent's own browser.
8. Generate video clips with Omni Flash in the agent's own browser, handheld smartphone UGC style.
9. Generate the creator voiceover and burn in synchronized captions.
10. Edit and assemble everything into one MP4 (9:16, 720p, ~15 seconds).
11. Run the Quality Inspector and regenerate only any failed scene.
12. Deliver the MP4 with a title, social caption, hashtags, cover concept, and quality report.

## Supported creators

| Creator | Angle | Delivery |
|---|---|---|
| **Jessica** | Viral Walmart finds | Energetic, excited, expressive American English |
| **Karen** | Smart shopping deals | Smart, practical, helpful, confident |
| **Patricia** | Home and family finds | Friendly, relatable, warm, natural |
| **Linda** | Hidden clearance finds | Confident, experienced, assured, conversational |

Each creator has a separate identity: consistent face and appearance, skin tone, hair identity, hand appearance, clothing rules, visibility settings, a distinct voice profile, her own personality and speaking style, and independent character reference images. Identities are never mixed and a creator is never substituted. Her Character Sheet and Creator Identity configuration are created once during initial setup and retrieved by name for every later production; if a named creator does not exist, the Character Sheet must first be created.

## Required user inputs — only two (mandatory)

1. **Creator Name:** Jessica, Karen, Patricia, or Linda.
2. **One Walmart Product Image.**

The user must NOT be asked to manually provide: product name, product price, product category, product description, target audience, product benefits, video concept, hook, voiceover script, or scene descriptions. All other information is automatically extracted, retrieved from existing configuration, or requested only when genuinely unavailable (e.g. an unreliable price or product identity). The user also selects one of the three generated creative concepts.

## Example

USER INPUT:
Creator: Linda + [product image]

EXPECTED RESULT:
Three creative concepts to choose from, then a complete 15-second Walmart UGC video and social media package.

## Production workflow

```
Creator Name + Product Image
→ Product Analysis
→ Creator Identity Loading
→ Creative Brief
→ Three Creative Concepts
→ User selects concept
→ Voiceover and Storyboard
→ Image Generation
→ Omni Flash Video Generation
→ Voiceover and Captions
→ Editing and Assembly
→ Quality Inspector
→ Final Video Delivery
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

Send your agent only a creator name and one product image, for example:

> Creator: Linda [product image attached]

The agent loads [SKILL.md](SKILL.md), runs product analysis and creator loading automatically, presents three creative concepts for you to select from, then produces and returns the finished MP4 and social package.

## Browser automation architecture

The skill is browser-first and requires no API connections in this version. The agent uses its own browser and the tools already configured in its environment:

- **Duck.ai** (duck.ai) for scene reference image generation.
- **Omni Flash** (the tool already configured in the agent's browser) for video clip generation.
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
- Only two user inputs (creator name + product image); never ask for product details, audience, benefits, concept, hook, script, or scene descriptions.
- Never mix or substitute creator identities; identity lock is strict. A creator with no Character Sheet must have one created first.
- Never redesign the product, its packaging, shape, or colors; never invent logos, labels, or price signs.
- Always end with a ZIP-code comment CTA; no generic follow/like CTAs.
- Never claim a video is finished unless the MP4 exists and passed the Quality Inspector.
- Never publish automatically.
