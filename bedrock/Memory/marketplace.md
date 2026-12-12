---
note_type: domain-memory
domain: marketplace
project: guestpost-platform
updated: 2026-08-21
---

# Marketplace

## Listing → Service architecture (post-Phase-7)

A `MarketplaceListing` represents a **website** (or an INTERNAL_SERVICE bundle). It owns site-level fields only — title, slug, description, reviewed categories, one primary language, placement policy, source-aware buyer-safe metric summaries, country, tags, and `featured` / `verified`. The legacy listing-level `type` / `price` / `turnaroundDays` / `revisionRounds` / `warrantyDays` columns + the `ListingType` enum were **dropped in migration `20260615130000_phase7_listing_columns`** — every per-service attribute now lives on the child `ListingService` row.

`ListingService` is the orderable unit: `(listingId, serviceType, price, currency, turnaroundDays, revisionRounds, warrantyDays?, requirements?, fulfillmentSettings?, availability, version)`. One listing exposes N services; unique on `(listingId, serviceType)`. Availability: `AVAILABLE` (orderable), `PAUSED` (hidden from buyers, kept for historical order references), `WAITLIST` (visible, not orderable; favorites with matching serviceType get notified on flip to AVAILABLE).

Customer flow (locked after listing-detail pick):
1. Browse `GET /marketplace/listings` — search filters key off `services.some({availability:"AVAILABLE", serviceType?, price?, turnaroundDays?})`. Card returns `priceFrom` (min AVAILABLE price), `serviceTypes[]`, `lifecyclePhase`.
2. Open listing → service picker shows AVAILABLE + WAITLIST rows.
3. Pick a service → `listingServiceId` is locked. The order wizard collapses Service+Website into a read-only summary and cannot back-step.
4. `POST /orders` body carries `listingServiceId` + `briefData` (per-service Zod-validated payload). Server snapshots `serviceType`, `amount`, `turnaroundDays`, `fulfillmentChannel`, `listingId`, `listingServiceId`, `briefData` onto the order — later listing edits never alter an in-flight contract.

Marketplace discovery is authenticated. The marketing website has no `/marketplace` route or navigation link, and all marketplace browse endpoints (listings, detail, service picker, categories, tags, services, search, and stats) use the API's global session guard. Customer browsing remains at `/dashboard/marketplace` in the portal.

## Taxonomy, language, and placement policy (2026-07-18)

Migration `20260718180000_marketplace_taxonomy_and_listing_policies` replaces the single `categoryId` with explicit `MarketplaceListingCategory` rows. A listing must select 1–7 unique active categories from the reviewed 87-category taxonomy. DTO validation, active-category lookup, a compound join-table primary key, and a serialized database trigger jointly enforce the invariant. Marketplace filters may select multiple categories, while a listing editor cannot select more than seven.

A listing stores exactly one controlled primary language. Search can select multiple languages. The following listing attributes also store one value each: Sports/Gaming allowed, Pharmacy allowed, Crypto allowed, number of backlinks (1/2/3), link type (DoFollow/NoFollow/Sponsored/UGC), link validity (Permanent/5 years/1 year/6 months/3 months), Google News, Marked as Sponsored, and Foreign-language content allowed. These values are required in publisher and platform creation/edit flows and before submission or approval; existing migrated rows remain nullable until an inventory owner reviews them rather than receiving guessed policy values.

Buyer cards/details expose categories, primary language, link policy, and current source-specific metrics. Filters are multi-select for categories, languages, backlink count, link type, and validity, plus Any/Yes/No selectors for boolean policies. Public projections never expose raw provider rows.

GSC and GA4 metrics are quarantined as untrusted history because property ownership did not prove exact marketplace-domain binding. OAuth initiation/callback, discovery, linking, sync, schedules, daily writes, denormalized summaries, and public projection all fail closed with `GOOGLE_METRICS_DISABLED`; PostgreSQL also rejects stale-writer metric inserts. Marketplace projection, filtering, sorting, ranking, and recommendations require a current, unexpired, value-valid, exact metric-key/provider/direct-source match. Ahrefs DR accepts Ahrefs free or paid API evidence, Ahrefs organic traffic accepts paid API evidence only, Moz DA accepts Moz paid API evidence, and OpenPageRank fields accept OpenPageRank API evidence. `PUBLISHER_MANUAL`, `STAFF_MANUAL`, `ADMIN_IMPORT`, expired rows, mismatched providers, and unknown future sources remain available to authorized internal workflows but never appear in buyer responses or influence buyer discovery.

## Lifecycle phase (derived UI state)

`packages/shared/src/lifecycle/listing-phase.ts:computeListingPhase(status, ownerType, websiteVerificationStatus, availableServiceCount)` returns one of:
- PUBLISHER + DRAFT + website≠VERIFIED → `AWAITING_VERIFICATION`
- PUBLISHER + DRAFT + no AVAILABLE service → `AWAITING_SERVICES`
- PUBLISHER + DRAFT + verified + ≥1 AVAILABLE → `READY_FOR_REVIEW`
- PENDING_REVIEW → `IN_REVIEW`
- PLATFORM + DRAFT + ≥1 AVAILABLE → `READY_TO_PUBLISH`
- APPROVED → `PUBLISHED` ; PAUSED → `PAUSED` ; REJECTED → `REJECTED` ; ARCHIVED → `ARCHIVED`

Publisher lifecycle endpoints use an explicit `expectedVersion`, locked revalidation,
and the same moderation policy as staff commands:
`POST /marketplace/listings/:id/{submit,pause,unpause,archive}`. Submission gates
on an active, VERIFIED website and at least one AVAILABLE service. A publisher can
restore only its own pause, and can resubmit after a staff request-changes/archive
decision only when staff explicitly allowed resubmission. Publisher website aliases
use the same versioned policy rather than an independent status writer.

## Moderation authority and history (2026-08-21)

`ListingStatus` remains the customer lifecycle state, while `ModerationEvent` is
the append-only authority/history record for both listing and website decisions.
Each target has a current-event pointer plus `moderationVersion`; commands require
the expected version, lock Website before MarketplaceListing, update the target and
projection, append the event, and record audit/communication outbox evidence in one
transaction. Notifications are dispatched only after commit.

The shared fail-closed transition matrix computes server-side `allowedActions`.
Finance receives none. Operations may moderate publisher inventory and assigned
platform inventory; Super Admin has global archive/reopen and emergency authority.
Publishers cannot overwrite Operations or Super Admin holds, restore another
authority's pause, or escape an archive unless resubmission is explicitly enabled.
Website pause/archive changes domain availability only and never guesses or rewrites
the listing lifecycle. Legacy paused/archived/inactive records are conservatively
backfilled as `LEGACY_ORIGIN_UNKNOWN` with no invented prior state.

The applied moderation migration is checksum-pinned. A forward correction updates
only unchanged current legacy-pause projections whose complete import tuple still
matches; immutable `ModerationEvent` rows are not rewritten. Publisher-facing
history corrects the obsolete Operations wording only at presentation time and
only for the exact deterministic legacy-import tuple.

## Buyer availability and public projection (2026-08-21)

Buyer discovery and orderability require all three facts: listing `APPROVED`,
website `isActive = true`, and website verification `VERIFIED`. The same predicate
is applied to Prisma and raw-SQL search, detail/related, favorites, saved lists,
service discovery, recommendations, trending/statistics, and checkout. Order
creation locks Website, MarketplaceListing, then ListingService and revalidates the
predicate so moderation cannot race a purchase.

Buyer DTOs are true allowlist projections. Deposit-gated URLs, internal organization
and publisher identifiers, staff moderation evidence, metric storage fields,
publisher tier/trust data, raw review actors, and service fulfillment settings are
not returned. Publisher and staff DTOs use separate source-complete projections.

## Per-service brief (Phase 6)

`packages/shared/src/briefs/index.ts` exports a Zod registry keyed on `ServiceType` (8 schemas: GUEST_POST / NICHE_EDIT / EDITORIAL_LINK / OUTREACH_LINK / LOCAL_CITATION / FOUNDATION_LINK / BLOG_ARTICLE / SEO_CONTENT). `validateBrief(serviceType, payload)` returns the parsed brief; throws `ZodError` (translated to 400 with field path) or `UnknownServiceTypeError`. Snapshotted onto `Order.briefData` (JSONB); legacy `Order.title` + `Order.instructions` remain as denormalized mirrors for older renderers.

Portal `<BriefForm serviceType={…}>` (`apps/portal/src/components/BriefForm.tsx`) renders per-service field configs (text/textarea/url/number/select/tags/address).

## Ownership attribution

`MarketplaceListing.ownerType` (`PUBLISHER` | `PLATFORM`) is authoritative. Public DTOs surface `attribution = {kind, label}`:
- PLATFORM → "Listed by GuestPost.cc"
- PUBLISHER → publisher display name

For PLATFORM sites, `Website.managedByUserId` points at the OPERATIONS staffer who owns the site. Set on `POST /admin/websites` when creator is OPERATIONS; mutable via `PATCH /admin/websites/:id/assign` (validates target role; audit-logs from/to). In-flight orders' `FulfillmentAssignment` rows are NOT migrated on reassignment — only new orders route to the new owner.

The July platform-management update makes this assignment an access boundary: OPERATIONS staff can list only websites and marketplace listings assigned to them, while only `SUPER_ADMIN` can reassign a website. Staff marketplace listing filters also support `ownerType`.

## Per-service endpoints

| Method | Path | Notes |
|---|---|---|
| POST | `/marketplace/listings/:id/services` | Publisher path. Add a ListingService. |
| PUT  | `/marketplace/listings/:id/services/:serviceId` | Version-guarded update. WAITLIST→AVAILABLE flip triggers favorite fan-out. |
| DELETE | `/marketplace/listings/:id/services/:serviceId` | Soft-disable (sets availability=PAUSED). Hard delete never offered — historical orders would orphan. |
| POST/PUT/DELETE | `/admin/marketplace/listings/:id/services[/:serviceId]` | Mirror endpoints for staff-managed PLATFORM listings. |
| GET | `/marketplace/listings/:slug/services` | Lightweight service-picker fetch. |

## Features

- Categories and tags for listing organization
- Reviews and favorites for social proof (favorites can now be scoped per-serviceType for waitlist notifications)
- Saved lists for user curation
- Per-service prices on `ListingService`. Listing-level price/range fields removed in Phase 7
- Current source-aware marketplace metrics; GSC/GA4 remain quarantined until exact domain binding exists
- AI-powered recommendations (`MarketplaceRecommendation`) — now match on AVAILABLE-service overlap, not the dropped listing-level `type`
- Fraud detection flags (`MarketplaceFlag`)
- Marketplace stats include `totalServices`, `activeServices`, `servicesByType` (per-`ServiceType` count + avg price)
- Analytics: `MarketplaceListingClick.serviceType` + `MarketplaceSearchHistory.serviceType` capture which service the user picked / filtered

## Publisher Inventory UX (updated 2026-07-18)

Publisher inventory now follows the same aggregate boundary as platform inventory: the Enlist Website flow creates the publisher website and its single DRAFT listing atomically. The form captures URL/location, buyer-facing title, 1–7 required marketplace categories, one primary language, every placement-policy value, a description of at most 500 characters, and an optional first service. Manual Ahrefs organic traffic and Moz DA are persisted with provenance; Google metrics remain quarantined. It redirects to the website workspace rather than exposing a second standalone listing-creation path.

The publisher website detail page is the management home for its listing. It combines listing metadata, review-readiness checks, DNS ownership status, lifecycle actions, and the complete service menu. Service price, turnaround, revisions, warranty, currency, and availability remain version-guarded per row; historical orders retain their checkout snapshot. Submission requires an active verified domain, category, 1–500 character description, and at least one AVAILABLE service. DRAFT listings can enter moderation; REJECTED or ARCHIVED listings can re-enter only when the active moderation decision explicitly allows resubmission (publisher self-archive remains reversible).

The Listings page is a searchable overview with status, service, and category filters plus readiness and service-count summaries. It links into the website workspace for edits. Publisher metadata updates are server-allowlisted to title, description, categories, primary language, placement policy, tags, do-follow policy, and sample URL; publishers cannot change moderation status, featured/verified state, ownership, website association, metrics, or services through the general metadata endpoint.

Buyer marketplace ownership labels use brand-separated colors everywhere: PLATFORM is purple and PUBLISHER is blue. Listing cards clamp descriptions to two lines with an ellipsis, while detail pages render the complete description. The buyer filter sidebar uses padded groups and additional label-to-control spacing.

## Admin Portal UX (2026-06-28 — `apps/admin/src/app/dashboard/marketplace/page.tsx` + `[slug]/page.tsx`)

- **Critical fix**: Force-approve gate now checks `user.staffRole === "SUPER_ADMIN"` (was checking deprecated `user.role` from `UserRole` enum — never matched). Same fix applied to dispute resolution and settlement approval endpoints.
- **Admin listings endpoint** returns ALL services (AVAILABLE + PAUSED + WAITLIST) for Manage Services dialog; display fields (`priceFrom`, `serviceTypes`, `type`, `price`) computed from AVAILABLE-only subset.
- **Admin API client** (`packages/api-client/src/services/admin.ts`) added `add/update/pausePlatformListingService` methods; frontend calls `api.admin.*` instead of non-existent `api.marketplace.*`.
- **Manage Services dialog** reads directly from listing row data (included in listings response) — removed stale `servicesQuery` that read local table state.
- **Type filter cleanup**: Removed invalid "PUBLISHER_WEBSITE" option (website ownership type, not a ServiceType).
- **Field name fix**: Backend response uses `revisionRounds` (matches Prisma) — frontend type updated from `revisions`.

## Admin Preview Page (`apps/admin/src/app/dashboard/marketplace/[slug]/page.tsx`)

- Domain verification status badge added (VERIFIED/PENDING/FAILED/REVOKED)
- Approve action passes `force: true` for SUPER_ADMIN
- Status mutation signature: `{ status: string; force?: boolean }`

## Marketplace Order Page (Portal)

- Single-page order form at `/dashboard/marketplace/[slug]/order` bypasses 5-step wizard when coming from a listing. Listing summary card + BriefForm + campaign selector + Place Order → `POST /orders` → redirects to `/dashboard/orders/checkout/{id}`.

## Buyer URL Visibility (2026-07-13)

The buyer portal withholds a publisher website URL until the customer's
organization has verified successful-deposit evidence. The API is the
authoritative disclosure boundary; a positive balance, unverified ledger row,
or order draft does not unlock the URL.

### Server-authoritative URL projection (2026-07-24)

Marketplace search/detail and customer order projections now resolve permanent
website access from an organization-scoped successful `DepositAttempt`, with a
verified legacy `DEPOSIT` ledger-row fallback for credits created before the
attempt model.
`SUCCEEDED`, `PARTIALLY_REFUNDED`, and `REFUNDED` prove that a successful
deposit occurred. Locked responses omit the real website/sample/signup URL and
return an explicit access reason; CSS blur is never a secrecy boundary.
Publisher and authorized staff order views retain the website needed for
fulfillment.

## Buyer Marketplace Decision Flow (2026-07-18)

The customer marketplace is service-aware from discovery through checkout. Browse cards prioritize the information needed to compare a purchase: selected-service or starting price, service type, turnaround, categories, primary language, placement policy, current Ahrefs organic traffic, fulfillment attribution, review evidence, and URL-access state. Discovery supports deferred text search, quick service chips, category/language/policy/service/budget/current-traffic/turnaround/country filters, removable active-filter pills, mobile filters, and stable pagination.

Filtering by a service makes each card quote that service rather than an unrelated listing minimum. Price sorting also operates on the minimum matching AVAILABLE `ListingService.price`; it no longer references the removed listing-level price column. Text search includes listing title/description/slug plus category and tag names, and country/language matching is case-insensitive.

The detail page presents the service picker as the primary decision surface on mobile and a sticky purchase card on desktop. It preserves first-deposit URL protection, explains that access rule without rendering fake/blurred domain text, separates PLATFORM versus PUBLISHER fulfillment expectations, surfaces reviews and related inventory, and sends the chosen immutable `listingServiceId` into order creation. WAITLIST services create service-scoped favorites so a buyer can request availability notifications without making the service orderable.

## One Listing per Domain (updated 2026-07-18)

Canonical domains are globally unique across publisher and platform websites. Each website retains one listing (archived listings are restored/resubmitted rather than replaced), and every sellable offering is a `ListingService` beneath it. The active-listing database constraint remains the concurrency boundary while application workflows preserve the same listing id for its lifetime.

Platform websites are created only from `/dashboard/websites`. Creation writes the PLATFORM website plus its single DRAFT listing atomically; Marketplace has no independent platform-listing creation path. Platform listings and their services are edited from the Platform Website detail page.

`SUPER_ADMIN` controls platform website field edits, reassignment, pause/archive, featured/verified state, and publisher service corrections. `OPERATIONS` can create platform websites, which are always assigned to the creator, and can add/update/pause services only on assigned platform sites. Operations remains read-only for publisher listing services and can perform listing moderation (`APPROVED`, `REJECTED`, `PAUSED`).

Platform websites start `VERIFIED` because DNS ownership verification is not required. Existing GSC/GA4 account and link rows are retained only for incident-safe recovery and are disabled; configuration, discovery, linking, and sync fail closed until exact property-to-domain binding is implemented. Credential ownership remains explicit as `{ownerType: PLATFORM, ownerId: websiteId}` so any later repair cannot cross website trust boundaries.

## Features

- Categories and tags for listing organization
- Reviews and favorites for social proof (favorites can now be scoped per-serviceType for waitlist notifications)
- Saved lists for user curation
- Per-service prices on `ListingService`. Listing-level price/range fields removed in Phase 7
- Current source-aware marketplace metrics; GSC/GA4 remain quarantined until exact domain binding exists
- AI-powered recommendations (`MarketplaceRecommendation`) — now match on AVAILABLE-service overlap, not the dropped listing-level `type`
- Fraud detection flags (`MarketplaceFlag`)
- Marketplace stats include `totalServices`, `activeServices`, `servicesByType` (per-`ServiceType` count + avg price)
- Analytics: `MarketplaceListingClick.serviceType` + `MarketplaceSearchHistory.serviceType` capture which service the user picked / filtered

## Key Models

`MarketplaceCategory`, `MarketplaceListingCategory`, `MarketplaceTag`, `MarketplaceListing` (+ `ownerType`, placement policy, `ListingLinkType`, `ListingLinkValidity`), **`ListingService`**, `MarketplaceListingTag`, `MarketplaceListingImage`, `MarketplaceReview`, `MarketplaceFavorite` (+ optional `serviceType` for waitlist scope), `MarketplaceSavedList`, `MarketplaceSavedListItem`, `MarketplaceListingView`, `MarketplaceListingClick` (+ `serviceType`), `MarketplaceSearchHistory` (+ `serviceType`), `MarketplaceRecommendation`, `MarketplaceFlag`, `ListingFulfillmentRule`, `PublisherProfile`. **Dropped**: `MarketplacePricingTier` (Phase 5), `Service` (Phase 7 part 1), `ListingType` enum + 5 listing columns (Phase 7 part 2), and the listing's legacy single `categoryId` (taxonomy migration).

## Key Files

- `apps/api/src/modules/marketplace/`

## 2026-07-24 secure order entry validation

- Marketplace order links preserve the selected `service` query through authentication redirects.
- Target keywords accept comma/newline-separated input, enforce shared limits, trim and deduplicate without silent truncation.
- Website URL disclosure is decided by the API from verified organization deposit evidence; locked responses do not include the raw URL.
- Customer-supplied guest-post articles are accepted with the validated brief and remain separately versioned from fulfiller submissions.


## Marketing entry to buyer marketplace (2026-12-12)

The public marketing header's **Sites** link opens the customer portal marketplace; discovery remains authenticated. Buyer listing cards show current buyer-eligible Moz DA, Ahrefs DR, and Ahrefs organic traffic. Semrush traffic is shown as unavailable until it has an approved public metric source. The **Order now** call to action opens the listing detail page so the customer can select an available service through the existing order flow.
