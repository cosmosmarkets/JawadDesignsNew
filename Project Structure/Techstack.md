# Tech Stack

The full toolchain for the portfolio. Everything here is **free or has a free tier**, runs solo on a laptop, and matches the Next.js workflow.

> Quick version: **Next.js + Tailwind + GSAP, hosted on Vercel.** Everything else is a small add-on for a specific job.

---

## At a glance

| Layer | Choice | Why | Cost |
|---|---|---|---|
| Framework | **Next.js 16** (App Router) + **React 19** | Your usual stack; file-based routing = the site map *is* the folder structure. *(Spec originally said 15; scaffolded on the current stable 16.2.x — App Router + React 19 unchanged.)* | Free |
| Language | **TypeScript** | Catches mistakes before runtime; weld already used it | Free |
| Styling | **Tailwind CSS v4** + CSS variables | Fast, no separate CSS files; brand tokens live in `:root` | Free |
| Scroll/hover animation | **GSAP 3.13+** + ScrollTrigger + SplitText | The whole motion guide; now 100% free incl. all plugins | Free |
| Smooth scroll | **Lenis** | The buttery scroll that makes parallax feel premium | Free |
| Page transitions | **GSAP overlay** via `template.tsx` (start here) → Framer Motion later | Ink-wipe between pages without a second mental model | Free |
| Custom cursor | Hand-rolled with GSAP `quickTo` | Full control, no dependency | Free |
| Fonts | **Bebas Neue** + **Space Mono** via `next/font/google`; wordmark = transparent PNG/SVG | Self-hosted, fast, no layout shift | Free |
| Lead capture | **Route Handler + Resend** (email to hi@jawad.design); optional **Supabase** row | Simplest reliable contact form | Free tier |
| Analytics | **Vercel Analytics** (or Plausible) | See what the site is doing from day one | Free tier |
| Images | `next/image` + SVG/PNG grain overlay | Auto-optimised, lazy-loaded | Free |
| Quality | ESLint + Prettier | Clean, consistent code | Free |
| Hosting | **Vercel** | One-click deploy, preview URLs, owns GSAP now | Free tier |

---

## Why each choice (plain language)

- **Next.js App Router** — each folder in `app/` becomes a URL. `app/work/page.tsx` → `/work`. So the site map and the codebase are the same shape. Less to keep in your head.
- **GSAP over Framer Motion for the heavy stuff** — GSAP's ScrollTrigger is the industry standard for scroll-driven motion (reveals, pins, parallax) and it's now free. You learn *one* animation tool for 90% of the site.
- **Lenis** — native scroll is choppy; Lenis smooths it and feeds scroll position to GSAP so parallax stays locked. ~5 lines to wire up.
- **Resend, not a heavy backend** — a portfolio contact form doesn't need a database. A tiny serverless route emails you the enquiry. Add Supabase only if you later want a dashboard of leads.

---

## Install (after `create-next-app`)

```bash
# scaffold
npx create-next-app@latest jawad-design --typescript --tailwind --app --eslint

cd jawad-design

# animation + scroll
npm i gsap lenis

# transitions (optional, add when needed)
npm i framer-motion

# lead capture + analytics
npm i resend
npm i @vercel/analytics
```

---

## Config notes (the non-obvious bits)

**1. Brand tokens — put these in `globals.css`:**
```css
:root{
  --color-base:#0D0D0D; --color-surface:#141414; --color-paper:#F5F0E8;
  --color-red:#E8202A; --color-yellow:#FFD600; --color-muted:#3A3A3A;
  --ease-bounce:cubic-bezier(.34,1.56,.64,1);
  --ease-smooth:cubic-bezier(.16,1,.3,1);
}
```

**2. Lenis + GSAP must talk to each other** (or parallax drifts out of sync):
```js
const lenis = new Lenis()
lenis.on('scroll', ScrollTrigger.update)
gsap.ticker.add((t)=> lenis.raf(t*1000))
gsap.ticker.lagSmoothing(0)
```

**3. GSAP in React** — register plugins once, run animations inside `useGSAP()` (from `@gsap/react`) so they clean up on unmount.

**4. Fonts** — load Bebas Neue + Space Mono via `next/font/google` in the root layout; the hand-drawn wordmark is an `<Image>`, not a font.

---

## "Good enough" shortcuts (don't over-engineer v1)

- **Page transitions:** App Router makes true *exit* animations fiddly. Ship with an **enter-only** GSAP wipe in `template.tsx` first. Add full exit wipes later if it bugs you.
- **No CMS yet.** Hard-code weld + placeholder projects as TypeScript data objects. Add a CMS (Sanity/Contentlayer) only once you have 3+ real projects to manage.
- **Contact form:** Resend free tier is plenty. Skip Supabase until you actually want to track leads.
- **Custom cursor + 3D tilt:** desktop only. Gate behind `pointer: fine` and ship mobile without them.

---

## What to learn from this (so you're not a blind vibe-coder)

1. **App Router routing** — how folders map to URLs, `layout.tsx` vs `page.tsx` vs `template.tsx`.
2. **GSAP ScrollTrigger** — the one concept (`trigger`, `start`, `scrub`, `pin`) behind every scroll effect.
3. **CSS custom properties** — why the brand lives in `:root` and how `data-theme` swaps accents per project.

Start by reading the GSAP ScrollTrigger docs — it's the highest-leverage thing to understand for this site.
