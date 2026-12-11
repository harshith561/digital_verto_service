# DigitalVerto — Services Page

Standalone Services page project for **DigitalVerto**, built with semantic HTML5, **Tailwind CSS** (Play CDN), **Montserrat** typography, custom **`.dv-services-`** CSS effects, and modular inline vanilla JavaScript.

---

## Folder Structure

```text
digitalverto-services/
├── README.md
├── index.html
├── css/
│   └── style.css
└── images/
    ├── about/
    │   ├── about-collaboration.mp4
    │   └── companyteam.png
    ├── hero/
    │   └── hero-services-bg.jpg
    ├── marketing/
    │   ├── marketing-content.png
    │   ├── marketing-lead-generation.png
    │   ├── marketing-sem-ppc.jpg
    │   ├── marketing-seo.webp
    │   └── marketing-social-media.webp
    ├── principles/
    │   ├── principle-craft.svg
    │   ├── principle-execution.svg
    │   ├── principle-strategy.svg
    │   └── principle-transparency.svg
    ├── services/
    │   ├── service-01-branding-design.jpg
    │   ├── service-02-web-app-development.jpg
    │   ├── service-03-seo.png
    │   ├── service-04-ppc.png
    │   ├── service-05-social-media.png
    │   ├── service-06-pr-influencer.png
    │   ├── service-07-content-marketing.jpg
    │   ├── service-08-event-marketing.jpg
    │   ├── service-09-political-marketing.png
    │   ├── service-10-whatsapp-marketing.png
    │   └── service-11-video-production.jpg
    └── video/
        └── connect.mp4
```

---

## Page Sections

1. **Hero (`#services-hero`)**
   - Full-viewport (`100svh`) studio background with frosted editorial copy card, scroll indicator, and letter-by-letter human-paced typing/backspacing animation on `SERVICES`.
   - Stacks `OUR` above `SERVICES` on mobile viewports and displays them inline on `sm:` and larger screens.
2. **Best Services Gallery (`#services-gallery`)**
   - Category filter tabs (`All`, `Creative & Brand`, `Web & Tech`, `Search & Paid`, `Social & Content`, `Campaigns`) plus staggered zigzag showcase of all **11 services**:
     1. Branding & Design
     2. Web Development
     3. Search Engine Optimisation (SEO)
     4. PPC Services
     5. Social Media
     6. PR & Influencer Marketing
     7. Content Marketing
     8. Event Marketing
     9. Digital Marketing For Politicians
     10. WhatsApp Marketing
     11. Video Production
   - Hover zoom + revealed service descriptions on desktop; full non-clipped layouts across mobile and tablet.
3. **Integrated Marketing Engine (`#services-marketing`)**
   - Dark `#0d1010` section featuring three white editorial cards (`SEO & SEM / PPC`, `Social & Content`, `Lead Generation`) with Iris Blue / Luminous Aqua hover glows.
   - Responsive layout: 1 column on mobile, 2+1 centered layout on tablet (`md:`), and 3 columns on desktop (`lg:`).
4. **What We Stand For (`#services-principles`)**
   - Core methodology cards (`CHALLENGE`, `STRATEGY`, `RESULT`) with animated bottom-right corner accents and 2+1 centered layout on tablet (`md:`).
5. **About Our Team & Collaboration (`#services-about`)**
   - Agency collaboration overview, three white metric cards (`11`, `150+`, `99.4%`) with scroll-triggered `0`-to-target count-up animations (2+1 centered on mobile, 3-column on `sm:+`), and layered 3D-hover media frames with a background collaboration video (hover pause/play toggle) and foreground team photo.
6. **Connect & Discuss Services (`#services-connect`)**
   - Full-bleed muted background video CTA section with a highlighted Luminous Aqua (`#3de0dd`) consultation button and pulsing outer halo.

---

## Brand & Tech Stack

- **Styling**: Tailwind CSS CDN configured in `index.html` with DigitalVerto custom color tokens (`dv-iris`, `dv-aubergine`, `dv-white`, `dv-canvas`) plus `css/style.css` for custom keyframe animations, 3D card depth shadows, sheen sweeps, and `@media (prefers-reduced-motion: reduce)` rules.
- **Colors**:
  - Iris Blue: `#00b1af`
  - Luminous Aqua: `#3de0dd`
  - Aubergine: `#231f20`
  - Dark Surface: `#0d1010`
  - White: `#ffffff`
- **Typography**: Google Font **Montserrat** (`400`, `500`, `600`, `700`, `800`, `900`).
- **JavaScript**: Modular vanilla JS embedded inside `<script>` tags at the bottom of `index.html` (no external JS files or frameworks; no inline `style=""` attributes or `<style>` blocks).

---

## Local Preview & Deployment Notes

- **Preview locally**: Open `digitalverto-services/index.html` via a local static server (e.g., VS Code Live Server or `python -m http.server`) so local relative paths, `.mp4` videos, and `IntersectionObserver` features behave consistently across browsers.
- **Before going live**:
  - Replace the placeholder anchor targets (`href="#service-...-placeholder"`) on the 11 cards in `#services-gallery` with their live service page URLs.
  - Update `href="#contact-placeholder"` in `#services-connect` with your live Contact page, booking form, or WhatsApp consultation link.
