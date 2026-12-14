---
type: RUNBOOK
status: rehearsed 2026-12-12 on a local copy of production (every step below ran; the reader Shop matched the tables)
scope: the owner's clicks in the live horo-admin on reprice day (WP3 of docs/plans/2026-12-12-price-book-reprice-plan.md)
last_reviewed: 2026-12-12
owner: product
---

# Reprice day checklist (owner, live horo-admin, about 15 minutes)

When: after WP1–WP3 are live (horo-be, horo-fe, horo-admin pushed and checked), on a day **between Dec 14 and Dec 21**
with no sale event running (12.12 ends Dec 14 00:00; 1.1 starts Dec 30). The admin refuses a sale offer's price while
its event runs, and says when it ends.

Why this order: a sale offer's struck price is computed from the everyday price of the same tickets, so everyday prices
go first; cut offers go before repricing so the Shop never shows a bundle priced above its parts.

## 1. Turn off the monthly drop (do it by Dec 14: the drop's 139 price would start on Dec 15)
Flags › `monthly_drop` › off.

## 1b. Turn on the late-month bonus (any time before Dec 22; needs horo-be 78c50eb live)
Flags › `monthly_late_bonus` (แถมดวงเดือนหน้าเมื่อเปิดปลายเดือน) › on. From the 22nd, a reader who opens this month's ดวงเดือน with a
paid everyday ticket also gets next month's ticket free; the door says "เปิดตอนนี้ แถมตั๋วดวงเดือน…ฟรี 1 ใบ". Off again at any time.

## 2. Archive the cut offers (admin › สินค้าในร้าน (/shop/catalog) › the offer row › "เก็บข้อเสนอ", then OK)
| Offer slot | What it is today |
|---|---|
| monthly.12 | ดวงเดือน 12 ใบ 999 |
| heart.5 | รู้ใจ 5 ใบ 239 |
| bundle.pair | ชุดดวงเดือน + รู้ใจ 219 |
| bundle.full | ชุดใหญ่ 439 |
| bundle.exam_heart | ชุดดวงสอบ + รู้ใจ 99 |
| event.heart_5 | โปรอีเวนต์ รู้ใจ 5 ใบ 129 |
| event.pair | โปรอีเวนต์ คู่ 129 |
| drop.mid | ดรอปกลางเดือน 139 |
| drop.set | ดรอปชุด 2 ใบ 149 |

Products left with no live offer (the bundles) disappear from the reader Shop by themselves; no product archive needed (rehearsed).

## 3. Reprice everyday offers (the live offer row › "▸ เปลี่ยนราคา" › type the price › keep "แสดงราคาเดิมขีดฆ่า 30 วัน" ticked › read the line "ผู้ใช้จะเห็น …" › "เปลี่ยนราคา" › OK)
| Slot | From | To | Readers see for 30 days |
|---|---|---|---|
| monthly.1 | 189 | 99 | ~~189~~ 99, ลด 47% |
| monthly.3 | 389 | 249 | ~~389~~ 249, ลด 35% |
| heart.1 | 69 | 49 | ~~69~~ 49, ลด 28% |
| heart.3 | 169 | 99 | ~~169~~ 99, ลด 41% |
| check.10 | 99 | 49 | ~~99~~ 49, ลด 50% |
| exam.1 | 69 | 49 | ~~69~~ 49, ลด 28% |

## 4. Reprice the two sale offers (no strike box; the struck price is the everyday price)
**Done 2026-12-14** (scheduled task): new offers `event.monthly@20261214` and `event.heart_3@20261214`, both 69 มู. The admin is now at https://admin.สายมู.com (the old `admin-horo.up.railway.app` address returns 404).

| Slot | From | To | Readers see during a sale |
|---|---|---|---|
| event.monthly | 99 | 69 | ~~99~~ 69, ลด 30% |
| event.heart_3 | 89 | 69 | ~~99~~ 69, ลด 30% |

## 5. Check as a reader
Open สายมู.com signed in (not the admin): Shop shows 6 everyday offers (the 2 sale offers appear only during a sale), no bundle and no drop; the ดวงเดือน door
shows 99 with 189 struck; the top-up sheet offers ฿49 / ฿99 / ฿149 / ฿299 / ฿499. Tell the agent; it checks the
production rows read-only with your OK.

ดวงเดือนแรก ฿49 (monthly.first) comes later with WP4, behind its own flag.

## Rehearsal notes (2026-12-12, local copy, nothing in production)
- The order archive → everyday → sale also works; the sale step is refused while a sale runs and names its end time.
- After a restart no archived offer came back; the upcoming 1.1 sale pointed at the new sale offers.
- Each saved price is a new row named `<slot>@<date>` with the admin's email on it, plus one row in `catalog_price_changes`.
