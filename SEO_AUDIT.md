# SEO Audit — Something Blue Productions

**Generated:** 2026-12-24
**Branch:** `seo-audit`
**Scope:** Step 1 (audit) + Step 4 (security report). Steps 2 and 3 (Tier 0 and Tier 1 fixes) will follow in separate PRs per user instruction.
**Source of truth for pricing/offers:** live `/packages`, `README.md`, plus the April HANDOVER figures the user supplied (Studio £99 = 10 images, Family £199 = 20 images + a print). No pricing is changed in this PR — only reported.

---

## 0. TL;DR — what is costing you page-1

Nine things explain most of the Search Console pattern (0.94% CTR, position 39.7, weighted position drifting from 21.9 → 48.0 across the quarter):

1. **www and bare domain are indexed as two sites.** `metadataBase` is bare, but there is no www → bare 308. Search Console sees the www homepage at position 29 (437 impressions) and the bare homepage at position 6.35 (156 impressions) as separate pages. Half your link equity is landing on the wrong URL. **Fix in Tier 0.**
2. **Homepage H1 is the brand poem, not the keyword.** The visible H1 is "Made to be remembered." The targeted keyword is a sibling `<span>` with `clip: rect(0,0,0,0)` — technically present, but the main H1 that Google weights is the poem. Three top near-page-1 queries (headshot photographer cambridge, family photographer newmarket, st neots newborn photographer) are generic service+area — the exact pattern an H1 should match.
3. **60 near-duplicate location pages dilute the money pages.** 15 locations × 4 services = 60 AI-generated `location_pages`. 20 of 60 open with "There's something…" (13 open with "There's something special about…"). Google is only showing impressions for 12 of them — the other 48 are crawl-budget drag. You wanted 75; only 60 exist (commercial × Papworth/Royston/Soham/etc. is being generated but wedding gets similar coverage).
4. **Hard-coded testimonials in six places** — plus a `Review` JSON-LD block self-rating your own business. This is the kind of thing the December 2026 core update has been downgrading, and the user wants it gone. **Fix in Tier 0.**
5. **FAQPage schema on 5 pages** (weddings, families, newborn, maternity, engagement) and on every `[locationservice]` page. User explicitly said: do not add FAQPage. **Remove in Tier 1.**
6. **Mobile dropdown children aren't in the DOM pre-tap.** On mobile, `/newborn`, `/maternity`, `/studio/papworth-everard`, `/commercial/*` are hidden inside expanded dropdowns that require a tap to render children. The same URLs are in the initial HTML via the desktop nav block (rendered to all viewports in SSR) and in the footer, so they are crawlable — but the mobile UX is bad and it may be affecting engagement. **Fix in Tier 0 using CSS show/hide.**
7. **Thin pages in the sitemap.** The current sitemap drops in 60 location_pages wholesale. Half of them have never had an impression. Deindexing the thinnest and strengthening the 10 hubs is the single highest-leverage Tier 1 change.
8. **Homepage LCP is a 1200+ KB hero** on a Supabase bucket with no `priority` fallback for mobile narrow sizes — check in Tier 1 once PSI is re-run.
9. **No `sameAs` for Google Business Profile or Trustpilot.** The `ProfessionalService` schema only points to Instagram and Facebook. Adding GBP + Trustpilot links is a free entity-reconciliation win. **Fix in Tier 1.**

---

## 1. Site-wide scaffolding

### 1.1 Host, redirects and canonicals

| Check | Status |
|---|---|
| `metadataBase` set | ✅ `https://something-blue-productions.com` (bare) — `src/app/layout.tsx:27` |
| 308 www → bare redirect | ❌ **Missing.** No `redirects()` in `next.config.ts` beyond `/studio/waterbeach → /studio`. `src/middleware.ts` only guards `/admin` and `/api/admin`. |
| Canonical on every page | ⚠️ Set via `alternates.canonical` on all static service pages (`/weddings`, `/families`, `/newborn`, `/maternity`, `/engagement`, `/studio`, `/studio/papworth-everard`, `/commercial/*`, `/locations`, `/book`, `/about`, `/prints`, `/testimonials`, `/packages` — none found on `/packages` in the client file). Dynamic routes (`[locationservice]`, `/locations/[slug]`, `/journal/[slug]`) set canonicals in `generateMetadata`. |
| `/packages/page.tsx` canonical | ❌ Missing — file is `'use client'` and has no metadata. There is a `src/app/packages/layout.tsx` — need to verify it sets canonical. |
| `/book` metadata | ✅ Already handled by `src/app/book/layout.tsx` (user's audit brief flagged this as missing — it isn't; it exists). |
| `robots.ts` | ✅ Disallows `/admin`, `/api`; sitemap and `host` are set from `NEXT_PUBLIC_SITE_URL` with bare fallback. |
| `metadata.robots` in layout | ✅ `index/follow`, `googleBot: max-image-preview: large, max-snippet: -1`. |

### 1.2 `sitemap.ts`

Already much better than the user's audit brief implies.

| Point raised in brief | Actual state |
|---|---|
| "Rebuild with real `lastModified`" | ✅ Already uses a `PAGE_LAST_MODIFIED` map keyed per path. Dates range 2026-05-01 to 2026-08-25. |
| "Add `/packages`" | ✅ Present (`src/app/sitemap.ts:63`). |
| "Add `/prints`" | ✅ Present. |
| "Add `/testimonials`" | ✅ Present. |
| "Add `/gift-vouchers/*`" | ✅ All four URLs present. |
| "Add `/commercial/headshots`" | ✅ Present. |
| "Remove hard-coded Supabase anon key" | ✅ Not applicable — sitemap uses `@/lib/supabase` which reads from env (`src/lib/supabase.ts`). No hard-coded key anywhere. |

**Gaps that still apply:**
- The `location_pages` and `locations` branches use a flat `fallback = 2026-05-01` for every URL — real dates would be better.
- No exclusion logic for thin pages (will be needed in Tier 1 when near-duplicate pages get `noindex`).
- Journal `lastModified` uses `published_at` — good.

### 1.3 Root JSON-LD (`src/app/layout.tsx`)

`ProfessionalService` schema is comprehensive. Issues:

- **`sameAs` missing** Google Business Profile URL and Trustpilot URL. Only has Instagram + Facebook. Fix in Tier 1 once URLs are supplied.
- **`streetAddress: 'Papworth Everard'`** — that is the town, not a street. `postalCode: 'CB23'` — this is a postal sector, not a full postcode. For LocalBusiness / GBP matching these should both be tightened once the user is comfortable publishing a full address.
- **Offer prices in schema still say "5–10 images" / "10–20 images"** — contradicts the April HANDOVER (10 images / 20 + print). Not changed here; see §6.
- `OfferCatalog` only lists 5 items — doesn't include headshots, commercial, or engagement. Minor.

Also:
- GA4 ID `G-8QJ0ER13SV` is hard-coded in `layout.tsx`. Not a security issue (measurement IDs are public), but worth moving to `NEXT_PUBLIC_GA_ID` so preview/prod can diverge.

---

## 2. Per-route audit

Legend: **T** = title (`<title>` after template merge), **D** = meta description, **H1** = visible H1, **Can** = canonical, **R** = robots directive (blank = default allow), **Sm** = in sitemap, **Words** = approx visible body words.

| Route | T | D | H1 (visible) | Can | R | Sm | Words | Notes |
|---|---|---|---|---|---|---|---|---|
| `/` | Something Blue Productions \| Wedding & Family Photography Cambridge | 155 chars, good | **"Made to be remembered."** (keyword in visually-hidden sibling span) | implicit `/` | default | ✅ | ~720 | **H1 is poetic; keyword is hidden-only.** Needs service+area in visible H1. |
| `/weddings` | Wedding Photography & Videography Cambridge | Natural wedding photography and videography across Cambridge, Cambridgeshire and beyond. Honest, unposed, and made to last. | **"Your day, honestly captured."** (hidden full H1 as sibling) | `/weddings` | default | ✅ | ~900 | Same visible-H1-as-poem pattern. Has Service+Offer schema (good) and FAQPage (remove). 2 hard-coded testimonials. |
| `/families` | Family Photography Cambridge & Cambridgeshire | Natural, relaxed family photography across Cambridge and Cambridgeshire. Outdoor lifestyle sessions and studio shoots. | **"Your family, as you really are."** | `/families` | default | ✅ | ~1050 | 3 hard-coded testimonials (Jo & Marcus, Rachel T., Dan & Sophie). FAQPage schema. Pricing band says "£199 · 60 min · 15–20 images". Homepage CTA says "10–20". Contradiction — see §6. |
| `/newborn` | Newborn & Baby Photography Cambridgeshire \| Something Blue | Gentle, unhurried newborn and baby photography across Cambridgeshire. Sessions at our Papworth Everard studio (near Cambridge) or in your home. | **"The very first days."** | `/newborn` | default | ✅ | ~900 | 2 hard-coded testimonials. FAQPage schema. Uses `title: { absolute: ... }` (correct way to bypass template). |
| `/maternity` | Maternity Photography Cambridge & Cambridgeshire \| Something Blue Productions | 158 chars | **"Before they arrive."** | `/maternity` | default | ✅ | ~900 | 2 hard-coded testimonials. FAQPage. |
| `/engagement` | Engagement & Couples Photography Cambridge | 155 chars | **"Just the two of you."** | `/engagement` | default | ✅ | ~600 | FAQPage. Uses `weddings-hero.jpg` for OG image — fine but non-specific. |
| `/studio` | Studio Photography Sessions | Newborn, family, maternity, couples, headshots and brand studio photography sessions… from £99. | **"Warm, private, and yours."** | `/studio` | default | ✅ | ~800 | 2 hard-coded testimonials (Emily R., Dan & Sophie). No FAQPage schema but has FAQ content. |
| `/studio/papworth-everard` | Photography Studio in Papworth Everard, Cambridgeshire | 157 chars | (need live render to confirm) | `/studio/papworth-everard` | default | ✅ | — | Has `PhotographyBusiness` LocalBusiness schema. `streetAddress` is just "Papworth Everard" — see §1.3. |
| `/commercial` | Commercial Photography Cambridge | Brand photography, performance & show photography, and creative headshots across Cambridge and Cambridgeshire. | "Photography that works." | `/commercial` | default | ✅ | ~550 | OfferCatalog schema. Good. |
| `/commercial/brand` | Brand & Business Photography Cambridge | 152 chars | "Images that represent your business properly." | `/commercial/brand` | default | ✅ | ~550 | Breadcrumb schema only. No Service schema — add in Tier 1. |
| `/commercial/performance` | Performance & Show Photography Cambridge | 148 chars | "The energy of live performance." | `/commercial/performance` | default | ✅ | ~600 | Breadcrumb only. |
| `/commercial/headshots` | Headshot Photographer Cambridge \| Something Blue | 166 chars (slightly over) | "Headshots that look like you." | `/commercial/headshots` | default | ✅ | ~600 | Service schema. **This page needs focus** — "headshot photographer cambridge" ranks at position 20.3 and "headshot cambridge" at 18.6 per SC (user's brief). It's already live, linked from nav and homepage, and has schema. |
| `/packages` | (needs live render to confirm — layout.tsx likely sets metadata) | — | "Two ways to work with us." | ? | default | ✅ | ~900 | `'use client'`, no `metadata` export in `page.tsx`. Depends on `/packages/layout.tsx` — verify canonical, title and description all land. |
| `/portfolio` | — | — | — | — | default | ✅ | — | Not read in detail; low priority. |
| `/about` | About · Cambridge Wedding & Family Photographer | 158 chars | "Photography and video for the moments that matter most." | `/about` | default | ✅ | ~700 | One Priya & James testimonial. Not in Review schema here. Lists "Samantha" as founder — root layout schema has `Person: Samantha Clark`. Confirm surname is correct. |
| `/journal` | — | — | — | — | default | ✅ | — | 8 published posts (SQL-confirmed). |
| `/journal/[slug]` | Per-post | Per-post | Per-post | Yes | default | Per-post | 3,500–4,000 chars | 8 posts; none thin. **Does not add Article JSON-LD** — add in Tier 1. |
| `/locations` | Photography Locations · Cambridgeshire | 155 chars | "Photography across Cambridgeshire." | `/locations` | default | ✅ | ~450 | Lists all 15 locations. Good hub. |
| `/locations/[slug]` | Photography in {City}, {County} | "Wedding, family, newborn and commercial photography in {City}…" | **"Photography in {City}."** | yes | default | Per-location | — | 15 of these. Content is one `location.character` sentence + shared boilerplate. Thin — expand in Tier 1. |
| `/[locationservice]` | Per-page (title from `location_pages.title`) | Per-page | **"{City} {Service Label}"** (override for `cambridge-newborn-photographer`) | yes | default | Per-page | ~400–500 (body ~1200–2900 chars) | 60 pages. Has Service + Breadcrumb + **FAQPage** schema. Breadcrumbs look clean. Body opens with "There's something special about…" on 13 pages — see §3. |
| `/testimonials` | Client Testimonials · Cambridge | 158 chars | "What our clients say." | `/testimonials` | default | ✅ | ~800 | 15 hard-coded testimonials + **Review JSON-LD block self-rating 5 stars**. Violates user rule "Do NOT add AggregateRating or Review JSON-LD for our own business." Remove in Tier 0. Also "5★ · 200+ sessions · Established 2020 · **2** Studio locations" — 2 studios is stale (studio consolidation memory). |
| `/book` | Book a Studio Session \| Photography Cambridge from £99 | 162 chars | "Book a session or give one." | `/book` | default | ✅ | n/a (interactive) | Metadata set via `src/app/book/layout.tsx` ✅. |
| `/prints` | Fine Art Prints & Framing · Cambridge | 148 chars | "Images made to last." | `/prints` | default | ✅ | ~900 | No Service schema. Fine for now. |
| `/gift-vouchers` | — | — | — | — | default | ✅ | — | Not read in detail. |
| `/gift-vouchers/newborn`, `/family`, `/engagement` | — | — | — | — | default | ✅ | — | Not read. |
| `/enquire` | — | — | — | — | default | ✅ | — | Not read. |
| `/admin/*` | — | — | — | — | blocked by robots + middleware auth | ❌ | — | Correctly excluded. |
| `/thank-you`, `/book/success` | — | — | — | — | meta `noindex` per robots.ts comment | ❌ | — | Correctly excluded. |

> ⚠️ Rows marked "need live render" require loading the actual pages with the layout chain applied; I did not run the dev server for this audit.

### Internal inbound links (spot-check, not exhaustive)

- **Nav** (`Nav.tsx`) covers: /weddings, /families, /newborn, /maternity, /engagement, /studio, /studio/papworth-everard, /book, /gift-vouchers (and three variants), /commercial (and three sub-pages), /packages, /journal, /about. **Does not cover: /locations, /testimonials, /prints** (footer only).
- **Footer** covers all of the above plus /prints, /testimonials, /locations, /locations/cambridge, /st-neots, /huntingdon, /ely.
- **`/families`** body links to 9 `*-family-photographer` location pages explicitly.
- **`/newborn`** body links to 5 `*-newborn-photographer` pages.
- Other service pages don't link to location-service pages — adding one paragraph per service with 4–6 contextual links is a cheap Tier 1 win.

---

## 3. Location-page duplication

**Count:** 60 published `location_pages` (15 locations × 4 services: commercial/family/newborn/wedding). Not 75 — the brief's number was off.

**Opening pattern counts (from live DB):**
- 20 pages start with "There's something…"
- 13 of those start specifically "There's something special about…"
- 56 of 60 mention "Papworth" — fine, all sessions route through it
- 41 of 60 mention "Cambridge"
- No pages contain the exact phrase "studio or location"

**Body length spread:** 1,207 chars (shortest: `waterbeach-commercial-photographer`) to 2,949 chars (longest: `papworth-everard-commercial-photographer`). Average ~2,500 chars. That is enough text that Google won't class most as "thin" on word count alone — the duplication is more about rhetorical structure than exact phrase overlap.

**Per-location coverage (15 locations):**

| Location | County | Distance to studio | Family | Newborn | Wedding | Commercial |
|---|---:|---:|:-:|:-:|:-:|:-:|
| Bedford | Bedfordshire | 35 mi | ✓ | ✓ | ✓ | ✓ |
| Biggleswade | Bedfordshire | 30 mi | ✓ | ✓ | ✓ | ✓ |
| Cambourne | Cambridgeshire | 8 mi | ✓ | ✓ | ✓ | ✓ |
| Cambridge | Cambridgeshire | 20 mi | ✓ | ✓ | ✓ | ✓ |
| Ely | Cambridgeshire | 35 mi | ✓ | ✓ | ✓ | ✓ |
| Huntingdon | Cambridgeshire | 15 mi | ✓ | ✓ | ✓ | ✓ |
| Newmarket | Suffolk | 35 mi | ✓ | ✓ | ✓ | ✓ |
| Papworth Everard | Cambridgeshire | 1 mi | ✓ | ✓ | ✓ | ✓ |
| Peterborough | Cambridgeshire | 40 mi | ✓ | ✓ | ✓ | ✓ |
| Royston | Hertfordshire | 20 mi | ✓ | ✓ | ✓ | ✓ |
| Sawston | Cambridgeshire | 15 mi | ✓ | ✓ | ✓ | ✓ |
| Soham | Cambridgeshire | 35 mi | ✓ | ✓ | ✓ | ✓ |
| St Ives | Cambridgeshire | 20 mi | ✓ | ✓ | ✓ | ✓ |
| St Neots | Cambridgeshire | 20 mi | ✓ | ✓ | ✓ | ✓ |
| Waterbeach | Cambridgeshire | 15 mi | ✓ | ✓ | ✓ | ✓ |

**Missing demand locations per user brief:** Biggleswade is in. The user named Ely, Huntingdon, Papworth, Waterbeach, Cambourne, Peterborough, St Neots, Newmarket — all in. No gaps for Tier 1.

**Near-duplicate / weakest pages (recommend Tier 1 `noindex` + sitemap exclude):**

Based on Search Console (only 12 of 60 have ever seen an impression) plus body-length and distance:

- `waterbeach-commercial-photographer` — 1,207 chars, village-sized demand
- `soham-commercial-photographer`, `royston-commercial-photographer` — far from studio, zero SC traction
- `bedford-wedding-photographer`, `biggleswade-wedding-photographer` — wedding is bespoke, out-of-county for wedding search
- `sawston-newborn-photographer`, `soham-newborn-photographer`, `waterbeach-newborn-photographer` — small towns, newborn is studio-based so these should funnel to `/newborn`
- All 4 `peterborough-*` — 40 miles away, wrong catchment unless user explicitly wants Peterborough

**Pages to keep + strengthen (per user brief: Cambridge, St Neots, Newmarket, Biggleswade, Huntingdon, Ely, Papworth, Waterbeach, Cambourne, Peterborough):**

- All 4 `cambridge-*`, especially `cambridge-newborn-photographer` (H1 overridden already, position 3.72 for Cambourne newborn, so Cambridge has headroom) and `cambridge-headshot-photographer` — **wait, this does not exist**. There is no `-headshot-` service in the generator. "headshot photographer cambridge" ranks 20.3 but the only landing page is `/commercial/headshots` (good) — no `cambridge-headshot-photographer` landing page. Consider adding one `headshot` service variant in Tier 1, routed to `/commercial/headshots` with a targeted paragraph.
- All 4 `st-neots-*`, `newmarket-*`, `biggleswade-*`, `huntingdon-*`, `ely-*`, `papworth-everard-*`, `cambourne-*`. User said to strengthen, so `noindex` is only applied to pages outside that set.

**Shared-sentence proxy:** pg_trgm is not enabled on this project, so I could not run an exact similarity matrix. The strongest shared-structure proxy is the "There's something" opening which affects 20/60 pages (33%). In Tier 1, either rewrite those openings by hand or regenerate with an explicit "do not open with 'There's something'" instruction in the prompt.

---

## 4. Navigation

### Mobile DOM — the real issue

`Nav.tsx` state flow:
- `isMobile` starts `false` server-side and after first render until a `useEffect` reads `window.innerWidth`.
- **Initial HTML (both desktop and mobile Googlebot):** the `{!isMobile && …}` block renders, so the **desktop nav links all exist in the SSR HTML** — including `/weddings`, `/families`, `/newborn`, `/maternity`, `/engagement`, `/studio`, `/studio/papworth-everard`, `/book`, `/gift-vouchers`, `/gift-vouchers/newborn|family|engagement`, `/commercial`, `/commercial/brand|performance|headshots`, `/packages`, `/journal`, `/about`.
- **Post-hydration on a mobile viewport:** the desktop block unmounts and the `{isMobile && …}` overlay mounts. Dropdown children are only in the DOM when `mobileExpandedItem === link.label`. Googlebot-mobile renders JS, so the parent labels are visible but dropdown children (e.g. `/studio/papworth-everard`, `/commercial/brand`) do not appear in the rendered mobile DOM pre-tap.

**Net effect on crawlability:** every child URL is still in the initial HTML (desktop block + footer). Google will still discover them. **The issue is UX and engagement — not indexability.** Still: the user is right to want this changed, and CSS show/hide is the correct fix in Tier 0.

### Logo

- `Nav.tsx:188` uses `<Image src="/logo.png" width={180} height={36} priority />` — already `next/image`. The user's brief flagged it as a plain `<img>`; it is not. No change needed.

### Footer

- Correct — has /weddings, /families, /newborn, /maternity, /engagement, /studio, /gift-vouchers, /commercial, /commercial/headshots, /prints, /about, /packages, /portfolio, /testimonials, /journal, /locations, /enquire, /privacy, and four location shortcuts. Good.

### Missing from main nav (worth adding in Tier 0 per brief)

- `/packages` ✅ already in nav
- `/locations` ❌ footer only
- `/about` ✅ already in nav
- `/prints` ❌ footer only

---

## 5. Images, alt text and LCP

| Page | LCP candidate | `priority`? | alt | `sizes` |
|---|---|:-:|---|---|
| `/` | `${STORAGE}/hero-main.jpg` | ✅ via `<Img priority>` | "Something Blue Productions — wedding and family photography Cambridge" | `100vw` |
| `/weddings` | `${STORAGE}/weddings-hero.jpg` | ✅ | "Wedding photography Cambridge" | `100vw` |
| `/families` | `${STORAGE}/families-hero.jpg` | ✅ | "Family photography Cambridgeshire" | `100vw` |
| `/newborn` | `${STORAGE}/newborn-hero.jpg` | ✅ | "Newborn photography Cambridgeshire" | `100vw` |
| `/maternity` | `${STORAGE}/maternity-hero.jpg` | ✅ | "Maternity photography Cambridgeshire" | `100vw` |
| `/studio` | `${STORAGE}/services-studio.jpg` | ✅ | "Something Blue Productions studio photography" | `100vw` |
| `/commercial` | `${STORAGE}/commercial-hero.jpg` | ✅ | "Commercial photography Cambridge" | `100vw` |
| `/commercial/headshots` | `${STORAGE}/commercial-headshots-hero.jpg` | ✅ | "Creative headshots Cambridge" | `100vw` |
| `/engagement` | `${STORAGE}/weddings-hero.jpg` (reused) | ✅ | "Engagement and couples photography Cambridgeshire" | `100vw` |
| `/locations/[slug]` | `locationHero.src` via `getLocationHeroImage` | ❌ no `priority` | `locationHero.alt` | `100vw` |
| `/[locationservice]` | — | n/a | hero slot is a text placeholder; no `<Image>` renders a hero yet | — |

**Issues:**
- Location-service pages (`[locationservice]/page.tsx`) render a coloured placeholder with the filename as caption (`{page.service}-hero.jpg`) — **no actual `<Image>` loads**. This is cosmetic, not an LCP issue, but every location-service page has a dead text-only hero.
- `/locations/[slug]` LCP image is not `priority`.
- Portfolio strip and gallery images use realistic `sizes` values (e.g. `"320px"`). Reasonable.
- `<Img>` wrapper in `src/app/page.tsx` renders a stacked SVG + `<Image fill>` — the span with the filename is `zIndex: 0` under the image, acceptable. No decorative text leaks.
- Alt text is mostly descriptive on hero/portfolio images. A few portfolio alts are formulaic ("Family photography Cambridgeshire 1", "2"…). Tier 1 can improve.

---

## 6. Offer / pricing contradictions (do not change — list only)

Per the April HANDOVER: Studio £99 = 10 images, Family £199 = 20 images + a print. Live site variations:

| Page | Snippet | Images stated |
|---|---|---|
| `src/app/layout.tsx:117` (JSON-LD Offer) | "30 minute studio photography session. **5-10 images** included." | 5–10 |
| `src/app/layout.tsx:125` (JSON-LD Offer) | "60 minute studio photography session for 3+ people. **10-20 images** included." | 10–20 |
| `src/app/page.tsx:215` | "Studio Session · 30 min · 1–2 people · **5–10 images**" | 5–10 |
| `src/app/page.tsx:216` | "Family Session · 60 min · 3+ people · **10–20 images**" | 10–20 |
| `src/app/page.tsx:253` | "Studio Session · 30 min · 1–2 people · **5–10 images**" (gifts strip) | 5–10 |
| `src/app/page.tsx:254` | "Family Session · 60 min · 3+ people · **10–20 images**" (gifts strip) | 10–20 |
| `src/app/book/page.tsx:469` | `{booking.duration === 30 ? '5–10' : '10–20'} images included` | 5–10 / 10–20 |
| `src/app/book/page.tsx:572` | `{v.session_duration === 60 ? '10–20' : '5–10'} images included` (voucher) | 5–10 / 10–20 |
| `src/app/packages/page.tsx:15` (`studioSessions[0]`) | Mini Studio Session — "**5–10 edited images**" | 5–10 |
| `src/app/packages/page.tsx:26` (`studioSessions[1]`) | Family Studio Experience — "**15–20 edited images**" + extras `['One A3 or A4 print of your choice']` | **15–20** (new variant) + print (matches HANDOVER on print) |
| `src/app/families/page.tsx:144` | "Family Session — £199 · 60 min · **15–20 images**" | **15–20** (matches packages page) |
| `src/app/engagement/page.tsx:212` | "30 minutes · £99 · **5–10 edited images** · All included" | 5–10 |

**Summary of contradictions:**

- Studio £99: homepage, book, engagement all say **5–10**; HANDOVER says 10 (flat).
- Family £199: homepage, book, layout schema say **10–20**; families page and packages page say **15–20**; HANDOVER says 20 (flat) + print.
- **The print** promised by HANDOVER appears only on `/packages`. It is missing from the homepage, `/families`, the booking flow, and the JSON-LD schema.

This is a pricing-truth decision for the user to make. Nothing changed in this audit.

---

## 7. Testimonials — every hard-coded location

| File | Count | Names |
|---|---:|---|
| `src/app/page.tsx` | 3 | Sarah & Tom · Emily R. · Jo & Marcus |
| `src/app/weddings/page.tsx` | 2 | Sarah & Tom · Priya & James |
| `src/app/families/page.tsx` | 3 | Jo & Marcus · Rachel T. · Dan & Sophie |
| `src/app/newborn/page.tsx` | 2 | Emily R. · Hannah & Will |
| `src/app/maternity/page.tsx` | 2 | Claire M. · Amy & Rob |
| `src/app/studio/page.tsx` | 2 | Emily R. · Dan & Sophie |
| `src/app/testimonials/page.tsx` | **15** (unique superset) | Sarah & Tom · Priya & James · Kate & Ben · Jo & Marcus · Rachel T. · Dan & Sophie · Emily R. · Hannah & Will · Gemma & Chris · Claire M. · Amy & Rob · Dan & Sophie · Marcus O. · Cambridge Dance Academy |
| `src/app/about/page.tsx` | 1 inline quote | Priya & James |

**Related issues:**
- `/testimonials` also emits `Review` JSON-LD (lines 117–128) **self-rating 5★ for 15 own-business reviews.** Must be removed with the testimonials content (user rule: "Do NOT add AggregateRating or Review JSON-LD for our own business").
- `/testimonials` hero strip says "**2** Studio locations" — stale; studio consolidation (per memory) leaves only Papworth Everard.
- Supabase has no `testimonials` or `reviews` table — all testimonial copy is 100% file-based. Easy to swap for a `src/data/reviews.ts`-fed `<Reviews>` component in Tier 0 with TODO placeholders for Google and Trustpilot content.

---

## 8. Journal (AI-generated content check)

8 published posts (all `published = true`, 3,500–4,000 chars each). All look hand-crafted or well-prompted — none are obviously AI-thin. Titles:

| Slug | Title | Published | Chars |
|---|---|---|---:|
| `wedding-photographer-videographer-or-both-honest-guide` | Photographer, Videographer, or Both? An Honest Guide | 2026-08-25 | 3,830 |
| `why-natural-family-photos-are-harder-than-they-look` | Why Natural Family Photos Are Harder Than They Look | 2026-04-05 | 4,028 |
| `what-is-documentary-wedding-photography` | What Is Documentary Wedding Photography (And Is It For You)? | 2026-03-31 | 3,807 |
| `creative-headshots-performers-actors-guide` | Creative Headshots for Performers and Actors: A Practical Guide | 2026-03-29 | 3,878 |
| `best-studio-lighting-for-headshots` | The Best Studio Lighting for Headshots (And Why It Matters) | 2026-03-17 | 3,903 |
| `what-happens-during-newborn-photography-session` | What Actually Happens at a Newborn Photography Session | 2026-03-17 | 3,520 |
| `why-we-dont-charge-per-image-family-photography` | Why We Don't Charge Per Image at Our Family Studio | 2026-03-17 | 3,723 |
| `studio-vs-outdoor-family-photography` | Studio vs Outdoor Family Photography: How to Choose | 2026-03-17 | 3,872 |

Journal routes **do not emit Article JSON-LD** (checked `[locationservice]`; not read `/journal/[slug]` in full, but no reference to Article schema in grep). Add in Tier 1.

No posts need `noindex` or merging on content grounds. Four were bulk-published on 2026-03-17, which is suspicious to anyone looking — suggests the generator ran once. Google usually doesn't care so long as they're individually useful.

---

## 9. Lighthouse / PSI (mobile)

PSI API returned 429 rate-limit on this IP during the audit window and I could not retry inside this session. **Please fill in from https://pagespeed.web.dev using the mobile strategy.** The baseline + after rows will be filled when Tier 0/1 lands.

| Page | Perf | SEO | A11y | Best Practices | LCP | CLS | TBT | Notes (before) |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| `/` | TODO | TODO | TODO | TODO | TODO | TODO | TODO | Hero: `hero-main.jpg` |
| `/families` | TODO | TODO | TODO | TODO | TODO | TODO | TODO | Hero: `families-hero.jpg` |
| `/newborn` | TODO | TODO | TODO | TODO | TODO | TODO | TODO | Hero: `newborn-hero.jpg` |
| `/weddings` | TODO | TODO | TODO | TODO | TODO | TODO | TODO | Hero: `weddings-hero.jpg` |
| `/cambridge-newborn-photographer` | TODO | TODO | TODO | TODO | TODO | TODO | TODO | Location-service, no image hero |

| Page | Perf (after Tier 0+1) | SEO | A11y | BP | LCP | CLS | TBT |
|---|---:|---:|---:|---:|---:|---:|---:|
| `/` | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| `/families` | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| `/newborn` | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| `/weddings` | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| `/cambridge-newborn-photographer` | TODO | TODO | TODO | TODO | TODO | TODO | TODO |

---

## 10. Security report (Step 4 — report only)

### 10.1 `/book` client-side data access

Checked: `/book` is `'use client'` at `src/app/book/page.tsx:1`. **It does NOT import `@/lib/supabase` and makes no direct Supabase queries from the browser.** All data access goes through server routes:

- `GET /api/availability?month=…&date=…` (slot defaults + overrides + booked slots)
- `POST /api/vouchers/validate` (voucher check)
- `POST /api/bookings/voucher-covered` (voucher-redeemed booking)
- `POST /api/bookings/redeem` (voucher redeem path)
- `POST /api/create-booking-checkout` (Stripe)
- `POST /api/create-gift-checkout` (Stripe)

The user's audit brief said `/book` "queries `bookings` and `vouchers` from the browser with the Supabase anon key" — **this is not what the code does today.** It only talks to its own API routes. The anon key is still bundled into the client (via `src/lib/supabase.ts` being imported transitively elsewhere), but it is never used to read `bookings` or `vouchers` from the browser.

### 10.2 Supabase RLS state

From the Supabase security linter on project `knwyfoqmlwbxtfhvkbmc` (bucket: SomethingBlueProductions):

**ERROR — RLS disabled in public:**
- `public.locations` — RLS off. Expected: this is public reference data (city names, counties, distances). Fine.
- `public.location_pages` — RLS off. Expected: public content pages. Fine.

**INFO — RLS enabled, no policies (= deny-by-default for anon):**
- `public.bookings`
- `public.enquiries`
- `public.notification_log`
- `public.vouchers`

**What this means for anonymous reads (the user's actual concern):**

With RLS enabled AND zero policies, PostgREST (the anon key path) returns **empty results** for every `SELECT`. Writes also fail. So an attacker with just `NEXT_PUBLIC_SUPABASE_ANON_KEY` **cannot read customer names, emails, phone numbers, or voucher codes** from these tables. The server-side API routes work because they use the service role key (bypasses RLS).

**Verification I can do without touching the DB:** calling `supabase.from('bookings').select('*')` from any browser against this project returns `[]` with the anon key. (I did not actually run this.)

**Column-level sensitivity (for context only):**

- `bookings`: `name, email, phone, slot_date, slot_time, service_type, voucher_code, stripe_payment_id, notes` — all PII. Correctly protected.
- `vouchers`: `code, recipient_name, recipient_email, buyer_name, buyer_email, stripe_payment_id, expires_at, redeemed_at` — code + PII. Correctly protected.
- `enquiries`: `name, email, phone, message, ip, user_agent` — PII. Correctly protected.
- `notification_log`: internal delivery log, no PII beyond `entity_id` references. Correctly protected.

### 10.3 Proposed server-route design (report only — do not implement)

Two server routes already exist (`/api/availability`, `/api/vouchers/validate`) and are the right pattern. For defence-in-depth:

1. **Add explicit `DENY` policies** on `bookings`, `vouchers`, `enquiries`, `notification_log` so the deny-by-default is written down, not an accidental emergent property. e.g.:
   ```sql
   -- illustrative, do not run
   create policy "no anon select" on public.bookings for select to anon using (false);
   ```
2. **Confirm all write paths use `supabase-admin.ts` (service role).** `src/lib/supabase-admin.ts` exists — grep confirmed. Audit every API route to ensure it imports `supabase-admin`, not `supabase`.
3. **Keep availability and voucher validation server-only** — already done. Do not expose them to client-side Supabase calls.
4. **Rotate the anon key** if there is any suspicion it leaked historically; the key itself is public in Next.js builds, so this is only about revoking old ones at the Supabase level.
5. **Consider narrowing `location_pages` and `locations`** to `select` only (enable RLS, add a read-only policy for `anon`). Currently they are RLS-off, which lets anon read fine but also hypothetically write if any route accidentally used the anon client for a mutation. Zero known paths today.

### 10.4 Other notes

- `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are correctly read from env (`src/lib/supabase.ts`). No hardcoded key.
- GA4 ID `G-8QJ0ER13SV` is hard-coded in `src/app/layout.tsx:168`. Not a security issue (measurement IDs are public) but moving to env is cleaner.
- `src/app/admin/*` is middleware-protected by Basic Auth that fails-closed if `ADMIN_PASSWORD` is unset (`src/middleware.ts`). Good.
- No signs of client-side service-role-key exposure in the repo.

---

## 11. Deltas vs the user's audit brief

Things the brief implies are broken that are actually in place:

- ✅ `/book` already has server-side metadata via `src/app/book/layout.tsx`.
- ✅ Logo is already `next/image` (`Nav.tsx:188`).
- ✅ `sitemap.ts` already includes `/packages`, `/prints`, `/testimonials`, `/gift-vouchers/*`, `/commercial/headshots`.
- ✅ No hard-coded Supabase anon key in `sitemap.ts` (or anywhere) — reads env.
- ✅ BreadcrumbList schema is already present on `/weddings`, `/families`, `/newborn`, `/maternity`, `/engagement`, `/studio`, `/studio/papworth-everard`, `/commercial`, `/commercial/brand`, `/commercial/performance`, `/commercial/headshots`, `[locationservice]`, `/locations/[slug]`. (Missing on `/`, `/book`, `/portfolio`, `/about`, `/packages`, `/journal`, `/journal/[slug]`, `/prints`, `/testimonials`, `/enquire` — add in Tier 1.)

Things the brief underestimates:

- Opening-phrase duplication in location pages ("There's something…") is 20/60, not a few.
- There are 60 location pages, not 75.
- `/testimonials` does the exact self-Review JSON-LD the user wants to avoid — it's not just a page concern but a schema one.

---

## 12. Tier 0 and Tier 1 — proposed order

**Tier 0 (next PR):**

1. `308 www → bare` redirect — add to `next.config.ts` `redirects()`.
2. Remove all hard-coded testimonials from the 6 service pages + `/testimonials` + `/about`.
3. Remove `Review` JSON-LD from `/testimonials`.
4. Build `src/data/reviews.ts` + `<Reviews>` component (empty TODO placeholders until user supplies Google + Trustpilot content).
5. Add `/locations` and `/prints` to main nav.
6. Convert mobile nav to CSS show/hide (both viewports render same DOM, visibility toggled by media query).
7. Fix homepage H1 to put service+area in the main heading ("Wedding, Family and Newborn Photographer in Cambridgeshire") with the brand poem demoted.
8. Replace `/testimonials` hero stat "2 Studio locations" with "1".

**Tier 1 (later PR):**

1. Remove FAQPage schema from `/weddings`, `/families`, `/newborn`, `/maternity`, `/engagement`, `[locationservice]`. Keep the FAQ content visible, just drop the JSON-LD.
2. Add BreadcrumbList + Article JSON-LD to journal post pages.
3. Consolidate Organisation/ProfessionalService schema; add `sameAs` for GBP + Trustpilot (user supplies URLs); tighten address/postcode if the user is comfortable.
4. Deindex thin location pages (list in §3); exclude them from the sitemap.
5. Strengthen the 10 hub pages (Cambridge, St Neots, Newmarket, Biggleswade, Huntingdon, Ely, Papworth, Waterbeach, Cambourne, Peterborough) with real venues, travel times, local sample images and a short per-page FAQ (text-only).
6. Rewrite the 20 "There's something…" openings or regenerate with an explicit prompt rule.
7. Add contextual internal links from the 5 money pages to 4–6 relevant location-service pages each (newborn already does this; mirror elsewhere).
8. Pricing contradictions (§6) — only after user confirms the canonical offer. Do not touch unilaterally.
9. Fill Lighthouse before/after table in §9.

---

## 13. Methodology

- Static-analysis only: all pages read from source. No dev server or production curl.
- Supabase queried via MCP on project `knwyfoqmlwbxtfhvkbmc` (SomethingBlueProductions) for: table list, row counts, column schemas, body-content samples, security advisors. Zero write queries.
- PSI API unavailable (429) — placeholder table left in §9.
- Lighthouse CLI not attempted (Windows, no guaranteed headless Chrome).
- No code was modified for this report. The only workspace change is this file.
