# CLAUDE.md — Carolina Towing Services Website

This file defines the project. Read it before every task and stay on-spec.
This is a brand-new site with no connection to any previous site. Do not import,
reference, or replicate anything from a prior build.

## What this is
A static marketing site for Carolina Towing Services LLC, a 24/7 towing and roadside
company. The visitor is usually stranded, stressed, on a phone, often at night.
The page's single job: earn trust fast and get them to tap call. Speed and
clarity beat decoration.

## Stack (do not substitute without asking)
- **Framework:** Astro — static output, zero client JS unless a feature needs it
- **Hosting:** Cloudflare Pages (deploys on git push)
- **Images:** Astro's built-in `<Image>` — output WebP/AVIF; never hand-optimize
- **Forms (only if needed):** Cloudflare Pages Functions. No third-party services.
- Source lives in git. Every change is a commit.

## Business facts (use exactly — never invent or vary)
- **Name:** Carolina Towing Services LLC
- **Domain:** carolinatowingservices.com
- **Phone:** 704-774-0107  (the only number; use everywhere, link as tel:7047740107)
- **Base:** Steele Creek area, Charlotte, NC — available 24/7

## Service area (drives the city pages)
Charlotte NC · Rock Hill SC · Fort Mill SC · Lake Wylie SC · Clover SC · Tega Cay SC

## Services (drives the service pages)
- Towing
- Roadside assistance
- Private-property impound
- Battery installs — standard 12V AND EVs. For EVs be precise: we handle the
  12V auxiliary battery (jump/replace), NOT the high-voltage traction pack.
  Say so plainly so EV owners trust the page.

## Design brief — make it distinctive, not a template
Read /mnt/skills/public/frontend-design/SKILL.md and follow its process: build a
token system (palette, type, layout, signature), critique it against the three
generic AI looks, revise anything that reads as a default, THEN build.

Direction for THIS brief — derive specifics yourself, but ground them here:
- **Subject's world:** night work, the highway, recovery, mechanical competence,
  showing up when someone's stuck. Reliable, not flashy. Trust under stress.
- **Brand:** red is the anchor color, but a flat red-on-white towing site is itself
  a template — develop a deliberate palette around it (consider a confident
  safety-red against a deep asphalt/charcoal neutral, with one high-visibility
  accent). Justify the choice; don't default to near-black + single neon accent.
- **Type:** pair a characterful display face (industrial/confident, used with
  restraint) with a highly legible body face — this is read on phones, fast.
- **Signature element:** the one memorable thing. The always-present call action is
  the natural candidate — make it unmistakable and calm, not a panic button.
- **Quality floor:** responsive to mobile, visible keyboard focus, reduced motion
  respected. Motion is deliberate and minimal, never decorative.

## Media & imagery (important)
- **Use ONLY the owner's real photos.** They live in src/assets/photos/. These are
  real trucks and real jobs — they are the trust signal, so use them where it
  matters most: hero, service proof, about. Never crop out anything that proves
  it's a real local operation.
- **No stock photography. Ever.** No purchased, free, or AI-generated photos of
  people/trucks. If a spot needs a visual and there's no owner photo for it,
  fill it with motion or graphics, not a stock image.
- **Animation fills the gaps** — lightweight CSS/SVG only (no heavy video, no JS
  libraries). Use it for atmosphere, transitions, hover states, section accents,
  and section dividers. Keep it deliberate and minimal; over-animating reads as
  AI-generated and slows mobile.
- **Don't animate what should look real.** Trust sections (truck, operator, work)
  use the real photos; motion is for accent and atmosphere around them.
- If you're unsure whether a given slot has a usable owner photo, list what you'd
  need and ask — don't reach for stock.

## Page architecture
- One Astro **content collection** drives the city × service matrix from a single
  data file, rendered by one template. Do NOT hand-build the ~20 pages.
- Core pages: home, each service, each city, contact/about.
- Clean, readable slugs (e.g. /towing, /rock-hill-sc, /rock-hill-sc/towing).

## SEO requirements (every page)
- `LocalBusiness` schema sitewide; `Service` schema on service/city pages (JSON-LD)
- Unique title + meta description + single H1 per page, per research.md
- Generate sitemap.xml; tight internal linking between related city/service pages
- Fast: no unnecessary JS, no heavy fonts, below-fold images lazy-loaded

## Conversion rules
- Sticky tap-to-call button on mobile (tel:7047740107) on every page — primary CTA.
  Breakdown callers don't fill out forms.
- Phone number visible in the header on every page.

## Hard constraints
- Brand-new build in this directory. No prior site exists for our purposes.
- Build and verify on the Cloudflare *.pages.dev preview URL first. The live DNS
  cutover is a manual step the owner does last — never assume it's done.
- When unsure about scope or a stack/design choice, ask before building.
