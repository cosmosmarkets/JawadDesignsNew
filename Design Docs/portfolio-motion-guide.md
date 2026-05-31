# Motion Guide
**Jawad Design — Animation & Interaction System**

---

## Motion Personality

**Playful & bouncy** — things overshoot slightly, spring back, feel alive. Not cartoonish, not stiff. Like a premium toy: satisfying physics, unexpected delight. Every interaction should make the person feel like the site is *responding* to them.

> **Golden rule:** Motion should feel like it has mass. Things accelerate in and decelerate out — never linear.

---

## Easing Tokens

Define these once, use everywhere.

```js
// Use these in GSAP or CSS custom properties
const ease = {
  bounce:  "elastic.out(1, 0.4)",   // overshoot + settle — your primary ease
  snap:    "back.out(1.7)",          // sharp overshoot, snappy
  smooth:  "power3.out",             // standard enters/exits
  cinematic: "power4.inOut",         // slow, dramatic transitions
}
```

```css
/* CSS equivalents */
--ease-bounce: cubic-bezier(0.34, 1.56, 0.64, 1);
--ease-smooth: cubic-bezier(0.16, 1, 0.3, 1);
```

---

## Page Intro / Loader

**Full intro sequence.** This is the first handshake — it sets the entire tone.

### Recommended sequence (1.8s total)
```
0.0s  — Black screen, silence
0.3s  — Custom logo/wordmark draws in (SVG stroke animation or image fade)
0.8s  — Logo holds for a beat
1.2s  — Screen wipes or splits, content beneath is revealed
1.8s  — Hero settles into place with bounce ease
```

### Implementation options
- **GSAP Timeline** — most control, smoothest result
- **Framer Motion** (if using React/Next.js) — `AnimatePresence` + layout animations
- **CSS only** — viable for a simple fade/wipe, less control over sequencing

**Pitfall:** Don't make the loader too long. After 2s users get impatient. Keep it tight.

---

## Scroll Animations

### Text Reveals
Lines stagger in from below as they enter the viewport. Each line is a separate element.

```js
// GSAP SplitText + ScrollTrigger
gsap.from(".reveal-line", {
  y: 60,
  opacity: 0,
  duration: 0.8,
  stagger: 0.08,
  ease: "power3.out",
  scrollTrigger: { trigger: ".reveal-line", start: "top 85%" }
})
```

**Note:** Wrap each line in a `overflow: hidden` div so text clips while rising — cleaner than a raw fade.

---

### Image Parallax
Images move slower than the scroll — creates foreground/background depth.

```js
gsap.to(".parallax-img", {
  yPercent: -20,
  ease: "none",
  scrollTrigger: {
    trigger: ".parallax-img",
    scrub: true  // ties directly to scroll position
  }
})
```

**Usage:** Project thumbnails, the hero image, background textures. Don't parallax everything — pick 2–3 focal elements.

---

### Pinned Sections
Section stays fixed while inner content scrolls through it — great for showcasing a project's story.

```js
ScrollTrigger.create({
  trigger: ".pin-section",
  start: "top top",
  end: "+=200%",
  pin: true,
  scrub: 1
})
```

**Usage:** One pinned section max per page. Best for a "featured project" deep-dive.

---

### Counter Animations
Stats count up when they scroll into view.

```js
gsap.from(".counter", {
  textContent: 0,
  duration: 1.5,
  ease: "power2.out",
  snap: { textContent: 1 },
  scrollTrigger: { trigger: ".counter", start: "top 80%" }
})
```

**What to count:** Projects completed, years active, client revenue driven, etc. Keep it 3 stats max.

---

## Hover Interactions

### Magnetic Buttons
Button drifts toward the cursor when hovering nearby — feels alive, premium.

```js
const btn = document.querySelector('.magnetic')
btn.addEventListener('mousemove', (e) => {
  const rect = btn.getBoundingClientRect()
  const x = e.clientX - rect.left - rect.width / 2
  const y = e.clientY - rect.top - rect.height / 2
  gsap.to(btn, { x: x * 0.3, y: y * 0.3, duration: 0.3, ease: "power2.out" })
})
btn.addEventListener('mouseleave', () => {
  gsap.to(btn, { x: 0, y: 0, duration: 0.5, ease: "elastic.out(1, 0.4)" })
})
```

**Usage:** Primary CTA buttons only. "Let's build something." / "Work with me."

---

### Custom Cursor
Replace the default cursor. Changes state on hover.

```
Default state:  Small circle (12px), outline only
Hover on links: Expands to 40px, fills with accent color
Hover on projects: Shows text inside cursor — "VIEW" or "OPEN"
Hover on images: Cursor inverts or shows a custom icon
```

**Library:** [cursor.js](https://github.com/nicktindall/cycler) or build with GSAP `quickTo` for smooth lag effect.

**Pitfall:** Always hide the cursor on mobile/touch — check `pointer: fine` in CSS media queries.

---

### Image Tilt / 3D
Project cards tilt in 3D toward the mouse position.

```js
card.addEventListener('mousemove', (e) => {
  const rect = card.getBoundingClientRect()
  const x = (e.clientX - rect.left) / rect.width - 0.5
  const y = (e.clientY - rect.top) / rect.height - 0.5
  gsap.to(card, {
    rotateY: x * 15,
    rotateX: -y * 15,
    duration: 0.4,
    ease: "power2.out",
    transformPerspective: 800
  })
})
card.addEventListener('mouseleave', () => {
  gsap.to(card, { rotateY: 0, rotateX: 0, duration: 0.6, ease: "elastic.out(1, 0.3)" })
})
```

---

### Text Scramble
Letters randomize, then resolve to the real word on hover.

```js
// Simple scramble effect
const chars = "!<>-_\\/[]{}—=+*^?#"
function scramble(el) {
  let iteration = 0
  const interval = setInterval(() => {
    el.innerText = el.dataset.value
      .split("")
      .map((char, i) => i < iteration ? char : chars[Math.floor(Math.random() * chars.length)])
      .join("")
    if (iteration >= el.dataset.value.length) clearInterval(interval)
    iteration += 0.5
  }, 30)
}
```

**Usage:** Nav links, section headings, the hero name. Don't overuse — 2–3 instances max.

---

## Timing Reference

| Interaction | Duration | Ease |
|---|---|---|
| Button hover | 200–300ms | `power2.out` |
| Magnetic drift | 300ms | `power2.out` |
| Magnetic release | 500ms | `elastic.out` |
| Text scramble | ~600ms total | linear |
| Scroll text reveal | 800ms | `power3.out` |
| Card tilt | 400ms | `power2.out` |
| Card tilt release | 600ms | `elastic.out` |
| Page intro | 1800ms total | staged |

---

## Tech Stack Recommendation

| Tool | Use | Cost |
|---|---|---|
| **GSAP** | Everything scroll + hover | Free (non-commercial) / $150 commercial |
| **GSAP ScrollTrigger** | Scroll animations, pinning, scrubbing | Included with GSAP |
| **GSAP SplitText** | Text line/word/char splitting | Club GSAP ($150) |
| **Framer Motion** | If building in Next.js/React | Free |
| **Lenis** | Smooth scroll wrapper | Free |

**Minimum viable:** GSAP free + Lenis + hand-rolled cursor. Gets you 80% of the effect list above.

---

## One-Line Summary

> Bouncy, physical, alive — every interaction makes the site feel like it's paying attention to the person using it.
