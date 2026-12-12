---
type: PLAN
status: active brief for the builder (Sonnet), 2026-12-12
scope: WP1b of docs/plans/2026-12-12-price-book-reprice-plan.md — horo-admin groups and filters offers by role, numbers unchanged
last_reviewed: 2026-12-12
owner: product
---

# WP1b brief: horo-admin reads offer roles (refactor, numbers unchanged)

Read first: the plan above (Target, Role vocabulary, WP1) and `docs/plans/2026-12-12-price-roles-wp1a-brief.md`
(what horo-be now does). WP1a is done on branch `price-roles` in horo-be: `catalog_offers.role` and
`catalog_purchases.role` exist and are backfilled for every known id, archived history included.
Branch here: `price-roles` in horo-admin (created). **Do not commit. Do not touch horo-be or horo-fe. Do not run
`next build`** (a preview dev server on :3012 is running; the lead builds after stopping it). No price, label or
layout change: every admin page must show the same text as before.

## Goal

horo-admin stops deciding by price-named offer ids. It decides by role, read from the database:
`COALESCE(p.role, o.role)` with `o` = the `catalog_offers` row of `p.offer_id` (a purchase can be role-null when it
collided in the backfill; its offer row always has the role). For `product_events` that carry an offer id (in
`detail` or `props->>'offerId'`), join `catalog_offers` on that id for the role.

## 1. `src/lib/shop/price-set.ts` (horo-admin cannot import horo-be, so this stays a copy)

- Copy the role vocabulary and groups from `horo-be/lib/shared/types/shop.ts` (OFFER_ROLES, OfferRole, EVENT_ROLES,
  DROP_ROLES, SPECIAL_ROLES, BUNDLE_ROLES, MONTHLY_ROLES) and `LEGACY_ROLE_BY_ID`, the latter only as a fallback for
  an offer id with no catalog_offers row. Header comment: copied from horo-be, change both together.
- Remove the `*_OFFER_ID(S)` constants and the RETIRED_* id lists; replace their uses with role checks.
- OFFER_ANCHOR and EXPECTED_PRICE_MOO: key them by role, same numbers (WP2 deletes both).
- PRICED_OFFERS, BUNDLES, EXAMPLE_OFFER: by role. Labels shown on pages come from `catalog_offers.label_th` where the
  page already reads rows; keep any existing hard-coded label text only where the page has no row to read, keyed by role.

## 2. Every non-test use found by the scout (path:line from the 2026-12-12 scout)

- `src/lib/shop/pricing-model.ts` :16-22, :116-117, :171-178 (bundle / sale / drop classification, expected price).
- `src/lib/shop/pricing.ts` :6, :127 (`offer_id = ANY(MONTHLY_YEAR_OFFER_IDS)` → role `monthly.12`).
- `src/lib/shop/stats-model.ts` :14, :253, :274 (BUNDLE_OFFER_IDS → BUNDLE_ROLES).
- `src/lib/sales/sales-model.ts` :27-30, :151 (sale offer list by role) and `src/app/(dashboard)/sales/page.tsx:126`
  (`row.offerId === 'event_monthly_99'` → role `event.monthly`; the query must return the role).
- `src/lib/stats/monthly-funnel-model.ts` :20-32, :45-125, :153, :172-193 and `src/lib/stats/monthly-funnel.ts`
  :12-16, :129, :391, :460-645: regular / promo / bundle groups by role. The legacy terms map (tickets, price of
  monthly_1_199, monthly_pass_1 ...) → read quantity and price_moo from the catalog_offers row; keep the hand map only
  as a fallback for an id with no row. In the funnel, `monthly_mid_99` and `monthly_pair_149` were "promo" offers:
  their roles are now drop.mid / drop.set; the funnel's promo group must still contain them (promo = event.monthly
  plus the drop roles), so the numbers stay identical.
- `src/lib/shop/pricing-events-model.ts:56`, `price-set.ts:166`, `activity-model.ts`: any id comparison → role.
- `src/app/(dashboard)/shop/catalog/page.tsx`: show each offer's role as a small read-only label next to its id
  (the only visible addition). The create/edit form does not send a role (WP2 adds the reprice action).
- `scripts/preview/seed-volume.sql:55`: leave the ids, but set `role` on the rows it inserts (same values as the map).

## Tests

- Update the unit tests that build ids (`price-set.test.ts`, `pricing-model.test.ts`, `pricing-events.test.ts`,
  `pricing.test.ts`, `activity-model.test.ts`, `catalog-model.test.ts`, `stats-model.test.ts`,
  `sales-model.test.ts`, `monthly-funnel-model.test.ts`, `monthly-funnel.test.ts`, `FeatureFunnels.test.tsx`).
- `tests/*.localdb.test.ts`: their fixtures need the role columns; read how they get a database before running them
  and report whether you could.
- New: a purchase with null role is classified by its offer row's role; an offer id with no catalog row falls back to
  LEGACY_ROLE_BY_ID; the vocabulary copy equals the role list in the plan's table (18 roles).

## Checks you run

`bun run type-check`, `bun test` in horo-admin. No build. Report files changed (one line each), test tails, what you
could not run, and any judgment call. Under 350 words.
