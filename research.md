# Carolina Towing Services — SEO Research & Page Architecture

**Prepared:** 2026-06-30  
**Business:** Carolina Towing Services LLC · 704-774-0107 · Steele Creek, Charlotte NC  
**Domain:** carolinatowingservices.com  
**Scope:** Towing · Roadside Assistance · Private-Property Impound · Battery Installs (12V + EV auxiliary)  
**Markets:** Charlotte NC · Rock Hill SC · Fort Mill SC · Lake Wylie SC · Clover SC · Tega Cay SC · York SC

---

## 1. SERP Landscape

Towing and roadside assistance is one of the highest-intent local search categories. The person searching is usually already stuck. They need a number, not a comparison.

**Local Services Ads (LSAs):** Appear above the map pack for towing queries in Charlotte-size markets. Pay-per-lead, Google Guaranteed badge. Enroll immediately after GBP is verified.

**Map Pack (3-pack):** Captures 40–60% of mobile clicks for location-based towing queries. Driven by GBP optimization, not website quality alone. Primary battleground.

**Organic:** Matters most for private property, battery/EV queries, and the smaller SC cities where map pack competition is thin. Also lifts GBP authority over time.

---

## 2. Keyword Research

### Charlotte NC (primary)
| Keyword | Est. Monthly Volume | SERP Feature |
|---|---|---|
| towing charlotte nc | 1,200–1,800 | LSA + Map Pack |
| tow truck charlotte nc | 700–1,100 | LSA + Map Pack |
| 24 hour towing charlotte nc | 350–550 | Map Pack + Organic |
| roadside assistance charlotte nc | 400–650 | Map Pack |
| car battery replacement charlotte nc | 150–280 | Map Pack + Organic |
| ev auxiliary battery charlotte nc | 20–60 | Organic (near-zero competition) |
| private property towing charlotte nc | 100–200 | Organic |

### York SC (dedicated page target)
| Keyword | Est. Monthly Volume | SERP Feature |
|---|---|---|
| towing york sc | 75–150 | Map Pack | 
| tow truck york sc | 50–100 | Map Pack |
| roadside assistance york sc | 25–50 | Organic |

### Clover SC (dedicated page target)
| Keyword | Est. Monthly Volume | SERP Feature |
|---|---|---|
| towing clover sc | 60–120 | Map Pack |
| tow truck clover sc | 40–80 | Map Pack |
| roadside assistance clover sc | 25–50 | Organic |

**Cross-cutting:** "towing near me" is the highest-volume query in this category but resolves via GBP proximity — build GBP correctly, don't target this phrase on pages.

---

## 3. Competitor Analysis

Three organic competitors analyzed: Frank Bobo's Wrecker (Rock Hill SC), KJ Towing (Charlotte NC), Big Daddy Towing (Charlotte NC).

**Universal pattern across all three:** Single-page anchor-link sites, no dedicated service or city URLs, no meta descriptions, no schema markup. None have city×service pages. None cover York SC or Clover SC organically.

**The gap CTS fills:** Every competitor Google cannot rank for a query like "towing york sc" because no URL exists that targets it. CTS's dedicated city pages are uncontested.

See git history for full competitor profiles.

---

## 4. Page Architecture — 6 Pages

**Total: 6 pages**

### URL structure
```
/               ← Home
/services       ← All four services (one page)
/york-sc        ← City page: "towing York SC"
/clover-sc      ← City page: "towing Clover SC"
/about          ← Trust / Why Us
/contact        ← Service area + contact
```

### Internal linking
- Home → /services, /york-sc, /clover-sc, /about, /contact (via nav + service area section)
- /services → /york-sc, /clover-sc, /contact
- City pages → /services, /contact
- /about → /contact
- Footer: all 6 pages

---

### Page specs

| Page | Slug | Title Tag | Meta Description | H1 |
|---|---|---|---|---|
| Home | `/` | `Carolina Towing Services \| Charlotte NC & York County SC` | `Stranded in Charlotte NC or York County SC? Carolina Towing Services is 24/7 — towing, roadside, battery & impound. Call 704-774-0107.` | `24/7 Towing & Roadside — Charlotte NC and York County SC` |
| Services | `/services` | `Towing & Roadside Services \| Carolina Towing Services LLC` | `Towing, roadside assistance, private-property impound, and battery installs — including EV 12V auxiliary. Carolina Towing Services LLC. Call 704-774-0107.` | `Our Services` |
| York SC | `/york-sc` | `Towing in York, SC \| Carolina Towing Services LLC` | `Need a tow in York SC? Carolina Towing Services LLC dispatches 24/7 — towing, roadside help & battery installs throughout York County. Call 704-774-0107.` | `Towing & Roadside Assistance in York, SC` |
| Clover SC | `/clover-sc` | `Towing in Clover, SC \| Carolina Towing Services LLC` | `Need a tow in Clover, SC? Carolina Towing Services LLC responds 24/7 — towing, roadside assistance & battery installs in Clover SC. Call 704-774-0107.` | `Towing & Roadside Assistance in Clover, SC` |
| About | `/about` | `About Carolina Towing Services \| Charlotte NC` | `Carolina Towing Services LLC is a locally owned 24/7 towing company based in Steele Creek, Charlotte NC. Real trucks, real service. Call 704-774-0107.` | `Why Choose Carolina Towing Services` |
| Contact | `/contact` | `Service Area & Contact \| Carolina Towing Services` | `Carolina Towing Services LLC serves Charlotte NC, Rock Hill, Fort Mill, Lake Wylie, Clover, Tega Cay & York SC. Call 704-774-0107 — 24/7 dispatch.` | `Service Area & Contact` |

---

## 5. Schema

### Sitewide — LocalBusiness (TowingService)
```json
{
  "@context": "https://schema.org",
  "@type": "TowingService",
  "@id": "https://carolinatowingservices.com/#business",
  "name": "Carolina Towing Services LLC",
  "telephone": "+17047740107",
  "url": "https://carolinatowingservices.com",
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "Charlotte",
    "addressRegion": "NC",
    "postalCode": "28278",
    "addressCountry": "US"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 35.1268,
    "longitude": -80.9751
  },
  "openingHours": "Mo-Su 00:00-23:59",
  "areaServed": [
    {"@type": "City", "name": "Charlotte", "addressRegion": "NC"},
    {"@type": "City", "name": "Rock Hill", "addressRegion": "SC"},
    {"@type": "City", "name": "Fort Mill", "addressRegion": "SC"},
    {"@type": "City", "name": "Lake Wylie", "addressRegion": "SC"},
    {"@type": "City", "name": "Clover", "addressRegion": "SC"},
    {"@type": "City", "name": "Tega Cay", "addressRegion": "SC"},
    {"@type": "City", "name": "York", "addressRegion": "SC"}
  ],
  "priceRange": "$$"
}
```

### City pages — add Service schema
```json
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Towing in York, SC",
  "provider": {"@id": "https://carolinatowingservices.com/#business"},
  "areaServed": {"@type": "City", "name": "York", "addressRegion": "SC"},
  "serviceType": "Towing"
}
```

---

## 6. Technical SEO

- [ ] Sitemap generated by @astrojs/sitemap — all 6 URLs
- [ ] Each page self-canonicalizes
- [ ] NAP: "Carolina Towing Services LLC" in schema; "Carolina Towing Services" as display name
- [ ] OG tags on every page (og:title, og:description, og:image)
- [ ] Hero image: `loading="eager"`, all others `loading="lazy"`
- [ ] robots.txt: allow all, Sitemap pointer
- [ ] No orphan pages — all 6 reachable via nav + footer

---

## 7. GBP & LSA

- Business name in GBP: `Carolina Towing Services LLC`
- Primary category: `Towing service` · Secondary: `Roadside assistance service`
- Service area: set all 7 cities (including York SC)
- Hours: open 24 hours every day
- LSA enrollment: begin immediately after GBP verified (Charlotte is confirmed LSA market)
- Reviews: build post-service request process; even 15–20 reviews beats all SC border-city competitors

---

## 8. Photo assignments

| File | Content | Used on |
|---|---|---|
| `wheel-lift-ram-1500-neighborhood.jpg` | White wrecker + silver Ram 1500, suburban neighborhood | Hero (Home) |
| `wheel-lift-dodge-ram-towing-proof.jpg` | Wrecker wheel-lifting Dodge Ram 1500 | Services — towing section |
| `private-property-tow-kia-sorento.jpg` | Kia Sorento with SC plate impounded from apartment lot | Services — private property section |
| `wheel-lift-ford-f150-commercial.jpg` | Ford F-150 being towed at commercial building | Services — roadside or towing |
| `wheel-lift-jeep-compass-residential.jpg` | Jeep Compass in residential driveway | About page |
| `wrecker-truck-portrait.jpg` | Ram 3500 wrecker door close-up, truck portrait | About page (primary) |
| `wheel-lift-chevy-traverse-wooded.jpg` | Red Chevy Traverse, wooded road | York SC and/or Clover SC city pages |
| `wheel-lift-sedan-tow-yard.jpg` | Navy sedan, tow yard setting | Contact or secondary Services |

**Note:** Truck decals in photos still show old "Charlotte City Towing LLC" branding. New name in all alt text and copy. Plan new decals when ready.

---

## 9. Build priority

Phase 1 (done): SEO research, competitor analysis, 6-page architecture  
Phase 2 (current): Scaffold Astro site, build all 6 pages  
Phase 3 (post-build): GBP setup, LSA enrollment, review velocity  
Phase 4 (owner action): DNS cutover to carolinatowingservices.com
