# Page: Work (`/work`)

The full gallery. Proves the talent is real. Currently one flagship (weld) + placeholders designed to read as a full grid.

**Route:** `app/work/page.tsx` → links to `app/work/[slug]/page.tsx`

---

## Sections

### 1. Header
- Short, confident line. e.g. *"The work."* / *"Selected work."*
- No long intro — let the grid talk.

### 2. Masonry gallery
- Intentional collage: mixed sizes (2/3 + 1/3, occasional full-width). Planned, not random.
- 4–6 slots. **weld is live; 3–5 are "Coming soon" / concept placeholders styled identically** so the layout reads full.
- Card states:
  - Default: greyscale, muted.
  - Hover: colour snaps in (project accent), 3D tilt toward cursor, name scrambles → resolves, "VIEW" in custom cursor.
- Each card → `/work/[slug]`.

### 3. Closing CTA
- *"One seat is open this month."* → **"Work with me"** → `/contact`.
*Funnel: BELIEVE → ACT.*

---

## Placeholder strategy
- Real: **weld**.
- Placeholders: label clearly (e.g. "In the studio" / "Coming soon") or use self-initiated concept pieces. Identical card styling so the grid never looks empty.
- Swap placeholders for real case studies as they ship — see `Project-Detail.md` for the template each one fills.
