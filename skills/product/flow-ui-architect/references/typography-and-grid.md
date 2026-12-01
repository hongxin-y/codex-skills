# Typography and grid

## Typography roles

Define semantic roles instead of choosing a font and improvising sizes:

- Display: optional brand or editorial expression.
- Page title: identifies the current job or destination.
- Section title: groups task-relevant content.
- Body: readable instructions and content.
- Label: controls and fields.
- Metadata: secondary context with sufficient contrast.
- Numeric: aligned and tabular when comparison matters.

Choose type by language coverage, readability, platform, brand intent and density. A visual direction may use a serif, humanist sans or grotesk, but the role system must still support scanning and accessible reading.

Keep the active scale disciplined: most screens achieve clearer hierarchy with 3–4 distinct size tiers paired with deliberate weight, spacing and ink-tone contrast than with accidental `1px` steps (`12 / 13 / 14 / 15 / 16px`) that look uncalibrated.

## Reading ergonomics and mixed-script rhythm

- **Comfortable line measure**: Constrain continuous body prose so the eye can sweep back to the next line without losing place (commonly around 55–75 Latin characters or 28–42 CJK characters per line). Never stretch multi-line reading copy across an unconstrained wide container.
- **Script-aware line height and spacing**: CJK glyphs occupy dense uniform blocks without ascenders or descenders; multi-line CJK and mixed CJK/Latin paragraphs generally need slightly more open line height (often `1.6–1.8`) and clear paragraph separation than compact Latin UI labels (`1.4–1.55`), while multi-line headings tighten (`1.2–1.35`) to hold together as one unit. Avoid positive tracking or synthetic italics on CJK body text.
- **Numeric and unit scannability**: Apply `font-variant-numeric: tabular-nums` and consistent decimal precision where numbers are compared vertically or updated live. Right-align or decimal-align numeric columns, keep headers aligned with their column's data edge, and place units in the column header or a consistent suffix rather than repeating verbose wording in every cell.
- **Key–value proximity**: Keep field labels close to their values (stacked label-above-value, or a bounded left label column). Do not left-align a short label and right-align its value across a wide container, which forces repeated horizontal eye jumps.

## Grid, alignment axis economy and optical balance

Record shell, content columns, alignment edge, max width, gutters, density mode and responsive transformation. Strong alignment is usually more valuable than decorative composition in operational interfaces. Editorial and expressive pages may vary column rhythm when the content supports it.

- **Alignment axis economy**: Minimize the number of distinct vertical starting `x`-coordinates down a screen. Align page title, filter/toolbar controls, section headers and table/content left edges onto shared primary and secondary grid lines; nested indents should earn their offset. When an optional badge, avatar or helper block is absent, collapse its reserved space cleanly when cross-row alignment does not require a fixed slot.
- **Spacing hierarchy**: Make inner spacing visibly tighter than outer group spacing (`label-to-value < field-to-field < group-to-group < region-to-region`) so grouping is obvious before adding borders.
- **Optical over raw geometric alignment**: Center leading/trailing icons against the optical center of adjacent CJK or cap-height glyphs rather than raw line-box bounds; give rounded or capsule buttons slightly more horizontal than vertical padding so curved ends do not crowd text.

Do not use equal columns or centered hero composition without a content reason. Keep content that must be compared on a shared alignment system. Let tables and long labels influence the grid before styling cards.

## Concrete grid and alignment example

~~~text
Avoid (scattered axes & wide key-value ping-pong):
  [Icon] Order #8492
      Status Badge
  Customer Name ............................................. Lin Wei
  Payment Amount ........................................ ¥ 12,480.00
    [ Card: Shipping ]
        Address: No. 18 West Rd...

Prefer (shared left axes, proximate pairs & tabular alignment):
  Order #8492 · Pending Review                           ¥12,480.00
  ─────────────────────────────────────────────────────────────────
  Customer        Lin Wei                Amount          ¥12,480.00
  Shipping        No. 18 West Rd...      Tax                ¥748.80
~~~

## Density and stress

Density follows task frequency, content volume and session duration. Compact, standard and relaxed are descriptive modes, not universal numeric quotas. Validate with realistic long labels, large numbers, missing values, mixed CJK/Latin strings, localized text and narrow screens.

Review type hierarchy, line height, numeric alignment, wrapping, truncation, focus rings and disabled states at every responsive mode.
