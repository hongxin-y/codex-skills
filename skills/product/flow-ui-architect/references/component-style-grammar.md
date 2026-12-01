# Component style grammar

## Separate the axes

Visual variant is not interaction pattern. Keep these axes independent:

interaction semantics × emphasis × density × shape × surface × material × brand expression

For example, a B2B approval action can be a high-emphasis button with compact density, restrained radius, solid surface, no glass and a brand accent. A consumer play action can use comfortable density, a capsule shape and expressive color. The task semantics stay the same while expression changes.

## Variant selection rules

| Component | Useful variants | Selection logic | Avoid |
| --- | --- | --- | --- |
| Button | filled, tonal, outlined, ghost, text, icon, split | Emphasis and action risk determine variant: one filled primary per local decision scope; outlined/tonal for secondary; ghost/text for repeated row or toolbar actions | Every button filled, or three equal-weight bordered buttons side by side |
| Input | bordered, quiet, filled, underline, search field | Crisp `1px` bordered inputs for structured forms; `quiet` (borderless at rest) only for inline-editable titles/cells; avoid `filled` inputs on already-tinted cards and avoid `underline`-only across multi-column forms | Large rounded inputs with placeholder-only labels, or muddy gray-on-gray filled fields |
| Select | native-like, bordered, quiet, combobox, searchable | Option count, search need and density | Every selector becoming a pill |
| Checkbox/radio | standard, card-select, tile-select | Use rich tiles only when options need multi-line explanation or price/spec comparison | Turning simple Yes/No or 6-item lists into heavy bordered cards |
| Switch | standard, labeled | Immediate binary setting only | Using a switch for a save/confirm workflow |
| Tabs | underline/indicator, segmented, quiet text, contained | Underline tabs switch peer sections without adding a box; segmented controls fit 2–5 compact view/scope toggles | Capsule/contained tabs nested inside an already-bordered card header, or tabs used as sequential steps |
| Navigation | sidebar, rail, top, bottom, command | Device, module count, hierarchy and frequency | A default desktop sidebar without IA analysis |
| Card | flat grouping, hairline-bordered, subtle tonal, elevated, media | Heterogeneous grouping or independent clickable entry point; keep inner content unboxed | Card-inside-card and cards for homogeneous rows |
| Table/data grid | horizontal-hairline, borderless, dense, comfortable, grouped, tree (subtle zebra or cell-grid only when justified) | Prefer horizontal hairlines or clean borderless rows + subtle hover/selected tint; use low-contrast zebra only on very wide multi-column spans without hover, and vertical cell rules only for spreadsheet-like editing | Heavy dark zebra stripes, 4-sided cell cages, or rainbow badges/buttons hiding data columns |
| Modal | alert, confirmation, form, content | Short blocking tasks only | Long forms, tables or complex wizards in a modal |
| Drawer/panel | overlay, push, persistent inspector, detail | Preserve parent context during inspection/editing | All deep work forced into a narrow drawer |
| Popover/tooltip | menu, selection, info, contextual, label | Short local clarification or choice | Hiding required information in hover |
| Toast | success, neutral, lightweight error | Non-blocking feedback only | Important recovery instructions that disappear |
| Status/badge | dot + text, soft tonal fill, subtle outlined, high-emphasis solid | Dot + neutral text for routine rows; soft tonal fill + deep semantic text/icon for actionable exceptions; solid fill only for rare critical blockers | Every metadata value becoming a saturated pill |
| FAB/assistant | standard, extended, contextual, embedded | Only when the global action or helper is real | Decorative floating orb added because the product uses AI |
| Charts | line, bar, area, scatter, histogram, stacked, small multiples | Match chart to a specific analytical question | A decorative donut, line and bar trio |
| Empty state | text-only, action-led, illustrative, educational | Cause, next action and user confidence determine it | A large illustration for every empty state |
| Forms | single-column, compact grid, sectioned, progressive, inline | Task sequence and field relationships determine it | Two columns only to look more professional |
| Toolbar | flat, grouped, contextual, sticky, floating | Frequency and selection state determine it | A wall of circular icon buttons |

## Derivation rule

For each important component, write:

component → interaction meaning → emphasis → density → shape → surface/material → brand expression → states.

If a component variant is chosen only because it is fashionable, replace it with a task or visual grammar rationale.
