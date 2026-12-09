# Product Analysis — Automatic Product Intelligence

Stage 1 of the pipeline. Input: the single Walmart product image supplied by the user — one of only two user inputs (creator name + product image). The user is never asked for the product name, price, category, description, target audience, or benefits; all of it is extracted here automatically. Output: a factual product brief that every later stage must obey.

## Automatic product intelligence

After receiving the product image, automatically:

1. **Identify the product** — what the item is.
2. **Read the visible product name** when possible.
3. **Detect the displayed price** when visible.
4. **Analyze the product category.**
5. **Identify visible product features** — size cues, materials, parts, how it appears to be used, quantity/count if printed.
6. **Determine potential target customers** — who this product is for, inferred from the product itself.
7. **Extract selling angles** — the strongest honest reasons to feature it, grounded only in visible facts.
8. **Identify visual opportunities** — demonstrations, close-ups, in-use moments, and shelf/context shots the image suggests.

Also record brand (only when visible), packaging and colors, label layout, and any visible text.

## Missing information rule

- If the price or product identity cannot be reliably determined, ask ONLY for the missing information — one short question about that one item, nothing else.
- Unreadable optional details are not a blocker: proceed with a generic description ("this organizer", "this mug") and no price.
- Never turn a missing detail into a request for the user to supply the brief, concept, hook, script, or scene descriptions. Those are always generated automatically.

## Truth rules (non-negotiable)

- Never invent a price or product specifications. Never invent product facts, discounts, or savings either.
- A price may be used only if it is clearly readable in the image. If the price is blurry, partial, or absent, there is no price.
- Never state a "was" price, a percentage off, or a clearance claim unless the image itself clearly shows it.
- Never guess a brand or product name from a similar-looking product.
- Never claim features that are not visible or printed (capacity, battery life, materials, compatibility).
- If the image shows a shelf tag, read it exactly; if any digit is uncertain, treat the price as unreadable.
- Target customers and selling angles are interpretation, not facts: they guide the creative brief but never become spoken claims unless traceable to visible product facts.

## Fidelity notes for generation stages

Record, for [duck-ai-image-generation.md](duck-ai-image-generation.md) and [muse-video-generation.md](muse-video-generation.md):

- Exact product shape and proportions.
- Exact colors of product and packaging.
- Label/logo placement as seen (to preserve, never to redesign).
- What must NOT appear: invented logos, invented label text, invented price signs, duplicate products.

## Output format

Write the brief into the production job file ([../workflows/production-job-template.md](../workflows/production-job-template.md)). Every field is automatic — extracted from the image, never supplied by the user:

```
PRODUCT BRIEF (all fields automatic)
Product identity:
Name (only if readable):
Brand (only if visible):
Price (only if clearly readable, else: none):
Category:
Visible features:
Packaging & colors:
Potential target customers:
Selling angles:
Visual opportunities:
Fidelity must-preserve:
Fidelity must-not-invent:
Missing info requested from user (only if price/identity unreliable, else: none):
```

Every creative brief, concept, script line, scene prompt, caption, and delivery text is checked against this brief. Anything not in the brief does not get claimed.

## V3 Product-to-Hook Matching (§3.7)

The product brief feeds hook selection: match the product's real characteristics and intended use to suitable hooks and storytelling concepts ([viral-chaos-hook-library.md](viral-chaos-hook-library.md)). Reject hook patterns that require facts the image does not prove. Never invent product features, benefits, prices, discounts, specifications, or availability. Detail: [creative-intelligence-engines.md](creative-intelligence-engines.md).

## V4 claim protection

Analyze category, visible name, brand, packaging, visible features, intended use when reliably established, and presentation opportunities. Never invent product specifications, features, benefits, performance results, discounts, prices, savings, availability, Walmart inventory, customer reviews, or product claims. Only use information supported by the uploaded image or reliable available product information. If a price is not legible or supplied, do not mention a price. Do not fabricate Walmart stock status or imply generated scenes are authentic recorded Walmart footage. Do not suggest official Walmart endorsement.
