---
type: SPEC
status: active; the 2026-12-12 price book is deployed in horo-be, horo-fe and horo-admin, and the owner-approved live prices were set in horo-admin on 2026-12-12 (everyday) and 2026-12-14 (the two event specials)
scope: how Shop prices, struck prices, offers, event specials and the top-up packs are made, shown and changed (roles, the reprice action, the pack ladder, the runbook)
last_reviewed: 2026-12-14
owner: product
---

# Shop pricing: how we make a price

One page for anyone changing a price in the Shop, the mini shop (the buy dialog at a paid door) or a sale. Code wins over this page where they disagree. The reasoning and numbers are in `~/product-decisions/horo/2026-12-12-monetize.md` (owner's local decision log, not in the repo, addendum 2 for the cut). The build is in `docs/plans/2026-12-12-price-book-reprice-plan.md`.

## What a price is now

- **Every sellable price is a `catalog_offers` row.** Code never names a priced offer id. It talks about a **role**, a stable slot such as `monthly.1` or `event.heart_3` (`horo-be/lib/shared/types/shop.ts`, synced to horo-fe). At most one published offer per role (a partial unique index). An offer id is opaque (`monthly.1@20261214`) and never carries its price.
- **The database is the truth.** The catalog seed (`SEED_OFFERS` in `horo-be/src/lib/catalog.ts`) only bootstraps a role that has **no offer row in any status**: fresh and test databases. Archiving a role in horo-admin leaves it empty for good; a deploy never brings it back or undoes an admin's price. The seed's prices are the pre-reprice ones on purpose (no id churn); do not read prices from it.
- **Packs are code**, in one file: `horo-be/src/lib/pricing.ts` (`PACKS`, `OFFERED_PACK_IDS` in `lib/shared/types/wallet.ts`). Orders and the payment path depend on them. horo-fe and horo-admin read them from the API; they keep no copy.

## The two prices a reader sees

| Tier | What it is | Charged? | Shown as |
| --- | --- | --- | --- |
| Offer | the price we sell at | Yes | the bold price |
| Struck price | a higher price next to it | **Always a price someone was or can be charged** | struck-through number plus a "ลด N%" chip (the percent is floored, never rounded up) |

There is no hand-typed anchor anywhere. A struck price comes from one of two sources (`horo-be/src/lib/strike.ts`):

1. **Everyday offer** (monthly, heart, check, exam): the price it had before its last reprice, kept as `strike_price_moo` until `strike_until` (30 days). Set only by the reprice action, only when lowering and only if the admin ticks "แสดงราคาเดิมขีดฆ่า 30 วัน". After 30 days the strike disappears by itself.
2. **Special** (event.\*, drop.\*): the sum of the everyday prices of what it contains, computed at read time (event.monthly strikes monthly.1, event.heart_3 strikes heart.3). The everyday offer's own strike is never used.

Nothing to strike means the API sends the price as its own struck price and 0%: the app shows no strike.

## The rules

1. **A struck price is a charged price for 30 days**, or the contents' everyday price for a special. Never a number that nobody paid.
2. **Specials sit about 30% under the everyday price** of what they contain. They exist only inside a sale event (โปรวันคู่, Songkran, Halloween: `EVENT_OFFERS` in `horo-be/src/lib/sale-events.ts`), once per reader per event, and are never listed in the Shop outside it.
3. **At most one deal on a paid door.** The mini shop at a door shows the 1-ticket everyday offer and at most one deal (a live sale-event or first-month special of that product; the cheaper if several); every multi-ticket offer is left to the Shop (`miniShopOffers` in `horo-fe/src/features/shop/offer-display.ts`). While a sale event is live and the reader may buy `event.monthly`, that special is the deal and nothing else is stacked on it.
4. **At most two options per item in the Shop.** The product page keeps both the 1-ticket and the 3-ticket offer. More choices lose the reader (in 90 days every bundle, ดวงเดือน 12, รู้ใจ 5, the exam offers and the drop's set had 0 picks).
5. **Every price must be buyable with the packs.** A price is covered by one pack; the leftover is the pack's bonus plus what the price does not use, and never expires. Keep the leftover small (table below).
6. Promo tickets expire at the end of their month; say so where the offer is shown.

Chips are no longer held to a band: the old 40 to 45% band and the "a single is always discounted less than a pack" rule are gone, because a strike is now a real previous price and not a designed number (ดวงเดือน 1 shows 47%, ดวงเดือน 3 shows 35%).

## The catalog: 9 offers

Owner decision 2026-12-12 (addendum 2): 17 offers cut to 9. The prices below were set in horo-admin (checked on its catalog page on 2026-12-14); the live price of a role is always what `GET /internal/price-book` says (horo-admin's pricing panel).

| Role | Offer | Price (มู) | Strike for 30 days | Where it is sold |
| --- | --- | --- | --- | --- |
| `monthly.1` | ดวงเดือน 1 | 99 | 189 (47%) | Shop and the monthly door |
| `monthly.3` | ดวงเดือน 3 | 249 | 389 (35%) | Shop only |
| `monthly.first` | ดวงเดือนแรก | 49 | none | the monthly door, once per reader (WP4, behind flag `monthly_first`, not built yet) |
| `heart.1` | รู้ใจ 1 | 49 | 69 (28%) | Shop and the ดวงคู่ door (the door adds event.heart_3 during an event) |
| `heart.3` | รู้ใจ 3 | 99 | 169 (41%) | Shop only (the ดวงคู่ door shows รู้ใจ 1, plus event.heart_3 during an event) |
| `exam.1` | ดวงสอบ 1 | 49 | 69 (28%) | the exam page only (its door opens the mini shop; no Shop card, `shopGridCategories`; the exam-countdown recommendation card can still feature it) |
| `check.10` | ดูเพิ่ม 10 ครั้ง | 49 | 99 (50%) | only when the free checks run out |
| `event.monthly` | event ดวงเดือน 1 | 69 | monthly.1 everyday (99): 30% | inside a sale event |
| `event.heart_3` | event รู้ใจ 3 | 69 | heart.3 everyday (99): 30% | inside a sale event |

Cut (archived in horo-admin, nothing else to do; the seed will not bring them back): `monthly.12`, `heart.5`, `bundle.pair`, `bundle.full`, `bundle.exam_heart`, `event.heart_5`, `event.pair`, and the monthly drop (`drop.mid`, `drop.set`; also switch the `monthly_drop` flag off). A product whose offers are all archived (the bundle products) disappears from `/api/shop` and from the horo-fe Shop with no empty card; a category with no product goes too. Past purchases and analytics of every cut or renamed id still group by role through `LEGACY_ROLE_BY_ID`.

**Not a ticket: ดูเพิ่ม 10 ครั้ง.** `check.10` (product `compat_check_pack`) sells 10 more free ดวงคู่ checks after the 5 free ones in 24 hours run out. It is priced per check, has no expiry, no promo, no month scope, is in no event, and is not in the ticket history. Cost to serve is about 8.7 on 99 (9% of the price) at the old price; recheck at 49.

**ดวงสอบ** (`exam.1`) is sold on the exam page only; its reading has its own rules in `horo-be/docs/exam-reading.md`.

## Top-up packs

`OFFERED_PACK_IDS`, five packs, the bonus grows with the price paid:

| Pack | Pay | Get | Bonus |
| --- | --- | --- | --- |
| `p50` | ฿49 | 49 | 0% |
| `p100` | ฿99 | 99 | 0% |
| `p149b` | ฿149 | 149 + 6 = 155 | 4% |
| `p299b` | ฿299 | 299 + 30 = 329 | 10% |
| `p499b` | ฿499 | 499 + 75 = 574 | 15% |

`p189b` (฿189 = 199) and `p999` (฿999 = 1,199) are no longer sold. Every old pack id keeps its meaning so old orders and history resolve; an id never changes meaning (a changed ladder is a new id).

**คุ้มสุด** is data: `GET /api/wallet` marks `bestValue: true` on the one offered pack with the largest bonus percent (today `p499b`, 15%; a tie goes to the cheaper pack; none when no pack gives a bonus). horo-fe shows the tag on whatever pack carries the flag; it names no pack.

**Fit with the prices.** With the targets above: 49 is exact on `p50`; 69 leaves 30 and 99 is exact on `p100`; 249 leaves 80 on `p299b`. 80 is above the old limit of 75 left over; the owner delegated this call ("do what u see fit", 2026-12-12) and the agent accepted 80 for 249 (decision log); that replaces the 75 limit. If a price is added, check this table first.

## Sale events and the monthly drop

- **Event specials**: `event.monthly` and `event.heart_3` only. The generator `ensureEvents` links the published event offers to each generated event. Changing a role's price is refused while a live event links its offer (see the runbook).
- **The monthly drop** (`horo-be/src/lib/monthly-drop.ts`, flag `monthly_drop`) is cut: the flag stays off, there is no code change, and its two roles are archived. If it is ever turned on again its roles need offers and prices first.
- **Late-month bonus** (`horo-be/src/lib/monthly-late-bonus.ts`, flag `monthly_late_bonus`, default off): the end-of-month price drop is cut, so the late gap is filled by value, not a second price. From Bangkok day 22, opening the current month with a paid everyday ticket also gives one free ticket for next month, same door and price. It is never a second price: no offer, no catalog row.
- A reader who already holds a usable promo ตั๋วดวงเดือน for the current month cannot buy a second promo for it. Promo tickets expire at 00:00 Bangkok on the 1st of the next month and stay in the ticket history as derived `expired` rows (`horo-be/docs/shop.md`).
- Events, dates and the modal: `horo-be/docs/shop.md` (sale events) and `horo-fe/DESIGN.md` ("Signature: โปรวันคู่").

## Honesty rules

- No label like "ราคาปกติ" or "ราคาเดิม" next to the struck number, and no copy saying the price "was" that. The strike and the chip only.
- The same struck price on every surface for the same offer: the Shop card, the dialog, the mini shop and the sale modal all render one `ShopOffer` from the catalog API (`horo-be/src/lib/catalog.ts`), through `horo-fe/src/features/shop/offer-choices.tsx`.
- If a reader or complaint reads a strike as false, reprice again without a strike; the price stays.

## Runbook: how to change a price

1. horo-admin > Shop > catalog > the offer > **เปลี่ยนราคา** (an offer that has a role).
2. Type the new price. Lowering: keep "แสดงราคาเดิมขีดฆ่า 30 วัน" on if you want the old price struck. Raising: no strike is possible.
3. Check the preview (price, struck price, chip), save. horo-be archives the old row and publishes the new one in one transaction, with the admin as the actor (audit row in `catalog_price_changes`). Readers see the new price at once. No code, no deploy, no CI run.
4. **An order already quoted** (a reader scanned a QR for the old price): paid after a lowering reprice, the ticket is bought at the new, lower price and the reader keeps the difference in มู. Paid after a raise, or after a plain archive, the มู is credited and the reader buys again (an admin sees a fulfilment failure; an archive is a kill switch and is never followed). This ships with part A of `docs/plans/2026-12-12-price-roles-wp3-brief.md` (built, reviewed and accepted, in the same release as WP1 to WP3).
5. **During a live sale event** the special's price cannot change; wait for the event to end or end it. Upcoming events are relinked to the new offer in the same transaction.
6. **Cut a product or role**: archive its offers in the catalog. Nothing else; the seed leaves it alone.
7. **A new product or a new pack is still code**: a role for a product (`lib/shared/types/shop.ts`, `bun run sync:types`), `pricing.ts` and `OFFERED_PACK_IDS` for packs; one horo-be release.
8. Afterwards: look at the Shop and one mini-shop dialog, and update this page if a rule changed.

## Tests that hold this page

`horo-be/tests/sale-events.test.ts` (the strike of every special from the everyday prices), `tests/reprice.test.ts` (the reprice transaction, strike expiry, refusals), `tests/offer-roles.test.ts` (roles, the seed fills only an empty role), `tests/catalog-cut-roles.test.ts` (an archived role stays empty after the seed; a cut product leaves the Shop), `tests/wallet.test.ts` (the ladder, leftovers, `bestValue`), and horo-fe `src/features/wallet/wallet.test.tsx` (the tag follows the flag).

## Done when

A price change is made in horo-admin alone, shows the same on every surface, a struck price on screen is one someone was charged in the last 30 days (or the contents' everyday price), and this page names the rule that was used.

FRESH before → after (2026-12-12, re-scored after review): F 3→3 (index line in docs/README.md reworded to the new content and its plan entry now says built, held to ship) · R 2→2 (the stale 10-25 table, `OFFER_ANCHOR` and id-encoded prices are gone and claims were checked against `pricing.ts`, `strike.ts`, `offer-display.ts` and the tests, but the 9-offer prices are targets not live data, and the reprice-chain and pack ladder are not deployed, so it does not reach 3) · E 2→3 (the 17-row id table and id history were removed; three small tables and short rules) · S 3→3 (one spec; shop.md and wallet.md keep the mechanics) · H 3→3 (each rule names its file or role; the runbook is stepwise). Total 13/15 (A band) → 14/15 (A).

FRESH before → after (2026-12-14): F 3→3 · R 2→2 (the status line no longer says the work sits on a branch, and the live
offer prices were checked on the admin catalog page; strikes, packs and the WP4 note were not re-checked, so not 3) · E 3→3 ·
S 3→3 · H 3→3. Total 14/15 (A) → 14/15 (A).
