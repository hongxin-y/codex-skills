# Art direction comparison: B2B order workbench

## Context

A high-frequency operations team reviews exceptions, compares orders and approves or rejects changes. The repository has a component system but no established visual thesis.

## Visual Context Profile

- Product mode: Operate
- Audience: experienced operations staff
- Session: repeated short tasks and long queue sessions
- Density: dense, because comparison and next-task throughput matter
- Trust/risk: consequential; approvals and money-related data need clear status
- Brand: calm and credible, with modest differentiation
- Content: structured data, filters, tables and evidence
- Device: desktop-first responsive web
- Differentiation: product tool feel, not decorative SaaS

## Candidate directions

### A — Swiss Operational

Grid-led, shared left alignment axes, horizontal-hairline table rows, restrained `4–6px` control/panel radius, soft low-glare neutral surface ladder plus one restrained action accent, and zero decorative gradients or nested sub-cards.

### B — Humanist Enterprise

Warm low-chroma paper/stone ground, humanist sans, rounded `12–16px` card containers around queue groups and inspector blocks, looser padding, and educational illustrations in empty states.

### C — Fluent Productivity

Layered neutral acrylic/tinted surfaces, stronger desktop shell framing and familiar office-suite toolbar density; less product-specific character.

## Selection

Choose A because multi-hour comparison sessions depend on crisp column alignment, quiet resting chrome and high vertical scan density. Borrow Carbon-like table and state discipline from the system foundation, while keeping the visual language Swiss. Reject B—not because a warm neutral undertone is harmful (a subtle warm or cool off-white ground actually reduces `#FFFFFF` glare), but because B's puffy rounded card wrappers and looser padding reduce visible queue rows and fragment shared alignment edges. Reject C because translucent/layered office chrome adds container weight without clarifying order evidence, and the repository can reuse Fluent-like interaction mechanics without adopting its shell styling.

## Visual Grammar Contract

- Type: neutral grotesk UI roles (`3–4` disciplined size steps) with right-aligned `tabular-nums` for amounts, counts and SLA ages.
- Grid & layout: compact rail/sidebar + **asymmetric `~65% / 35%` queue-to-inspector split** (avoiding a cramped `50/50` split); proximate two-column label–value pairs inside the inspector rather than edge-to-edge stretched rows.
- Density: compact hairline queue rows, comfortable reading rhythm inside evidence notes.
- Color: start candidate comparison with exact [personal-color-preferences](../references/personal-color-preferences.md) tokens because no product-owned brand palette exists (for example, preserving Scheme A `#e2e2e9` / `#bad3ef` / `#c5c3cc` / `#aeb1c9` or Scheme C `#fefeff` / `#f1e5dc` / `#d1eaf8` / `#bbe2f7` verbatim for soft low-glare shell, subtle inspector grouping and active-row selection wash, paired with deep charcoal/slate ink, crisp `1px` border and independent `success`/`warning`/`danger` companions). Render routine row states with dot + neutral text and reserve soft tonal fills for exceptions.
- Shape: restrained `4–6px` control/panel radius; capsules only for compact filter chips or count counters.
- Surface: flat de-boxed sections with single horizontal hairlines; no 4-sided cell cages, heavy zebra stripes or card-in-card nesting; elevation reserved strictly for overlays.
- Component emphasis: one filled primary decision button in the active inspector (`Approve`), outlined secondary (`Transfer`/`Escalate`) and quiet ghost/text tertiary (`Hold`).
- Icons: one crisp stroke family optically centered to CJK/cap-height text.
- Motion: short directional transitions for panel and row updates, zero hover scale-jumping, with `prefers-reduced-motion` fallback.

## Stress cases

Review long customer names, large totals, missing evidence, partial approval failure, permission denial, no results, many filters and narrow width before implementation.
