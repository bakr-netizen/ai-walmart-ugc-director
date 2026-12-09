# Voiceover System

Stage 9 of the pipeline (Voiceover and Captions). Generate the voiceover from the exact script text ([script-generation.md](script-generation.md)) using the best voice generation tool already available in the agent environment.

## Delivery requirements

- **Female creator-style delivery** — a real shopper talking to her phone.
- **Natural conversational American English.**
- **Slightly fast but fully understandable** pace, fitted to ~15 seconds.
- **Emotion matched to the creator:** excited (Jessica), confident/helpful (Karen), warm/friendly (Patricia), assured (Linda). See [creator-profiles.md](creator-profiles.md).
- **Never** a formal advertisement announcer voice. No radio polish, no corporate read.

## Voice profiles

Keep one consistent voice identity per creator across productions, mirroring the visual identity lock:

| Creator | Voice profile |
|---|---|
| Jessica | Young-adult female, bright, high energy, upward inflection on discoveries |
| Karen | Adult female, steady, clear, trustworthy |
| Patricia | Adult female, warm mid-range, relaxed, smiling |
| Linda | Mature adult female, confident, assured, conversational |

If the environment's voice tool supports saved voices or voice references, save one per creator at first use and reuse it. If it only offers preset voices, pick the closest preset per creator once, record the choice in `assets/<creator>/identity.md`, and reuse that same preset every time.

## Procedure

1. Take the voiceover text verbatim from the job file. Do not paraphrase.
2. Generate with the selected creator's voice profile.
3. Listen/check the result: correct words, natural delivery, duration inside the scene plan's voiceover sync.
4. If duration overruns, first tighten pauses; if still over, shorten the script text (record the change in the job file and regenerate captions from the new text). Never speed the voice into unintelligibility.
5. Save as `voiceover.mp3` (or the tool's native format) in the production folder.

## Failure handling

If voice generation fails, use another available voice tool if one is configured. If none is available, report the limitation plainly in the delivery report — never deliver a silent video while claiming it has voiceover. See [error-recovery.md](error-recovery.md).

## V3 Voice Personality Engine (§3.3)

Each creator keeps an independent, recognizable voice identity across productions. Adapt emotional delivery to each scene — excitement, surprise, curiosity, humor, confidence, natural conversational reactions — without changing the voice identity itself. The same emotion is played differently by Jessica, Karen, Patricia, and Linda. A take that sounds like a different person, or flat for its beat, is regenerated (§3.13). Detail: [creative-intelligence-engines.md](creative-intelligence-engines.md).

## V4 integration

Voiceover is directed by the Advanced Audio Director ([v4-audio-director.md](v4-audio-director.md)): permanent Creator voice identity, scene-matched emotional delivery, synchronized ambient/SFX design, balanced levels, no robotic announcer style.
