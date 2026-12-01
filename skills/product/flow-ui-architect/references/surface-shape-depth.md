# Surface, shape and depth

## Surface model

Choose a surface model for the product and explain what it communicates:

- Flat: grouping through spacing, alignment and restrained borders.
- Border-led: clear structure and scanning for operations and data.
- Layered: distinct navigation, content and contextual layers.
- Elevated: limited depth for overlays, draggable objects or important separation.
- Translucent: controlled material for navigation/control layers or spatial media contexts.

Do not apply a material effect to every container. Content, tables and forms usually need stable backgrounds and clear contrast. Translucency must preserve text, focus and status readability.

## Grouping escalation and de-boxing

Express grouping with the lightest mechanism that keeps structure unmistakable:

1. **Proximity and spacing ratio**: Keep intra-group gaps visibly tighter than inter-group gaps.
2. **Shared alignment axis and section heading**: Let typography and a common left edge define sections.
3. **Single hairline divider**: Add a subtle `1px` rule on one axis when dense rows or sections need scan guidance.
4. **Bounded card or subtle surface tint**: Reserve for heterogeneous modules, independently clickable/draggable objects, or content that must stand apart from an open canvas.
5. **Elevation / shadow**: Reserve for floating overlays (`Popover`, `Menu`, `Modal`, `Drawer`), sticky bars scrolling over content, or actively dragged items.

Avoid **Russian-doll ("box-in-box") nesting**—such as a shaded page containing a bordered panel containing tinted section cards containing bordered field boxes. Three or more nested visible containers eat horizontal width with cumulative padding and create visual claustrophobia. Flatten inner containers into spacing + headings whenever they share the parent surface's lifecycle and ownership.

~~~text
Avoid (3-layer nested boxes eating space and adding border noise):
┌─ Panel ───────────────────────────────────────────┐
│ ┌─ Card: Summary ───────────────────────────────┐ │
│ │ ┌─ Metric ─┐ ┌─ Metric ─┐ ┌─ Metric ────────┐ │ │
│ │ │ Pending  │ │ Today    │ │ SLA Breach      │ │ │
│ │ └──────────┘ └──────────┘ └─────────────────┘ │ │
│ └───────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────┘

Prefer (one surface container + spacing & hairline structure):
┌─ Summary ─────────────────────────────────────────┐
│ Pending           Today             SLA Breach    │
│ 14                82                3             │
└───────────────────────────────────────────────────┘
~~~

## Shape grammar and concentric geometry

Define a radius family and where each shape is allowed. Capsules are useful for tags, filters, search chips or deliberately expressive controls; they are not a default shape for every button, tab and card. A restrained direction should not mix random radii. A playful direction can use expressive shapes only when they reinforce brand and hierarchy.

When a rounded child element sits close to the corner of a rounded parent container, keep their curves optically concentric (`outer_radius ≈ inner_radius + container_padding`) so the corner gap stays even instead of looking pinched.

## Borders and elevation

Use borders, elevation and background changes to clarify relationships, not to decorate empty space. Decide:

- Which surfaces are separated by spacing and alignment alone.
- Which need a hairline border for row scanning, input affordance or focus clarity.
- Whether border + shadow are accidentally doubled: in light mode, subtle elevation often needs either a crisp hairline or a soft shadow plus minimal edge definition—avoid heavy dark borders combined with heavy drop shadows unless Neo-brutalist grammar is explicitly chosen.
- In dark mode, communicate surface hierarchy primarily through stepped lighter surface luminance and subtle edge highlights rather than dark drop shadows that vanish against dark grounds.
- How hover, pressed, selected, disabled and focus states change surface or border weight without causing layout shift.

## Cross-page contract

Keep surface, radius, border and depth semantics consistent across pages. A page may use a different density or composition for a different job, but should not invent a new surface language without recording why.
