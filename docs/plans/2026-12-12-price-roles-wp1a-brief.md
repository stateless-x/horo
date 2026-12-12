---
type: PLAN
status: active brief for the builder (Sonnet), 2026-12-12
scope: WP1a of docs/plans/2026-12-12-price-book-reprice-plan.md — offer roles in horo-be and horo-fe, behaviour unchanged
last_reviewed: 2026-12-12
owner: product
---

# WP1a brief: offer roles in horo-be and horo-fe (refactor, no price or behaviour change)

Read first: `docs/plans/2026-12-12-price-book-reprice-plan.md` (sections "Target", "Role vocabulary", WP1).
Branches: `price-roles` in horo-be and horo-fe (already created and checked out). **Do not commit. Do not touch horo-admin
(that is WP1b). Do not run `next build` in horo-fe. Do not change any price, label, anchor or sort.**

## Goal

After this WP, horo-be logic and horo-fe never decide anything by a priced offer id. They decide by the offer's
**role**, a stable slot stored on the row. Offer ids appear only in (a) the bootstrap seed and SEED_SUPERSEDES in
`horo-be/src/lib/catalog.ts`, (b) `LEGACY_ROLE_BY_ID`, (c) OFFER_ANCHOR in `list-prices.ts` (WP2 replaces it; key it
by role now), (d) tests that seed legacy rows. Every reader-facing API response is identical to today except a new
`role` field on offers.

## 1. Shared vocabulary — `horo-be/lib/shared/types/shop.ts`

- `export const OFFER_ROLES = [...] as const; export type OfferRole = typeof OFFER_ROLES[number];` with exactly:
  `monthly.1, monthly.3, monthly.12, monthly.first, heart.1, heart.3, heart.5, check.10, exam.1, bundle.pair,
  bundle.full, bundle.exam_heart, event.monthly, event.heart_3, event.heart_5, event.pair, drop.mid, drop.set`.
  (`monthly.first` has no offer yet; WP4 adds it.)
- Role groups as role lists, replacing the id lists: `EVENT_ROLES`, `DROP_ROLES`, `SPECIAL_ROLES` (event + drop),
  `BUNDLE_ROLES`, `MONTHLY_ROLES` (every role that grants a ตั๋วดวงเดือน), and a helper `isOfferRole(x): x is OfferRole`.
- `export const LEGACY_ROLE_BY_ID: Readonly<Record<string, OfferRole>>`, every id ever used:
  - monthly.1: monthly_1_189, monthly_1_199, monthly_1_249, monthly_pass_1
  - monthly.3: monthly_3_389, monthly_3_399, monthly_3_447 · monthly.12: monthly_12_999, monthly_12_1199
  - heart.1: heart_1_69, heart_1_99, heart_ticket_1 · heart.3: heart_3_169, heart_3_199, heart_ticket_3
  - heart.5: heart_5_239, heart_5_299, heart_ticket_5 · check.10: compat_check_10 · exam.1: exam_1_69
  - bundle.pair: bundle_pair_219, bundle_pair_249 · bundle.full: bundle_full_439, bundle_full_449
  - bundle.exam_heart: bundle_exam_heart_99
  - event.monthly: event_monthly_99 · event.heart_3: event_heart_3_89, event_heart_3_99
  - event.heart_5: event_heart_5_129 · event.pair: event_pair_129
  - drop.mid: drop_monthly_139, monthly_mid_99 · drop.set: drop_monthly_set_149, monthly_pair_149
- `ShopOffer`, `SaleEventOffer` (and any other offer shape the shop, sales, monthly-pass or wallet APIs return) gain
  `role: OfferRole | null` (null = an admin-made offer with no role).
- Remove the `*_OFFER_ID` / `*_OFFER_IDS` exports from this file once nothing imports them, **except** keep what the
  seed needs by moving those literals into catalog.ts. `MonthlyOfferId` and `MONTHLY_OFFER_IDS`: see section 5.
- Then run `bun run sync:types` in horo-be (copies to horo-fe/src/lib-packages; never hand-edit the copy).

## 2. Schema — `horo-be/lib/db/schema/shop.ts` (additive only)

- `catalog_offers`: `role varchar(32)` null; `strike_price_moo integer` null; `strike_until timestamp` null (the two
  strike columns are unused until WP2; add them now so WP2 has no schema change). Partial unique index
  `catalog_offers_published_role_idx` on `(role)` where `status = 'published' and role is not null`.
- `catalog_purchases`: `role varchar(32)` null, written on every new purchase from the offer row's role.
- Local databases: apply by hand SQL (a local `drizzle-kit push` stops on leftover catalog_* tables), to `horo_dev`
  and to the test database you use, e.g.:
  `docker exec local-postgres psql -U dev -d horo_dev -c "ALTER TABLE catalog_offers ADD COLUMN IF NOT EXISTS role varchar(32), ..."`.
  Put the exact SQL you ran at the end of your report.

## 3. Backfill, in the lazy seed — `horo-be/src/lib/catalog.ts` `seed()`

- Seed offers carry their role. Insert behaviour unchanged (onConflictDoNothing by id), plus: skip a seed offer whose
  role already has a published row with another id (the database is the truth from now on; a deploy must never
  publish a second offer in an occupied role).
- Then, in the same transaction, set `role` from LEGACY_ROLE_BY_ID on `catalog_offers` and on `catalog_purchases`
  where `role is null` and the id/offer_id is in the map (one UPDATE ... FROM (VALUES ...) each; idempotent).
- If the role backfill would put two published offers in one role, the unique index throws: let it throw (no catch).
  Production today has 17 published offers in 17 distinct roles (measured 2026-12-12).

## 4. Logic by role (horo-be) — every site from the scout, non-test

- `src/lib/sale-events.ts`: EVENT_OFFERS keyed by `role` (not offerId); `eventOfferDef(role)`; DEFAULT_EVENT
  list as roles; resolving an event offer goes row → row.role → def. `anchorFor` / `listAnchorOf` look up by role.
- `src/lib/monthly-drop.ts`: DROP_OFFERS keyed by role; `dropOfferDef(role)`; `pickMonthlySpecial` returns the
  published offer of the role. `SPECIAL_OFFER_IDS` → `SPECIAL_ROLES`.
- `src/lib/bundles.ts`: BUNDLE_OFFERS keyed by role; parts name `everydayRole` (not everydayOfferId);
  `BUNDLE_PART_OFFER_IDS` → part roles; saving computed from the published offers of the part roles.
- `src/lib/list-prices.ts`: OFFER_ANCHOR keyed by role, same numbers (WP2 removes it).
- `src/lib/catalog.ts`: every `SPECIAL_OFFER_IDS.includes(offer.id)` → role check; `notInArray(catalogOffers.id,
  SPECIAL...)` → filter on role; `eq(saleEventOffers.offerId, EVENT_MONTHLY_OFFER_ID)` → join catalog_offers and
  filter `role = 'event.monthly'`; `inArray(catalogPurchases.offerId, DROP_OFFER_IDS)` → `catalogPurchases.role in
  DROP_ROLES`; `toShopOffer` / `toEventShopOffer` / `toDropShopOffer` / sales builders emit `role`; the door's
  everyday single = published offer of role `monthly.1` (or the product's single-unit rule as today, whichever the
  code does now — keep the behaviour). Purchases write `role`.
- `src/lib/catalog-admin.ts` (:14, :208, :213) and `src/lib/sale-events-admin.ts` (:125): role checks.
- Product-id checks (`product.id === 'monthly_pass'`) stay: product ids are stable.

## 5. Analytics validation

`src/lib/analytics-events.ts:121` and `src/routes/analytics.ts:22,240` validate `monthly_offer_viewed/selected`
offerId against a fixed id list. After WP2 ids are versioned, so this would reject real events. Change: accept any
offer id that is a short safe string (`/^[a-z0-9_.@-]{1,64}$/`), and type it `string`. Keep the stored shape.

## 6. horo-fe (after sync:types)

Switch to `offer.role` / `offer.role` on sale offers: `features/shop/shop-copy.ts` (:63-92 tag and copy maps keyed by
role), `features/sales/sale-model.ts:27` (rank by role), `features/sales/sale-preview-model.ts:30-34` (preview fixture:
set role, keep its numbers), `features/shop/offer-display.ts:13` (isDropOffer by DROP_ROLES), `features/shop/bundle-tickets.tsx:10`,
`features/fortune/monthly/monthly-sale-strip.tsx:24`, `lib/art/index.ts:270-275` (art keyed by role). Leave
`wallet-copy.ts` BEST_VALUE alone (WP3). Update the horo-fe tests that build offers to include `role`.

## Tests (add; existing ones keep passing, updated only where they construct ids)

- Vocabulary: every SEED_OFFERS id and every SEED_SUPERSEDES id (both sides) is in LEGACY_ROLE_BY_ID; every seeded
  role is in OFFER_ROLES; each role maps to one product only.
- DB (inside `describe.skipIf(!WALLET_TEST_DATABASE_URL)`): seed backfills role on offers and purchases; running seed
  twice changes nothing; a seed offer is not inserted when its role already has a different published row.
- **The property this WP exists for** (DB): archive `drop_monthly_139`, publish a new offer id `drop.mid@test` with
  role `drop.mid` and price 139 → the drop logic on day 15 offers and sells `drop.mid@test`; same for an event offer
  (`event.monthly@test` linked to a live event) and a bundle part (`heart.1@test` changes the pair's saving).
- New tests must not depend on test-file order and must not reach a database outside the skipIf block.

## Checks you run before reporting

- horo-be: `PW=$(docker exec local-postgres printenv POSTGRES_PASSWORD); REDIS_URL= DATABASE_URL="postgresql://dev:$PW@localhost:5432/horo_test_pricing" WALLET_TEST_DATABASE_URL="postgresql://dev:$PW@localhost:5432/horo_test_pricing" bun test` (apply the section 2 SQL to horo_test_pricing first),
  `bunx tsc --noEmit`, `bun run sync:types -- --check` (or the script's --check form).
- horo-fe: its type-check and test scripts from package.json. No `next build`.
- A backend on :3021 (horo-be-shop-fake-3021, hot reload, horo_dev) is running for the before/after API comparison;
  the reviewer runs that comparison, you don't need to.

## Report

Files changed (one line each), the SQL you ran, test/tsc output tails, anything you could not do, and any place where
keeping behaviour identical forced a judgment call. Keep it under 400 words.
