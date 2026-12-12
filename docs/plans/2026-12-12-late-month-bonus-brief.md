---
type: PLAN
status: brief for one builder (Sonnet), 2026-12-12; owner approved the idea ("do it")
scope: horo-be + horo-fe; horo-admin needs no code (it lists flags from horo-be)
last_reviewed: 2026-12-12
owner: product
---

# Late-month bonus: open this month's ดวงเดือน from the 22nd, get next month free

**Why.** A ดวงเดือน opened on the 25th has a few days left to read about, so a late buyer gets less for the same 99.
The end-of-month price drop was cut (one price per door, its set had 0 picks), so the gap is filled by value, not by a
second price: from the 22nd, opening the current month with a paid everyday ticket also gives a ticket for next month.
Same door, same price, same one button; only a line of text and a free ticket. The owner turns it on in the admin.

## Rule (horo-be, one new module `src/lib/monthly-late-bonus.ts`)

- **When:** the monthly unlock route (`POST /monthly/unlock`, `src/systems/fortune/routes.ts`) opens a report whose
  `yearMonth` is the **current Bangkok month**, on Bangkok day **≥ 22** (`LATE_BONUS_FIRST_DAY = 22`), with the flag
  `monthly_late_bonus` on. Take one `now` before the transaction and use it for the day, the month and the grant.
- **Only a paid everyday ticket earns it:** the use returned by `consumeWithin` must have `source === 'purchase'` and the
  consumed grant must have no `scope_month` (not a sale/promo ticket: one deal at a time). Never for admin or promotion
  grants, so the bonus can never earn another bonus. `consumeWithin` must return the consumed grant's `scopeMonth`
  (add it; do not re-query outside the transaction).
- **What:** inside the same transaction that saves the report, one `monthly_unlock` grant: units 1, source
  `'promotion'`, `scope_month` = next month, `expires_at` = 00:00 Bangkok on the 1st of the month after next (reuse the
  month-end helper in `sale-events.ts` / `monthly-drop.ts`), `source_ref` = `latemonth:<userId>:<nextYYYY-MM>`, note
  `แถมดวงเดือนหน้า (เปิดปลายเดือน)`, actor system. Not a `bonus:` ref: those count against the streak's monthly cap and a
  streak reset deletes them (`streak-claims.ts`). Once per reader per target month: check under the wallet lock, and add
  a partial unique index on `source_ref` `where source_type = 'promotion' and source_ref like 'latemonth:%'`
  (additive, `lib/db/schema/wallet.ts`).
- A failure to grant must fail the transaction (the unlock rolls back and the reader retries): no swallowed catch.
- **Answer:** the unlock response gains `lateBonus: { yearMonth: string } | null` (the month granted).
- **Door data:** `GET /monthly/pass` gains `lateBonus: { yearMonth: string } | null` for the current month only: non-null
  when the flag is on, today is day ≥ 22, the current month's report is unopened, no sale offer is on the door
  (`offer` null), and the reader has no `latemonth:` grant for next month yet. Shared type `MonthlyPassResponse` in
  `lib/shared/types`; run `sync:types` so horo-fe gets it.
- **Flag:** `monthly_late_bonus` in `src/lib/feature-flags.ts`, parent `monthly_lock`, category `sales`, default off.
  Label `แถมดวงเดือนหน้าเมื่อเปิดปลายเดือน`. Description: `เปิด: ตั้งแต่วันที่ 22 คนที่ใช้ตั๋วที่ซื้อเองเปิดดวงเดือนนี้
  ได้ตั๋วดวงเดือนเดือนหน้าฟรี 1 ใบ (ใช้ได้เฉพาะเดือนหน้า) คนละครั้งต่อเดือน ปิด: ไม่แถม`.
- Out of scope: revoking the bonus when an admin restores the paid ticket's use (rare; the admin sees the grant).

## horo-fe (`src/features/fortune/monthly/monthly-unlock.tsx` and its tests)

- When `pass.lateBonus` is set, under the button replace nothing; add one line above "ใช้ตั๋ว 1 ใบ เปิดแล้วกลับมาอ่านได้
  ตลอด": `เปิดตอนนี้ แถมตั๋วดวงเดือน<เดือนหน้า>ฟรี 1 ใบ` (month name via the existing Thai month-label helper, e.g.
  `historyMonthLabel` or its month-only form). Same style as the existing small line; no badge, no second price.
- After a successful unlock whose answer has `lateBonus`, say it once where the page already shows its notice, e.g.
  `ได้ตั๋วดวงเดือน<เดือน>ฟรีแล้ว ใช้ได้ตั้งแต่วันที่ 1`. If the answer is lost (the existing poll path), say nothing:
  the ticket shows on next month's door.
- Check the copy with the Thai voice rules (คุณ, plain, short). No new analytics events.

## Tests

horo-be (DB tests inside `describe.skipIf(!WALLET_TEST_DATABASE_URL)`, database `horo_test_late`; pure rule tests run
without a DB): day 21 → no grant; day 22 and the last day → grant scoped to next month, expiring at its end; December →
January across the year; past month opened late → none; flag off → none; admin, promotion or sale (scoped) ticket →
none; a second unlock call / replay → still one grant; the granted ticket cannot open this month and opens next month;
`/monthly/pass` `lateBonus` null/non-null cases; the unlock answer carries it. horo-fe: line shown only with
`lateBonus`, notice after unlock.

## Rules

Do not commit. Never touch production: set `DATABASE_URL` and `REDIS_URL=` explicitly every time
(`WALLET_TEST_DATABASE_URL=DATABASE_URL=postgresql://dev:<pw>@localhost:5432/horo_test_late`, password from
`docker exec local-postgres printenv POSTGRES_PASSWORD`; never print it). Apply the new index to `horo_test_late` with a
hand-written `CREATE UNIQUE INDEX` (not `db:push`). No `as any`, no swallowed catches; root cause in one sentence before
fixing a failing test. New tests must not depend on test order or a memoized singleton. Finish with: horo-be `tsc`, your
DB test files + every file you changed against `horo_test_late`, the full no-DB `bun test`; horo-fe `tsc` + `bun test`;
`sync:types --check`. Docs: a short "Late-month bonus" paragraph in `docs/shop-pricing.md` (section "Sale events and the
monthly drop") and in horo-be `docs/shop.md` next to the drop. Report under 200 words: files, test counts, anything you
could not do.
