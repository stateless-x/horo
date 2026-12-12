---
type: PLAN
status: active brief for the builder (Sonnet), 2026-12-12
scope: WP2 of docs/plans/2026-12-12-price-book-reprice-plan.md — struck price as data, admin reprice action, price book route
last_reviewed: 2026-12-12
owner: product
---

# WP2 brief: honest struck prices and the admin reprice action

Read first: the plan (Target, ADR, WP2, runbook) and the WP1a/WP1b briefs next to this file. WP1 is done, uncommitted,
on branch `price-roles` in horo-be, horo-fe and horo-admin: every offer and purchase has a `role`; once-per-reader rules
are by role; `catalog_offers.strike_price_moo` / `strike_until` exist and are unused. Keep working on those branches.
**Do not commit. Never touch production. No `next build` while a dev server runs. No `as any`, no swallowed catches.**
Tests: `REDIS_URL=` empty always (horo-be/.env.local points at production Redis); DB tests inside
`describe.skipIf(!WALLET_TEST_DATABASE_URL)` (Railway's build runs `bun test` with no database).

## 1. Struck price rule (horo-be) — replaces every hand-typed anchor

A struck price is always a price someone was or can be charged. One pure module, e.g. `src/lib/strike.ts`:

- **Everyday offer** (roles in monthly/heart/check/exam): struck = `strike_price_moo` while `now < strike_until` and
  `strike_price_moo > price_moo`; otherwise none.
- **Specials and bundles** (event.*, drop.*, bundle.*): struck = sum, over the offer's contents (product, tickets), of
  that content's current everyday price: the published everyday offer of the same product and ticket count if one
  exists, else the product's 1-ticket everyday price × tickets. Use the everyday **price**, never its own strike. Shown
  only when greater than the offer's price. Contents come from what bundles.ts / the offer row already know
  (bundleIncludes); list the resulting role → contents map in your report.
- "None" means the API sends `anchorPriceMoo = priceMoo` (or `compareAtMoo = priceMoo`) and `percentOff = 0`, exactly
  as an offer with no anchor does today, so horo-fe needs no change (verify with its tests; `showsAnchor` already hides it).
- Delete `OFFER_ANCHOR` / `listAnchorOf` (list-prices.ts) and `anchorFor`; route the three callers (catalog.ts
  toShopOffer, currentSale, currentDrop, and monthlySaleOffer's `compareAtMoo`) through the new rule.
  `shownPercentOff` rounding stays. `bundleSavingMoo` = struck − price under the same rule.
- Expected visible change, on purpose: today's never-charged anchors (330, 115, 230 …) go; specials show the everyday
  price struck. Put a before/after table of every published role (price, old anchor, new strike, %) in your report.

## 2. Reprice action (horo-be)

`POST /internal/catalog/roles/:role/reprice` in src/routes/internal-shop.ts, same `x-admin-secret` guard, body
`{ priceMoo: int > 0, showStrike: boolean, actor: {id, email} }`. Logic in catalog-admin.ts, **one transaction**:

1. `SELECT … FOR UPDATE` the published offer of the role. None → 404. Same price → 400.
2. Refuse (409) while a live sale event (status scheduled, starts_at ≤ now < ends_at) links an offer of this role;
   the Thai message says when the event ends (Bangkok time).
3. Insert the new offer: id `<role>@<YYYYMMDD Bangkok>`, then `-2`, `-3` … on collision; copy every descriptive column
   (product, label, tickets/quantity, badges, sort, description, whatever the row has) except id, price, status
   timestamps and strike; status published; `updated_by_label` = actor email.
4. Archive the old row (archived_at, updated_by_label). Order the insert/archive so the published-role unique index
   is never violated inside the transaction.
5. Strike: only when `showStrike` and the new price is lower: `strike_price_moo` = old price, `strike_until` = now + 30
   days. Raising or `showStrike` false: both null.
6. Relink upcoming events (scheduled, starts_at > now) from the old id to the new id in `sale_event_offers`. Ended
   and live events keep their links (history).
7. Audit: new additive table `catalog_price_changes` (id, role, from_offer_id, to_offer_id, from_price_moo,
   to_price_moo, strike_price_moo, strike_until, actor_id, actor_label, created_at) in lib/db/schema/shop.ts, one row
   per reprice. Local DBs: add it by hand SQL (local push stops on leftover catalog_* tables); production gets it from
   the deploy push (additive).

Return the new offer. Also `GET /internal/price-book`: offered packs (id, price THB, moo, bonus — from pricing.ts, no
copy), and per role: published offer id, label, price, struck price under §1, strike_until, product. Same guard.

**Orders already quoted** (Flow A: `orders.offer_id`, top-up then automatic exchange): find out what happens today when
the quoted offer is archived between quote and payment. The reader must end with either the ticket at the quoted price
or the มู in their wallet, never neither. Report the current behaviour with file:line. Do **not** change payment or
webhook code in this WP; if it can lose money, stop and report.

## 3. horo-admin

- Catalog page: on a published offer that has a role, a "เปลี่ยนราคา" control: new price input; checkbox
  "แสดงราคาเดิมขีดฆ่า 30 วัน" (default on when lower, disabled when higher or equal); a live preview line (price,
  struck price, % off) before saving; a server action calling the reprice route through admin-api.ts / callHoroBe with
  currentActor; horo-be's error message shown as is. Follow the page's existing form and action patterns.
- price-set.ts: delete OFFER_ANCHOR, anchorOf, shownPercentOff, EXPECTED_PRICE_MOO and the PACKS copy and their
  warnings. The pricing panel and pack ladder read `GET /internal/price-book`; if horo-be is unreachable that panel says
  so (the page's existing "can't reach horo-be" pattern), no fallback numbers. Fix the stale comment at
  pricing-model.ts:264. Every other admin number must stay the same.

## Tests (same commits)

horo-be: reprice transaction (new published, old archived, strike only when lowering + showStrike, audit row); refusal
during a live event; upcoming event relinked, ended event not; two concurrent reprices of one role → exactly one
succeeds, one published offer remains; strike shown before `strike_until`, gone after; special strike per role from
the everyday price; id collision suffix; price-book shape. horo-admin: preview line math; action error passthrough;
panel with price-book data and with horo-be unreachable.

## Checks you run

horo-be: `bunx tsc --noEmit`, `bun run sync:types --check` (run sync if shared types change), the full test suite on a
local test database (`REDIS_URL= DATABASE_URL=<local> WALLET_TEST_DATABASE_URL=<local> bun test`), and `bun test` with
no database. horo-fe: type-check + tests. horo-admin: type-check + `DATABASE_URL= bun test`. Report under 500 words:
files changed (one line each), the role table, the quoted-order finding, test tails, what you could not run, judgment calls.
