# Affordable Appliance Service LLC — demo site

Single-page demo built for the Wilson's Websites demo-first pitch. **First appliance-repair
build in the portfolio — a fresh category.**

- **Business:** Affordable Appliance Service LLC — residential appliance repair (washers,
  dryers, refrigerators)
- **Location:** 9079 Gallup Rd, Spring Hill, FL 34608
- **Phone:** (352) 573-0573 → `tel:+13525730573` · `sms:+13525730573`
- **Reputation:** 4.9 ★ / 195 Google reviews
- **Live URL (after deploy):** https://wilsonramstead.github.io/affordable-appliance/

## Angle

**The 55-minute fix.** A real call ran 10:20 → in the driveway by 10:40 → fridge cold again
by 11:15, with the common part already on the truck. The site leans on three levers pulled
straight from the reviews:

1. **Speed via phone pre-diagnosis** — describe the symptom on the call, the likely part rides
   out on the truck, many jobs done on the first visit.
2. **The safety catch** — dryer-vent checks that catch severely scorched lint before it starts
   a fire (Anna Valdes' review).
3. **Affordable + explained** — fair prices and a plain-English walkthrough, which is why
   customers keep the card on the fridge (Debra Richard's review).

Owner is referenced by first name (Joe) exactly once in body copy per the no-owner-shrine
rule; the reviews carry him the rest of the way.

## Reviews used (real Google names)

- **Diane Cusimano** 5★ — called 10:20, arrived 10:40, fixed by 11:15, kit on the truck
- **Anna Valdes** 5★ — dryer repair that caught severely scorched lint (fire risk)
- **Debra Richard** 5★ — washer AND fridge same visit; "we keep his card handy"

## Design

- **Fonts:** display **Lemonada**, body **Molengo** (Google Fonts). Molengo ships weight 400
  only, so every bold/strong is set in Lemonada 600. Pairing pre-verified unused across the
  portfolio.
- **Palette — "Clean Enamel":** warm porcelain page `#f4f0ea` + enamel-white cards `#ffffff`
  + warm kettle-black ink `#211f1e`, with a **cherry-enamel-red accent** `#cf3a2e` (CTAs) and a
  **stainless steel-blue secondary** `#3f5d6b` (dark bands, contact block). Safety-green
  `#2f7d54` for the dryer-vent check marks; gold `#e3a52a` reserved for star glyphs only. A
  clean-kitchen domestic-appliance identity that is absent from the ~117-site registry.

## Images (Unsplash, all globally unique — 0 collisions across websites/*/index.html)

| Slot | Photo ID |
| --- | --- |
| Hero bg / og:image (bright modern kitchen, stainless appliances) | `photo-1646592491578-01b3053d9053` |
| Refrigerator repair card (stainless fridge, clean kitchen) | `photo-1642497590397-7f4384a19966` |
| Washer & dryer repair card (front-load washer, clothes in drum) | `photo-1626806787461-102c1bfaaea1` |
| Dryer-vent safety card (tidy laundry shelf) | `photo-1701421048900-e0adbde9b90c` |
| 55-minute-fix band (open fridge interior, cold again) | `photo-1722603929403-de9e80c46a9a` |
| Safety feature section (home laundry room) | `photo-1626806819282-2c1dc01a5e0c` |

All verified HTTP 200 and viewed for topical fit. Repair-in-action shots on Unsplash are
mostly premium (`plus.unsplash.com`), so the build uses standard clean-appliance imagery.

## Domain

`affordableappliancefl.com` is **TAKEN**. Suggested alternative:
**`affordableappliancespringhill.com`** — **RDAP-verified AVAILABLE at build time (2026-07-26);
re-confirm at registrar before purchase**, since status can change. Fallback also available:
`affordableappliancesh.com` (RDAP AVAILABLE). Note `springhillappliancerepair.com` is TAKEN.

## Notes / guardrails honored

- `noindex` meta + DEMO removal comment; not deployed, not committed.
- E.164 `tel:`/`sms:` links; absolute `og:image`; `og:url` → GitHub Pages URL.
- LocalBusiness JSON-LD with `aggregateRating` (4.9 / 195) + 3 reviews.
- Wilson Innovations footer credit → https://wilsoninnovations.net.
- No fixed call bar, no owner-shrine section, no contact form.
- Invented nothing: no hours, emails, license numbers, founding year, "licensed/insured", or
  24/7 claims. Solo-operator sms CTAs throughout.
- Mobile guardrails: `overflow-x:clip`, brand name wraps ≤560px, longhand vertical padding,
  `min-width:0` on grid/flex children.

## After sale

Swap in the owner's real photos (labeled stock imagery is a placeholder), remove `noindex`,
point the domain, and wire the Stripe link.
