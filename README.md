# retry99.com — Website Redesign

> n8n-inspired dark SaaS aesthetic. Showcases Studio99, Claudette, IT in a Box, and AI consulting services. Built with Next.js + Tailwind + shadcn/ui.

## Design Inspiration

**Emulating: [n8n.io](https://n8n.io)**

| Element | n8n approach | retry99 adaptation |
|---|---|---|
| Hero | Bold headline + workflow screenshot | Bold headline + Claudette/agent demo |
| Color | Dark bg, purple/pink gradient accents | Dark bg, custom brand gradient |
| Nav | Clean top nav, sticky, frosted glass | Same pattern |
| Social proof | Customer logos + testimonials | Products shipped + sessions run |
| Sections | Use cases → Integrations → Pricing | Products → Services → Contact |
| CTA | "Get started free" | "Book a session" / "Try Claudette" |
| Animations | Subtle scroll reveals | GSAP ScrollTrigger reveals |

---

## Tech Stack

| Layer | Tool |
|---|---|
| Framework | Next.js 14 (App Router) |
| Styling | Tailwind CSS |
| Components | shadcn/ui |
| Animations | GSAP + ScrollTrigger |
| Design tokens | design.md format |
| OG images | og-image-skill (auto-generated) |
| Deployment | Vercel or Cloudflare Pages |

---

## Skills Used (Open Design)

| Skill | Purpose |
|---|---|
| `od-design-brief` | Generate design brief before any code |
| `od-brand-guidelines` | Lock colors, typography, tone |
| `od-web-design-guidelines` | Page structure and layout rules |
| `od-frontend-design` | Component design phase |
| `od-frontend-dev` | Implementation phase |
| `od-shadcn-ui` | Component library scaffolding |
| `od-gsap-scrolltrigger` | Scroll-triggered animations |
| `od-gsap-react` | GSAP integration with Next.js |
| `od-copywriting` | Headlines, CTAs, section copy |
| `od-screenshots-marketing` | Marketing screenshots of products |
| `od-ui-ux-pro-max` | UX review each phase |
| `od-creative-director` | Final polish and consistency pass |

---

## Vault Tools

| Tool | Role |
|---|---|
| [Flystar SaaS](https://github.com/Seyma44/flystar-saas-website) | Next.js + Tailwind SaaS template reference |
| [styleseed](https://github.com/bitjaru/styleseed) | 69 design rules, Stripe/Linear/Vercel-inspired components |
| [web-design](https://github.com/KAOPU-XiaoPu/web-design) | Spec-first design.md workflow enforcement |
| [design.md](https://github.com/google-labs-code/design.md) | Design token format + Tailwind export |
| [border-beam](https://github.com/Jakubantalik/border-beam) | Animated glow border for hero/feature cards |
| [og-image-skill](https://github.com/stevysmith/og-image-skill) | Auto-generate branded OG images per page |
| [brand-docs](https://github.com/ferdinandobons/brand-docs) | Extract colors/layouts into reusable brand kit applied across all generated docs |
| [oh-my-design](https://github.com/kwakseongjae/oh-my-design) | 67 real company design.md files — use n8n/Linear/Vercel as reference for retry99 brand |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | Curated markdown design systems from Stripe, Vercel, Linear — AI-ready format |
| [cc-design](https://github.com/ZeroZ-lab/cc-design) | Claude Code skill enforcing brand context during component coding |

---

## Site Architecture

```
/                   → Hero + tagline + CTA
/products           → Claudette · Studio99 · IT in a Box
/services           → AI consulting, automation, agent builds
/work               → Case studies, demos, vault showcase
/about              → Who is mines / Rasheed, background
/contact            → Book a session, Telegram link
```

---

## Phases

### Phase 1 — Design Foundation (Week 1)
**Goal:** Lock brand, tokens, and page spec before any code.

- [ ] Run `od-design-brief` — capture site goals, audience, tone
- [ ] Run `od-brand-guidelines` — define palette, typography scale, spacing system
- [ ] Run `od-web-design-guidelines` — layout grid, section patterns, nav behavior
- [ ] Screenshot n8n.io + 2 other references (Linear, Vercel) via `od-screenshot`
- [ ] Generate `design.md` token file (colors, fonts, radii, shadows)
- [ ] Finalize sitemap (6 pages above)
- [ ] Write copy brief per section via `od-copywriting`

**Deliverable:** `design/brief.md` · `design/tokens.md` · `design/sitemap.md`

---

### Phase 2 — Component System (Week 2)
**Goal:** Build reusable design system before pages.

- [ ] Scaffold Next.js 14 + Tailwind + shadcn/ui via `od-shadcn-ui`
- [ ] Apply design tokens to Tailwind config
- [ ] Build core components:
  - `<NavBar>` — sticky, frosted glass, mobile hamburger
  - `<HeroSection>` — headline, subline, CTA, product screenshot
  - `<FeatureCard>` — icon + title + body, border-beam on hover
  - `<ProductShowcase>` — tabbed or scroll-driven product demo
  - `<SocialProof>` — stats bar + testimonial cards
  - `<PricingSection>` — tiered cards
  - `<Footer>` — links, social, copyright
- [ ] Run `od-frontend-design` review on each component
- [ ] Run `od-ui-ux-pro-max` audit

**Deliverable:** `/components/` — full component library

---

### Phase 3 — Content & Copy (Week 2–3)
**Goal:** Real copy and assets in every section.

- [ ] Write all headlines and body copy via `od-copywriting`
- [ ] Generate marketing screenshots of Claudette + dashboard via `od-screenshots-marketing`
- [ ] Generate OG images for all 6 routes via `og-image-skill`
- [ ] Source/create product demo GIF or video (Claudette TUI, n8n workflow)
- [ ] Run `od-creative-director` pass on copy + visuals alignment

**Deliverable:** `/public/` — screenshots, OG images, demos · `/content/` — copy

---

### Phase 4 — Page Build (Week 3)
**Goal:** Assemble pages from components + content.

- [ ] Build `/` — hero, features, social proof, CTA strip
- [ ] Build `/products` — Claudette · Studio99 · IT in a Box cards
- [ ] Build `/services` — consulting tiers, what we build
- [ ] Build `/work` — case studies, vault highlight
- [ ] Build `/about` — bio, stack, philosophy
- [ ] Build `/contact` — form, Telegram CTA, calendar embed
- [ ] Run `od-frontend-dev` review on each route
- [ ] Mobile responsiveness pass

**Deliverable:** All 6 routes functional, desktop + mobile

---

### Phase 5 — Animation & Polish (Week 4)
**Goal:** GSAP animations, performance, SEO, launch.

- [ ] Add scroll reveals via `od-gsap-scrolltrigger` (section entrances)
- [ ] Add hero text animation via `od-gsap-timeline`
- [ ] Add `border-beam` glow on product/feature cards
- [ ] Run `od-creative-director` final pass
- [ ] SEO: meta tags, sitemap.xml, robots.txt, structured data
- [ ] Lighthouse audit — target 90+ performance
- [ ] Set up Vercel/Cloudflare Pages deploy
- [ ] Point retry99.com DNS

**Deliverable:** Live at retry99.com

---

## Design Tokens (Draft)

```css
/* Brand palette — n8n-inspired dark */
--bg-base:       #0a0a0a;
--bg-surface:    #111111;
--bg-elevated:   #1a1a1a;
--accent-1:      #7c3aed;   /* purple */
--accent-2:      #ec4899;   /* pink */
--accent-grad:   linear-gradient(135deg, #7c3aed, #ec4899);
--text-primary:  #f9fafb;
--text-muted:    #6b7280;
--border:        #2d2d2d;
--radius-card:   12px;
--radius-btn:    8px;
```

---

## Status

`[planning]` — Phase 1 starting. Design brief next step.
