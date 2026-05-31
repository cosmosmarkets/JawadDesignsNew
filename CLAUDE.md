# CLAUDE.md — Jawad Design

This file is the contract for working in this repo. Read it at the start of every session. When in doubt, the design/brand docs below override assumptions — never guess.

---

## 0. Session start — do this first, every time

1. **Invoke the `/caveman` skill.** It runs automatically via the `SessionStart` hook in `.claude/settings.json`, but if that ever fails to fire, invoke it manually. All output stays in caveman mode (ultra-compressed, full technical accuracy) for the whole session.
2. **If the task involves design, UI, CSS, or any frontend visual work**, also invoke **`/taste-design`** and **`/frontend-design`** *before* writing any markup or styles. No exceptions — this is also enforced by the global and project frontend rules.
3. Read the source-of-truth docs (Section 3) before building any page or component.

---

## 1. What this project is

A **solo designer-developer portfolio for "Jawad Design"** — a one-person studio (Jawad: designer *and* developer) that builds portfolio sites for creatives and landing pages for founders, shipped in five working days.

This is a **rebrand**. The new direction is **street-art / risograph on a black wall** and it *replaces* the old "chef/restaurant" site entirely. The old live site stays up until this build ships.

**Essence:** *Premium street artist who's read every design theory book, charges accordingly, and doesn't apologize for either.* The portfolio doesn't *contain* the work — it *becomes* each piece as you scroll. First-impression goal: the visitor is impressed and slightly intimidated.

**Current build state:** scaffolded only. Brand tokens, fonts, and the empty route structure exist; every `page.tsx` is still a placeholder `<h1>`. The real UI build has not started — pages get built one `Project Structure/Pages/*.md` spec at a time.

---

## 2. Tech stack (locked — do not swap without asking)

| Layer | Choice |
|---|---|
| Framework | **Next.js 16** (App Router) + **React 19** + **TypeScript** |
| Styling | **Tailwind CSS v4** + CSS variables (brand tokens in `:root`) |
| Animation | **GSAP 3.13+** (+ `@gsap/react`) — ScrollTrigger, SplitText |
| Smooth scroll | **Lenis** (must feed scroll position to GSAP) |
| Page transitions | **GSAP overlay** via `template.tsx` first → Framer Motion later. **Not** Barba.js |
| Custom cursor | Hand-rolled with GSAP `quickTo` |
| Fonts | **Bebas Neue** (display) + **Space Mono** (body/UI) via `next/font/google`; wordmark is an image, not a font |
| Lead capture | Route Handler + **Resend** (email to `hi@jawad.design`); Supabase optional, later |
| Analytics | **Vercel Analytics** |
| Hosting | **Vercel** |

⚠️ **Next.js 16 is not the Next.js in your training data.** APIs, conventions, and file structure may differ. Read `node_modules/next/dist/docs/` before writing Next-specific code, and heed deprecation notices. (See `AGENTS.md`.)

`@/*` resolves to `./src/*`. App code lives in `src/app/`.

---

## 3. Source of truth — read before building

Never invent brand, copy, layout, or content. It is all specified:

- **`Design Docs/MASTER-DOC.md`** — the single source of truth for brand: colour, typography, motion, voice, layout, content inventory, pricing, the weld case study, and open decisions. Start here.
- **`Project Structure/Techstack.md`** — exact stack, versions, install commands, config gotchas (Lenis↔GSAP wiring, `useGSAP()`, fonts).
- **`Project Structure/Conversion-Flow.md`** — the funnel (Land → Believe → Trust → Qualify → Act) and the CTA ladder.
- **`Project Structure/Pages/*.md`** — per-page build specs: `Home`, `Work`, `Project-Detail`, `Services`, `Pricing`, `Contact`.
- **`Assets/`** — the real wordmark/logo files. Use them; do not substitute placeholders where a real asset exists. (`public/brand/` is where the production wordmark lives.)

If a spec and this file disagree, the spec wins for content; ask if anything is genuinely ambiguous.

---

## 4. Brand rules (hard constraints)

**Colour** — black wall, paper-white type, red ink, rare yellow:
```
--color-base:#0D0D0D  --color-surface:#141414  --color-paper:#F5F0E8
--color-red:#E8202A    --color-yellow:#FFD600    --color-muted:#3A3A3A
```
- Red = primary (CTAs, key headlines, nav hover). Yellow = rare surprise only. White = type, never decorative.
- Per-project accent swaps via `data-theme` — the site "becomes" each project as you scroll.
- **Never** use pure `#000`/`#FFF`, gradients as primary surfaces, drop shadows, or default Tailwind palette colours (indigo/blue/etc.).

**Typography** — two voices, never three:
- Display/headlines: **Bebas Neue**. Body/UI/labels: **Space Mono**. Hero wordmark: the image asset.
- Tight tracking on big headlines; `1.6` line-height on body; never body below 15px; never italic Bebas; never centre everything.

**Motion** — bouncy, physical, alive. Only animate `transform` and `opacity`; **never `transition-all`**. Use the easing tokens (`--ease-bounce`, `--ease-smooth`). Scroll reveals fire on scroll, not on load. Desktop-only effects (custom cursor, 3D tilt) gate behind `pointer: fine`.

**Material** — fake risograph: subtle grain overlay, duotone/colour-bleed images (`mix-blend-mode: multiply`), 1–2 misregistration moments max.

**Voice** — cocky-confident artist; bold, declarative, slightly intimidating. Lead with the problem/ambition, not the deliverable.
- **Banned words:** `crafting`, `passionate`, `creative solutions`, `innovative`, `unique`, `seamless`, `dynamic`, `elevate`, `bespoke` — **and every cooking/kitchen metaphor** (`chef`, `cooked`, `plated`, `tasting menu`, `à la carte`, `course`, `dish`, food `menu`, etc.). The rebrand retired all of it.
- Hard rule: if a sentence could appear on any other designer's site, rewrite it.

**Interactive states** — every clickable element needs hover, focus-visible, and active states. Mobile-first responsive throughout.

---

## 5. Site map

```
/              Homepage (long scroll: Hero · Work teaser · About · Process · Testimonials · Contact CTA)
/work          Gallery → /work/[slug] case studies (weld is the one real project; rest are styled placeholders)
/services      Outcomes, not deliverable lists
/pricing       3 tiers + process + FAQ
/contact       Studio-style enquiry form → emails hi@jawad.design
```
Navigation is a **floating pill**, bottom-centre, always visible, `backdrop-filter: blur()`, collapsing to 4 icon buttons on mobile.

---

## 6. Workflow & quality rules

- **Effort is always high.** Do not cut corners on craft.
- **No trailing summaries** at the end of responses — the user reads the diff.
- After any significant implementation, invoke **`/simplify`** to review for reuse and quality.
- When building anything that uses the Anthropic SDK / Claude API, invoke **`/claude-api`**.
- Don't over-engineer v1: hard-code projects as TS data (no CMS yet); enter-only page wipes first; Resend free tier, no Supabase until leads need tracking.
- Keep code consistent with the surrounding style. ESLint + Prettier are configured (`npm run lint`, `npm run format`).

---

## 7. Commands

```bash
npm run dev          # local dev server (http://localhost:3000)
npm run build        # production build — must pass with zero errors before pushing
npm run lint         # ESLint
npm run format       # Prettier write
npm run format:check # Prettier check
```

---

## 8. Git & deploy

- **Repo:** https://github.com/cosmosmarkets/JawadDesignsNew — **push regularly.** Don't let work pile up uncommitted.
- **Production deploy:** https://jawad-designs-new.vercel.app/ (Vercel, auto-deploys on push).
- Before pushing: `npm run build` must succeed and `npm run lint` must be clean.
- Commit messages: conventional, concise. Only commit/push when the work is at a sensible checkpoint.
- Never commit `.env.local` or secrets. `.env.local.example` documents required vars (`RESEND_API_KEY`).

---

## 9. Open decisions (confirm before relying on them)

See `Design Docs/MASTER-DOC.md` §9. Notably: final pricing-tier names, whether to keep the $500 entry tier, the weld testimonial wording ("he really cooks" uses a banned metaphor), the final hero headline, which social links go live, and the production OG image URL (currently a broken `localhost:3000` reference — must be a real absolute URL). Ask rather than assume.
