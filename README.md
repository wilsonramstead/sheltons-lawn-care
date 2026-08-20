# Shelton's Lawn Care — demo site (Wilson Innovations, wave 61)

Single-page demo for **Shelton's Lawn Care**, a lawn-care, landscaping and tree-cutting crew working
out of Lake Wales, FL (Polk County) — **(863) 292-1329**. Google: **4.8 ★ / 93 reviews**.
No existing website. Tier 1 "Clean Slate".

- Live: https://wilsoninnovations.net/sheltons-lawn-care/
- Fonts: **IBM Plex Serif** (display) + **IBM Plex Sans** (body) — approved pair, per manifest.
  No lawn/landscaping sibling in the portfolio uses this pair (green-fusion = Gabarito+Onest,
  papa-green = Rammetto One+Nunito, precision-lawnscape = Schibsted Grotesk+Manrope,
  c-jones = Sorts Mill Goudy+STIX Two Text, ram = Cormorant SC+Carrois Gothic,
  fuqua = Noto Serif Display+PT Sans Narrow, southern-grounds, mills, matthew, krokis, beglad — all different).
- Palette: **crisp white + deep hunter green (#14432c / #0b2b1c) + golden-wheat accent (#e0b23f)**
  on a cool green-mist page tone (#f3f7f3). Deliberately deeper and warmer than the wave-61 cleaning
  pick `green-solutions-cleaning` (eucalyptus/lemon), and unlike any lawn sibling's combination.
- GBP name **"Shelton's Lawn Care LLC"** cleaned to *Shelton's Lawn Care* (LLC dropped).
- Owner is referenced as **Brandon** only. The surname is never printed — reviews use both
  "Brandon" and "Shelton" but never state "Brandon Shelton", so the site does not either.

## ⚠ Address privacy — deliberate omission

`1661 Tiger Lake Rd, Lake Wales, FL 33898` is a **rural residential parcel** and this is a **mobile
crew**. The street address is therefore **not published anywhere on the site**:

- No street address in any display text, card, footer or `<address>` element.
- **No `streetAddress` and no `postalCode` in the JSON-LD** — the `PostalAddress` carries
  `addressLocality: "Lake Wales"` / `addressRegion: "FL"` / `addressCountry: "US"` only.
- No map, no map pin, no embedded map iframe.
- Framing is service-area throughout: *"Based in Lake Wales — the crew comes to you"*,
  *"No walk-in shop — trucks and trailers come to the property"*, backed by an explicit `areaServed`
  array (Polk County + Lake Wales, Winter Haven, Babson Park, Frostproof, Dundee, Bartow).

## ⚠ The 24/7 hours are an owner-cell artifact — softened

GBP lists **"Open 24 hours" all seven days**. No review evidences night work for a lawn/tree crew —
this is the owner's cell being always on. So:

- **24/7 is never headlined** and no literal 24-hour schedule appears anywhere.
- It is framed as **"Call or text anytime"** / *"Scheduling flexes around your yard and the crew's route."*
- **`openingHoursSpecification` is omitted from the JSON-LD entirely** rather than published as
  00:00–23:59 — an honest omission beats a misleading claim.

## Images — 100% the business's own Google Business Profile photos

All 10 photos on the GBP are owner-attributed (*Shelton's Lawn Care LLC* / *Brandon Shelton*).
Nine are used; each was pulled through the Places API, EXIF-transposed, cropped and re-encoded
with PIL to **≤ 350 KB**:

| asset | GBP photo | shown as |
|---|---|---|
| `hero.jpg`, `og-preview.jpg` | front-yard landscaping, mowed lawn, curved mulch bed | hero background + OG card |
| `svc-mowing.jpg` | mowed acreage with barn and gravel drive | Lawn Care & Mowing |
| `svc-landscape.jpg` | white-rock bed with palms and crotons | Landscaping & Plantings |
| `svc-beds.jpg` | wheat river-rock bed with curbed border | Mulch, Rock & Bed Edging |
| `svc-tree.jpg` | climber roped into a live oak, orange rigging | Tree Cutting & Removal |
| `svc-palms.jpg` | two sabal palms freshly trimmed, crew below | Palm Trimming |
| `svc-trim.jpg` | trimmed palm, ladder and cleaned base | Cleanup & Debris Haul-Off |
| `feature.jpg` | new palm set in a fresh curbed bed | "How it goes" media |
| `kit-lake.jpg` | lakefront lot under thinned oaks, water view open | tree-crew feature |
| `cta-bg.jpg` | white-rock landscaping install (second crop) | CTA band background |

**No stock photography is used at all** — zero Unsplash IDs on the page, so the
`(premium_)?photo-[0-9]+-[0-9a-zA-Z_-]{8,}` dedup grep (run across `websites/*/index.html`,
`websites/*/README.md` and `templates/*/` before commit) has nothing from this build to collide with,
and no phash comparison against the UNKNOWN self-hosted folders was needed.
The 10th photo (a crew selfie in a sun gaiter) was rejected — a face-covered close-up reads badly as
a background and the alt could not honestly describe a job.

**Painted-phone check:** no phone number, lettering or signage is legible in any photo used; the only
phone published anywhere is the GBP number **(863) 292-1329**.

## Content — everything on the page is evidenced

- Rating **4.8 ★ / 93 reviews** displayed (≥ 4.4, so it is shown), sourced from the GBP.
- **All five reviews are printed verbatim** (light normalization of the ellipses/"yea…" only),
  attributed first name + last initial: Lindsey R., Pam K., Lisa S., Jovany O. — plus
  *Silver Surfer*, which is the reviewer's actual Google display name (a handle, printed as-is
  rather than invented into a person's name). All five are 5-star.
- Claims trace directly to reviews: on-time arrival ("which is big for this area"), a coordinated
  team rather than one person, same-day debris removal, "he listened to what I wanted and executed
  the plan", a quote on site within the hour of the call (framed as one customer's experience, not
  as a promise), and the lakefront canopy job that gave a customer their water view back.
- Tree cutting is marketed alongside lawn care because the GBP reviews and photos explicitly
  evidence a climbing/rigging tree crew — this is **not** a mow-only business.

**Deliberately left out:** the street address; any literal 24-hour schedule; the owner's surname;
prices, "free estimates", licensing/insurance, years in business, crew size, employee names and
service frequencies (weekly/biweekly) — none are stated on the GBP or in any review.

## Build notes

- Tier 1 "Clean Slate": hero stack (eyebrow → headline → sub → CTA pair → glass trust chip) fits with
  **no scroll at 1440×900 and 1366×768**, verified by fold screenshots; mobile 390 keeps
  headline + sub + CTAs + chip in the first viewport.
- Photo-led service cards (image-topped rather than icon chips), alternating white / green-mist
  bands, one-shot scroll reveals (`translateY(26px) scale(.975)` + `blur(7px)`, IntersectionObserver
  `rootMargin` bottom +12%, momentum-scroll safety sweep), Ken Burns settle on the hero — all gated
  behind `prefers-reduced-motion`.
- `noindex` + DEMO comment in `<head>`; og/twitter tags use absolute
  `https://wilsoninnovations.net/sheltons-lawn-care/` URLs with `og:image`.
- Mobile header standard: call CTA flush right, icon-only ≤ 600px, brand wraps to two lines.
  **No fixed bottom call bar.**
- Verified with puppeteer-core + Edge at 390 px and 1440 px: `scrollWidth === clientWidth` at
  390 / 1366 / 1440 — zero horizontal overflow.
