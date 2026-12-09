# Production History — Format Spec (V3 §3.6, §3.11, §3.12)

The persistent record that powers the **Anti-Repetition Engine** (§3.6), the **Learning & Improvement Engine** (§3.11), and **Performance Intelligence** (§3.12).

- **Live log location:** `assets/production-history.md` inside the skill folder (template shipped with the skill; entries accumulate there across productions).
- **When to read:** before creative brief / concept generation on every production — check recent hooks, expressions, scene concepts, camera angles, creator reactions, and visual patterns, especially for the same creator and product category.
- **When to write:** after each completed production (delivered or rejected at QC), append one entry. Never rewrite or delete past entries; corrections are appended as notes.
- **Nature:** reference-based learning and production memory, not automatic model fine-tuning.

## Entry format

```markdown
## <YYYY-MM-DD> — <Creator> — <product short name>
- Product category:
- Hook pattern family: (from viral-chaos-hook-library.md, e.g. "bottom-shelf crouch")
- Visual hook:
- Audio hook (exact opening line):
- Script structure: (beats, e.g. discovery → visible detail → decision → ZIP CTA)
- Repeated expressions used: (phrases to rest next time)
- Scene concepts:
- Camera angles:
- Creator reactions:
- Visual patterns:
- Creator performance: (identity stability, voice quality, reaction beats)
- Visual quality: (pass / issues)
- Production errors: (stage, failure, fix)
- Successful improvements:
- Repetition patterns noticed:
- QC result: (pass / rejected-then-corrected, criteria involved)
- Performance stats (only if user supplied): views / avg watch time / retention / engagement / comments + takeaway
```

## Rules

- One entry per production, appended in chronological order.
- Record what actually happened, including failures and rejected outputs — the learning value is in the errors.
- Performance fields stay empty unless the user supplies published statistics; empty stats never block production.
- Before choosing a hook, concept, opener, or CTA wording, scan at least the most recent entries for the same creator; rotate away from recent pattern families and expressions.
- The history contains production metadata only — no user product images, no finished videos, no personal data.
