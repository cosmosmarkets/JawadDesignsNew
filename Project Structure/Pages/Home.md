# Page: Home (`/`)

One long scroll that pulls the visitor through the [conversion flow](../Conversion-Flow.md). Floating pill nav is always present. Intro loader plays once per session.

**Route:** `app/page.tsx`

---

## Sections (in order)

### 0. Intro loader (~1.8s, once per session)
Black screen → hand-drawn wordmark draws/sprays in → holds → wipe → hero settles.
*Funnel step: pre-land. Sets tone.*

### 1. Hero — full viewport
- Hand-drawn wordmark (raster PNG, spray-reveal + ambient parallax).
- Headline: *"Design for founders who refuse to look average."* (confirm)
- One CTA: **"See the work"** → scrolls to Work.
- No nav competing here; pill can fade in after hero.
*Funnel: LAND.*

### 2. Work teaser — masonry
- 4–6 best projects, not the full catalogue. Currently **weld** + placeholder tiles.
- Cards: riso-treated image (greyscale → colour snap on hover), name in Bebas, category tag in Space Mono, 3D tilt + "VIEW" cursor.
- CTA: "See all work" → `/work`.
*Funnel: BELIEVE.*

### 3. About — statement + face
- Bold claim, 2–3 sentences (not a bio). Reframe "solo" as the feature.
- Risograph-treated portrait.
- 2–3 quick facts (based in… · since 2024 · projects shipped).
*Funnel: TRUST.*

### 4. Process — 5 days
- The five steps: **Brief · Direction · Build · Polish · Ship** (no cooking names).
- Horizontal scroll or pinned section (one pin per page max).
*Funnel: TRUST.*

### 5. Testimonials
- 2–3 large pull quotes, mono client labels. Currently 1 (Joel Jeon — see quote note in MASTER-DOC).
*Funnel: TRUST/BELIEVE.*

### 6. Contact CTA — the full stop
- Full-width bold line: *"Got a project?"*
- One button: **"Let's build something"** → `/contact`.
*Funnel: ACT.*

### Footer
Email (hi@jawad.design), nav repeat, socials, © 2026.

---

## Notes
- Grain overlay sits above everything (`body::after`).
- Per-project `data-theme` accent swaps as relevant sections scroll in.
- Mobile: masonry → single column; pill → 4 icons; tilt → tap colour-snap.
