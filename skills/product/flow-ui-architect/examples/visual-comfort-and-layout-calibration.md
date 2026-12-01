# Calibration examples: color ergonomics, page layout and visual comfort

These universal examples illustrate how color hierarchy, spatial proportion, alignment economy and perceptual comfort work together across operational, reading and consumer-decision products. When [personal-color-preferences](../references/personal-color-preferences.md) applies, keep its exact source hex tokens unchanged and apply the universal rules below to surface area weighting, undertone-matched ink/border/focus companions, status weight and container structure.

---

## Case 1 — Long-session B2B exception workbench

### Initial state (common failure)

- **Color**: Pure `#FFFFFF` canvas with `#000000` text; every table row displays solid `#00C853` / `#2979FF` / `#FFAB00` / `#FF1744` status pills plus a filled primary `Process` button.
- **Layout**: `50% / 50%` split between the order table and detail pane, stacked below four large KPI cards; three levels of bordered/shaded cards inside the detail pane.
- **Visual comfort**: High glare over multi-hour shifts, severe horizontal table clipping on the left, wide empty gaps between labels and values on the right, and `scale(1.02)` row hover jitter.

~~~text
Before (equal 50/50 split, KPI wall, nested boxes, rainbow row noise):
┌───────────────────────────────────────────────────────────────────┐
│ [ KPI Card 1 ]  [ KPI Card 2 ]  [ KPI Card 3 ]  [ KPI Card 4 ]    │
├─────────────────────────────────┬─────────────────────────────────┤
│ ┌─ Card: Queue (50% cramped) ─┐ │ ┌─ Card: Detail (50% sparse) ─┐ │
│ │ #849 [PAID] [NORMAL] [Edit] │ │ │ ┌─ Subcard: Info ─────────┐ │ │
│ │ #850 [RISK] [HIGH]   [Edit] │ │ │ │ Buyer ........... Alice │ │ │
│ │ ◄─── horizontal scroll ───► │ │ │ │ Total ......... ¥12,400 │ │ │
│ └─────────────────────────────┘ │ │ └─────────────────────────┘ │ │
└─────────────────────────────────┴─────────────────────────────────┘
~~~

### Diagnosis and repair

1. **Color & status calm**: Shift canvas/surface to a soft low-chroma neutral ladder with deep charcoal primary ink. Render standard pending items (`Pending`) as a small neutral/info dot + readable text; reserve soft tonal amber/red badges for actual SLA/blocked exceptions, and keep only one filled primary commitment button (`[ Approve ]`) inside the active detail action bar while secondary actions use outlined/ghost variants.
2. **Asymmetric proportion & vertical cadence**: Fold the four tall KPI cards into compact underline/segmented scope tabs in the queue header (`All 142 | SLA Risk 8 | Mine 19`) so the queue starts above the fold. Rebalance the split to roughly `64%` queue (`Task Area`) / `36%` inspector (`Reference + Decision Area`).
3. **De-boxing & alignment economy**: Remove nested sub-cards in the inspector; group fields with section headings, compact proximate two-column pairs, consistent decimal `tabular-nums` right-aligned amounts and single horizontal hairlines. Replace hover scale jumps with a subtle background step.

~~~text
After (asymmetric ~64/36 workbench, quiet chrome, consistent tabular amounts):
┌──────────────────────────────────────────────────────────────────────┐
│ Exception Queue   All 142 | SLA Risk 8 ▾ | Mine 19      [Search...]  │
├─────────────────────────────────────────────┬────────────────────────┤
│ ID     Customer      Amount    State   Age  │ #850 · SLA Risk (2h)   │
│ #850   Lin Wei   ¥12,400.00  ▲ SLA 2h   2h  │ ────────────────────── │
│ #849   Chen Yu    ¥1,080.00  · Pending  4h  │ Buyer      Lin Wei     │
│ #848   Zhao Min   ¥6,320.00  · Pending  5h  │ Total      ¥12,400.00  │
│                                             │ Reason     Addr diff   │
│                                             │ [Note................] │
│                                             │ [ Approve ] (Escalate) │
└─────────────────────────────────────────────┴────────────────────────┘
~~~

### Observable comfort verification

- At `25%` zoom, the active exception row, selected inspector header and primary `Approve` button form one unmistakable focal path.
- Routine rows stay visually quiet; numeric columns align on decimal/right edges without horizontal scrolling at standard desktop width.

---

## Case 2 — Wide-screen technical reading and reference page

### Initial state (common failure)

- **Color**: Bright white `#FFFFFF` page interrupted by pitch-black `#000000` callout/code blocks and a saturated top banner, forcing repeated pupil adaptation while reading.
- **Layout**: Single column of mixed Chinese/English prose stretched across `1360px` (`80+` CJK characters per line) with `1.3` line height, plus a tall sticky header and sticky feedback footer compressing vertical reading space.
- **Visual comfort**: Readers lose track of the next line on horizontal return sweeps, CJK text looks vertically cramped, and black callout slabs create strong visual afterimages.

### Diagnosis and repair

1. **Reading measure & mixed-script rhythm**: Introduce a quiet left chapter rail (`220–240px`) + bounded reading column (`640–720px`, roughly `32–40` CJK characters or `60–72` Latin characters per line) + generous breathing margin (`或按需展开的源码/术语对照栏`). Increase mixed CJK/Latin body line height to `1.7` with clear paragraph spacing and zero positive letter-spacing on CJK glyphs.
2. **Harmonized luminance across blocks**: Replace `#000000` callout/code islands on light pages with a softly stepped, undertone-matched `surface-2` container, hairline left accent and high-contrast charcoal syntax/body tokens (or, in dark mode, keep both prose and code on adjacent dark slate steps).
3. **Peripheral calm**: Demote the feedback prompt to the article end instead of a permanent bottom bar, and keep the chapter rail quiet (`muted` ink for inactive headings, subtle indicator + `primary` ink for current section).

~~~text
After (bounded reading measure, calm callout luminance, quiet rail):
┌──────────────┬───────────────────────────────────────────┬────────┐
│ Chapters     │ Understanding Exposure & Dynamic Range    │        │
│              │                                           │ (Quiet │
│ · Overview   │ 曝光由光圈、快门速度与感光度共同决定。当画  │ margin │
│ ▸ Metering   │ 面同时包含高光窗户与暗部室内细节时，测光模  │  or    │
│ · Histogram  │ 式决定了相机优先保护哪一部分层次。          │ opened │
│ · Examples   │                                           │ sample │
│              │ ┌─ Note (soft tonal surface-2, no glare)┐ │  pane) │
│              │ │ 高光溢出后难以拉回，实拍可先核对直方图。│ │        │
│              │ └───────────────────────────────────────┘ │        │
└──────────────┴───────────────────────────────────────────┴────────┘
~~~

---

## Case 3 — Consumer plan comparison and informed choice

### Initial state (common failure)

- **Color**: Centered purple-pink gradient hero, four glowing translucent cards, every plan badge rendered in a different neon hue, and four identical high-saturation `Subscribe Now` buttons.
- **Layout**: Each card lists features in a different order with centered text and decorative icons, forcing users to scan up and down across four columns to compare throttling limits and actual fees.
- **Visual comfort**: High chromatic clutter, poor text contrast over blurred gradients, and high cognitive effort to spot real differences.

### Diagnosis and repair

1. **Equal columns justified by peer comparison—with shared horizontal baselines**: Keep equal column widths for the plan matrix because plans are true peers, but left-align labels and lock every attribute (`Monthly fee`, `High-speed data`, `Post-cap speed`, `Contract/cancellation terms`) onto aligned horizontal rows.
2. **Chroma scarcity for real differences**: Remove glass blur and rainbow plan headers. Use one calm neutral surface across plans, subtle tonal highlight on the user's currently selected plan, neutral check/dash markers for shared baseline items, and semantic `warning` text/icon only where a genuine restriction applies (for example, speed cap after `50 GB`).
3. **Honest visibility before commitment**: Keep price calculation, renewal cycle and throttling caveats visible in the comparison row rather than hidden inside collapsed footnotes or hover tooltips.

~~~text
Before (glowing glass cards, misaligned perks, 4 competing primary CTAs):
  [ Neon Gradient Hero ]
  [ Glass Card A ] [ Glass Card B ] [ Glass Card C ] [ Glass Card D ]
  [  [Buy Now!]  ] [  [Buy Now!]  ] [  [Buy Now!]  ] [  [Buy Now!]  ]

After (calm neutral ground, shared row baselines, 1 active selection accent):
┌──────────────────┬─────────────────┬──────────────────┬─────────────────┐
│ Dimension        │ Basic           │ Standard (Chosen)│ Pro             │
├──────────────────┼─────────────────┼──────────────────┼─────────────────┤
│ Monthly total    │ ¥29 / mo        │ ¥59 / mo         │ ¥99 / mo        │
│ High-speed data  │ 20 GB           │ 80 GB            │ 200 GB          │
│ Post-cap speed   │ ▲ 1 Mbps cap    │ ▲ 3 Mbps cap     │ 10 Mbps cap     │
│ Contract / exit  │ Cancel anytime  │ Cancel anytime   │ 12-mo term      │
│                  │ (Select Basic)  │ [ Continue ¥59 ] │ (Select Pro)    │
└──────────────────┴─────────────────┴──────────────────┴─────────────────┘
~~~
