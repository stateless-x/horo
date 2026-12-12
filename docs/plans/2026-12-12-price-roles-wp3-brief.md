---
type: PLAN
status: active briefs for two builders (Sonnet A and Sonnet B), 2026-12-12
scope: payment fix for orders paid after a reprice (A) and the WP3 code (B) of docs/plans/2026-12-12-price-book-reprice-plan.md
last_reviewed: 2026-12-12
owner: product
---

# Briefs: reprice-chain fix (A) and WP3 code (B)

Context: WP1 and WP2 are done, uncommitted, on branch `price-roles` in horo-be, horo-fe and horo-admin (read the plan and
the WP1a, WP2 briefs next to this file). Owner decisions 2026-12-12: cut the catalog from 17 offers to 9 (decision log
`~/product-decisions/horo/2026-12-12-monetize.md`, addendum 2), build the fix in A, ship WP1–WP3 together, then the owner
reprices and archives in the live admin.

Rules for both: do not commit; never touch production (`.env.local` files point at it: set `DATABASE_URL` and
`REDIS_URL=` explicitly every time); no `as any`, no swallowed catches; root cause in one sentence before fixing a test;
DB tests inside `describe.skipIf(!WALLET_TEST_DATABASE_URL)`. **A and B run at the same time in the same checkout:**
touch only your own files (lists below); if you need a file of the other's list, stop and report. A uses database
`horo_test_wp1`, B uses `horo_test_wp3` (create it: `createdb -T horo_test_wp1` inside `local-postgres`). Run only your
own test files plus the files you changed against the DB; run the full no-DB `bun test` once at the end.

## A. An order paid after its offer was repriced still gets the ticket (payments: Opus review before ship)

Today (WP2 review): Flow A quotes `orders.offer_id` + price; if the offer is repriced before the payment is fulfilled,
`order-fulfilment.ts` exchange → `catalog.purchase` → `assertBuyable` throws `OfferUnavailable`/`PriceChanged`, a
`catalog_fulfilment_failures` row is written, the มู stays, no ticket; admin `retryFailure` re-buys the archived id and
can never succeed.

Build: one helper, used by both `order-fulfilment.ts` exchange and `catalog-admin.ts` retryFailure. On
`OfferUnavailable` or `PriceChanged` for an order's quoted offer: follow `catalog_price_changes` from `from_offer_id` =
the quoted id forward to the role's current published offer (several reprices in a row). If its price ≤ the quoted price,
`purchase` it at its own price with the same idempotency key (`order:<id>`); the reader keeps the difference in มู.
Otherwise, or when the chain does not lead to a published offer (a plain admin archive writes no change row, so it is
never followed: archive stays a kill switch), record the failure exactly as today. `assertBuyable` and every
eligibility rule stay untouched. No change to checkout, the webhook, Stripe, or wallet crediting.

Tests: lowered → done, balance = credit − new price, no failure row; raised → failure row, มู kept; plain archive → not
followed; two reprices in a row → follows to the last; drop role repriced mid-window → followed and still once per month;
webhook replay → exactly one purchase; admin retry of an old failure → follows.
A's files: `src/lib/order-fulfilment.ts`, `src/lib/catalog-admin.ts` (retryFailure only), a new helper file, new test file.

## B. WP3 code

1. **Seed never revives an archived role.** `catalog.ts` seed (`occupied`, ~line 476) fills a role only when it has no
   published offer, so archiving a cut role in admin would bring it back on the next deploy. Change: fill a role only
   when **no offer row of that role exists in any status**. Keep every role in `SEED_OFFERS` (PRODUCT_OF_ROLE derives
   from it); leave seed prices as they are (production is the truth; owner decision not to churn seed ids). Test: archive
   a role, run the seed, the role stays empty.
2. **Pack ladder** (`src/lib/pricing.ts`, `lib/shared/types/wallet.ts`, then `bun run sync:types`): offered packs become
   p50 (฿49 = 49), p100 (฿99 = 99), new **p149b** (฿149 = 149 + 6 = 155), p299b (฿299 = 329), p499b (฿499 = 574).
   p189b and p999 stop being offered; every existing pack id keeps its meaning (old orders). Add p149b to PACK_IDS.
3. **Best value from the API**: `GET /api/wallet` marks `bestValue: true` on the offered pack with the largest bonus
   percent; horo-fe stops hard-coding `'p999'` and reads the flag (find `p999` / best-value in horo-fe src).
4. `src/lib/feature-flags.ts`: the `monthly_drop` description stops naming "139 มู" (say what it does, no price).
5. **Shop with cut products**: confirm a product whose offers are all archived (bundle_set, bundle_exam after the cut)
   disappears from `/api/shop` and the horo-fe Shop with no empty card or category; if not, fix it. Test.
6. `docs/shop-pricing.md`: rewrite to the new rules (a struck price is a charged price for 30 days, or the contents'
   everyday price for a special; specials about 30% under everyday; at most one deal on a paid door; at most two
   options per item in the Shop), the 9-offer catalog, the pack ladder, and the runbook from the plan. Delete the
   "single discounted less than a pack" rule and the 40–45% chip band. Change its doc tests in the same commit.
B's files: `src/lib/catalog.ts` (seed only), `src/lib/pricing.ts`, `lib/shared/types/wallet.ts` (+ synced copies),
`src/routes/wallet.ts`, `src/lib/feature-flags.ts`, horo-fe wallet/pack UI files, `docs/shop-pricing.md`, their tests.

## Report (each, under 350 words)

Files changed, root causes, test tails (own files on your DB, full no-DB run), horo-fe type-check + tests (B), what you
could not run, judgment calls.
