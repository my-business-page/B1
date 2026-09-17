# B1 — Sip Snatch

## Project status
Blueprint/backbone phase only. **Do not build the final UI yet.** This document is the source of truth for the later implementation.

## Business intelligence
- Business: Sip Snatch
- Type: Singapore home-based café / drinks business
- Positioning: freshly brewed, made-to-order drinks; home-based operation
- Contact priority: WhatsApp first, Instagram second
- Official social hub: https://linktr.ee/sipsnatch
- Instagram: official profile linked from the business Linktree; exact handle should be read from the live profile before launch rather than guessed
- WhatsApp: official ordering channel exposed by the business Linktree
- Website status: no standalone business domain identified in the lead research
- Current evidence: official Linktree describes Sip Snatch as a Singapore home-based café and exposes WhatsApp ordering, menu and Instagram.
- Research source: https://linktr.ee/sipsnatch

## Website objective
Turn a social/WhatsApp-led home café into a polished local brand destination that increases discovery, trust and direct orders without pretending it is a large restaurant chain.

## Structural backbone
1. Global branded loading screen with Sip Snatch mark.
2. Sticky glass/morphing navigation: Home, Menu, Story, Gallery, FAQ, Contact/Order.
3. Home: cinematic drink hero, concise proposition, WhatsApp CTA, menu highlights, brand story, social proof, location/service-area note, final CTA.
4. Menu: categorized drinks with imagery, descriptions, optional price fields, availability badges and direct WhatsApp order buttons.
5. Story/About: home-based origin, craft, freshness and made-to-order positioning.
6. Gallery: drinks/product imagery with lightbox.
7. FAQ: ordering, pickup/delivery, lead time, custom requests and availability—only verified facts.
8. Contact/Order: WhatsApp-first conversion, Instagram, service-area information and map only if a public pickup location is verified.
9. Footer: brand, WhatsApp, Instagram, hours/availability if verified, navigation, legal/copyright.

## Visual blueprint
- Mood: fresh, energetic, premium-but-approachable.
- Palette: deep coffee/ink neutrals + a restrained cool accent inspired by the existing brand; exact colors to be sampled from authentic brand assets before implementation.
- Typography: oversized editorial display for headlines + highly legible modern sans for UI/body.
- Hero: macro drink photography, subtle liquid/glass depth, restrained parallax.
- Cards: soft radius, tactile surfaces, high-quality photography, no generic stock imagery.
- Motion: GSAP/Lenis-style smooth scroll, staggered reveals, image parallax, magnetic CTA, subtle cursor/light interaction on desktop; reduced-motion fallback.
- Mobile: thumb-friendly sticky WhatsApp CTA, compact nav, fast image loading, no heavy WebGL that harms performance.

## Conversion elements
Primary: Order on WhatsApp. Secondary: Instagram, Menu, enquire.

## Implementation rules
- Separate HTML/CSS/JS or equivalent files; no giant monolithic HTML.
- Mobile-first and desktop-polished.
- Use real business information only.
- Never invent menu items, prices, address, hours or contact details.
- Every section must earn its place; no empty filler blocks.
- Footer must be substantial.
- Build the architecture so later WhatsApp links, menu data and image assets are easy to update.
- Keep accessibility, SEO metadata, semantic HTML, performance and reduced-motion support from the beginning.
