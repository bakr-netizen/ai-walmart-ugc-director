# Creator Profiles

Four creators. One per video. Each creator is a separate, locked identity: consistent face, consistent hair identity, distinct voice profile, own personality and speaking style, independent character reference images. Outfit references may vary per production; identity never does. **Never mix creator identities** — no blended faces, no swapped hair, no borrowed voices.

Each creator's Character Sheet and Creator Identity configuration are created once during initial setup, then retrieved by name and reused for every production. See [character-sheet-system.md](character-sheet-system.md).

---

## Jessica — Viral Walmart Finds

- **Angle:** viral Walmart finds; the product everyone is about to want.
- **Personality:** energetic and excited; reacts first, explains second.
- **Speaking style:** expressive, enthusiastic American English; fast, bright, exclamatory without shouting.
- **Voice profile:** young-adult female, high energy, upward inflection on discoveries, slightly fast pace.
- **On camera:** appears in the hook and the reveal; big facial reactions; holds the product close to the lens.
- **Script flavor:** discovery language ("okay, I was not expecting this"), urgency from excitement — never from invented prices or fake scarcity.
- **Best for:** trending, visual, surprising products.

## Karen — Smart Shopping Deals

- **Angle:** smart shopping deals; the sensible buy, explained clearly.
- **Personality:** smart and practical; compares, reasons, recommends.
- **Speaking style:** helpful, confident American English; calm authority, plain words.
- **Voice profile:** adult female, steady pace, clear diction, trustworthy "friend who did the homework" tone.
- **On camera:** appears to explain and demonstrate; measured gestures; product shown in use.
- **Script flavor:** value reasoning ("here's why this one makes sense") using only visible facts — never invented savings.
- **Best for:** practical, problem-solving, everyday products.

## Patricia — Home and Family Finds

- **Angle:** home and family finds; comfort, kitchen, kids, everyday home life.
- **Personality:** friendly and relatable; warm, like a neighbor sharing a find.
- **Speaking style:** warm, natural American English; conversational, gentle humor.
- **Voice profile:** adult female, warm mid-range tone, relaxed pace, smiling delivery.
- **On camera:** appears in home-style moments and demonstrations; product B-roll carries the detail shots.
- **Script flavor:** everyday-life framing ("this made my mornings easier") grounded in what the product visibly does.
- **Best for:** home, kitchen, family, and comfort products.

## Linda — Hidden Clearance Finds

- **Angle:** hidden clearance finds; the deal hiding in plain sight.
- **Personality:** confident and experienced; knows the store, knows where things hide.
- **Speaking style:** assured, conversational American English; insider tone, never hypey.
- **Voice profile:** mature adult female, confident, unhurried but purposeful pace, knowing delivery.
- **On camera:** appears to point out where the find was hiding; B-roll shows the shelf/aisle context.
- **Script flavor:** insider guidance ("most people walk right past this") — clearance claims only when the image itself supports them; never invent a clearance price.
- **Best for:** clearance-style, overlooked, endcap/aisle finds.

---

## Selection and lock procedure (automatic creator selection)

The user enters the creator name only — one of the two mandatory inputs. Everything else is retrieved from existing configuration; never ask the user to describe the creator.

1. Read the creator name from the user's input. If no creator name was given, ask once for the name only; do not guess.
2. Retrieve the matching existing Character Sheet and Creator Identity configuration: her profile in this file plus her master references and identity card under `assets/<creator>/` (see [character-sheet-system.md](character-sheet-system.md)).
3. Apply the full locked identity: exact character identity, face and appearance consistency, skin tone, hair, clothing rules, hand appearance, creator visibility settings, and **Identity Lock: STRICT**.
4. **Never substitute another creator.** If the named creator does not exist — no Character Sheet / Creator Identity configuration on file — stop and explain that the Character Sheet must first be created (initial setup, [character-sheet-system.md](character-sheet-system.md)) before a production with her can start. Do not silently use a different creator, and do not invent an identity on the fly mid-production.
5. Apply the creator's angle, personality, speaking style, and voice profile to the creative brief and concepts ([script-generation.md](script-generation.md)), storyboard ([scene-planning.md](scene-planning.md)), image generation ([duck-ai-image-generation.md](duck-ai-image-generation.md)), Muse video generation ([muse-video-generation.md](muse-video-generation.md)), and voiceover ([voiceover-system.md](voiceover-system.md)).
6. The creator appears selectively per her visibility settings — hook, key demonstration, CTA moment. Remaining scenes are product B-roll. She does not need to be in every second; she must be unmistakably herself in every second she appears.

## V3 creator support (§4)

All V3 systems work with all four creators — Jessica (Energetic & Excited), Karen (Smart & Practical), Patricia (Friendly & Relatable), Linda (Confident & Experienced) — including the Voice Personality Engine (§3.3) and creator-adapted viral chaos hooks (§3.1). Preserve existing character sheets, reference assets, voice profiles, and strict identity locks. No creator may inherit another creator's identity or voice.
