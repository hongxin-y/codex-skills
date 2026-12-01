# Color strategy and semantic tokens

Color supports hierarchy, brand character, feedback and accessibility; it cannot replace task design.

## Derive from context

Consider audience, product positioning, environment, content density, existing brand and platform conventions. Do not claim that an industry universally requires a particular color.

When the palette is open, read [personal-color-preferences](personal-color-preferences.md) and include all three exact schemes in the candidate comparison. Preserve the selected scheme's fixed hex values. Add functional companions separately when contrast, status or focus requires them.

## Token layers

Primitive tokens: neutral scales, hue ramps and fixed source tokens.
Semantic tokens: `canvas`, `surface` (`surface-1`, `surface-2`, `surface-overlay`), `text` (`primary`, `secondary`, `muted`, `on-accent`), `border` (`subtle`, `strong`), `primary`, `success`, `warning`, `danger`, `info` and `focus`.
Component tokens: button, input, table, card, badge and navigation states mapped to semantic roles rather than raw hex values.

Reuse existing project tokens where possible. Avoid raw hex values scattered across components.

## Universal color ergonomics and harmony

### 1. Surface luminance ladder and quiet grounds

- Keep 80%+ of the viewport in low-chroma, perceptually quiet grounds so content and actions carry the signal.
- Use 2–3 deliberate surface steps (`canvas` → `surface-1` primary task area → `surface-2` subtle grouping/inset, plus `surface-overlay` for floating layers) instead of inventing a distinct tint for every nested box.
- Avoid maximum-glare 21:1 pairings (`#000000` ink on `#FFFFFF` canvas, or `#FFFFFF` ink on `#000000` void) in long-session reading or operational tools. Prefer deep charcoal/slate ink on a soft neutral ground in light mode, and stepped dark charcoal surfaces with off-white ink in dark mode to prevent halation while clearing WCAG AA with margin.
- Avoid dropping stark dark "islands" inside a bright page (or bright white slabs inside a dark workspace) unless media preview or canvas isolation requires it; repeated high-luminance jumps increase eye adaptation fatigue.

### 2. Area–chroma inverse budget

- Scale chroma inversely with rendered area: large backgrounds and containers stay near-neutral or softly tinted; medium grouping or selected states use low-chroma tonal washes; high-chroma solid fills belong only to compact focal actions, active markers or critical alerts.
- Avoid placing two high-chroma hues of similar lightness side by side (edge vibration / chromostereopsis).
- Within one action scope, do not let decorative badges, banners or secondary buttons match the chroma weight of the primary action.

### 3. Undertone cohesion for neutrals and companions

- Align neutral inks, subtle borders, dividers and muted metadata with the dominant ground's temperature: warm stone/taupe companions for warm cream, sand or blush surfaces; cool slate/steel companions for cool blue, grey or lavender surfaces. Mixing dead neutral `#808080` or clashing undertones across adjacent surfaces makes boundaries look muddy.
- When adding functional companions around fixed brand or personal preference tokens, keep the fixed tokens untouched and derive separate ink, border, hover, selected and focus companions that harmonize in undertone and pass contrast on every target surface.

### 4. Semantic status weight calibration

- Keep `success`, `warning`, `danger` and `info` unmistakable and independent from decorative or brand hues, always paired with text, icon or shape cues.
- Match visual intensity to urgency and repetition: in multi-row tables or queues, render routine states (`Active`, `Completed`, `Synced`) with quiet cues (status dot + primary/secondary ink, or soft tonal fill + deep semantic ink); reserve high-chroma solid fills or prominent banners for blocking errors, SLA breaches or destructive confirmations.

### 5. Monotonic interactive state progression

- Progress `rest → hover → pressed → selected` monotonically through predictable surface lightness or border shifts rather than sudden hue changes.
- Give `focus-visible` a dedicated, unmistakable indicator (`≥ 3:1` against adjacent colors; use an inner/outer contrast offset when controls appear over varied surfaces).
- Express `disabled` with explicit muted surface/ink tokens rather than container-wide `opacity`, which muddies borders and leaks background colors.

## Workflow

Choose a palette architecture with [color-strategy-catalog](color-strategy-catalog.md), establish the quiet surface ladder and undertone-matched inks, then assign restrained accent and independent status roles. Define hover, pressed, selected, disabled and focus states in both light and dark contexts where relevant, and verify foreground/background combinations against [visual-comfort](visual-comfort.md).

OKLCH or LCH is helpful for keeping perceived lightness and chroma consistent across hues and state steps, though not mandatory.

## Accessibility

WCAG 2.2 AA generally requires at least 4.5:1 contrast for ordinary text and 3:1 for qualifying large text. Applicable non-text UI indicators (control boundaries, focus rings, state icons, selected markers) generally require 3:1 contrast against adjacent colors. Evaluate the standard's actual exceptions.

These are evidence-based minimum standards, not targets to hover barely above on thin fonts or tinted surfaces.

## Concrete diagnostic and repair examples

| Scenario & symptom | Why it fails visually | Concrete repair |
| --- | --- | --- |
| **Dense operations table**: every row has a solid green/blue/orange/red status pill and a filled primary action button | Equal high-chroma accents repeat dozens of times; routine rows scream as loudly as broken ones | Use neutral row ground, small semantic dot + readable text for routine states, soft tonal amber/red fill only on actionable exceptions, and quiet outlined/text row triggers; reserve filled accent for the primary confirmation in the active detail view |
| **Soft/pastel surface palette**: pale tinted cards use `#8C8C8C` metadata text and default `#0066FF` links/focus rings | Mid-gray fails contrast on tinted grounds and looks washed out; uncalibrated saturated blue clashes with soft undertones | Preserve exact surface hex tokens unchanged; add deep undertone-matched primary ink (`≥ 7:1`), legible secondary ink (`≥ 4.5:1`), a subtle tonal border (`1px`), and a harmonized high-contrast focus/action companion |
| **Dark-mode workspace**: `#000000` background, `#FFFFFF` body copy, heavy `#4A4A4A` borders and neon purple/cyan glows | Extreme luminance contrast causes halation on text; bright borders and glows create visual buzz in peripheral vision | Rebuild as stepped charcoal surfaces (e.g., deep slate canvas → slightly lighter panel → elevated overlay), soft off-white primary ink, low-contrast hairline borders only where spacing cannot separate groups, and slightly desaturated accents |

## Heuristic limits

The 60/30/10 palette ratio is a possible starting point, not a law; operational and reading interfaces often benefit from 90%+ quiet neutral/low-chroma area with <5% focal accent. Color psychology varies by context and culture. Do not rely on color alone for status.

## Cross-page consistency

Use the same semantic token for the same meaning across pages. A warning, selected state or destructive action must not change meaning because a page has different styling.

Color is one part of the Visual Grammar Contract. It must agree with typography, grid, density, shape, surface, imagery, iconography, motion, visual comfort and component expression.
