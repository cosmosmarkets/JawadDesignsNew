# Colour & Materials Guide
**Jawad Design — Visual Language**

---

## The Concept

Street art on a black wall. The wall is always black — the art is whatever it needs to be. Your base never changes, but each piece of work brings its own world with it. Risograph-printed, slightly imperfect, physical. Nothing sterile, nothing corporate.

---

## Core Palette

```
Black     #0D0D0D   — Base. Background. The wall.
White     #F5F0E8   — Not pure white. Slightly warm, like paper. Sharp contrast without being clinical.
Red       #E8202A   — Primary accent. Bold, aggressive, confident. The ink that always shows up.
Yellow    #FFD600   — Secondary accent. Electric, unpredictable. Used for surprise moments.
```

### Why warm white over pure white?
Pure `#FFFFFF` reads as screen. `#F5F0E8` reads as *paper* — which pairs with the risograph texture and makes the whole thing feel printed, physical, intentional.

---

## Colour Tokens (CSS)

```css
:root {
  --color-base:    #0D0D0D;
  --color-surface: #141414;   /* slightly lifted black for cards/panels */
  --color-paper:   #F5F0E8;   /* warm white */
  --color-red:     #E8202A;   /* primary accent */
  --color-yellow:  #FFD600;   /* secondary accent */
  --color-muted:   #3A3A3A;   /* borders, dividers, subtle elements */
}
```

---

## Colour as Signal — Project Sections

Each project section inherits the colour world of the work itself. The base stays black, but the accent colour shifts to match the project's palette.

```
Default site:          Black + Red + White
Gaming/esports project: Black + Neon (pulled from asset)
Brand identity project: Black + Brand's primary colour
Editorial project:      Black + Ink tones from the piece
```

**How to implement:**
Add a `data-theme` attribute to each project section. CSS variables swap per theme.

```css
[data-theme="gaming"] {
  --color-accent: #39FF14;   /* neon green example */
  --color-secondary: #0FF;
}

[data-theme="brand-x"] {
  --color-accent: #FF6B35;   /* pull from actual project */
}
```

This means as users scroll through your work, the site itself *becomes* each project. The portfolio isn't a container — it's part of the work.

---

## Material: Risograph

### What risograph actually is
A Japanese print technique using overlapping spot colours and a slightly rough, misregistered look. Think: zine culture, lo-fi posters, intentionally imperfect. The ink layers don't line up perfectly — that slight offset is the aesthetic.

### How to fake it on the web

**1. Grain overlay (most important)**
A semi-transparent noise layer on top of everything. Makes flat digital colour feel printed.

```css
/* Grain layer — add as a fixed pseudo-element or body::after */
body::after {
  content: '';
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 9999;
  opacity: 0.04;
  background-image: url("data:image/svg+xml,..."); /* SVG noise */
  /* Or use a PNG grain texture at ~200x200, tiled */
}
```

**Free grain resources:**
- [grainy.dev](https://grainy.dev) — generates CSS grain
- [grain texture PNG](https://www.transparenttextures.com) — tileable textures

**2. Colour bleed / duotone on images**
Apply a CSS duotone filter to project images so they feel like risograph prints:

```css
.project-img {
  filter: contrast(1.1) saturate(0.9);
  mix-blend-mode: multiply;  /* bleeds into background colour */
}

/* Red tint example */
.project-img-wrapper {
  background-color: var(--color-red);
}
.project-img-wrapper img {
  mix-blend-mode: multiply;
  opacity: 0.9;
}
```

**3. Slight misregistration on type/elements**
The risograph "off-registration" look — elements have a subtle colour shadow that doesn't quite line up.

```css
.misregistered {
  text-shadow:
    1px 1px 0 var(--color-red),
    -1px -1px 0 var(--color-yellow);
}

/* Or for elements: */
.misregistered-box {
  box-shadow:
    3px 3px 0 var(--color-red),
    -2px -2px 0 var(--color-yellow);
}
```

**4. Rough edges on dividers / borders**
Instead of clean lines, use SVG squiggles or rough-edged dividers between sections. Libraries like [rough.js](https://roughjs.com) draw deliberately imperfect shapes.

---

## Colour Usage Rules

| Element | Colour |
|---|---|
| Page background | `--color-base` (#0D0D0D) |
| Cards / panels | `--color-surface` (#141414) |
| Primary body text | `--color-paper` (#F5F0E8) |
| Hero / display text | `--color-paper` or `--color-red` |
| CTAs / buttons | `--color-red` bg, `--color-paper` text |
| Hover / active states | `--color-yellow` |
| Borders / dividers | `--color-muted` |
| Tags / labels | `--color-muted` border, `--color-paper` text |
| Project section accents | Swap via `data-theme` |

---

## Accent Hierarchy

```
Red    — Primary. CTAs, key headlines, hover states on nav. Use confidently.
Yellow — Secondary. Surprise moments only: a single highlight word, a hovered button border, a stat.
White  — Typography. The thing you read. Never decorative.
```

**Pitfall:** Don't use red and yellow together too much — they fight each other. Yellow is the rare surprise, not a co-equal to red.

---

## Dos and Don'ts

| Do | Don't |
|---|---|
| Keep the base black in every section | Use pure `#000000` or `#FFFFFF` |
| Pull project colours intentionally from actual work | Randomly assign colours per section |
| Layer grain on everything | Use gradient backgrounds |
| Let `mix-blend-mode` do the heavy lifting | Use drop shadows (too clean) |
| Use misregistration on 1–2 hero elements | Misregister everything |

---

## Mood Reference

- **steak.studio red** — that confidence is right. Not a warning red, a *bold statement* red.
- **Your Blue Archive reference** — grayscale + single accent is the exact energy. Copy that restraint.
- **Bloody Beetroot poster** — black type on red. Flip it: red type on black.

---

## One-Line Summary

> Black wall, printed ink, every project brings its own colour world — and the grain makes it feel like you can touch it.
