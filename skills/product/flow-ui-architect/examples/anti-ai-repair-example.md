# Anti-template repair example

## Finding

A proposed operations page uses a centered hero, four KPI cards, rounded glass panels, pill badges for every metadata field and a purple-blue gradient. The data table is below the fold and the most frequent action is hidden in a menu.

## Classification

- Usability defect: the queue and primary action are hard to find.
- Art-direction weakness: no visual thesis beyond a generic SaaS aesthetic.
- System inconsistency: every metadata value uses a pill, so status and ordinary text have the same visual meaning.
- Subjective taste: the gradient is not automatically wrong, but no business or brand reason supports it.

## Repair

1. Rebuild the Visual Context Profile around a dense, repeated operations session.
2. Compare Swiss Operational, Humanist Enterprise and Fluent Productivity directions.
3. Select a border-led, low-chroma operational grammar with a soft neutral luminance ladder (avoiding stark `#FFF/#000` glare and glass blur).
4. Replace the centered hero and four tall KPI cards with compact inline queue scope tabs (`All · SLA Risk · Assigned to me`) unless trend monitoring is the actual job.
5. Rebalance layout proportions so the primary queue owns dominant width (`~65%`) with a subordinate contextual detail panel (`~35%`), aligned on shared vertical axes without nested box-in-box cards.
6. Use plain text + `tabular-nums` alignment for ordinary metadata, small semantic dots for routine statuses, and soft tonal badges only on actionable exceptions.
7. Move the frequent action into the active detail header/footer with one clear primary emphasis, keeping row-level secondary triggers quiet in resting state.
8. Stress-test long CJK/Latin names, missing values, error and permission states, and narrow-viewport transformation.
9. Run cross-page visual, comfort and route regression checks.

~~~text
Before (marketing hero + KPI cards + pill noise burying the queue):
  [ Centered Gradient Hero Banner ]
  [ KPI 1 ]   [ KPI 2 ]   [ KPI 3 ]   [ KPI 4 ]
  [ Glass Card: Table pushed below the fold; every cell is a pill ]

After (immediate task anchor + asymmetric workbench + quiet rows):
  Orders · [All 128] [SLA Risk 9] [Mine 14]             [Search...]
  ┌─ Queue (~65%, clean rows) ─────────┬─ Active Order (~35%) ────┐
  │ #1042  Lin Wei   ¥8,400  ▲ Hold    │ Evidence & Audit Context │
  │ #1041  zhou-co     ¥920  ·Synced   │ [Approve]   [Transfer]   │
  └────────────────────────────────────┴──────────────────────────┘
~~~

## Verification

The repair is not complete until the primary queue task is visible above the fold, resting-state visual noise is eliminated, the table survives realistic content without horizontal clipping, the visual grammar is documented and the issue ledger records affected routes and checks.
