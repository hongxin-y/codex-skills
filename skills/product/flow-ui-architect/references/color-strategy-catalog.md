# Color strategy catalog

## Personal preference palettes

When no stronger product-owned brand or token system fixes the palette, begin with the three exact schemes in [personal-color-preferences](personal-color-preferences.md). Keep their source hex values unchanged. Do not silently replace them with approximate shades or a generic blue, purple or neutral palette.

## Choose a palette architecture

Start from semantic roles and usage conditions, then choose a palette strategy. Do not start with a favorite hue.

| Strategy | Structure | Best perceptual & UI fit | Main aesthetic / ergonomic risk |
| --- | --- | --- | --- |
| Neutral plus single accent | Quiet low-chroma ground ladder + one restrained focal hue | Long-session tools, data workbenches, comparison and transaction flows across any industry | Safe but generic if typography, alignment and surface steps are uncalibrated |
| Low-chroma mineral / paper | Softly tinted off-white, stone or slate grounds + deep charcoal ink + muted accent | Sustained reading, writing, research, editorial and focus-heavy workspaces | Turns washed-out and foggy if text/border contrast drops too low |
| Monochromatic tonal | Neutral reading/work ground + one hue family varied by lightness and low-to-medium chroma | Cohesive brand tools or single-domain utilities needing calm unity | **Never tint every canvas and table in noticeable hue**—all-blue or all-purple chrome causes chromatic fatigue and swallows status cues |
| Tonal surface hierarchy | Related low-chroma surface tints replacing heavy borders for top-level grouping | Touch-first apps, modular overviews and softly layered shells | Overuse turns every inner block into a colored card ("patchwork UI") |
| Warm-undertone neutral | Warm cream/sand/stone neutral base + deep warm-charcoal ink + controlled accent | Approachable products, long-form reading, hospitality, editorial or calm productivity (not limited to food/lifestyle) | Amber/warning states blend into the background unless given distinct contrast and borders |
| Cool-undertone neutral | Crisp slate/ice/mist neutral base + deep slate ink + controlled accent | High-separation data views, precision instruments, commerce or clean media shells (not mandatory for tech/finance) | Feels sterile or glaring if paired with `#FFFFFF` grounds and heavy gridlines |
| Selective high chroma | Quiet neutral base (`85%+` area) + 1–2 punchy saturated focal moments | Expressive consumer actions, creator showcases, media playback and onboarding highlights | Collapses into visual chaos as soon as secondary badges or cards share high chroma |
| Analogous accent pair | Quiet ground + two neighboring hues with clear primary/secondary hierarchy | Lifestyle, editorial storytelling and gentle category differentiation | Neighboring accents easily collide with `success` green or `warning` amber |
| Complementary / split-complementary | Quiet neutral ground + opposing hue pair strictly bounded to focal highlights or diff/comparison polarity | Campaigns, sports/event energy, or positive-vs-negative analytical contrast—**not general UI chrome** | Placing opposing saturated hues on adjacent panels or buttons creates harsh edge vibration |
| Multi-hue categorical (triadic / tetradic) | Distinct perceptual hues balanced to similar lightness/chroma | **Data series, charts, calendars and bounded user-created tags only—never UI chrome or creative-tool shells** | Turning navigation, cards or toolbars into a rainbow dashboard, or color-casting a creative canvas |

## Decision sequence

Business risk → session duration → content density → brand personality → image/content palette → light/dark context → palette strategy → surface luminance ladder → semantic & companion roles → component roles → contrast & glare verification → color-blind redundancy.

Use quiet neutral or low-chroma grounds to establish structure. Reserve higher-chroma brand accent for intentional focus, active selection and primary commitment. Keep success, warning, danger and info mappings independent from decorative brand color.

## Calibrating palette behavior by session and intent

| Context profile | Ground & surface treatment | Accent & chroma budget | Status & data color discipline | Primary visual-fatigue risk |
| --- | --- | --- | --- | --- |
| **Long-session dense operations** (queues, IDE, finance, admin) | Low-chroma neutral ladder; crisp hairline separation; zero decorative gradients | Single restrained action accent on primary commitment and active selection | Quiet dot/tonal states for normal rows; high emphasis only on exceptions | Stark `#FFF/#000` glare, rainbow badges, competing row buttons |
| **Sustained reading & reference** (docs, research, knowledge base) | Soft off-white or calm dark slate ground; minimal container tinting | Subtle link/active-section cue; no saturated sidebars or banners | Muted callout washes (`info`/`note`/`warning`) with high-contrast text | Glare on wide white fields, heavy dark callout blocks breaking reading adaptation |
| **Side-by-side comparison & choice** (plans, specs, procurement) | Shared neutral ground across options; light tonal highlight only on selected/recommended column or diff | Accent marks genuine differences or chosen option, not every feature checkmark | Semantic cues reserved for real limits, caveats or incompatibilities | Highlighting every column in a different saturated hue so differences disappear |
| **Media, canvas & creative tools** | Neutral, non-competing chrome (often neutral grey or dark charcoal) so user artwork/media stays color-accurate | Compact active-tool indicator; zero tinted wash behind the canvas | Inline non-occluding status markers | Tinted UI chrome distorting perception of user photos, video or design colors |
| **Expressive consumer & discovery** | Tonal or warm/cool curated family with clear hierarchy between hero/media and reading cards | Controlled focal accent + subordinate secondary accents for categories | Distinct checkout/booking/error semantics unaffected by expressive surfaces | Pastel-on-pastel low contrast, or high-chroma washes burying prices and CTAs |

## Categorical and chart color discipline

- Separate **UI action/status colors** from **categorical data or tag colors**. If `danger` red means "overdue / failed", do not assign the same red to "Category B" in a summary chart on the same screen.
- Keep baseline, historical or reference series in calm neutral gray so the target or anomalous series stands out with a single accent.
- Avoid assigning 8–12 distinct saturated hues to tags or chart series; group minor categories into `Other`, use direct labels, or use a single-hue sequential ramp when values are ordered.

## Semantic and dark-theme rules

- Keep primitive, semantic and component token layers separate.
- Pair every surface token with explicit `on-surface` primary and secondary ink roles verified for contrast.
- Dark mode is a semantic remapping, not a light-theme inversion: raise elevated surfaces via subtle lighter-luminance steps rather than dark drop shadows, soften pure white text to reduce halation, and slightly desaturate chromatic accents and tonal badge backgrounds so they do not vibrate against dark grounds.
- Recheck hover, pressed, selected, disabled and focus states in both themes.
- Do not let a palette strategy override WCAG contrast or non-color status cues.
- Color/emotion research supports associations, not guaranteed behavior or conversion.

## Strategy failure and repair examples

- **Tonal strategy over-applied**: Every section, filter bar, metric and list row receives a colored tonal card, turning the screen into a patchwork quilt with no clear focal area. **Repair**: Keep `canvas` and primary `Task Area` neutral/quiet; use tonal fill on at most one grouping level or active selection, and separate sibling rows with alignment and spacing.
- **Analogous warm palette colliding with warnings**: A warm peach/amber brand accent looks nearly identical to `warning` banners and pending badges. **Repair**: Shift `warning` and `danger` onto distinct semantic hue/lightness pairs reinforced by explicit icons, borders and action labels, and keep the warm brand hue away from inline alert containers.

## Output

Record the chosen palette strategy, rejected strategies, surface luminance ladder, semantic and functional companion roles, dark-theme mapping, status/chart separation and contrast/comfort checks. If the existing project already owns tokens, map the visual direction to them instead of creating a parallel palette.
