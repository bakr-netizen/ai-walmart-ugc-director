# AI Walmart UGC Director — V4

An autonomous Agent Skill (AI Walmart UGC Studio V4 — Professional Production Upgrade, V2 + V3 + V4) that turns **only two user inputs — one Walmart product image + one Creator selection** — into one complete 15-second vertical UGC video: AI Hook Intelligence (five internal concepts), realism/camera/scene/audio/product-interaction direction, Duck.ai images, Muse video, voiceover, burned-in captions, professional editing, Final Video Quality Gate on the actual MP4, and production-history learning included.

V4 is a professional production upgrade on the preserved V2 + V3 foundation — not a rebuild. **Golden Rule: never remove, weaken, or break an existing V2 or V3 feature to implement a V4 improvement.** The result must look like authentic American Walmart UGC filmed by a real shopper on a smartphone, never a cinematic commercial.

> **ONE CREATOR NAME + ONE PRODUCT IMAGE = ONE COMPLETE UGC VIDEO.**

The two-input requirement is mandatory. The user is never asked for the product name, price, category, description, target audience, benefits, video concept, hook, voiceover script, or scene descriptions — all of it is automatically extracted from the image, retrieved from existing creator configuration, or generated. There are no intermediate approvals: no manual prompt writing, script writing, or scene planning — the agent is the autonomous creative director. Publishing is always manual.

## What it does

Given only a creator name and a product image, the skill directs the agent to:

1. Run automatic product intelligence on the image: identify the product, read the visible name, detect the displayed price, analyze the category, identify visible features, determine potential target customers, extract selling angles, and identify visual opportunities (no invented prices or claims; ask only for genuinely missing price/identity info).
2. Load the named creator's existing Character Sheet and Creator Identity configuration (Identity Lock: STRICT; never substitute another creator — if she does not exist, her Character Sheet must first be created).
3. Generate a creative brief automatically.
4. Generate five genuinely different Hook concepts internally, evaluate them on 9 criteria, and select the strongest itself (no intermediate approval; concepts never shown to the user).
5. Match a viral chaos dual hook to the product and write an original American UGC script (hook inside 1.5 seconds, natural ZIP-code CTA).
6. Storyboard ~15 seconds of scenes with scene consistency planned in.
7. Generate scene reference images on Duck.ai in the agent's own browser.
8. Generate video clips with Muse video generation in the agent's own browser, handheld smartphone UGC style.
9. Generate the creator voiceover (voice personality, emotion per scene) and burn in synchronized captions.
10. Edit and assemble everything into one MP4 (9:16, 720p, ~15 seconds, fast-paced, natural transitions/SFX/ambience).
11. Run the Strict Quality Control Engine (ten criteria); reject and correct insufficient output, regenerating only failed layers.
12. Deliver the MP4 with a title, social caption, hashtags, cover concept, and quality report — then record the production in history for anti-repetition and learning.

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

The user must NOT be asked to manually provide: product name, product price, product category, product description, target audience, product benefits, video concept, hook, voiceover script, or scene descriptions. All other information is automatically extracted, retrieved from existing configuration, or requested only when genuinely unavailable (e.g. an unreliable price or product identity). There are no intermediate approvals; the agent selects concepts and hooks itself.

## Example

USER INPUT:
Creator: Linda + [product image]

EXPECTED RESULT:
A complete 15-second Walmart UGC video and social media package, produced autonomously with no intermediate approvals.

## Production workflow

```
Creator Name + Product Image
→ Product Analysis
→ Creator Identity Loading
→ Creative Brief
→ Five Internal Hook Concepts (agent selects)
→ Agent selects the best concept (no intermediate approval)
→ Voiceover and Storyboard
→ Image Generation (Duck.ai)
→ Muse Video Generation
→ Voiceover and Captions
→ Editing and Assembly
→ Quality Inspector (Strict Quality Control Engine)
→ Final Video Delivery
→ Production History entry (learning)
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

The agent loads [SKILL.md](SKILL.md), runs product analysis and creator loading automatically, develops and selects concepts itself, then produces and returns the finished MP4 and social package — no intermediate approvals.

## Browser automation architecture

The skill is browser-first and requires no API connections in this version. The agent uses its own browser and the tools already configured in its environment:

- **Duck.ai** (duck.ai) for scene reference image generation.
- **Muse video generation** (the Muse video tool already configured in the agent's browser) for video clip generation.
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
├── references/               # per-stage guides, hook/script libraries, V3 engines
├── workflows/                # runbook, job template, delivery + V3 testing checklists
└── assets/                   # creator master references + production-history log
```

## Rules that never bend

- Never invent product facts, prices, discounts, savings, or specifications.
- Only two user inputs (creator name + product image); never ask for product details, audience, benefits, concept, hook, script, or scene descriptions.
- Never mix or substitute creator identities; identity lock is strict. A creator with no Character Sheet must have one created first.
- Never redesign the product, its packaging, shape, or colors; never invent logos, labels, or price signs.
- Always end with a ZIP-code comment CTA; no generic follow/like CTAs.
- Never claim a video is finished unless the MP4 exists and passed the Quality Inspector.
- Never publish automatically.

## V3 intelligence systems

Fourteen systems (§3.1–§3.14) upgrade creativity, consistency, quality, and learning on the preserved V2 core: Viral Chaos Hook Intelligence (40-hook library, inspiration not templates), American UGC Script Intelligence, Voice Personality Engine, Scene Consistency Engine, Strict Quality Control Engine (ten criteria, reject-and-correct), Anti-Repetition Engine, Product-to-Hook Matching, Dual Hook Synchronization, Product Presentation Intelligence, Standard Editing Enhancement, Learning & Improvement Engine (persistent production history; reference-based learning, not fine-tuning), Performance Intelligence (optional, only with user-supplied stats), Smart Error Recovery, and Autonomous Creative Director. Full index in [SKILL.md](SKILL.md); verification in [workflows/v3-compatibility-testing.md](workflows/v3-compatibility-testing.md). V4 adds the eight professional production systems documented below.

## V4 systems

1. AI Hook Intelligence — [references/v4-hook-intelligence.md](references/v4-hook-intelligence.md) + 40-reference learning library in 8 categories: [references/v4-hook-learning-library.md](references/v4-hook-learning-library.md)
2. Realism Director — [references/v4-realism-director.md](references/v4-realism-director.md)
3. Cinematic Camera Director — [references/v4-camera-director.md](references/v4-camera-director.md)
4. Advanced Scene Director — [references/v4-scene-director.md](references/v4-scene-director.md)
5. Advanced Audio Director — [references/v4-audio-director.md](references/v4-audio-director.md)
6. Advanced Product Interaction Director — [references/v4-product-interaction.md](references/v4-product-interaction.md)
7. Professional Editing Director — [references/v4-professional-editing.md](references/v4-professional-editing.md)
8. Final Video Quality Gate (PASS / REPAIR / REGENERATE on the actual MP4) — [references/v4-final-quality-gate.md](references/v4-final-quality-gate.md)

All V2 + V3 features, libraries, engines, and production memory remain operational. V4 scope is strictly these eight systems — no Creative Diversity Engine, marketing automation, audience targeting, performance strategy, affiliate optimization, extra inputs, approval stages, external APIs, or paid services.
