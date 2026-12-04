# FAYDARENT — selective frontend integration

## Goal and destination
Keep `ezadin2/starter-app-clone` as the only final application. Retain its routes, authentication, permissions, service calls and working workflows; selectively adapt presentation improvements from `ezadin2/screenshot-perfect`.

**Confirmed delivery:** prepare downloadable changed source files for the user to apply to `starter-app-clone`. This Lovable project is a blank template, not the primary application, and will not become a second final application. Stage the primary-based integration separately, preserve repository metadata, and include an application guide and changed-file inventory in the download. No direct write access to the named GitHub repository has been established; applying the download to that repository remains the user's step.

## Audit findings
Both public repositories and the live application were accessible on December 4, 2026. Inspected source archives: primary commit prefix `1dbab2f`; secondary `43971e9`. No imported scripts were executed and the primary archive's `.env` was excluded from inspection.

### Primary application
- React 19, TanStack Start/Router, React Query, Tailwind v4, Radix/shadcn controls, Lucide, Recharts, PDF and QR libraries.
- 16 content routes: `/`, `/admin`, `/agreements/$id`, `/categories`, `/dashboard`, `/how-it-works`, `/legal`, `/list-property`, `/owner`, `/rentals`, `/rentals/$id`, `/renter`, `/safety`, `/signin`, `/verify-agreement/$id`, `/verify`.
- A same-origin `/api/backend/*` proxy forwards to the hosted FaydaRent REST service. Authentication and some dashboard queries use the existing account/database client directly. Preserve these boundaries rather than copying a second data layer.
- Source references 13 tables: audit logs, bookings, categories, listings, notifications, payments, platform settings, profiles, reports, reviews, subscriptions and user roles. It also references the `admin_set_role` RPC. These are code references, not verification of the deployed schema.
- Owner features include overview, listings, listing creation/editing, plans, requests, agreements, payments and reviews. Renter features include overview, requests, saved rentals, agreements, payments, reviews and support.
- Shared workflows include booking chat, disputes, handover evidence, payment dialogs and agreement verification. Existing tests cover API behavior, listings, validation, booking conflicts, agreements, favourites and dialogs.
- No database schema migrations or record exports accompany either archive. This frontend task will not recreate, seed or migrate the existing database.

### Secondary application
- Same framework and route set; many shared UI primitives are unchanged.
- Useful additions: workspace account menu and mobile drawer refinements; stacked mobile tables; profile settings; renter application progress; identity badges; owner tenants screen; expanded owner/renter presentation.
- Owner route grew from 1,387 to 3,799 lines; renter from 638 to 2,028. Copying entire routes would compound maintenance risk and mix presentation changes with additional behavior.
- The secondary client explicitly falls back to an in-memory mock client when connection settings are absent. **Exclude the mock client and fallback entirely.**
- Secondary presentation also depends on its translation helper and extra CSS tokens. Adapt the needed presentation to primary interfaces; do not silently add a new language-switching feature.
- Some secondary status styles use hardcoded colors, and its custom mobile drawer has no complete focus-management implementation. Reuse the layout ideas, not those shortcomings.

### Live reference
Reviewed homepage content and screenshot, rental discovery, one furnished-studio detail page and sign-in. The live marketplace displayed 11 listings, search/sort/filter controls, listing prices and details, rental terms, amenities and reviews. It supports homes, vehicles and equipment, not homes alone. Uploaded references inform dense, scannable discovery and workspace layouts; they are not app imagery.

**Not verified:** signed-in owner/renter/admin behavior, payment processing, database policies, all production endpoints, every breakpoint or a security scan. Public page reads are not substitutes for signed-in workflow testing.

## Integration map
| Secondary source | Primary target | Treatment |
|---|---|---|
| `components/dash/DashShell.tsx` | Existing shared workspace shell | Adapt navigation, account dropdown, alerts and drawer; retain role gates, sign-out and query behavior. Use existing accessible Sheet/Dialog controls. |
| `components/dash/parts.tsx` | Existing dashboard primitives | Adapt stat grid, status labels and mobile table presentation. Keep existing helpers and action semantics; move colors into semantic tokens. |
| `components/dash/ProfileSettingsPanel.tsx` | Existing owner/renter profile areas | Extract shared presentation only after matching existing profile fields, save behavior and reset-password completion. Do not introduce new validation rules. |
| `components/dash/BookingTimeline.tsx` | Renter requests | Display only statuses confirmed by the primary workflow; do not infer escrow or approval stages from the secondary labels. |
| `components/site/IdentityVerifiedBadge.tsx` | Existing verification display | Reuse visual treatment while preserving the primary verification meaning and source. |
| Secondary owner overview/listings/forms/requests/tenants | Primary owner page | Integrate section by section. Derive tenant views only from existing authorized records and supported actions. Retain plans, reviews and all current dialogs. |
| Secondary renter overview/saved/requests/agreements/payments | Primary renter page | Adapt layouts and details while keeping original mutations, viewing steps, reviews and support. |
| Secondary public header/discovery/cards/details | Primary marketplace | Keep the primary homepage's complete content and all rental categories; adapt search, filters, listing grid and detail layouts selectively. |

## Ordered implementation
1. **Establish the primary baseline for the download.** Use the inspected primary source as the staging base. Keep its framework versions and repository metadata intact. Record the primary route/action inventory and run existing tests once source execution is appropriate.
2. **Unify the design system.** Deep emerald, warm ivory, champagne gold and charcoal, restrained borders/shadows, modern typography, consistent spacing, semantic status colors and Lucide icons. Define values centrally; keep repeated-item cards compact and avoid nested decorative cards.
3. **Integrate shared workspace presentation.** Accessible mobile navigation, stable text/action headers, account menu, notifications, stat grid, tables and dialogs. Keep auth and data unchanged. Verify both roles and admin compatibility before proceeding.
4. **Owner integration.** Overview, property/listing management, add/edit forms, applications/viewings, tenant view, agreements, payments, supported analytics, notifications and profile/settings. No fabricated figures or unsupported actions.
5. **Renter integration.** Overview, saved rentals, applications/viewings, agreements, payments, notifications and profile/settings, retaining reviews/support and real data.
6. **Public marketplace.** Preserve homepage content, category/query filters, sorting, favourites, details and booking entry points for properties, vehicles and equipment. Preserve public URLs and route-specific metadata.
7. **Responsive verification.** Check every owner/renter tab and major dialog at 375, 768, 1024 and 1440 pixels, plus a wider desktop. Verify navigation, long labels/prices, form errors, scroll behavior and mobile tables; do not hide clipping with global overflow rules.
8. **Final QA and downloadable handoff.** Run relevant existing tests after each phase. Exercise authenticated create/read/update flows for listings, applications and profiles, and safe agreement/payment paths with real supported inputs when existing service access is available. Verify results read back through the UI, clean up test records, and report integrated pieces and any externally blocked checks. Package only intentionally changed source files, with an application guide and inventory; exclude secrets, repository metadata, dependencies and generated build output. Inspect the archive before delivering it. Do not declare production readiness from public/demo screens.

## Required before authenticated QA
A working connection to the primary application's existing services and authorized owner/renter sessions. Use secure secret entry if configuration is needed; never ask for passwords or private keys in chat. Preserve service integrations and data; do not substitute mock data or claim a backend migration occurred.
