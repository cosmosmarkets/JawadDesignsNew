# Layout & Structure Guide
**Jawad Design — Site Architecture**

---

## What "Hybrid" Means (you asked)

Your homepage is one long scroll — it *feels* like a single experience. But other pages exist at their own URLs with full page transitions between them. So visitors flow through the homepage naturally, then branch off to `/work`, `/pricing`, `/services`, or `/contact` when they want depth. It's not one page, it's not a traditional multi-page site — it's one experience with depth behind it. That's exactly what you described.

---

## Site Map

```
/                  Homepage (long scroll)
  └── Hero
  └── Work (teaser — masonry, 4–6 projects)
  └── About
  └── Testimonials
  └── Contact CTA → links to /contact

/work              Full project gallery
  └── /work/[slug] Individual project page

/services          What you do, in depth

/pricing           Packages, how it works

/contact           Special artistic page (form + socials + Calendly + Discord)
```

---

## Homepage — Section by Section

### 1. Hero
Full viewport. Drawn/custom lettering as the centrepiece (per the typography guide). One line of supporting copy. One CTA.

```
[Custom drawn wordmark / name — full bleed]
[One-line hook from voice guide]
[CTA: "See the work" → scrolls to Work section]
```

No navbar competing for attention here. The hero should breathe.

---

### 2. Work (Teaser)
Masonry/collage — 4 to 6 projects, not the full catalogue. Best work only. The `/work` page handles everything else.

See **Masonry Layout** section below.

---

### 3. About
Not a biography. A statement + a face.

```
[Bold claim / philosophy — 2–3 sentences max]
[Photo or illustrated portrait — treated with risograph colour effect]
[2–3 quick facts: based in X · working since X · X projects shipped]
```

---

### 4. Testimonials
Social proof that doesn't feel like a LinkedIn endorsement section.

```
Large pull quote — one at a time, rotating or stacked
Client name + company as a small mono label beneath
Optional: client logo in muted/greyscale
```

Keep it 2–3 testimonials. More dilutes impact.

---

### 5. Contact CTA (homepage section)
Not the full contact page — just the moment that sends them there.

```
[Full-width bold line: "Got a project?"]
[Single button: "Let's talk" → /contact]
```

Make this section feel like a full stop. Bold, no clutter.

---

## Navigation — 3 Options (pick one)

You want it unique but always accessible without an extra click. Here are the realistic options:

---

### Option A — Floating Pill Nav *(Recommended)*
A small floating pill anchored to the bottom centre of the screen. Always visible, never blocks content. Expands slightly on hover.

```
[  Work  ·  Services  ·  Pricing  ·  Contact  ]
         ↑ floats at bottom-center, fixed position
```

**Why it works:** Feels like a phone UI — familiar but unexpected on a desktop portfolio. Unique without being inaccessible. Used by steak.studio and similar sites.

**Pitfall:** Must have a `backdrop-filter: blur()` background so it reads over all content.

---

### Option B — Persistent Side Tab
Vertical text anchored to the right edge. Letters rotated 90°. Always visible, minimal footprint.

```
                                    │
                              W O R K
                           S E R V I C E S
                            P R I C I N G
                            C O N T A C T
                                    │
```

**Why it works:** Feels editorial, typographic, very design-world. Leaves the full canvas for content.

**Pitfall:** Can feel cramped on smaller screens. Needs a mobile fallback.

---

### Option C — Minimal Top Bar + Full-Screen Expand
A thin top bar with just the logo and a single "Menu" word (not a hamburger icon). Click opens a full-screen overlay with large type links — which becomes its own design moment.

```
[ JAWAD ]                                      Menu

↓ on click:

[ JAWAD ]                                     Close

   Work
   Services
   Pricing
   Contact
```

**Why it works:** The full-screen nav *is* a design piece — you can put texture, colour, and motion in it. Very high ceiling for creativity.

**Pitfall:** Requires one extra click, which you said you wanted to avoid. Only choose this if the full-screen moment is worth the trade-off.

---

**Recommendation: Option A (floating pill).** Always accessible, genuinely different, works across all pages without rethinking.

---

## Masonry / Collage Layout

Not random — *intentional* collage. Different sizes, but planned.

### Grid logic
```
[  Large (2/3 width)  ] [ Small (1/3) ]
[ Small (1/3) ] [  Large (2/3 width)  ]
[      Full width project      ]
```

Each project card shows:
- Project image (risograph-treated, colour-shifted to project accent)
- Project name in Bebas Neue
- Category tag in Space Mono (small, tracked out)
- On hover: 3D tilt + colour bleeds in

### Card hover state
```
Default:   Greyscale image, muted
Hover:     Colour snaps in (project's accent from data-theme)
           Card tilts 3D toward cursor
           Name scrambles → resolves
           "View" appears in custom cursor
```

The gallery feels dormant until touched. Interaction is the reward.

---

## Individual Project Pages (`/work/[slug]`)

```
[Full-bleed hero image — with project accent colour]
[Project name — large display]
[Meta row: Client · Year · Services — Space Mono micro labels]

[Problem statement — 2–3 sentences]
[Process imagery — full width, scrolls with parallax]
[Outcome / result — bold stat or quote]

[Next project → ] (links to next slug — keeps people in the work)
```

---

## Special Pages

### `/contact` — The Artistic Form
This page should feel like a studio, not a contact form. It's the last impression — make it count.

```
[Big type: "Let's build something"]
[Artistic input fields — styled like handwritten labels, rough borders via rough.js]
[Social row: Instagram · Behance · LinkedIn — icon + handle]
[Calendly embed — styled to match the site, not the default Calendly UI]
[Discord server link — treated as a CTA card, not a plain link]
```

Form fields should feel tactile — consider rough-edged borders, slightly rotated labels, the grain texture underneath.

---

### `/services` — What You Do
Not a bulleted list of deliverables. Frame each service as an outcome.

```
[Service name — large type]
[One-line "you get this" statement]
[2–3 examples or mini case studies]
```

---

### `/pricing` — How It Works
Clear, confident, no apology. Founders want to know if they can afford you fast.

```
[Packages or tiers — 2–3 max]
[What's included — brief, scannable]
[Process overview — 3–4 steps]
[FAQ — 4–5 honest questions]
[CTA → /contact]
```

---

## Page Transitions

Between pages, don't just fade. Use a wipe or overlay that feels like turning a page or applying ink.

**Recommended:** A solid block (black or red) slides across the screen, hides the old page, new page loads underneath, block retracts.

```js
// With Framer Motion (Next.js)
// Or GSAP + Barba.js for non-React
```

**Library:** [Barba.js](https://barba.js.org) — purpose-built for smooth page transitions on any stack. Free.

---

## Spacing & Grid

```
Max content width:   1280px
Side padding:        clamp(24px, 5vw, 80px)   /* scales with viewport */
Section spacing:     clamp(80px, 12vw, 160px)  /* generous breathing room */
Grid columns:        12-column base
Gutter:              24px
```

Use `clamp()` everywhere for spacing — avoids media query clutter and scales smoothly.

---

## Mobile Rules

- Floating pill nav collapses to 4 icon buttons (still pill shaped)
- Masonry becomes single column, full width
- Hero type scales down via `clamp()` — never shrinks below readable
- 3D tilt disabled (touch devices) — replaced with a colour snap on tap
- Custom cursor hidden (`pointer: fine` media query)

---

## One-Line Summary

> One long homepage that pulls you in, six pages that go deeper — all connected by transitions that feel like turning the page on a limited-edition print.
