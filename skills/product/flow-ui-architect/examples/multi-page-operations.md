# Example: multi-page operations product with Review and Repair

## Request

“设计一个多页面订单运营系统，包含待处理队列、订单详情、分析报表和团队设置，要求处理高效且风格统一。”

## Function boundaries and page inventory

Finding an order leads to inspecting its evidence. Resolving it requires the current order state and the operator's permissions. A report can open the matching orders for inspection. Team settings determine which actions an operator can take. These relationships support the following page responsibilities.

- P-QUEUE: operational queue. Owns locating, prioritizing and selecting work.
- P-DETAIL: deep order inspection and complex resolution. Owns the evidence and decision interface.
- P-ANALYTICS: aggregated performance and drill-down. Owns analysis, not order approval.
- P-SETTINGS: team preferences and authorized configuration. Owns settings, not order processing.

For short cases that need the queue in view, the [order workbench](b2b-order-workbench.md) uses a detail panel. This example uses a dedicated detail page for long evidence or a direct link. Both entry points can reach the same order-processing operation.

## Page Element Blueprints

### P-QUEUE

Actor/job: operator finds next eligible order.
Functions: search, filter, sort, select, save view, open detail and use an eligible decision shortcut.
Content: order ID, exception, urgency, owner, state and age.
Red Routes: process exception; escalate exception; resume unfinished work.
Focus: next actionable record and why it needs attention.
Operations: locate → inspect summary → select; count only when specific interactions are defined.
State: loading, empty, filtered-empty, stale, permission.
Handoff: pass order ID and preserve query, filter, sort, scroll and selection.
Ownership: queue and prioritization; not canonical final approval.

### P-DETAIL

Actor/job: authorized operator reviews and resolves a selected order.
Functions: inspect evidence, add note, approve/reject/hold/escalate as permitted.
Content: order, payment, customer, policy, history, decision evidence.
Red Routes: process exception; escalate exception.
Focus: decision evidence and the next valid action.
Operations: inspect → decide → act → feedback; confirmation is conditional on risk.
State: eligible/ineligible, unsaved note, submitting, success, failure, conflict.
Handoff: return to queue with preserved context; update row and counts.
Ownership: decision interface. The shared order-processing operation validates and applies the mutation.

### P-ANALYTICS

Actor/job: manager understands performance and exceptions.
Functions: filter time period, compare trends, drill into matching records.
Content: volume, backlog, processing time, error categories.
Red Routes: investigate backlog and open affected orders.
Focus: trends and actionable exceptions.
Operations: choose metric/filter → inspect detail → drill into queue.
State: loading, no data, partial data, error.
Handoff: pass analysis filter into queue; provide return context.
Ownership: aggregate analysis; not a second approval workflow.

### P-SETTINGS

Actor/job: authorized administrator configures team preferences.
Functions: assign roles, edit permitted preferences, view audit of changes.
Content: team members, roles, policies and change history.
Red Routes: update team configuration.
Focus: permission-sensitive setting and its consequences.
Operations: select setting → edit → validate → save → feedback.
State: insufficient permission, unsaved changes, conflict, success.
Handoff: return to prior page; propagate relevant setting changes.
Ownership: configuration; not order processing.

## Shared contract used for review

Global navigation uses stable labels: 工作台, 分析, 团队设置.
Order statuses have one canonical vocabulary.
The detail action and the queue shortcut must submit to one order-processing operation. It checks permission and current eligibility when acting. A shortcut that lacks required decision evidence opens that order in detail for review.
Shared components include search, filters, status badges, feedback, confirmation and form fields.
Semantic tokens define a quiet low-glare surface ladder, deep charcoal/slate primary and secondary inks, restrained primary accent, and independent warning, danger, success and focus roles consistently (preserving exact [personal-color-preferences](../references/personal-color-preferences.md) tokens when the palette is open).

Layout and component expression adapt to each page's job without breaking product unity:
- **P-QUEUE**: full-width dense horizontal-hairline table with `tabular-nums`, segmented scope filters, quiet dot + text for routine statuses, and soft tonal badges only on urgent/overdue items.
- **P-DETAIL**: asymmetric two-column workspace (`~65%` evidence/history stream + `~35%` bounded decision/note rail), de-boxed via section headings and proximate label–value pairs rather than nested cards.
- **P-ANALYTICS**: compact metric summary strip + question-led trend/breakdown charts using calm neutral gray for historical baselines and one accent for exception series—never reusing `danger` red as an arbitrary category color.
- **P-SETTINGS**: left section navigation + bounded form column (`max-width` sized for readable labels and crisp `1px` bordered inputs, never stretched edge-to-edge across wide desktop monitors), with destructive/role-revocation actions visually separated from routine `Save`.

## Findings in the example design

**R-01 · Significant · Two approval paths disagree.** In the draft, the queue checks the operator's role, while detail also checks that the order is still pending. An old queue row could therefore approve an already resolved order.

Keep both entry points and route both through the shared approval operation. From each entry, check an eligible order, a user without permission and an order whose state changed after loading. If both entries submit the same pending order, verify one approval, one decrement in the pending count and feedback reflecting the actual outcome at each entry.

Issue R-02 — Significant: analytics drill-down opens an unfiltered queue.
Repair: carry the report's time range and exception filter in the queue URL or a link to an authorized saved view. Keep the return scroll position in the current browser history entry.
Regression: with the same user and data, compare the matching records after drill-down, refresh and opening the link in a new tab. Back from detail should also restore the original queue position.

Issue R-03 — Significant: status “待审” in queue and “处理中” in detail refer to the same backend state.
Repair: unify semantic status mapping and labels.
Regression: inspect all pages, filters, badges and notifications.

Issue R-04 — Improvement: settings page uses a full-width stretched form card and a visually different capsule gradient primary button.
Repair: constrain the settings form to the shared bounded column grid with proximate field pairs, and reuse the shared restrained-radius solid primary button and semantic tokens.
Regression: check settings, detail, focus and disabled states.

## Recheck affected routes

After repairs, rerun:
- Page completeness for P-QUEUE and P-DETAIL.
- Cross-page action ownership and status consistency.
- Red Route: queue → detail → resolve → updated queue.
- Red Route: analytics → filtered queue → detail → back.
- Shared component and accessibility checks.

If a route still loses context, reopen the issue and repair again. Do not claim success without actually validating the design or implementation.

## Review outcome

Close the design review when the revised blueprints resolve the findings and show who can act, how each critical route reaches its outcome and how a user can recover from failure. For BUILD, follow the [execution protocol](../SKILL.md#mandatory-execution-protocol) and record actual runtime results when the repaired routes can be exercised.
