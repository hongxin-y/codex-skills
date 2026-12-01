# Example: B2B order operations workbench

## Request

“设计一个运营每天处理大量异常订单的后台，能快速审核、备注、转交和处理下一单。”

## Inference

Actor: operations specialist, possibly supervisor.
Objects: order, exception, customer, payment/fulfillment state, notes, assignee and audit trail.
Outcome: safely resolve or escalate eligible exceptions while retaining queue context.

## How the functions fit together

Selecting an order supplies the ID for its evidence, note and decision. An operator can save a note and leave the order pending with its current assignee. Approving, transferring and holding are separate operations with their own eligibility checks. A confirmed decision can change which orders belong in the filtered queue.

## Layout, color and component expression

Use an asymmetric queue workbench (`~64%` queue / `~36%` contextual detail inspector on desktop) when operators handle short cases and need to compare adjacent orders—avoiding a mechanical `50/50` split that squeezes table columns while leaving wide empty gaps in the detail pane. A dedicated detail view fits a case with several long documents, a shareable link, or a screen too narrow to read the evidence alongside the queue. Both views use the same order and decision rules. Monitoring metrics are secondary to processing records; fold counts into compact segmented/underline scope filters rather than tall KPI cards above the table.

- **Color and resting calm**: Use a soft low-glare neutral surface ladder (when no product palette exists, start from exact [personal-color-preferences](../references/personal-color-preferences.md) tokens—such as Scheme A or Scheme C—for quiet canvas, subtle inspector grouping and active-row selection wash, paired with deep charcoal/slate ink and independent semantic companions). Render routine states with a small dot + neutral text, and reserve soft tonal amber/red badges for overdue or blocked exceptions.
- **Component grammar**: Separate queue rows with single horizontal hairlines (no card-per-row, 4-sided cell cages or heavy zebra stripes); right-align amounts and durations with `tabular-nums`; de-box detail sections using headings + proximate key–value pairs; and differentiate action emphasis with one filled primary `[ 批准 ]`, outlined secondary `转交` and quiet ghost/text `暂缓`.

## Blueprint

~~~text
┌──────────────────────────────────────────────────────────────────────┐
│ 订单工作台   [待处理 48] [即将超时 7] [我负责 12]   [搜索订单/客户...] │
├────────────────────────────────────────────┬─────────────────────────┤
│ 编号     客户 / 异常摘要     金额   时长 状态 │ #1048 · 即将超时 (18m)  │
│ #1048   林伟 · 地址不一致  ¥12,400  3h ▲待审 │ ─────────────────────── │
│ #1047   陈宇 · 发票抬头     ¥1,080  4h ·待审 │ 客户    林伟            │
│ #1046   赵敏 · 部分退款     ¥6,320  5h ·待审 │ 金额    ¥12,400.00      │
│ ...                                        │ 依据    收货地址变更记录 │
│                                            │ 备注    [..............]│
│                                            │ [ 批准 ]  (转交)   暂缓  │
│                                            │ 操作反馈 · 处理下一单    │
└────────────────────────────────────────────┴─────────────────────────┘
~~~

## Walk two orders through the queue

| Operator action | Expected behavior |
| --- | --- |
| Open order A from a filtered queue. Read the evidence and open a preview by keyboard. | Closing the preview restores the reading position and focus to its trigger. The decision controls are reachable from the end of the required evidence, including in the narrow detail view. |
| Approve A, then choose to continue. | Show the pending submission on A. Once the service confirms approval, update A's row and any affected queue count once, then offer `处理下一单`. An explicit `批准并处理下一单` shortcut can advance at that point. |
| Start order B and enter a note. | On explicit advance, identify A in the completion message and place focus on B's heading. Load B's own evidence, choices and note. A late response for A or a background queue refresh leaves B's input and focus intact. |
| Submit B's decision and lose the response. | Keep B selected with its note and show the outcome as unknown. Check the original submission before offering a retry. If it failed, keep the input available for correction. If it succeeded, update B once, including if the operator clicked twice. |
| Return to the queue from either detail view. | Restore the query, filters, sort and list position. Focus the originating row if it still matches. If it has left the queue, identify the resolved order and focus the nearest remaining row. When none is eligible, show the result and let the operator leave the queue. |

## Cost hypothesis

Reduced repeated search, context switching and memory burden. Confirmation remains when risk warrants it. No invented measured time savings.

## Build handoff and verification

These are expected interaction outcomes. For BUILD, inspect and reuse suitable components and satisfy the [pre-code requirements](../SKILL.md#mandatory-execution-protocol), including the approved reference, Engineering Blueprint and pre-code review. In the running UI, repeat the walkthrough with keyboard and pointer on wide and narrow views. Record which responses were simulated and which focus, queue and decision outcomes were observed.
