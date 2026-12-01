# Example: consumer mobile course booking

## Request

“做一个手机端健身课程预约 App，让用户快速找到合适的课、预约，并方便改期或取消。”

## Task

Actor: member.
Objects: course, instructor, slot, location, booking and cancellation policy.
Outcome: choose a class, confirm availability, book and manage later changes.

## Layout, color and component style

Discovery/search with a horizontal date strip, compact secondary filter sheet trigger, clean course list items, focused detail/slot selection and a bookings area. No default dashboard or FAB.

- **Layout & component hierarchy**: Treat date as a direct horizontal strip (`今天 · 周六 · 周日 ...`) and collapse secondary facets (`类型 / 地点 / 难度`) into a compact filter chip with active-condition summary so courses appear immediately above the fold instead of below four cramped dropdown boxes. Make each course row directly tappable with right-aligned `tabular-nums` time (`10:00`), clear instructor/studio metadata and a subtle chevron—do not repeat a heavy `[查看时段]` button on every card; reserve the single prominent filled CTA for the slot confirmation bar/sheet.
- **Color & status calm**: Keep the canvas and course rows on a quiet low-chroma ground (starting from exact [personal-color-preferences](../references/personal-color-preferences.md) tokens—such as Scheme C `#fefeff` / `#f1e5dc` / `#d1eaf8` / `#bbe2f7` or Scheme B `#F9EDEB` cream with one chosen primary accent—plus deep readable charcoal ink companions when no brand palette exists). Render open capacity in calm secondary text (`余 6 位`), use a soft tonal warning cue only when nearly full (`仅剩 1 位`), render sold-out slots with muted ink and explicit `已满` text rather than washed-out container `opacity`, and visually distinguish `当前已约` (quiet bordered card) from `拟改期时段` (accent border + subtle tonal fill) during rescheduling.

## Blueprint

~~~text
发现课程
┌─────────────────────────────────┐
│ 搜索课程 / 教练          [筛选] │
│ [今天]  [周六 ▸]  周日    周一   │
├─────────────────────────────────┤
│ 10:00   流瑜伽 · 林教练      ›  │
│ 60 min  静安馆 · 初级   仅剩1位 │
│ ─────────────────────────────── │
│ 14:00   核心力量 · 周教练    ›  │
│ 45 min  徐汇馆 · 中级    余 6位 │
│ ─────────────────────────────── │
│ 16:30   普拉提器械 · 陈教练  ›  │
│ 60 min  静安馆 · 初级      已满 │
├─────────────────────────────────┤
│   发现      我的预约      账户  │
└─────────────────────────────────┘
~~~

## Continuity

Preserve filters on return from detail. Show booking policy before commitment. On success show booking details and update My Bookings. Handle sold-out, duplicate booking, network failure and cancellation policy conflicts.

Use a sticky bottom action only if it does not obscure content. Provide accessible controls, status labels and contrast.

## When the replacement class fills up

The member has a confirmed Saturday 10:00 booking and wants Sunday 11:00. For this example, assume the booking service releases Saturday only when it secures the new slot.

| Event | What the member sees and can do |
| --- | --- |
| Sunday has one place when the member selects it. | Show Saturday as the current booking and Sunday as the requested change. Show any applicable terms before the member confirms. |
| Another member takes the place and the service rejects the change. | Say that Sunday is full and Saturday is still booked. Keep the member in the slot picker with the chosen course and filters, mark Sunday unavailable and offer the remaining slots or a return to Saturday's booking. |
| The change was sent but the response times out. | Show the last confirmed booking and the pending request separately. Check the original request and current booking before offering another change. Match a refresh or second tap to the original request so a successful change takes effect once. |
| The service confirms the change, immediately or after reconnection. | Show Sunday as the confirmed booking in both the detail view and My Bookings. Saturday is released. |

Some services require cancellation before rebooking. In that case, explain before cancellation that the replacement place is unreserved. If cancellation succeeds and the new booking fails, show the cancellation and offer available slots. Use the service's actual change policy to decide which recovery message is accurate.

## Evaluation

Walk through discovery, booking and confirmation, then change or cancel a booking. For a change, exercise success, a sold-out rejection and a lost response. Compare the detail view and My Bookings with the booking service after each outcome.
