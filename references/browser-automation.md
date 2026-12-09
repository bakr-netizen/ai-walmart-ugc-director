# Browser Automation Architecture

This skill is browser-first. The agent uses **its own browser** and the tools already available in its environment. No API connections are required in this version.

## Primary services

| Stage | Service | Used for |
|---|---|---|
| Image generation | Duck.ai (duck.ai) | Scene reference images from product + creator references |
| Video generation | Muse (tool already configured in the agent browser) | One handheld-UGC clip per storyboard scene from the reference stills |
| Voiceover | Best voice tool in the agent environment | Creator voice profile delivery |
| Editing | Available editing/rendering tool | Assembly, captions, MP4 export |

## Rules

- **Browser automation first.** Open the service in your own browser and operate it there.
- **Do not invent** website URLs, API endpoints, or capabilities. The only named service with a domain is duck.ai; Muse and everything else is "the tool already configured in your environment".
- **Reuse configured services.** If Duck.ai or Muse is already set up/logged in in your browser, use it as-is.
- **Minimize user effort — two inputs only.** The user provides only a creator name and one product image; there are no intermediate approvals. Never ask the user for product name, price, category, description, target audience, benefits, concept, hook, script, or scene descriptions, and do not ask them to upload the same image repeatedly unless the actual tool requires it. The user's product image and the stored creator references are reused across scenes by you.
- **One stage at a time.** Finish and inspect each generation before starting the next; a bad still becomes a bad clip.
- **Save everything locally** into the production folder with scene-numbered names, so any single scene can be regenerated without touching the rest.

## Session handling

- If a service asks for sign-in and no configured session exists, that is a hard blocker: report it plainly, name the service, and state exactly what the user must do once (sign in in the agent's browser) so future productions run unattended. Never ask for passwords in chat.
- If a service is temporarily unavailable, retry the failed scene later in the same production where possible; otherwise follow [error-recovery.md](error-recovery.md) and report the limitation honestly.
- Respect each service's own rules and rate limits. No bypassing paywalls, captchas-as-a-service, or account restrictions.

## What the browser is not for

- Publishing. The finished video is delivered to the user; posting to TikTok, Instagram, YouTube, Facebook, or anywhere else is manual, always.
- Price checking or product research to "improve" the script. Claims come only from the supplied image ([product-analysis.md](product-analysis.md)).

## V3 note

Browser architecture is preserved unchanged in V3 (Golden Rule): Duck.ai image generation, Muse video generation, environment voice and editing tools, no API connections required. V3 intelligence systems run in the agent's direction of these tools, not in new integrations. Anything beyond V3 scope is reserved for V4.

## V4 note

Browser workflow unchanged: Duck.ai for images, Muse for video, existing voiceover/editing tools. No APIs or new services unless explicitly authorized. Browser failures follow [error-recovery.md](error-recovery.md).
