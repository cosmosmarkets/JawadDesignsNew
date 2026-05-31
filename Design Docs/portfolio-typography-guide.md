# Typography Guide
**Jawad Design — Type System**

---

## The Pairing Logic

You want graffiti/brushstroke energy for display with Druk/Bebas weight — that's raw, loud, tactile. To stop it from reading as chaotic, the body type needs to go the *opposite* direction: clean, technical, restrained. That tension is what makes it feel premium instead of just messy.

> **Rule:** One voice shouts. One whispers. Neither competes.

---

## Quick answer: What's a "quirky humanist"?

A humanist sans-serif is based on calligraphy proportions — letters have slight variation in stroke width, feel slightly hand-drawn. "Quirky" means it has personality quirks (unusual g's, double-story a's, odd terminals). Examples: **Schibsted Grotesk**, **Instrument Sans**, **Plus Jakarta Sans**. They feel warm and human even in small sizes. For your direction though — see the recommendation below — it's probably *not* the right call.

---

## Recommended Type System

### Display / Hero — `BRUSHER` or `Permanent Marker` → upgrade to `Recoleta` or `Degular Display`

**Best free options:**
| Font | Where to get | Vibe |
|---|---|---|
| **Bebas Neue** | Google Fonts | Compressed, loud — your baseline |
| **Permanent Marker** | Google Fonts | Brushstroke, raw, hand-touched |
| **Boogaloo** | Google Fonts | Loose, playful brush energy |

**Worth paying for:**
| Font | Source | Why |
|---|---|---|
| **Recoleta** | Font Squirrel / MyFonts | Retro brush meets editorial — very unique |
| **Dharma Gothic E** | Dharma Type | Druk-level compression, more affordable |
| **Basement Grotesque** | Basement Studio | Heavy, modern, design-world credibility |

**Recommendation:** Pair **Bebas Neue** (free) for headlines with a custom/display brush font for the hero only — keeps it grounded while still hitting the street aesthetic.

---

### Body / UI — `Space Mono`

**Why mono, not humanist:**
Your display type is already personality-heavy. Putting a quirky humanist body next to brushstroke display = two personalities fighting. A monospace font reads as *technical precision* — it says "this person is intentional, not just chaotic." It's the contrast that makes the display type hit harder.

| Font | Where to get | Use for |
|---|---|---|
| **Space Mono** | Google Fonts | Body copy, labels, nav |
| **JetBrains Mono** | Free / Google | Smaller UI labels, metadata |
| **iA Writer Mono** | Free | Long-form if needed |

---

## Scale System

```
Hero:        96–144px  — brushstroke/display, full-bleed
Section H2:   48–64px  — Bebas Neue, tight leading
Sub-labels:   11–13px  — Space Mono, tracked out +0.15em
Body:         15–17px  — Space Mono or clean sans, 1.6 line height
Micro:        10–11px  — ALL CAPS, tracked +0.2em, used for tags/dates
```

---

## Layout Rules

### Full-bleed headlines
Type runs edge to edge. No centering. Left-align or intentionally oversized so it clips the frame. This is a *statement*, not a label.

```
Example: "DESIGN" in 144px Bebas, viewport-width, clipping right edge by ~20px
```

### Animated / kinetic type (your chosen style)
- **Marquee:** Horizontal scroll of project categories or a manifesto line — always looping, slight tilt `rotate(-2deg)`
- **Stagger reveal:** Each word/letter animates in on scroll with a slight upward drift + opacity fade
- **Cursor-tracked distortion:** Letters warp subtly toward the cursor (advanced — CSS/JS)
- **Recommended starting point:** GSAP `SplitText` + ScrollTrigger for scroll-based reveals. Free for non-commercial, $150 for commercial (worth it).

---

## Dos and Don'ts

| Do | Don't |
|---|---|
| Mix extreme sizes (144px next to 11px) | Use 3+ typefaces |
| Let type bleed off the edge | Center-align everything |
| Use ALL CAPS for labels/tags | Use italic on Bebas (looks wrong) |
| Track out small mono text | Set body text below 15px |
| Animate on scroll, not on load | Animate every text element |

---

## The Stack (copy-paste ready for CSS)

```css
/* Display */
font-family: 'Bebas Neue', 'Arial Narrow', sans-serif;

/* Body / UI */
font-family: 'Space Mono', 'Courier New', monospace;

/* Micro labels */
font-family: 'Space Mono', monospace;
font-size: 11px;
letter-spacing: 0.2em;
text-transform: uppercase;
```

---

## One-Line Summary

> Brushstroke display type that hits like graffiti on a wall. Monospace body that says every decision was deliberate.
