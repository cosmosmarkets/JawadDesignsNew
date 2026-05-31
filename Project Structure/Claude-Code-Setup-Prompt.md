# Claude Code — Project Setup Prompt

Copy everything in the block below into Claude Code, run from an empty folder. Drop the `Project Structure/` and `Design Docs/` folders into that folder first so Claude Code can read them.

> **Scope:** pure project setup — install, configure, folder structure. **No components, no UI, no animation wiring yet.** You'll design the actual screens separately and build them in later.

---

```
You are setting up a brand-new Next.js project for "Jawad Design", a solo designer-developer portfolio. This session is PROJECT SETUP ONLY: scaffold the app, install dependencies, configure the design tokens and fonts, and create the empty route structure. Do NOT build any components, UI, layouts, animations, or content yet — I'm designing the screens separately first. If you're unsure whether something counts as "setup" vs "building", leave it out and ask me.

## Read first (source of truth)
Before doing anything, read these files in this repo so future sessions have context:
- ./Project Structure/Techstack.md       (exact stack + versions)
- ./Project Structure/Conversion-Flow.md  (funnel context)
- ./Project Structure/Pages/*.md          (the pages that will exist)
- ./Design Docs/MASTER-DOC.md             (brand: colour, type, motion, voice)

## Stack to install (don't wire anything together yet — just install + minimal config)
- Next.js 16 (App Router) + React 19 + TypeScript  <!-- updated from 15: scaffolded on current stable 16.2.x -->
- Tailwind CSS v4
- GSAP 3.13+ (+ @gsap/react), Lenis  — install only, no providers/wiring this session
- @vercel/analytics, resend           — install only
- ESLint + Prettier

## What to do this session
1. Run create-next-app with: TypeScript, Tailwind, App Router, ESLint, src/ dir, import alias "@/*".
2. Install the dependencies listed above (no integration code).
3. In globals.css, add the brand tokens to :root and set the base background/text — nothing else:
   --color-base:#0D0D0D; --color-surface:#141414; --color-paper:#F5F0E8;
   --color-red:#E8202A; --color-yellow:#FFD600; --color-muted:#3A3A3A;
   --ease-bounce:cubic-bezier(.34,1.56,.64,1); --ease-smooth:cubic-bezier(.16,1,.3,1);
   (body background = --color-base, body color = --color-paper.)
4. Wire the two fonts in the root layout via next/font/google — Bebas Neue (display) and Space Mono (body/UI) — exposed as CSS variables. Do NOT style any text beyond making the fonts available.
5. Make the brand tokens available to Tailwind (theme config / @theme) so colours like bg-base, text-paper, text-red exist. No component styling.
6. Create the EMPTY route structure so navigation exists, each page.tsx containing only a placeholder <h1> with the page name (no sections, no layout, no components):
   /  ·  /work  ·  /work/[slug]  ·  /services  ·  /pricing  ·  /contact
7. Create a public/brand/ folder (empty, for the wordmark later) and an .env.local.example with a RESEND_API_KEY placeholder. Do not build the contact API yet.
8. Add a clean .gitignore and initialise a git repo with one initial commit.

## Do NOT do this session
- No FloatingPillNav, CustomCursor, page transitions, RevealText, ParallaxImage, or any component.
- No GSAP/Lenis provider or ticker wiring.
- No marketing copy, no project data, no section markup, no styling beyond tokens + fonts.
- No contact form / API implementation.

## When done
1. Confirm `npm run dev` builds with zero errors and every route loads its placeholder heading.
2. Print a tree of what you created.
3. Give me a short, ordered list of the NEXT steps for when I return with designs (e.g. wire Lenis, build the nav, etc.) — but do not start them.
```

---

## How to use this
1. Make an empty project folder.
2. Copy `Project Structure/` and `Design Docs/` into it.
3. Open Claude Code in that folder, paste the block, let it scaffold.
4. Go design the screens (Claude / Figma). When you're back, build them in one `Pages/*.md` file at a time, and drop your transparent wordmark at `public/brand/wordmark.png`.
