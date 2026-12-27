# Image + Design Audit — MAIN PORTFOLIO Landing Pages

Every image on all six pages + gallery was downloaded and visually inspected
against its adjacent copy (not trusted from alt text/URLs). Incongruent,
duplicated and falsely-labelled photos were replaced with subject-specific
photos, each replacement visually verified before shipping. All 56 final
image URLs return 200 with a cross-origin referer; zero duplicate images
within any page.

## HVAC — NorthPeak Air & Heat (7 images, all replaced)
- Hero: electrician at fuse panel → technician inspecting outdoor AC condenser.
- AC repair: desk with blueprints → technician repairing outdoor AC with gauges.
- Furnace & heating: man at computer monitors → hands adjusting heating-unit controls.
- New system install: dog with french fries → technician connecting refrigerant
  lines to a split-system condenser during installation.
- Ducts & air quality: welding sparks → exposed metal HVAC ductwork.
- Maintenance plan: duplicated house photo → technician servicing indoor AC unit.
- Service area: same house duplicated → suburban street with houses.

## Dental — Lumen Dental Studio (9 images, 5 replaced)
- Smile gallery: unsmiling blue-lit portrait and a duplicate of the hero
  replaced with two distinct broad smiles (woman, man); third kept.
- Teeth whitening: soft-smile duplicate (no teeth visible) → bright white
  smile close-up.
- Clear aligners: dentist pointing at screen → woman holding a clear aligner.
- Dental implants: empty clinic interior → implant model between teeth.
- Hero, check-up (dentist reviewing X-rays), nervous-patient interior kept.

## Medspa — Velvet Skin Atelier (13 images, 8 replaced + slider redesigned)
- Hero: spa still life → esthetician giving a facial in a treatment room.
- Before/after slider showed two different women (fake transformation) →
  redesigned honestly as "Drag through a treatment": clay-mask ritual vs
  facial-massage finish, captioned as illustrative stages, not a result.
- Micro-Needling: women's high-heel shoes → micro-needling pen in gloved hands.
- Hydration Infusion: Thai body massage → serum dropper application.
- Velvet Body Polish: duplicate still life → body-scrub exfoliation.
- Event-Ready Glow / Clarifying / Deep Restoration: duplicates of other cards
  → radiant-skin portrait / charcoal-mask application / back-and-shoulder massage.
- Quiz interior: same shoes image → serene treatment room.
- Signature Facial, Radiance Peel, Sculpt & Drain kept, alts corrected.

## Real Estate — Harbor & Vine Realty (7 images, 2 replaced, alts corrected)
- Hero/villa/detached kept; alts corrected to actual photos (daytime pool
  villa, glass villa, dark-clad house — no garage/golden-hour claims).
- Townhouse: interior shot → row of brick townhouses with garages.
- Cottage: large A-frame chalet contradicting 2-bed copy → white cottage
  with pink shutters matching the specs.
- Selling interior/exterior kept, alts made specific.

## Gym — Forge Athletics (8 image slots, 4 replaced)
- Hero: empty gym (alt falsely said battle ropes) → woman training with
  battle ropes while a coach watches her form.
- Coach Dami: barbell squat from behind → man gripping loaded barbell, face visible.
- Coach Funmi: dumbbell flat-lay, no person → woman mid kettlebell swing.
- Coach Tobi: deadlift legs → man stretching (mobility), face visible.
- Goal images kept; false "kettlebell" alt corrected to sit-ups/core training.

## Short-Let — Palm Court Residences (7 images, 3 replaced)
- Palm Suite: sunroom lounge → workspace desk by glass doors + kitchenette.
- Courtyard Flat: living room with desk → open-plan flat, six-seat dining
  table + lounge + kitchen.
- Penthouse Terrace: lounge with TV, no terrace → living area opening onto
  a furnished terrace.
- Hero kept; collage interiors given real descriptive alts.

## Gallery
- HVAC card: electrician → technician drilling open rooftop AC unit.
- Gym card: empty gym → battle-ropes coaching photo (matches gym hero).
- Dental/medspa/real-estate/short-let alts corrected to actual photos.

# Design Audit — rules applied, violations fixed

Standard: visual hierarchy, typographic scale, spacing rhythm/grid,
WCAG AA contrast, balance, repetition/consistency, proximity, image
treatment, CTA prominence, creative signature touches. Generic sections
were redesigned, not recoloured.

- **Gallery**: plain equal grid → asymmetric editorial showcase: feature
  cards, full-width short-let card, numbered 01–06 chips, per-sector accent
  system, oversized outlined "06" numeral, header meta row, arrow-in-circle
  hover micro-interaction, tilted marquee with hover-pause.
- **Dental**: arch motif from hero repeated into treatment cards (repetition),
  editorial highlighter underline on headline italic, offset outline frames,
  staggered journey steps, hairline-divided trust items, aqua checkmarks
  2.43:1 → teal 6.28:1, fluid spacing rhythm, balanced headings.
- **Medspa**: one focal point per section, vertical editorial side-label,
  outlined italic "Ritual" watermark, numbered treatment cards 01–09,
  uniform 16/10 image crops with focal points, bronze darkened to AA
  (6.5:1), button hover jitter removed, safe-area sticky CTA.
- **HVAC**: white-on-orange buttons failed AA at 2.87:1 → text orange
  deepened to 4.79:1 (vivid orange kept for graphics); numbered service
  cards 01–05 with clipped brand-angle image corners, hero offset shadow
  frame, process timeline redesigned as clipped cards, tabular numerals,
  micro-interactions with reduced-motion guards.
- **Real Estate**: brass CTAs 3.1:1 → 4.7:1 AA across buttons/sticky/heart;
  vertical area-list hero label, search-bar brass rule + focus highlighting,
  consistent image grade/focal points, offset-frame editorial photo,
  brass-ruled process steps.
- **Gym**: emoji chips removed, sections indexed 01/–06/ with lime rules,
  unified spacing rhythm, numbered hero proof points, rotated edge label,
  enlarged marquee with hover-pause, CTA glow + press states, trainers
  numbered C.01–C.03 with middle card offset, giant outlined "FORGE"
  backdrop, safe-area sticky bar. Contrast already AA (muted 8.82:1).
- **Short-Let**: muted text 4.49/4.09:1 → 5.79/5.27:1; terracotta eyebrow
  4.06:1 → 5.22:1; button 4.48:1 → 5.76:1 (all AA). Sections indexed,
  booking-widget deposit cell highlighted as money focal point, polaroid
  washi-tape detail, dashed step connector, oversized outlined italic
  "Palm Court" backdrop, safe-area sticky bar.

Honest caveat: layout QA was code-level + visual inspection of every
shipped photo (no live browser in this environment). One visual pass in a
real browser — gallery feature row, gym trainer offset, HVAC card numbers,
dental staggered steps — is the final confirmation before hosting.
