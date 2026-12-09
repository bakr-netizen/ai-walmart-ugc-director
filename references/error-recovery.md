# Error Recovery

Robust per-stage recovery. The principle: **fix the failed unit, never restart the whole production unnecessarily, and never claim success that did not happen.**

## Image generation fails (Duck.ai)

- Retry with an improved prompt: simplify the scene, restate product fidelity and identity requirements, reduce background complexity.
- Preserve the original product reference and creator references on every retry.
- If identity keeps drifting, strengthen the reference set (add angle/expression references) before retrying again.
- After repeated failures on one scene, simplify that scene in the plan (e.g., B-roll instead of creator close-up), record the change in the job file, and continue.

## Video generation fails (Muse video generation)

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

## Missing inputs / missing creator

- The skill requires ONLY TWO user inputs: creator name and one Walmart product image. If one is missing, ask once, briefly, for that input only.
- Never ask the user to manually provide product name, price, category, description, target audience, product benefits, video concept, hook, voiceover script, or scene descriptions — all are generated automatically.
- If the price or product identity cannot be reliably determined from the image, ask ONLY for that missing information. Never invent a price or product specifications.
- Other unreadable product details are not a blocker: proceed with generic description and no price, per [product-analysis.md](product-analysis.md).
- If the named creator does not exist (no Character Sheet / Creator Identity configuration), explain that the Character Sheet must first be created before production can start. Never substitute another creator.
- Concept selection (stage 5) is the agent's own decision as autonomous creative director (§3.14); there are no intermediate approvals. If no concept fits, generate three fresh ones automatically — never ask the user to choose.

## Honesty rule

Never claim a video is finished unless the actual MP4 exists and has been checked by the Quality Inspector ([quality-control.md](quality-control.md)). Partial results are reported as partial, with the exact stage that failed and what was tried.

## V3 Smart Error Recovery Engine (§3.13)

Automatically identify and repair production failures per affected layer, preserving successful assets: Duck.ai image failure → retry and improve the affected prompt; Muse video-generation failure → regenerate the affected clip; voiceover issue → regenerate the voiceover; caption issue → correct the affected captions; editing issue → repair the edit without unnecessarily rebuilding the entire video. Record failures and fixes in the job file and [production-history.md](production-history.md) for the Learning Engine (§3.11). Detail: [quality-learning-engines.md](quality-learning-engines.md).

## V4 integration

Recovery covers browser, image-generation, video-generation, voiceover, caption, editing, file-export, corrupted-output, identity-inconsistency, and product-distortion failures: identify the exact failure, retry the affected operation, preserve successful work, respect a reasonable retry limit, avoid repeating identical failed prompts, change approach when necessary, verify every recovered asset. Report unavailable tools honestly; never invent completed assets or claim an export that did not happen.
