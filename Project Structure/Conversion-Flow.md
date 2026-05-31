# Conversion Flow

How a stranger becomes a paying client. Every section on the site exists to move the visitor one step down this path. If a section doesn't serve a step here, cut it.

> **Target:** a tech-startup founder (or serious creative) who wants to look a tier above where they are and will pay someone who *gets it*.
> **Goal feeling:** impressed, slightly intimidated — *"I need to work with them before my competitor does."*
> **Primary conversion:** an enquiry email via `/contact` (reply within 24h).

---

## The funnel

```
1. LAND      Hero — gravity in 3 seconds
      ↓  hook + one CTA
2. BELIEVE   Work — proof the talent is real (weld case study)
      ↓
3. TRUST     About + Process — one person, ships in 5 days, no agency risk
      ↓
4. QUALIFY   Pricing — "can I afford this / is this for me?" answered fast
      ↓
5. ACT       Contact — low-friction enquiry, scarcity ("one project at a time")
```

---

## Step by step

### 1. Land — *earn the scroll*
- The hand-drawn wordmark + one declarative headline do the work.
- One CTA only: **"See the work"** (scrolls to Work). No nav noise competing.
- **Win condition:** they keep scrolling instead of bouncing.

### 2. Believe — *prove it's real*
- The masonry teaser → the **weld** flagship. Real product, real outcomes (200 signups, $0 paid, built solo).
- Lead with the *problem/ambition*, not the deliverable.
- **Win condition:** "this person can actually build, not just decorate."

### 3. Trust — *de-risk hiring one person*
- About reframes "solo" as the feature: undivided attention, nothing lost in handoffs.
- Process shows a clear **5-day** path — predictable, not a mystery.
- **Win condition:** "working with one person is safe *because* it's one person."

### 4. Qualify — *answer money fast*
- Three tiers, prices visible ("from $X" = conversation starter, not a hard quote).
- "Always included" (fast, SEO, owned code, responsive, analytics) removes objections.
- **Win condition:** they self-select a tier in their head before contacting.

### 5. Act — *make enquiring easy and a little urgent*
- One clear action: leave an email, get a plan + price within 24h.
- Scarcity is real: **one project at a time** / "one seat this month."
- Pre-fill the chosen tier (e.g. `/contact?tier=...`) so the enquiry arrives qualified.
- **Win condition:** the email lands in `hi@jawad.design`.

---

## CTA ladder (consistency matters)

| Stage | CTA copy | Goes to |
|---|---|---|
| Hero | "See the work" | scroll → Work |
| Work / project | "Work with me" | `/contact` |
| Pricing tier | "Start a [tier]" | `/contact?tier=...` |
| Global (footer + homepage close) | "Let's build something" | `/contact` |

Avoid soft CTAs: *"Get in touch," "Let's collaborate," "Reach out."*

---

## Friction to kill

- No login, no multi-step form, no "book a discovery sprint." One email field + a message.
- Pricing must be **visible** — hiding it loses founders who want to qualify themselves.
- Mobile: the floating pill keeps `/contact` one tap away on every screen.

---

## What to measure (Vercel Analytics / Plausible)

- Scroll depth on the homepage (do they reach Work? Pricing?).
- Clicks on each CTA (which tier draws interest).
- `/contact` page views → enquiries submitted (the only conversion that counts).
