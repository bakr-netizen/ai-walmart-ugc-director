# Error Recovery

Robust per-stage recovery. The principle: **fix the failed unit, never restart the whole production unnecessarily, and never claim success that did not happen.**

## Image generation fails (Duck.ai)

- Retry with an improved prompt: simplify the scene, restate product fidelity and identity requirements, reduce background complexity.
- Preserve the original product reference and creator references on every retry.
- If identity keeps drifting, strengthen the reference set (add angle/expression references) before retrying again.
- After repeated failures on one scene, simplify that scene in the plan (e.g., B-roll instead of creator close-up), record the change in the job file, and continue.

## Video generation fails (Muse)

- Retry the failed scene only, with an improved motion prompt: less movement, camera-led motion, clearer action.
- If the clip morphs the product or face, reduce requested motion further — a near-static handheld clip beats a distorted one.
- Do not restart the entire project for one scene; approved clips stay approved.

## Voiceover fails

- Use another available voice tool if one is configured, keeping the creator's voice profile.
- If no voice tool is available, report the limitation plainly in the delivery report. Never deliver a silent video described as having voiceover.

## Editing fails

- Attempt another available rendering method or tool in the environment.
- Simplify the edit (hard cuts, fewer effects) before giving up on a render.
- Verify the exported file plays; a corrupt export is a failed edit, not a deliverable.

## Service unavailable / sign-in required

- Name the exact service and blocker in the report.
- If sign-in is required and no session is configured, tell the user the one action needed (sign in once in the agent's browser). Never ask for credentials in chat.
- Complete every stage that does not depend on the blocked service, so work resumes instantly once unblocked.

## Missing inputs

- No product image or no creator selected: ask once, briefly, for the missing input. These are the only routine questions allowed.
- Unreadable product details are not a blocker: proceed with generic description and no price, per [product-analysis.md](product-analysis.md).

## Honesty rule

Never claim a video is finished unless the actual MP4 exists and has been checked against [quality-control.md](quality-control.md). Partial results are reported as partial, with the exact stage that failed and what was tried.
