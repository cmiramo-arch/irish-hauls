# Irish Hauls — Landing Page Spec

**Date:** 2026-06-03
**Type:** Single-page marketing site for a local junk-hauling business.

## Goal
A bold, friendly one-page site that converts local visitors into texts/emails. Visual
language matches the existing cartoon mascot logo (kelly green, dark forest green, gold
gradient, cream, heavy black outlines, shamrocks).

## Contact / facts
- **Text:** (317) 850-5896 → `sms:+13178505896`
- **Email:** irishhauls@gmail.com → `mailto:`
- **Owners:** two college students running their own business (trust/likability angle).
- **Service area:** Indianapolis & surrounding areas (317).

## Tech
- Static HTML + CSS + vanilla JS. No framework, no build step.
- Files: `index.html`, `styles/styles.css`, `scripts/main.js`, `assets/logo.jpeg`.
- Truck art: hand-coded inline **SVG** of a navy-blue 2003-style F150 in the logo's
  bold-outline cartoon style (animatable, scalable, no API key needed).

## Palette (from logo)
kelly `#2f9e3f` · bright green `#46b94f` · forest `#173d1d` · deep forest `#0f2a14` ·
gold `#e9b949` · gold-light `#f6d574` · cream `#f6f1e3` · ink `#14160f` · navy `#27375f`.

## Type
Display: **Anton** (heavy condensed, matches logo lettering). Body: **Nunito** (friendly,
rounded). `font-display: swap`, 2 families max.

## Sections (top→bottom)
1. **Hero** — logo (3s intro animation on load), name + tagline, primary CTAs (Text / Email).
   Light cream background so logo corners blend.
2. **Services** — dark forest-green band, cream cards w/ bold icons: Junk Removal,
   Property Cleanouts, Furniture & Appliance Haul-Off, Yard & Garage, Single-Item Pickup.
3. **Story** — "Two college students, one truck, no job too small." Navy F150 SVG lives here.
4. **How it works** — 3 steps (Text a photo → We quote → We haul it) + trust points.
5. **Contact / footer** — repeat phone + email, service area, shamrock motif, copyright.

## Logo intro animation (~3s, once per load)
Badge scales + fades in, gold name sweeps up, a shamrock spins, a light "shine" sweeps
across the logo, settling by ~3s. Respect `prefers-reduced-motion` (logo appears instantly,
no motion). Plays once on initial load only.

## Responsive
Mobile-first, tested to 320px. Thumb-sized CTAs. `sms:`/`mailto:` links tap straight
into the device's texting / mail app.

## Non-goals (YAGNI)
No backend, no form submission, no CMS, no multi-page routing, no analytics (can add later).
