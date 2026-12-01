# Task-to-layout selection

Choose layouts according to the dominant job, information density, object relationships and continuity needs.

| Pattern | Good fit | Common failure |
| --- | --- | --- |
| Queue / inbox | Triage and resolve incoming work | Opening every item as an unrelated page |
| Table workbench | Repeated filtering, inspection and bulk work | Wide unreadable tables |
| Master-detail | Process many records while retaining list context | Detail area too narrow |
| Search + results | Locate, narrow and evaluate objects | Losing query and filters |
| Dashboard | Monitor health, trends and exceptions | Replacing task tools with KPI cards |
| Form workspace | Enter or edit structured information | Fragmenting a simple form |
| Wizard | Staged dependencies and consequential decisions | Unnecessary steps |
| Timeline / calendar | Sequence and time are central | Forcing unrelated data into a calendar |
| Canvas / editor | Compose, arrange or manipulate content | Unfocused tool overload |
| Feed / discovery | Browse and explore changing content | Hiding deliberate search |
| Split comparison | Evaluate alternatives side by side | No clear differentiation |
| Detail page | Deep review, complex editing or shareable context | Routine navigation overhead |

## Selection procedure

Identify whether users process many objects repeatedly or one object deeply. Determine whether comparison, time, spatial editing, discovery or dependency dominates. Compare plausible patterns before choosing.

A hybrid is valid when the hierarchy remains clear.

## Compositional proportion and layout aesthetics

### 1. Asymmetric dominance over mechanical equal splits

- Do not default to `50% / 50%` two-column splits or uniform 3-card / 4-card rows when regions carry unequal roles.
- Give the primary task surface unmistakable spatial and visual dominance (for example, roughly `60%–75%` of working width in queue + inspector, article + reference rail, or form + summary layouts), while keeping secondary navigation, filters or reference panels subordinate in width, border weight and chroma.
- Use equal-width columns only when items are genuine peers being compared or scanned symmetrically (plan comparison tables, side-by-side diffs, or homogeneous media/product galleries).

### 2. Viewport elasticity, underfill and anti-void discipline

- Specify explicitly what happens on wide viewports (`≥ 1440px`) as well as sparse/short-content states:
  - **Multi-column tables, canvases, timelines and split workspaces** claim extra horizontal space to show meaningful columns, preview area or parallel context.
  - **Prose reading, standard forms, onboarding steps and settings pages** cap content measure and shell width so lines, inputs and key–value pairs never stretch across an empty full-bleed viewport.
- **Eliminate structural slack and hollow containers**:
  - Do not stretch a short secondary panel or card (`align-items: stretch` / fixed `min-height`) to match a tall neighbor when doing so leaves a half-empty bordered box (`hollow container`); align independent panels to `start` or switch to a stacked/compact strip.
  - When a card grid has fewer items than columns (e.g., 2 items in a 4-column grid) or optional slots/badges are empty, collapse unused tracks/slots cleanly instead of leaving dead holes.
  - Keep primary actions proximate to the end of the content/form they commit rather than stranded across a vast `100vh` bottom desert.
- **Repair order for redundant whitespace (never pad with fluff)**:
  1. Reclaim stacked top chrome (merge redundant title/breadcrumb/filter bars) and collapse empty conditional wrappers.
  2. Shrink-wrap containers to actual content + balanced padding, or rebalance column/section grouping.
  3. Switch layout axis (e.g., tall sparse cards → compact horizontal summary strip or proximate 2-column key–value pairs)—**never** fill dead space with decorative illustrations, oversized body type or nested boxes.

### 3. Vertical focal cadence

- Structure top-to-bottom scan rhythm intentionally: **orientation anchor** (compact header + object/scope state) → **control/filter bar** (if needed) → **uninterrupted primary task area** → **contextual continuation/recovery**.
- Avoid stacking three or four unrelated bands of equal height and visual weight (hero banner + announcement strip + 4 KPI cards + chart row) above the surface where the user actually works.

## Concrete layout diagnostic and repair examples

| Anti-pattern | Observed layout friction | Structural repair |
| --- | --- | --- |
| **50/50 master–detail workbench** | The 7-column queue truncates key fields and scrolls horizontally while the right detail card sits half-empty with stretched labels | Shift to an asymmetric split matched to the bottleneck: ~`65/35` when scanning/triaging rows dominates, or a compact `280–340px` object list + wide workspace when deep editing dominates |
| **KPI-wall above operational queue** | Four tall decorative summary cards push the actionable queue below the fold on laptop screens | Collapse summary counts into compact inline filter/scope tabs (`All 128 · SLA Risk 9 · Mine 14`) directly above the queue unless trend monitoring is the primary job |
| **Full-bleed 1600px settings form** | Single text inputs stretch `1100px` wide and switches sit `900px` away from their labels, forcing horizontal eye ping-pong | Use a stable left section nav + bounded form column (`max-width` sized to field content) with switches/controls proximate to their labels |

## Multi-page rule

Choose page boundaries only after assigning jobs and responsibilities. A page exists because a distinct task context, permission boundary, shareable state or information depth justifies it—not because a navigation menu needs more entries.

Use [multi-page-design](multi-page-design.md) to document page ownership before building screens.

## Responsive transformation

Desktop may support list and detail simultaneously. Mobile may use focused sequential views while preserving search, selection, return position and drafts. Do not merely squeeze a desktop table into a narrow screen.
