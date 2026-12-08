# Product Analysis

Stage 1 of the pipeline. Input: the single Walmart product image supplied by the user. Output: a factual product brief that every later stage must obey.

## Extract from the image

- **Product category** — what kind of product this is.
- **Product name** — only when readable in the image.
- **Brand** — only when visible in the image.
- **Packaging and colors** — box/bottle shape, dominant colors, label layout, any visible text.
- **Visible characteristics** — size cues, materials, parts, how it appears to be used, quantity/count if printed.
- **Price** — only if clearly readable in the image. If the price is blurry, partial, or absent, there is no price.

## Truth rules (non-negotiable)

- Never invent product facts, prices, discounts, savings, or specifications.
- Never state a "was" price, a percentage off, or a clearance claim unless the image itself clearly shows it.
- Never guess a brand or product name from a similar-looking product. Unreadable means unnamed: describe it generically ("this organizer", "this mug").
- Never claim features that are not visible or printed (capacity, battery life, materials, compatibility).
- If the image shows a shelf tag, read it exactly; if any digit is uncertain, treat the price as unreadable.

## Fidelity notes for generation stages

Record, for [duck-ai-image-generation.md](duck-ai-image-generation.md) and [muse-video-generation.md](muse-video-generation.md):

- Exact product shape and proportions.
- Exact colors of product and packaging.
- Label/logo placement as seen (to preserve, never to redesign).
- What must NOT appear: invented logos, invented label text, invented price signs, duplicate products.

## Output format

Write the brief into the production job file ([../workflows/production-job-template.md](../workflows/production-job-template.md)):

```
PRODUCT BRIEF
Category:
Name (only if readable):
Brand (only if visible):
Packaging & colors:
Visible characteristics:
Price (only if clearly readable, else: none):
Fidelity must-preserve:
Fidelity must-not-invent:
```

Every script line, scene prompt, caption, and delivery text is checked against this brief. Anything not in the brief does not get claimed.
