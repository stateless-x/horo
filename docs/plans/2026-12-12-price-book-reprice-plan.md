---
type: PLAN
status: proposed, not started (owner approved the direction 2026-12-12)
scope: make every sellable price data with a stable role, so a price change is an admin action; then ship the 2026-12-12 reprice, ดวงเดือนแรก ฿49, the exact-price door, three funnel events and an adults-only email audience
last_reviewed: 2026-12-12
owner: product
---

# Plan: one price source (offer roles) and the 2026-12-12 reprice

Why: `~/product-decisions/horo/2026-12-12-monetize.md` (owner's local decision log; the price table is its addendum).
Team (owner 2026-12-12): Opus plans and writes one brief per work package, Haiku scouts (finds references, reads files,
reports paths only), Sonnet builds one work package at a time, Opus reviews each diff. Monorepo root: /Users/purin/dev/horo.

## The problem in one line

Prices already live in `catalog_offers.price_moo`, but **offer ids carry the price** (`monthly_1_189`, `heart_1_69`) and
about 20 files in three repos branch on those ids, so a new price means a new id and edits everywhere. Two price tables
also live only in code: the struck "anchors" (`horo-be/src/lib/list-prices.ts` OFFER_ANCHOR) and the top-up packs
(`horo-be/src/lib/pricing.ts` PACKS, OFFERED_PACK_IDS). horo-admin keeps a hand copy of all three
(`horo-admin/src/lib/shop/price-set.ts`, with EXPECTED_PRICE_MOO pinned by a test), and horo-fe hard-codes the best-value
pack (`wallet-copy.ts` BEST_VALUE = 'p999') and art keyed by offer id (`src/lib/art/index.ts`).

## Target: what "centralized" means here

1. **Every sellable price is a `catalog_offers` row.** Nothing else in any repo writes a price or names a priced id.
2. **Code talks about roles, never ids.** A role is a stable slot such as `monthly.1` or `drop.mid`. At most one
   published offer per role (partial unique index). Offer ids become opaque and never encode a price.
3. **A struck price is data and is always a price someone was charged.** Everyday offers: `strike_price_moo` until
   `strike_until`, set only by the reprice action to the previous published price. Specials: the struck price is the
   current everyday price of the matching role, computed. No hand-typed anchors anywhere.
4. **A price change is one admin action:** horo-admin, Shop › catalog › an offer › "เปลี่ยนราคา": new price, "แสดงราคาเดิมขีดฆ่า 30 วัน" (on by default when lowering, unavailable when raising). horo-be archives the old row and
   publishes the new one in one transaction, with the admin as actor. No code, no deploy, no CI run.
5. **Packs stay in code, in one file** (`horo-be/src/lib/pricing.ts`), because orders and the payment path depend on them
   and they change rarely. horo-admin and horo-fe read them from the API; their copies are deleted.

### Decision record (ADR-lite)

- **Context:** the owner wants the next price change to be easy; pushes cost CI (one push per repo rule, 2026-12-08).
- **Options:** (A) one code price book in horo-be, served to admin and fe, deploy per change; (B) roles in the database,
  admin reprices with no deploy; (C) B plus packs and sale schedules in the database too.
- **Chosen: B.** Owner pick 2026-12-12 ("Admin page, no deploy"); it reuses the admin catalog editor and the
  internal catalog routes that already exist. **Not C:** packs touch order creation and the webhook path; moving them
  is a payments change with no current need (no reader has bought a pack above ฿99).
- **Consequences:** the seed only bootstraps an **empty** role (fresh and test databases); in production the database is
  the truth and a deploy never overwrites an admin's price. `SEED_SUPERSEDES` freezes as history.

## Role vocabulary (horo-be `lib/shared/types/shop.ts`, synced to horo-fe)

| Role | Today's id | After the reprice |
| --- | --- | --- |
| `monthly.1` | monthly_1_189 | 99, strike 189 for 30 days |
| `monthly.3` | monthly_3_389 | 249, strike 389 |
| `monthly.12` | monthly_12_999 | archived |
| `monthly.first` | (new) | 49, regular ticket, once per reader (WP4) |
| `heart.1` | heart_1_69 | 49, strike 69 |
| `heart.3` | heart_3_169 | 99, strike 169 |
| `heart.5` | heart_5_239 | archived |
| `check.10` | compat_check_10 | 49, strike 99 |
| `exam.1` | exam_1_69 | 49, strike 69 |
| `bundle.pair` | bundle_pair_219 | 129 (saving vs parts shown, no strike) |
| `bundle.full` | bundle_full_439 | archived |
| `bundle.exam_heart` | bundle_exam_heart_99 | 79 (saving shown) |
| `event.monthly` | event_monthly_99 | 69 |
| `event.heart_3` | event_heart_3_89 | 69 |
| `event.heart_5` | event_heart_5_129 | archived |
| `event.pair` | event_pair_129 | 99 |
| `drop.mid` | drop_monthly_139 | 79 |
| `drop.set` | drop_monthly_set_149 | 129 |

`LEGACY_ROLE_BY_ID` (same file) maps every past id, retired ones included, to its role, so analytics and history keep
grouping old purchases and events with new ones.

Special strike rule (one function in horo-be): event.monthly, drop.mid → monthly.1; drop.set → 2 × monthly.1;
event.heart_3 → heart.3; event.pair → bundle.pair. The chip stays `shownPercentOff` (floored).

## Work packages

Ship order per repo: horo-be first, then horo-fe, then horo-admin, so the frontend never names something the backend
has dropped. Owner ship rule: checks run locally, one push per repo per batch. Each WP is one commit set, revertable alone.
Release gates (WP1 review, 2026-12-12): after horo-be deploys, confirm the new image is live (a role on `/api/shop`) and
that `catalog_offers.role` and `catalog_purchases.role` exist in production (read-only `information_schema.columns`)
before pushing horo-fe or horo-admin. A failed Railway build keeps the old image and `drizzle-kit push` runs in the
background, so "horo-be pushed" alone proves nothing. Without the columns, horo-admin's /engagement and /sales return 500.
Also at the gate (read-only, owner OK): `select id, status from catalog_offers where role is null` must return no published row
(a published role-null offer would not block the seed from publishing a bootstrap offer next to it); and no order
with status pending and an unexpired expires_at for a retired pack (p189b, p999) or a soon-archived offer.

### WP1. Roles, behaviour unchanged (refactor only)

Status 2026-12-12: built and reviewed, uncommitted on branch `price-roles` in horo-be, horo-fe and horo-admin (held to ship with WP2–WP3). Checked on a local copy of production: the deploy push is additive only, the backfill gives every offer and purchase a role, and every admin page reads the same as main apart from the catalog role labels. Open nit: no test guards the offer-row-role-wins fix in stats.ts, sales-stats.ts and ticketFlow.

- horo-be schema (additive, push applies it): `catalog_offers.role varchar(32)` null, `strike_price_moo int` null,
  `strike_until timestamp` null; partial unique index `(role) where status = 'published' and role is not null`.
  `catalog_purchases.role varchar(32)` null, written on every new purchase.
- Seed: set `role` on existing rows by `LEGACY_ROLE_BY_ID` where it is null (one-time, idempotent). Seed inserts an
  offer only when its role has no published row.
- Replace every id constant in logic with role lookups: catalog.ts (single-unit price, door offer), monthly-drop.ts,
  sale-events.ts (definitions keyed by role), bundles.ts (`everydayRole` instead of `everydayOfferId`), routes.
- Catalog and sales APIs add `role` to each offer. horo-fe: shop-copy.ts, sale-model.ts, sale-preview-model.ts,
  monthly-sale-strip.tsx, art/index.ts switch to role. horo-admin: sales-model.ts, monthly-funnel-model.ts,
  pricing-model.ts group by role (purchases.role, else the legacy map).
- Anchors still come from OFFER_ANCHOR in this WP (by role now), so readers see no change.
- Acceptance: the Shop, mini shop and sale API responses for the dev user are identical before and after except the
  added `role` field (Sonnet saves both JSONs; Opus diffs them). All existing tests pass unchanged.
- Haiku scout first: list every reference to an offer id or offer-id constant in the three repos (non-test and test),
  with path:line. Opus turns it into the WP1 file list.

### WP2. Struck price as data, and the admin reprice action

Status 2026-12-12: built and reviewed (accepted), uncommitted on `price-roles` in horo-be and horo-admin (horo-fe unchanged). Local stack: only anchorPriceMoo/percentOff/savingMoo changed in the reader API; reprice route tried live (lower with strike, raise without, refused during a live event, 401 without secret, audit row). Open: (1) Flow A reprice-chain fallback for orders paid after a reprice — owner decision pending; until it ships, check no pending QR order before each WP3 reprice; (2) event.pair strikes the two single prices, not bundle.pair — moot if the 9-offer cut is approved.

- horo-be: strike from `strike_price_moo` while `now < strike_until`; specials use the rule above; OFFER_ANCHOR and the
  admin copy are deleted. Private route `POST /internal/catalog/roles/:role/reprice {priceMoo, showStrike, actor}`:
  in one transaction, insert the new offer (id `<role>@<YYYYMMDD>`, suffix on collision; label, units, badges, sort
  copied), archive the old one, set strike = old price for 30 days only if lowering and `showStrike`, audit the actor.
  Refused while a live sale event links that role's offer (message says when it ends); upcoming events are relinked to
  the new id in the same transaction.
- Once-per-reader rules move from offer id to role: new partial unique indexes on `catalog_purchases`
  `(user_id, role, scope_month)` and `(user_id, role, sale_event_id)`; old ones stay (harmless). Otherwise a mid-month
  drop reprice would let a reader buy the drop twice.
- horo-admin: "เปลี่ยนราคา" on a published offer with a role (catalog page), showing the new chip before saving;
  EXPECTED_PRICE_MOO, its warning and price-set.ts copies go; the pricing panel reads `GET /internal/price-book`
  (offered packs, roles, live prices and strikes).
- Visible change: today's never-charged anchors (330, 115, 230 ...) disappear from the Shop until WP3 sets real strikes.
  Ship WP2 and WP3 the same day.
- Tests: reprice transaction (archive + publish + strike), refusal during a live event, relink of an upcoming event,
  role uniqueness under two concurrent reprices, strike expiry at `strike_until`, special strike per role.

### WP3. The reprice itself (mostly data)

- Owner, in horo-admin: reprice the 13 kept roles to the table above and archive monthly.12, heart.5, bundle.full,
  event.heart_5. About 15 minutes, every row audited. (Opus can walk the owner through it; agents never enter the admin
  password.)
- Code, same release as WP2: `SEED_OFFERS` carry the new prices (for fresh and test databases only); packs in pricing.ts:
  OFFERED = p50 (฿49 = 49), p100 (฿99 = 99), new p149b (฿149 = 155), p299b (฿299 = 329), p499b (฿499 = 574); p189b and
  p999 retire (ids keep their meaning). horo-fe: BEST_VALUE comes from the wallet API (`bestValue: true` on the
  largest bonus) instead of 'p999'. feature-flags.ts: the monthly_drop description stops naming "139 มู".
- docs/shop-pricing.md rewritten: the "single discounted less than a pack" rule and the 40 to 45% chip band no longer
  hold (ดวงเดือน 1 shows 47%, 3 shows 35%); new rules are "a strike is a charged price, 30 days" and "specials about
  30% under everyday". Add the runbook below. Its tests change in the same commit, on purpose.
- Cutover date: not on a live sale-event day and before 2026-12-22 (the drop's day-22 set). The owner checks the sale
  calendar in horo-admin; a prod read for it needs the owner's OK.

### WP4. ดวงเดือนแรก ฿49 (behind DB flag `monthly_first`)

Carried from the WP3 review (2026-12-12): the door's one deal is picked as the cheapest special (horo-fe offer-display.ts miniShopOffers); WP4 must pick by role in the order first-month > event > drop, and `isSpecialOffer` only counts an offer with `endsAt`, so monthly.first needs to count without one. From WP3, door offer_viewed / monthly_offer_viewed no longer fire for monthly.3 and heart.3 (they left the doors): note it against the pick → QR baseline.

- Role `monthly.first`, grants one regular ตั๋วดวงเดือน that never expires (owner 2026-12-12).
- Eligible: no catalog purchase by the reader (actor user, not reversed) of product monthly_pass or bundle_set, paid
  with มู or cash (owner: "paid for any ดวงเดือน"; admin grants and free tickets don't count). Once per reader:
  unique `(user_id) where role = 'monthly.first'` on catalog_purchases, so a double tap or two tabs give one sale.
- Door precedence, one tag at a time: monthly.first (if eligible) > event.monthly > drop > monthly.1. Not listed in the
  Shop grid; shown at the ดวงเดือน door and in the mini shop with the label "เดือนแรก", no strike.
- Tests: eligibility table (new reader, wallet buyer, cash buyer, bundle buyer, admin-grant-only, refunded buyer),
  concurrent purchase gives one row and a clean "ซื้อแล้ว" answer, precedence against a live event and each drop step.

### WP5. Exact-price door and three funnel events (behind DB flag `exact_pay`; payments: owner review + Opus review)

- horo-be: order pack id `exact` (same pattern as ค่าครู `kru`): the server computes `max(offer price − balance,
  MIN_CHARGE_BAHT)` at order creation, credits that many มู (bonus 0), then the existing flow-A exchange buys the offer.
  A stale price uses the existing `price` refusal. `MIN_CHARGE_BAHT` is one shared constant with ค่าครู (today
  KRU_MIN_BAHT = 20, reason not written down; Stripe's THB minimum is about ฿10 `[A]`, confirm before choosing).
- horo-fe pack sheet, catalog context: one primary button "จ่าย ฿X" (and "เหลือ N มูในกระเป๋า" when the minimum
  rounds up), secondary link "เติมเป็นแพ็ก มีโบนัส" to today's ladder. Wallet page unchanged.
- Events (vocabulary in horo-be lib/shared/types/analytics.ts, synced): `buy_tapped` (mini shop and Shop buy button,
  offer role and price), `topup_sheet_opened`, `topup_sheet_closed` with `stage: choose | qr | paid`.
- Tests: amount math (balance 0, partial, over price, below minimum), webhook replay credits once, exchange failure keeps
  the มู (existing failure path), events written once per action.

### WP6. Adults-only email audience (needed before the January email)

- horo-be campaign sender: optional audience `adults` = birth profile age ≥ 18 in Bangkok time today; no profile =
  excluded. horo-admin campaign panel: audience picker with a live recipient count before send.
- The January email copy is a separate task (thai-ux-writer); send date 2026-12-29, after WP3 and WP4 are live.

## How to change a price after this ships (runbook for docs/shop-pricing.md)

1. horo-admin › Shop › catalog › the offer › เปลี่ยนราคา.
2. Type the new price. Lowering: keep "แสดงราคาเดิมขีดฆ่า 30 วัน" on if you want the old price struck. Raising: no strike.
3. Check the preview chip, save. The old offer is archived, readers see the new price at once; an order paid after its offer was repriced gets its มู in the wallet and the reader buys again (until the follow-up fix ships).
4. During a live sale event the special's price can't change; wait for the event to end or end it.
5. New product or new pack: that is still code (pricing.ts for packs, a role for a product), one horo-be release.

## Verification per WP (real commands, local only)

- horo-be: `REDIS_URL= DATABASE_URL=<horo_test> WALLET_TEST_DATABASE_URL=<horo_test> bun test`, `bunx tsc --noEmit`,
  `docker build --target builder` (Railway runs tests on Bun 1.1.38). New tables/columns on local DBs by hand SQL
  (local push stops on leftover catalog_* tables).
- horo-fe and horo-admin: type-check, tests, build (never `next build` while a dev server runs).
- Browser check on the fake-payment stack (horo-be-shop-fake-3021 + horo-fe-shop-fake-3010): door, mini shop, Shop,
  wallet, a paid exact-price order, the first-month offer, a sale event.
- Not verifiable locally: the real Stripe minimum, and production rows after the admin reprice (owner checks in admin).

## Risks

- Two price sources during WP1 (seed and admin): the seed must never touch a role that has a published row. Test it.
- Concurrency on reprice: the partial unique index on published role is the guard; the loser gets a clear error.
- Analytics continuity: the pick → QR baseline (3 of 17, 90 days) is keyed by offer id in product_events.detail; read
  it through LEGACY_ROLE_BY_ID or the baseline breaks.
- Scope: WP1 touches about 20 files in three repos. If it grows past about 600 changed lines, split horo-admin's
  part into its own WP.
