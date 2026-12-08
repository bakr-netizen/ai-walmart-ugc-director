# Changelog

All notable changes to the **ai-walmart-ugc-director** skill are documented here.

## [1.0.0] — 2026-12-08

### Added

- Initial release of the autonomous AI Walmart UGC production director skill.
- Core principle: ONE PRODUCT IMAGE + ONE CREATOR = ONE COMPLETE UGC VIDEO.
- Four locked creator identities: Jessica (viral finds), Karen (smart deals), Patricia (home & family), Linda (hidden clearance), each with personality, speaking style, voice profile, and independent character references.
- Character sheet generation system with strict identity lock; master references generated at initial setup and reused.
- Eleven-stage autonomous pipeline: product analysis, creator selection, script generation, scene planning, Duck.ai image generation, Muse video generation, voiceover, captions, editing, quality control, final delivery.
- Production defaults: ~15 seconds, 9:16, 720p, American English, Walmart-style retail environment, raw smartphone UGC, handheld camera, burned-in captions, manual publishing only.
- Truth rules: no invented product facts, prices, discounts, or specifications; price used only when clearly readable in the supplied image.
- ZIP-code comment CTA requirement on every script; no generic follow/like CTAs; no link-in-bio or group references unless explicitly requested.
- Browser-first architecture: Duck.ai for scene images, Muse for video clips, environment voice and editing tools; no API connections required.
- Per-stage error recovery: retry the failed scene only, never restart the whole production, never claim completion without a checked MP4.
- Reference guides for every stage, a complete production runbook, a production job template, and a final delivery checklist.
