# Art direction comparison: consumer mobile discovery

## Context

A mobile app helps a user decide what to eat tonight and move to a real order. The primary task is a quick decision, not a preference-management dashboard.

## Visual Context Profile

- Product mode: Persuade plus Experience
- Audience: broad consumer audience with short attention and varied accessibility needs
- Session: occasional short decision
- Density: sparse at entry, richer after a recommendation
- Trust and risk: low to moderate; price, availability and delivery claims must be real
- Brand: warm and confident
- Content: food imagery, short copy, selection controls and recommendation evidence
- Device: touch-first mobile
- Differentiation: warm recommendation experience without generic orange gradients

## Candidate directions

### A — Warm editorial

Aspect-ratio-bounded food photography separated cleanly from a solid low-chroma warm ground, readable editorial display + UI sans, aligned price/ETA metadata and one restrained action accent.

### B — Playful expressive

Characterful display type, selective high-chroma badges, motion-heavy card stacks and custom illustrations competing around food photos.

### C — Neutral product utility

Cool compact list rows, dense filter chrome and minimal photography, optimized for repeat reordering rather than tonight's appetite-led choice.

## Selection

Choose A because deciding what to eat benefits from appetizing, natural-color photography paired with calm, legible decision evidence (total price, delivery window, dietary notes) on the same first viewport. Reject B because saturated stickers, multi-hue badges and card-flip motion compete with real food colors and slow quick comparison. Reject C because stripping visual appetite cues makes first-time evening discovery feel like an inventory table.

## Visual Grammar Contract

- Type: warm editorial display role for the recommendation prompt (`3–4` clear type tiers total) plus highly readable UI sans and `tabular-nums` for prices, fees and delivery minutes.
- Grid & layout: single-column touch-first flow where hero photography uses a bounded aspect ratio (`4:3` or `16:10`) so dish name, real total/delivery window and primary action stay visible above the fold—never full-screen photo overlays that push decision terms off-screen.
- Color: start candidate comparison with exact [personal-color-preferences](../references/personal-color-preferences.md) tokens when no brand palette exists (for example, Scheme C `#fefeff` + `#f1e5dc` warm neutral ground with `#d1eaf8` / `#bbe2f7` soft selection accents, or Scheme B `#F9EDEB` cream ground with one chosen primary accent and deep warm-charcoal ink companions; document a brand exception if an existing restaurant brand mandates another hue). Avoid generic saturated orange-red gradients, and never place white text over busy food photos via murky dark scrims.
- Shape & component grammar: comfortable `10–14px` media/card corners (optically concentric when padded); capsules reserved strictly for 2–4 bounded dietary/craving filter chips, while price, ETA and rating sit as clean inline text (`¥38 · 25–35 min`) rather than five colored pills per dish. One filled primary CTA for ordering the chosen dish; quiet text/outlined controls for `换一批` or adjusting filters.
- Surface: calm flat or softly stepped surfaces separated by spacing and subtle hairlines; no glassmorphism blur over food photography.
- Imagery: authentic dish photography in neutral framing so food color stays accurate; purposeful empty/error state guidance without filler cartoons.
- Motion: short spatial transitions for sheet/selection feedback, zero auto-carousel or hover/scroll bounce, with `prefers-reduced-motion` fallback.

## Stress cases

Review long restaurant names, missing imagery, unavailable items, price uncertainty, error recovery, large text, screen readers and narrow widths.
