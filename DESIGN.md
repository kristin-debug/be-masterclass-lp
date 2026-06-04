# DESIGN.md — Mindvalley Masterclass Landing Pages

Design system for Mindvalley masterclass registration pages. Extracted from the live
`mindvalley.com/be-extraordinary/masterclass/purpose-var` page. Any AI tool building
or editing these pages must follow this file.

## Brand Tokens

### Colors
| Token | Value | Use |
|---|---|---|
| `--mv-purple` | `#7A12D4` | Primary CTA buttons, key accents, links |
| `--mv-purple-dark` | `#5E0EA6` | CTA hover state |
| `--mv-blue` | `#7ABFFF` | Secondary accent, highlights, icons |
| `--mv-bg-blue` | `#EBF5FF` | Soft section backgrounds |
| `--mv-bg-purple` | `#F5E7FF` | Soft section backgrounds (alternate) |
| `--mv-ink` | `#1A1A2A` | Headlines, body text |
| `--mv-ink-soft` | `#4A4A5A` | Secondary text |
| `--mv-white` | `#FFFFFF` | Page background, button text |

Light theme only. Generous whitespace. No gradients heavier than a subtle soft-purple wash.

### Typography
- Brand font is MV Grotesk. Web fallback stack: `'Hanken Grotesk', Verdana, system-ui, sans-serif` (load Hanken Grotesk from Google Fonts).
- Headlines: 600–700 weight, tight leading (1.1), large (clamp 32–56px).
- Body: 400 weight, 17–19px, leading 1.6.
- Eyebrow labels: 13px, uppercase, letter-spacing 0.12em, purple or ink-soft.

### Buttons
- Primary CTA: background `--mv-purple`, white text, **fully rounded pill (border-radius: 60px)**, 16–18px text, padding 18px 40px. Hover: `--mv-purple-dark`.
- CTA copy: benefit-led, 2–4 words. Canonical: **"Reserve my spot now"**. Never "Submit".
- One primary CTA per page, repeated down the page. No competing buttons.

## Page Rules (CRO + brand)
1. **One page, one goal**: masterclass registration. No global nav, no footer link maze.
2. **Sign-up form is a fixed component** — Name, Email, Select Date, Select Time,
   "Reserve my spot now" button, legal consent line. Reproduce exactly; do not redesign.
3. Headlines sell the **outcome + timeframe**, never "free webinar".
4. All proof is real: quotes from the BE testimonials CSV / script case studies, with real
   names, professions, locations. Never invent counts, timers, or quotes.
5. Urgency must be genuine: real session dates/times, "limited time" only as on the live page.
6. Mobile-first: single column, CTA within thumb reach, hero under 80vh on mobile.
7. No em dashes in copy. Full Unicode. No hype words ("unlock", "skyrocket").
8. Footer carries the standard results disclaimer.

## Approved Imagery (from Storyblok Main, space 60579)
All served via `storyblok-cdn.mindvalley.com` with `?quality=80&auto=webp&width=...`:
- **On-stage Vishen** (`author-vishen.jpg`, the image the live page uses) → V1 + V3 Meet-Vishen sections.
- **Editorial seated portrait** (`vishen-lakhiani-founder-and-ceo-of-mindvalley.png`) → V2 Meet-Vishen (matches narrative tone).
- **BE Extraordinary banner** (`be-extraordinary-masterclass-vishen-mindvalley.webp`) — held as hero option.
- **3MIQ branded title graphic** (`3miq_1920x1080_en.webp`) — held as a section/hero option.
Headshot containers are landscape `aspect-ratio:4/3`, `object-fit:cover`.

## Files
- `index.html` — review hub for CEO (links + rationale per variant)
- `v1-piece-of-paper.html` — concreteness + brevity lever
- `v2-not-your-goals.html` — pattern interrupt + narrative lever
- `v3-masters.html` — social proof density lever
