# Page: Contact (`/contact`)

The last impression — should feel like a studio, not a form. Low friction, a little urgency.

**Route:** `app/contact/page.tsx` + a Route Handler (`app/api/contact/route.ts`) that emails `hi@jawad.design` via Resend.

---

## Sections

### 1. Big type
- *"Let's build something."* Full-bleed, confident.

### 2. The form (artistic, tactile)
- Minimal fields: **name · email · message** (+ hidden `tier` if arriving from `/pricing?tier=...`, shown as a small pre-filled label).
- Styling: rough-edged borders (rough.js), slightly rotated handwritten-style labels, grain underneath.
- Submit: "Send it" → Route Handler → email to you. Success state in-brand (not a default alert).
- **Win condition:** enquiry lands within the form, you reply in 24h.

### 3. The pitch / scarcity
- "One project at a time, so yours gets undivided attention. One seat this month."
- Reinforces premium + urgency without pressure.

### 4. Socials + direct
- Row: Instagram · Behance · LinkedIn (confirm which are live) — icon + handle.
- Email shown directly: `hi@jawad.design`.
- **Discord** as a CTA card, not a plain link (confirm if live).
- **Calendly** embed, restyled to match the site (not default Calendly UI) — optional.

---

## Build notes
- Resend free tier handles the email. Optional: also insert the lead into a Supabase table if you want a record.
- Validate fields client-side + server-side. Honeypot field for spam.
- Pre-fill tier from query param so enquiries arrive qualified.

> **Fix carried from MASTER-DOC:** the current live OG image points at `localhost:3000` — set a real absolute URL in metadata for proper link previews.
