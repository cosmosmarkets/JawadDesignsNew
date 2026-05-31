# Jawad Design — Master Brand & Build Doc

**The single source of truth.** Consolidates the colour, typography, motion, layout, and voice guides into one coherent spec, resolves the open decisions, and folds in the real content from the live site.

> **Status:** This is a **rebrand**. The street-art/risograph direction *replaces* the current "chef/restaurant" site. The live site (`jawad-designs-green.vercel.app`) stays up as-is until the new build ships. All kitchen/cooking language is retired.

---

## 0. The Essence (read this first)

> **Premium street artist who's read every design theory book, charges accordingly, and doesn't apologize for either.**

A black wall. Risograph ink. Brushstroke type that hits like graffiti, monospace that says every decision was deliberate. One designer-developer, one project at a time, shipped in days. The portfolio doesn't *contain* the work — it *becomes* each piece as you scroll.

**Locked decisions (from the grilling):**

| Decision | Choice |
|---|---|
| Brand direction | Street-art **replaces** chef metaphor entirely |
| Voice | **Cocky-confident artist** (bold, declarative, slightly intimidating) |
| Navigation | **Floating pill** (bottom-centre, always visible) |
| Hero wordmark | **Custom hand-drawn** SVG (no font dependency) |
| Tech stack | **Next.js + GSAP** (GSAP now 100% free, incl. all plugins) |
| Vocabulary | **Enforce the ban** — strip all craft/cooking clichés |
| Gallery | Design masonry for **4–6 projects**; weld is the one real piece, rest are placeholders |

---

## 1. Brand Foundation

### Who this is
One person — **Jawad, designer *and* developer**. Strategy, design, and a production build from one pair of hands, brief to launch. No agency, no handoffs, nothing lost in translation. One project at a time, by choice.

### What gets made
Two things, done exceptionally:
- **Portfolio sites for creatives** — built so the next commission comes from the last visitor.
- **Landing pages for founders** — built around the offer, not a template, with copy a CFO can't argue with.
- **A light brand system** ships with every project — type, colour, voice — so the site, deck, and next launch feel like one studio made them.

### The promise
A finished, deployed site in **five working days** — and the client watches it come together day by day. Not five weeks to a mockup.

### Target client
Tech-startup **founders** (and serious creatives) who:
- Care how their brand looks but don't have the taste/time to direct it.
- Want to look like they belong in a higher tier than they currently do.
- Treat design as leverage, not decoration — and will pay for someone who gets it over a generalist who'll "figure it out."

### First-impression goal
**Impressed. Slightly intimidated.** *"This person is on another level — I need to work with them before my competitor does."* The site should have gravity.

---

## 2. Voice & Tone

> **One voice shouts. One whispers. Neither competes.** (Applies to type *and* copy.)

### Three pillars
1. **Hype — but earned.** Real excitement, not corporate enthusiasm.
2. **Visionary — not a service provider.** You see things; you don't just execute briefs.
3. **Confident — not arrogant.** Present the work, state the truth, let the right clients self-select. No begging for the hire.

### Tone by context
| Context | Tone |
|---|---|
| Hero headline | Bold, declarative, slightly cocky |
| Project descriptions | Specific, outcome-first, no filler |
| About | Human, direct, a little irreverent |
| CTAs | Short, confident — never pleading |
| Social / captions | Loose, opinionated, conversational |

### Copy patterns
**Hero headline — recommended:** *"Design for founders who refuse to look average."*
Alternatives: *"Brands that look like they're already winning." · "Built different. On purpose." · "The gap between your product and your competition might just be design."*

**About opener:** *"I'm Jawad. I design brands that make people stop scrolling and start paying attention."*

**Project descriptions** lead with the problem/ambition, not the deliverable:
> ❌ "Designed a brand identity for a fintech startup."
> ✅ "A fintech that needed to look trustworthy to institutions without boring the founders who built it."

**CTAs:** *"Let's build something." · "See if we're a fit." · "Work with me."*

### Words to USE
`sharp` `intentional` `built` `different` `rare` `precise` `earned` `real` `distinct`

### Words to AVOID (ban enforced)
`crafting` `passionate` `creative solutions` `innovative` `unique` `seamless` `dynamic` `elevate` `bespoke` — **plus all cooking/kitchen metaphors** retired in the rebrand: `chef` `cooked` `plated` `made to order` `from the pass` `tasting menu` `à la carte` `course` `dish` `menu` (as in food).

**Hard rule:** *Never look generic.* If a sentence could appear on any other designer's site, rewrite it.

---

## 3. Colour & Materials

**Concept:** Street art on a black wall. The wall never changes; each project brings its own colour world.

### Core palette
```
Black     #0D0D0D   — Base. The wall.
White     #F5F0E8   — Warm, paper-like. Sharp contrast without being clinical.
Red       #E8202A   — Primary accent. Bold, confident. The ink that always shows up.
Yellow    #FFD600   — Secondary accent. Electric. Surprise moments only.
```
Warm white over `#FFFFFF` because pure white reads as *screen*; `#F5F0E8` reads as *paper*.

### Tokens (CSS)
```css
:root {
  --color-base:    #0D0D0D;
  --color-surface: #141414;   /* lifted black for cards/panels */
  --color-paper:   #F5F0E8;   /* warm white */
  --color-red:     #E8202A;   /* primary accent */
  --color-yellow:  #FFD600;   /* secondary accent */
  --color-muted:   #3A3A3A;   /* borders, dividers */
}
```

### Colour as signal (per-project theming)
Base stays black; the accent swaps to match each project's real palette via a `data-theme` attribute. As users scroll, **the site becomes each project.**
```css
[data-theme="weld"]     { --color-accent: #<pull-from-weld>; }
[data-theme="gaming"]   { --color-accent: #39FF14; }
```

### Material: risograph (fake it on the web)
1. **Grain overlay** (most important) — semi-transparent noise layer (`body::after`, `opacity: 0.04`, `pointer-events: none`). Resources: grainy.dev, transparenttextures.com.
2. **Duotone / colour-bleed images** — `mix-blend-mode: multiply` over an accent background; `filter: contrast(1.1) saturate(0.9)`.
3. **Misregistration** — 1–2 hero elements only, e.g. `text-shadow: 1px 1px 0 var(--color-red), -1px -1px 0 var(--color-yellow);`.
4. **Rough edges** — rough.js for imperfect dividers/borders.

### Usage rules & hierarchy
- Background `--color-base`; cards `--color-surface`; body text `--color-paper`; CTAs `--color-red` bg + `--color-paper` text; hover/active `--color-yellow`; borders `--color-muted`.
- **Red** = primary (CTAs, key headlines, nav hover). **Yellow** = rare surprise only (one highlight word, a hovered border, a stat). **White** = typography, never decorative.
- **Don't:** pure `#000`/`#FFF`, gradients, drop shadows, red+yellow fighting each other, misregistering everything.

---

## 4. Typography

> **Brushstroke display that hits like graffiti. Monospace body that says every decision was deliberate.**

### The system
- **Hero wordmark — custom hand-drawn SVG.** The "Jawad" mark is drawn by hand, exported as SVG (enables the stroke-draw intro animation). No font dependency for the centrepiece.
- **Display / headlines — Bebas Neue** (Google Fonts, free). Compressed, loud.
- **Body / UI / labels — Space Mono** (Google Fonts, free). Technical precision that grounds the loud display. *Mono, not humanist — two personalities would fight.*

### Scale
```
Hero:        96–144px  — hand-drawn wordmark / Bebas, full-bleed
Section H2:   48–64px  — Bebas Neue, tight leading
Sub-labels:   11–13px  — Space Mono, tracked +0.15em
Body:         15–17px  — Space Mono, 1.6 line height
Micro:        10–11px  — ALL CAPS, tracked +0.2em (tags/dates)
```

### Layout rules
Full-bleed headlines, left-aligned or oversized to clip the frame — statements, not labels. Kinetic type: looping marquee at `rotate(-2deg)`, stagger reveals on scroll (not on load). **Don't:** 3+ typefaces, centre everything, italic Bebas, body below 15px.

### Stack (CSS)
```css
/* Display */ font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;
/* Body/UI */ font-family: 'Space Mono', 'Courier New', monospace;
/* Micro    */ font: 11px 'Space Mono'; letter-spacing: 0.2em; text-transform: uppercase;
```

---

## 5. Motion System

> **Bouncy, physical, alive.** Motion has mass — accelerate in, decelerate out, never linear. Every interaction makes the site feel like it's paying attention.

### Easing tokens
```js
const ease = {
  bounce:    "elastic.out(1, 0.4)",  // primary — overshoot + settle
  snap:      "back.out(1.7)",        // sharp, snappy
  smooth:    "power3.out",           // standard enters/exits
  cinematic: "power4.inOut",         // dramatic transitions
}
```
```css
--ease-bounce: cubic-bezier(0.34, 1.56, 0.64, 1);
--ease-smooth: cubic-bezier(0.16, 1, 0.3, 1);
```

### Intro / loader (~1.8s)
Black screen → hand-drawn wordmark draws in (SVG stroke) → holds → screen wipes/splits → hero settles with bounce. Keep under 2s.

### Scroll
- **Text reveals:** lines stagger up from `overflow:hidden` wrappers (GSAP SplitText + ScrollTrigger).
- **Parallax:** 2–3 focal images at `yPercent: -20`, `scrub: true`.
- **Pinned section:** one per page max — the featured deep-dive.
- **Counters:** count up on enter (weld's *200 signups*, *$0 paid*, *1 solo build*). 3 stats max.

### Hover
- **Magnetic buttons** (primary CTAs only) — drift toward cursor, elastic release.
- **Custom cursor** — small outline circle → expands/fills on links → shows "VIEW" on projects. Hidden on touch (`pointer: fine`).
- **3D card tilt** — `rotateX/Y` toward cursor, elastic release. Disabled on touch.
- **Text scramble** — letters randomise then resolve. 2–3 instances max (nav, headings, hero name).

### Timing reference
| Interaction | Duration | Ease |
|---|---|---|
| Button hover | 200–300ms | power2.out |
| Magnetic drift / release | 300 / 500ms | power2.out / elastic.out |
| Scroll text reveal | 800ms | power3.out |
| Card tilt / release | 400 / 600ms | power2.out / elastic.out |
| Page intro | 1800ms | staged |

---

## 6. Layout & Site Architecture

### What "hybrid" means
One long homepage that *feels* like a single experience, with deeper pages at their own URLs and full page transitions between them.

### Site map (renamed — no restaurant labels)
```
/              Homepage (long scroll)
  └ Hero · Work teaser · About · Process · Testimonials · Contact CTA
/work          Full gallery → /work/[slug] case studies
/services      What you do, framed as outcomes
/pricing       Tiers + process + FAQ
/contact       The artistic form (email, socials, Calendly, Discord)
```

### Navigation — Floating Pill (locked)
Small pill anchored bottom-centre, always visible, expands on hover. **Must** have `backdrop-filter: blur()` to read over all content. Mobile: collapses to 4 pill-shaped icon buttons.
```
[  Work  ·  Services  ·  Pricing  ·  Contact  ]
```

### Homepage sections
1. **Hero** — full viewport, hand-drawn wordmark, one-line hook, one CTA ("See the work"). No nav competing.
2. **Work teaser** — masonry of 4–6 best projects (see below). Currently: weld + placeholders.
3. **About** — a statement + a face, not a bio. Bold claim (2–3 sentences) + risograph-treated portrait + 2–3 quick facts.
4. **Process** — the 5-day flow (Section 7). Strip the cooking names.
5. **Testimonials** — 2–3 large pull quotes, mono client labels. Currently 1 (Joel Jeon).
6. **Contact CTA** — full-stop moment: "Got a project?" + one button → /contact.

### Masonry gallery
Intentional collage, planned sizes (2/3 + 1/3 mixes, occasional full-width). Each card: riso-treated image (greyscale → colour snaps in on hover), name in Bebas, category tag in Space Mono, 3D tilt + name scramble + "VIEW" cursor on hover. **The gallery feels dormant until touched.**
> **Placeholder strategy:** ship 4–6 card slots now. weld is live; fill 3–5 with "Coming soon" / concept tiles styled identically so the layout reads full. Swap in real work as it lands.

### Project pages (`/work/[slug]`)
Full-bleed accent hero → large name → meta row (Client · Year · Services in mono) → problem (2–3 sentences) → process imagery w/ parallax → outcome stat/quote → "Next project →".

### Special pages
- **/contact** — feels like a studio, not a form. Big type "Let's build something," rough-edged input fields (rough.js), social row, themed Calendly embed, Discord as a CTA card. **Fix:** current OG image points to `localhost:3000` — set a real absolute URL.
- **/services** — each service framed as an outcome, not a deliverable list.
- **/pricing** — 3 tiers, scannable inclusions, process overview, 4–5 honest FAQs, CTA → /contact.

### Page transitions
Solid block (black or red) slides across, hides old page, new loads underneath, block retracts. Next.js → **Framer Motion** or GSAP for this (drop Barba.js — it's for non-React sites).

### Spacing & grid
```
Max width 1280px · side padding clamp(24px,5vw,80px) · section spacing clamp(80px,12vw,160px)
12-col grid · 24px gutter · use clamp() everywhere
```

### Mobile
Pill nav → 4 icons · masonry → single column · hero scales via clamp() · 3D tilt → tap colour-snap · custom cursor hidden.

---

## 7. Content Inventory (real, de-cheffed)

Everything below is carried from the live site, **rewritten to drop kitchen language**. Proposed new names are flagged — confirm or change.

### Positioning lines
- One designer-developer. One project at a time. Strategy, design, production Next.js build — same hands, brief to launch.
- Shipped in **five days**, watched come together day by day.
- "One project at a time isn't a limitation — it's the feature."

### Services
1. **Portfolio sites for creatives** — the next commission comes from the last visitor.
2. **Landing pages for founders** — built around your offer; copy you can defend to a CFO.
3. **Light brand system** with every project — type, colour, voice. Yours, not stock.

### Pricing tiers (prices kept; names need de-cheffing)
| Old name | Price | Proposed new name | Includes |
|---|---|---|---|
| À la carte | from **$500** | **The Single** | Up to 3 pages, copy direction, 1 revision, live in 5 days, 30 days care |
| Tasting Menu | from **$1,200** | **The Edition** *(most popular)* | Up to 5 pages, copy + light brand polish, 2 revisions, CMS, source files + handoff |
| Chef's Table | from **$3,000** | **The Commission** | Full multi-page site, one signature interaction, full brand system, 3 revisions, priority + 60 days care |

> *Naming idea ties to the "limited-edition print" motif (riso/street-art). Alternatives: Print / Series / Original. **Open question:** does a $500 entry fit the "charges accordingly / premium" positioning, or does it undercut the tier?*

### Process — 5 days (rename the steps)
| Day | New name | What happens |
|---|---|---|
| 1 | **Brief** | 30-min call: scope, taste, references. No discovery sprint. |
| 2 | **Direction** | Moodboard + page structure in 24h. Sign off before pixels move. |
| 3 | **Build** | Design + build in parallel on a real domain. Daily snapshot. |
| 4 | **Polish** | Copy pass, motion, performance, responsive QA. |
| 5 | **Ship** | Deploy + handoff: repo, CMS, analytics, + 30 days care. |

### Flagship case study — **weld**
- **What:** two-sided marketplace connecting game studios with vetted developers. `weldapp.vercel.app`.
- **Problem:** studios couldn't find proven devs; devs had nowhere to show verified work. No product existed.
- **Built solo:** brand, product design, production build — onboarding, profiles, search, two-sided matching.
- **Stack:** Next.js · TypeScript · Tailwind · Supabase · Vercel.
- **Results:** **200** organic signups · **$0** paid marketing · **1** person start to ship.
- **Testimonial:** *"Really nice to work with, he really cooks."* — **Joel Jeon, Co-Founder, weld.**
  > ⚠️ This quote uses "cooks" (kitchen metaphor). Either keep it as a real client quote (authentic > on-brand) or ask Joel for a reword. **Open question.**

### Contact / identity
- Email: **hi@jawad.design** · reply within 24h · "one seat at a time" scarcity framing.
- Elsewhere: weld, Read.cv. Domain: **jawad.design**. Established 2024.
- *Layout guide also references Instagram / Behance / LinkedIn / Discord — confirm which are real and live.*

---

## 8. Build Stack (locked)

| Layer | Choice | Cost |
|---|---|---|
| Framework | **Next.js** (React, your usual stack) | Free |
| Styling | **Tailwind CSS** | Free |
| Animation | **GSAP** + ScrollTrigger + SplitText | **Free** (100% free incl. all plugins since 2025) |
| Smooth scroll | **Lenis** | Free |
| Page transitions | **Framer Motion** (or GSAP) — *not* Barba.js | Free |
| Backend (if needed) | **Supabase** | Free tier |
| Hosting | **Vercel** | Free tier |
| Custom cursor | Hand-rolled w/ GSAP `quickTo` | Free |

> The entire effect list is now achievable on **$0** in tooling. Your earlier guides quoted GSAP at "$150 commercial" — no longer true.

---

## 9. Open Decisions (confirm before/while building)

1. **Pricing tier names** — accept *The Single / The Edition / The Commission*, or pick *Print / Series / Original*, or other.
2. **$500 entry tier** — keep, or raise the floor to protect the premium positioning?
3. **weld testimonial** — keep "he really cooks," or get a reworded quote?
4. **Hero headline** — confirm *"Design for founders who refuse to look average"* or pick another.
5. **Real social links** — which of Instagram / Behance / LinkedIn / Discord actually go live?
6. **OG image** — replace the broken `localhost:3000` URL with a real one.
7. **Placeholder gallery** — "Coming soon" tiles vs. concept/self-initiated pieces to fill 3–5 slots.

---

## One-line summary
> A black wall, printed ink, and a confident voice — one designer-developer who makes founders look like they're already winning, and ships it in five days.
