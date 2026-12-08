# Creative Brief, Three Concepts, and Script Generation

Stages 3–6 of the pipeline. Inputs: the automatic product brief ([product-analysis.md](product-analysis.md)) and the loaded creator identity ([creator-profiles.md](creator-profiles.md)). The user supplies none of this — never ask the user for a video concept, hook, voiceover script, target audience, or product benefits. All of it is generated automatically here; the user's only creative act is selecting one of three concepts.

## Stage 3 — Creative Brief (automatic)

Generate the brief from the product analysis and creator profile: potential target customers, chosen selling angle, tone matched to the creator, must-show visible product facts, visual opportunities to exploit, and claims that are off-limits (anything not in the product brief).

## Stage 4 — Three Creative Concepts (automatic)

Generate exactly three distinct concepts from the creative brief. Each concept is short: a working title, the hook (first-frame visual + first spoken line), the angle/story thread, and the key visual moment. The three must genuinely differ (e.g. discovery, demonstration, problem/solution) — not one idea reworded three times. Every concept obeys the truth rules: no invented price, discount, or specification.

## Stage 5 — User selects concept

Present the three concepts briefly and let the user pick one. Do not proceed to the full script until a concept is selected, and do not ask the user to write or fix a concept — if none fits, generate three fresh ones automatically.

## Stage 6 — Voiceover script (for the selected concept)

Output: a ~15-second American-English voiceover script, timed to the storyboard ([scene-planning.md](scene-planning.md)).

## Required elements

1. **Strong visual hook** — the first frame must stop the scroll: creator reaction, product close to lens, or the product already in use. The visual hook is defined here and executed in [scene-planning.md](scene-planning.md).
2. **Audio hook in the first 1.5 seconds** — the first spoken words create curiosity or name the benefit immediately. No greetings, no "hey guys", no slow build-up.
3. **Natural voiceover** — short, spoken American English in the creator's personality and speaking style. It must sound like a real shopper talking to her phone, never like an advertisement announcer.
4. **Product storytelling** — one clear thread: discovery → what it does → why it matters, using only facts from the product brief.
5. **ZIP-code comment CTA** — always. Invite viewers to comment their ZIP code, worded naturally and varied per video. Example:

   > "Drop your ZIP code in the comments and I'll help you check your local Walmart!"

   Vary the wording every production ("Comment your ZIP and I'll check if your store has it", "Tell me your ZIP code and I'll look at your Walmart", …) while keeping the mechanic identical.

## Hard rules

- No generic follow/like CTAs ("follow for more", "like this video").
- No "link in bio", Facebook group, or Telegram references unless the user explicitly requests them for that production.
- Avoid repeatedly starting scripts with "Wait". Vary openers across productions.
- No invented prices, discounts, savings, specifications, or claims. A price appears only if the product brief recorded it as clearly readable.
- No fake urgency or scarcity ("selling out fast", "today only") unless the image itself proves it.
- Keep total spoken length inside ~15 seconds at a slightly fast, natural pace — roughly 35–45 words. If it does not fit, cut words, not speed.

## Creator voice in the script

- **Jessica:** excited discovery energy, expressive reactions.
- **Karen:** practical reasoning, confident recommendation.
- **Patricia:** warm everyday-life framing.
- **Linda:** assured insider guidance.

Same structure, four different women. If the script could be read by any creator unchanged, rewrite it until it sounds like the selected one.

## Output format

Write into the production job file:

```
CREATIVE BRIEF (automatic)
Target customers:
Selling angle:
Tone / creator fit:
Must-show visible facts:

THREE CREATIVE CONCEPTS (automatic)
Concept 1 (title / hook / angle / key visual):
Concept 2:
Concept 3:
Selected by user:

SCRIPT (selected concept)
Visual hook (first frame):
Audio hook (0–1.5s):
Voiceover (full text):
ZIP-code CTA (exact wording):
Estimated spoken duration:
Facts used (each traceable to the product brief):
```

The voiceover text is the single source for [voiceover-system.md](voiceover-system.md) and for captions in [captions-and-editing.md](captions-and-editing.md). Do not paraphrase it later.
