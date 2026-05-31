# Page: Project Detail (`/work/[slug]`)

The reusable case-study template. Every project (real or future) fills this exact shape — keeps them consistent and easy to add.

**Route:** `app/work/[slug]/page.tsx` (dynamic). Data per project as a TS object for now (no CMS yet).

---

## Sections (in order)

### 1. Hero
- Full-bleed image tinted with the project's accent colour (`data-theme`).
- Project name, large display (Bebas).

### 2. Meta row
- `Client · Year · Services` in Space Mono micro labels.

### 3. Problem / ambition
- 2–3 sentences. Lead with the problem, not the deliverable.
- *weld example:* "Studios couldn't find proven developers; developers had nowhere to show verified work. No product existed."

### 4. What I built
- Short paragraph: scope, what was designed + built solo.
- *weld:* brand, product design, production Next.js build — onboarding, profiles, search, two-sided matching.

### 5. Process imagery
- Full-width visuals, parallax scroll. 2–3 focal images max.

### 6. Outcome
- Bold stat row or pull quote. Counter animation on scroll-in.
- *weld:* **200** signups · **$0** paid · **1** solo build.
- The stack, as a mono line: `Next.js · TypeScript · Tailwind · Supabase · Vercel`.

### 7. Next project
- "Next →" links to the next slug. Keeps people inside the work.

### 8. Contact CTA
- "Work with me" → `/contact`.

---

## Per-project data shape (suggested)
```ts
type Project = {
  slug: string; name: string; client: string; year: string;
  services: string[]; accent: string; // hex for data-theme
  problem: string; built: string; stack: string[];
  stats: { value: string; label: string }[];
  hero: string; images: string[]; live?: string;
}
```
